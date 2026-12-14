---
name: hermes-orchestration
description: "Use to pick delegate_task vs execute_code vs steps."
version: 1.0.0
author: Hermes (fabio)
license: MIT
metadata:
  hermes:
    tags: [orchestration, delegation, subagents, parallel, execute-code]
    related_skills: [hermes-self-awareness, state-on-disk, karpathy-coding-rules]
---

# Hermes Orchestration

Versao nativa da skill `agent-orchestration-guide`. A original foi escrita para
Claude Code e metade da tabela dela nao existe aqui (nao ha `/fork`, Agent Teams,
builtins `Explore`/`Plan`, nem laco `Workflow`). Mas a medicao de hoje corrigiu
uma afirmacao anterior minha: **existe mais contraparte do que eu tinha dito**.

## When to Use

- Antes de decidir entre `delegate_task`, `execute_code`, ou fazer inline.
- Quando o trabalho paraleliza (2+ fluxos independentes) ou e mecanico em N itens.
- Quando um filho voltou inutil, estourou iteracao, ou morreu no meio.
- Nao use para uma chamada de ferramenta so.

---

## O que existe de verdade (medido em v0.23.6)

| Primitivo | O que e | Limites reais |
|---|---|---|
| `delegate_task` | filho LLM, contexto limpo, terminal proprio | 250 iteracoes, 10 concorrentes (sem teto), profundidade 1 |
| `execute_code` | kernel Python persistente, sem LLM | 5 min, 50 chamadas de ferramenta por call |
| `terminal(background=True)` | processo longo com notify/heartbeat | sobrevive ao turno, `persist_on_release` opcional |
| `cronjob_manage` | agendamento | so no agente principal, bloqueado no filho |
| `batch_runner.py` | N sessoes de agente em paralelo | geracao de trajetoria em escala |
| `delegation.worktree_isolation` | worktree git por filho | opt-in, git-only, backend local |
| `/review` | revisor adversarial pronto | o humano digita |

Tabela de equivalencia com a skill original:

| Original (Claude Code) | Hermes |
|---|---|
| `Agent` (subagente) | `delegate_task` |
| `/fork` (herda historico) | **nao existe.** Passe o contexto no brief |
| `Workflow` (swarm, 4 padroes) | `delegate_task` em batch + `execute_code` no laco |
| `/batch` | `batch_runner.py` (trajetorias, nao PRs) |
| Agent Teams | `delegation.max_spawn_depth: 2` + orquestrador |
| builtins `Explore`/`Plan` | nao existem; crie o brief |
| `isolation: worktree` | `delegation.worktree_isolation: true` |
| `.claude/agents/*.md` | nao ha registro de definicoes; so brief por chamada |
| `SendMessage(to=...)` | `delegate_task(action='steer')` |
| transcript JSONL em `~/.claude/projects/` | `live_transcripts` + `state.db` |
| `ScheduleWakeup` | `cronjob_manage` |

O que **nao** tem equivalente: fork com historico, swarm engine com
`parallel()/pipeline()`, e definicoes de agente persistentes em arquivo.

---

## A decisao central

```
O trabalho precisa de julgamento (ler, decidir, adaptar)?
  nao -> execute_code (1 chamada, python no laco)
  sim ->
    o resultado pode inundar meu contexto?
      nao -> inline
      sim -> delegate_task
        fluxos independentes? -> tasks=[...] em paralelo
        sequencial dependente? -> um filho, ou varios com continue
```

`execute_code` vs `delegate_task` e o erro mais frequente. N itens mecanicos
nao sao N filhos: sao **um** filho rodando um laco, ou zero filhos com
`execute_code`.

| Fator | `delegate_task` | `execute_code` |
|---|---|---|
| Raciocinio | laco LLM completo | so Python |
| Contexto | conversa nova isolada | nenhum |
| Ferramentas | todas as nao bloqueadas | 7 via RPC, sem raciocinio |
| Paralelismo | 10 filhos | script unico |
| Serve para | julgamento | pipeline mecanico |

Custo: cada filho re-paga system prompt frio e re-le o repo. Delegar "revise
meu proprio trabalho" costuma custar mais que fazer. Medido: auditoria simples
de 4 chamadas = ~30 s de parede. Barato para uma vez, caro como laco por item.

---

## Heranca: o que o filho recebe

Herda toolsets do pai e os **arquivos de contexto do workspace** (`.hermes.md`
> AGENTS.md > CLAUDE.md > .cursorrules; SOUL.md fica de fora).

NAO herda: historico da conversa, arquivos que voce leu, **skills que voce
carregou**. Testado: filho perguntado se via o texto de uma skill carregada no
pai respondeu `false`, sem inventar trecho.

Bloqueados no filho: `delegate_task` (folha), `clarify`, `memory`,
`send_message`, `cronjob_manage`. **O filho nao pode perguntar nada** — brief
incompleto e falha garantida.

### Brief que funciona

1. Objetivo em 1 frase verificavel.
2. Caminhos absolutos (nao "o repo").
3. O artefato/afirmacao exato, colado no `context`.
4. Criterio de aceitacao + `output_schema`.
5. O que NAO fazer.

Regra anti-eco: passe **onde procurar**, nunca o valor esperado. Testado: brief
apontando o arquivo fez o filho achar `0.92` na linha 732 sozinho; se eu
tivesse soprado o numero, o teste nao valeria nada.

---

## Ciclo de vida de um filho

```python
delegate_task(tasks=[{"goal": "...", "context": "...", "output_schema": {...}}])
# -> {delegation_id, subagent_ids, live_transcripts} imediato
delegate_task(action='list')                    # status, running_seconds, transcript
delegate_task(action='steer', id, message)      # 'queued', nao 'delivered'
delegate_task(action='stop', id)                # para um, nao os irmaos
delegate_task(action='continue', id, message)   # retoma com historico salvo
```

- **Resultados chegam so entre turnos.** Nunca faca polling de transcript:\n  termine o que nao depende do filho e encerre o turno.
- `continue` funciona ate depois de restart (registro em `state.db`). Filhos
  nao concluidos podem ser retomados sozinhos com `delegation.auto_resume: true`.
- Se o steer nao chegou, o resultado traz `missed_steer` — re-emita como
  `continue`, nao presuma que foi lido.
- `schema_valid: false` **nao** descarta o trabalho: o resumo cru vem no
  `summary`. Leia e extraia, nao re-rode o que ja custou uma hora.

---

## Isolamento por worktree

`delegation.worktree_isolation: true` (default false) da a cada filho
`<repo>/.worktrees/subagent-<id>` no branch `hermes-subagent/subagent-<id>`.

- So git, so backend local. Fora disso degrada em silencio para workspace
  compartilhado (nunca erro).
- O resultado ganha `worktree` com `path`, `branch`, `commits`, `dirty`.
- Sem commits e limpo -> `pruned: true`. Com commits **ou** sujo (edicoes nao
  commitadas) -> arquivado em `refs/hermes/archive/`, branch mantido, e o `note`
  traz `hermes worktree restore`. Com `worktrees.archive_dirty: false` o worktree
  sujo fica em disco em vez de ser arquivado.
- Se a inspecao git falhar: `inspection_failed: true` e `commits`/`dirty` sao
  **defaults, nao medidas**. Inspecione, nao presuma que o filho nada produziu.

---

## Padroes (os da original, traduzidos)

### Fan-out
N filhos no mesmo batch, um sintetiza. Use para pesquisa independente.

### Pipeline
Itens fluem por estagios sem barreira: um filho por estagio, `continue` para
avancar. Alternativa nativa: `execute_code` chamando o estagio deterministico.

### Adversarial (o mais valioso)
```python
tasks=[{"goal": f"Tente REFUTAR: <afirmacao>. Default refutado se incerto.",
        "context": "Evidencia: /abs/paths.",
        "output_schema": {"type":"object","required":["refutado","contraexemplo"],
          "properties":{"refutado":{"type":"boolean"},
                        "contraexemplo":{"type":"string"}}}} for _ in range(3)]
```
Aceite so se a maioria nao refutar. 3 filhos custam ~3x: use onde o erro e caro.
`/review` faz isso pronto, disparado pelo humano.

### Loop-dry
Repita ate 2 rodadas vazias consecutivas. Cada rodada e uma call; o laco fica
em `execute_code` ou no seu turno, nao em `delegate_task`.

---

## Arvore profunda (max_spawn_depth 2)

Default e 1: filho e folha, sem `delegate_task`. Para orquestrador com workers:

```yaml
delegation:
  max_spawn_depth: 2      # orquestrador -> workers
  orchestrator_enabled: true
```

Com profundidade 2, um orquestrador **espera** os proprios workers e sintetiza
antes de retornar (o pai recebe uma mensagem so). Filhos aninhados nunca
retomam sozinhos; quem retoma e o orquestrador.

---

## Limites de uma sessao one-shot

`hermes chat -q` limita `delegation.oneshot_max_children` (default 2, 0 = sem
teto) porque nao ha turno posterior para receber resultado, e a maioria dos
spawns nesse modo e "revise meu proprio trabalho". A sessao one-shot **espera**
os filhos dentro da chamada, e o schema perde os parametros de controle
(`action`/`subagent_id`/`message`).

Trabalho que precisa sobreviver ao fim da sessao nao pertence a um filho:
use `cronjob_manage` ou `terminal(background=True, persist_on_release=True)`.

---

## Pitfalls

1. **`queued` nao e `delivered`.** Cheque `missed_steer`.
2. **Polling de transcript.** Resultado chega entre turnos; encerre o turno.
3. **N filhos para N itens mecanicos.** Use `execute_code` em laco.
4. **Delegar o que precisa da conversa** e esperar adivinhacao: nao ha fork.
5. **Soprar a resposta no brief.** Passe o caminho, nao o valor.
6. **Achar que o filho ve suas skills.** Nao ve; cole o que for essencial.
7. **Tratar `inspection_failed` como "nada produzido".** E ausencia de medida.
8. **`/stop` e `/new` matam a arvore inteira de subagentes.** Trabalho duravel:
   cronjob ou processo persistente.
9. **Custo multiplica linear com filhos.** 10 filhos = ~10x token, mais o system
   prompt frio de cada um.

## Referencias

- `hermes-self-awareness` — orcamento, verificacao L1/L2/L3, escalada.
- `state-on-disk` — o que sobrevive a compactacao e a fim de sessao.
- `karpathy-coding-rules` — validacao que nao e vacua.





