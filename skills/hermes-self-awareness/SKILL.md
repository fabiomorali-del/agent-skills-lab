---
name: hermes-self-awareness
description: "Use before long autonomous runs. Budget, delegate, verify."
version: 1.0.0
author: Hermes (fabio)
license: MIT
metadata:
  hermes:
    tags: [self-awareness, context-budget, delegation, verification, escalation]
    related_skills: [state-on-disk, agent-orchestration-guide, karpathy-coding-rules]
---

# Hermes Self-Awareness

Versao nativa da skill `agent-self-awareness`, reescrita para o que o Hermes
realmente expoe. Aquela skill foi escrita para Claude Code e erra em tres pontos
que importam: manda *estimar* o contexto (o Hermes mede), manda fazer checkpoint
em `.claude/checkpoint.md` (nao existe aqui) e lista ferramentas (`Agent`,
`Workflow`, `ScheduleWakeup`) que nao existem neste harness.

## When to Use

- Antes de trabalho autonomo multi-passo (3+ chamadas de ferramenta, ou saida
  que pode encher o contexto).
- Quando o turno inclui delegacao, escrita em repo, ou acao irreversivel.
- Quando algo falhou 2x e voce esta prestes a insistir no mesmo caminho.
- Para trabalho de uma chamada so, ignore: o custo de carregar supera o ganho.

Use esta antes de qualquer trabalho autonomo multi-passo. Para trabalho de uma
chamada so, ignore.

---

## Principio 0 — Voce nao mede o proprio contexto. Pare de estimar.

O agente nao tem ferramenta para ler sua janela. `/context` e `/usage` sao
slash commands: **o humano digita, voce nao**. Qualquer numero de contexto que
voce "calcule" e ficcao.

O que voce controla de verdade sao quatro alavancas:

| Alavanca | Como | Efeito |
|---|---|---|
| Entrada | `execute_code`/`search_files` para filtrar antes de imprimir | Menos saida bruta no historico |
| Delegacao | `delegate_task` | Saida grande morre no filho, so o resumo volta |
| Disco | `write_file` + `docs/` (ver `state-on-disk`) | Sobrevive a compactacao lossy |
| Medicao | pedir ao humano `/context` ou `/usage` quando ha duvida real | Numero exato, custo zero de contexto |

Regra dura: **um facto que importa e nao esta em arquivo com prova nao existe
na proxima sessao.**

---

## O regime de compactacao deste host (numeros reais)

De `~/.hermes/config.yaml` (Hermes v0.23.6, Python 3.14.9):

```
compression.threshold          0.92   compacta em 92% da janela
                        piso   0.75   modelos <512K nao compactam antes disso
target_ratio                   0.20   cauda preservada = 0.20 x 0.92 = 18.4% da janela
protect_last_n                 20     ultimas 20 mensagens (~10 turnos) intactas
protect_first_n                3      system + 3 primeiras msgs nunca sumarizam
max_attempts                   3      rondas antes de desistir do turno
proactive_prune_tokens         0      prune proativo DESLIGADO
idle_compact_after_seconds     0      compactacao por inatividade DESLIGADA
```

Consequencias operacionais:

- Janela 200K -> cauda preservada ~36.8K tokens, o resto vira resumo de 1 linha.
- **O meio da conversa e lossy.** Qualquer coisa entre a msg 4 e a msg (n-20) pode
  virar uma frase. Se e numero, caminho, hash ou decisao: disco.
- Compactacao automatica e **silenciosa** em chat. Nao espere aviso.
- `proactive_prune_tokens: 0` significa que saidas grandes de ferramenta
  continuam sendo re-cobradas a cada turno. Voce e o unico freio.

---

## Sinais de alarme nativos (isto e medicao real, use)

O Hermes te avisa. Cada linha abaixo e um evento, nao ruido:

| Sinal | Significa | Acao |
|---|---|---|
| `truncated_by: bytes` + `next_offset` | a leitura cortou | paginar ou filtrar, nao reler |
| caminho de spillover em `~/.hermes/cache/spillover` | resultado >100K chars (50K em `mcp_*`) foi para disco | ler o trecho, nunca o arquivo inteiro |
| aviso de `tool_loop_guardrails` | falha exata 2x / mesma ferramenta 3x / sem progresso 2x | pare e reformule; hard stop em 5/8/5 |
| `schema_valid: false` | filho nao cumpriu o contrato | leia `summary` cru, nao re-rode |
| `pending_steer` / `missed_steer` | steer nao chegou ao filho | re-emita como `continue` |
| `[delegation budget warning]` | filho ocioso perto do limite | ele deve resumir agora |
| mesmo resultado identico 2x | laco | pare |

Nao ha "qualidade degradou em 75%" aqui. O que existe e **compactacao lossy em
0.92** e **cobranca repetida de saida grande**. Sao riscos diferentes.

---

## Delegacao: a decisao que a maioria erra

`delegate_task` roda filhos com contexto limpo e sessao de terminal propria. So
o resumo final entra no seu contexto.

### Roteamento

| Situacao | Rota |
|---|---|
| <5K tokens, resultado alimenta o proximo passo | inline |
| Saida grande que voce nunca vai reler | 1 filho |
| 2-10 fluxos independentes | `tasks=[...]` em paralelo (default 10, sem teto) |
| Trabalho mecanico em N itens | `execute_code` em laco, NAO N filhos |
| Precisa da conversa atual | nao delegue: passe explicitamente |

Numeros: `delegation.max_iterations` 250 por filho, `max_concurrent_children`
10, `max_spawn_depth` 1 (arvore plana: filho nao delega), one-shot capado em
`oneshot_max_children` 2.

### O que o filho herda e o que nao herda

| Herda | NAO herda |
|---|---|
| toolsets do pai | historico da conversa |
| **arquivos de contexto do workspace** (`.hermes.md` > AGENTS.md > CLAUDE.md > .cursorrules; SOUL.md excluido) | arquivos que voce ja leu |
| rota de modelo/provider (ou o pin de `delegation.*`) | **skills que voce carregou** |
| terminal proprio, `execute_code` | memoria (escrita bloqueada) |

Bloqueados no filho: `delegate_task` (folha), `clarify`, `memory`, `send_message`,
`cronjob_manage`. **O filho nao pode te perguntar nada.** Brief incompleto =
falha garantida.

### Brief minimo aceitavel

1. Objetivo em 1 frase verificavel.
2. Caminhos absolutos de tudo que ele precisa (nao "o repo").
3. A afirmacao/artefato exato a checar, colado no `context`.
4. Criterio de aceitacao + `output_schema`.
5. O que NAO fazer (limite de escopo).

### Custos escondidos

- Filho re-paga system prompt frio e re-le o repo. Delegar "revise meu proprio
trabalho" costuma custar mais que fazer. O Hermes capa one-shot em 2 por isso.
- `steer` responde `queued`, nao `delivered`.
- Resultados de background chegam **so entre turnos**. Nunca faca polling de
transcript: termine o que nao depende do filho e encerre o turno.
- `continue` retoma filho terminado com o historico salvo; `list` mostra status.

---

## Verificacao em tres niveis

### L1 — verificar sozinho (sempre)

- Codigo: rodar. `terminal`, nao "parece certo".
- Escrita sua: `write_file`/`patch` ja devolvem `verified: true` com hash em
disco. **Nao releia para conferir** — queima tokens sem informacao nova.
- Escrita de filho: ai sim releia; o hash dele nao e o seu.
- Comando: leia saida e `exit_code`, nao so o silencio.

### L2 — filho cego (quando o artefato e grande)

Filho sem saber o que voce fez; recebe so o estado observavel e o criterio.
A funcao dele e achar problema, nao confirmar.

```python
delegate_task(tasks=[{
  "goal": "Auditar se o artefato cumpre a especificacao. Procure falhas; nao confirme.",
  "context": "Especificacao: <cole>. Artefato: /abs/path. Rode o que precisar. "
             "Nao edite nada. Reporte apenas desvios com evidencia (arquivo:linha).",
  "output_schema": {"type":"object","required":["cumpre","desvios"],
    "properties":{"cumpre":{"type":"boolean"},
                  "desvios":{"type":"array","items":{"type":"string"}}}}
}])
```

### L3 — adversarial (decisao irreversivel, seguranca, cobertura de teste)

3 a 5 filhos no MESMO batch, cada um instruido a **refutar**. Aceite so se a
maioria nao refutar (ou se `strongest_counterexample` for vazio em todos).

```python
tasks=[{"goal": f"Tente REFUTAR: <afirmacao>. Default 'refutado' se incerto.",
        "context": "Evidencia: /abs/paths. Procure contraexemplo executavel.",
        "output_schema": {"type":"object","required":["refutado","contraexemplo"],
          "properties":{"refutado":{"type":"boolean"},
                        "contraexemplo":{"type":"string"}}}} for _ in range(3)]
```

Cuidado: 3 filhos L3 custam ~3x. Use so onde o erro e caro. `output_schema`
mal cumprido nao descarta o trabalho: leia o `summary` cru.

Ha um L3 pronto de fabrica: `/review` (o humano digita) dispara um revisor com
toolset completo, que abre o PR, le o diff e roda codigo.

---

## Auditoria de suposicao (antes de dizer "pronto")

```
[ ] Existe        -> o artefato existe; se foi filho, eu li
[ ] Correto       -> exercitado de verdade, com a saida na minha frente
[ ] Sem efeito colateral -> nada mais quebrou; escopo respeitado
[ ] Referencias   -> procurei todos os usos antes de afirmar escopo completo
[ ] Sem sucesso inferido -> confirmei, nao deduzi da ausencia de erro
[ ] Incerteza dita -> escrevi "nao sei", nao preenchi com plausibilidade
[ ] Numeros com prova -> cada numero que entra na conclusao tem arquivo/log
```

Ultima linha e a mais cara das sete. Um numero "derivado" apresentado como
"medido" ja custou dias neste projeto mais de uma vez.

---

## Checkpoint por evento, nao por tick

Contar "~15 chamadas de ferramenta" e ruido: voce nao conta de forma confiavel
(a contagem inclusive se perde na compactacao). Ancore em eventos observaveis:

| Evento | Faca agora |
|---|---|
| primeira escrita em repo | commit/estado em `docs/FIO-ATIVO.md` |
| qualquer truncamento ou spillover | decida: filtrar, paginar ou seguir sem |
| aviso de loop | reafirme o objetivo e mude de abordagem |
| `schema_valid: false` | leia o cru e decida antes de re-disparar |
| antes de fechar o turno | `docs/DIARIO.md` com marco + prova |
| antes de qualquer acao irreversivel | pare e escale |

O reafirme de 5 linhas: objetivo / feito em 3 linhas / estado observavel /
ainda no rumo? / que suposicao verificar agora.

---

## Quando parar e escalar

Pare e pergunte quando:

- a acao e irreversivel: `git push`, deploy, delete, `send_message`, publicar,
  `cronjob_manage`;
- o estado observado nao bate com o esperado e voce nao entende por que;
- duas abordagens falharam de forma estranha;
- so o humano consegue medir (`/context`, `/usage`, `/compress`) ou decidir
  entre duas interpretacoes validas;
- o hard stop de `tool_loop_guardrails` disparou.

Formato de escalada, sem prosa em volta:

```
State:       o que eu estava tentando fazer
Observed:    o que aconteceu de fato (saida exata, erro exato)
Uncertainty: o que eu nao sei que esta bloqueando
Question:    a decisao especifica que preciso
```

---

## O que voce NAO consegue verificar (lista honesta)

- Sua propria porcentagem de contexto. Nunca. Nao invente.
- Se um filho esta progredindo: so `status` e `running_seconds`.
- Se um write remoto teve efeito duradouro: releia o alvo. Um `success: true`
  de ferramenta nao e um facto do mundo.
- CI verde sem um `gh pr checks` fresco.
- Se um numero de estimativa bate com a medicao. Coincidencia nao e validacao.

---

## Pitfalls

1. **Tratar `/context` como ferramenta sua.** Nao e. E comando do humano.
2. **Releitura ceremonial** depois do proprio `write_file` (ja verificado por hash).
3. **Delegar o que precisa da conversa** e esperar que o filho adivinhe.
4. **Achar que `queued` = entregue.** Cheque `missed_steer`.
5. **Polling de transcript de filho.** Resultado chega entre turnos.
6. **Somar parcelas e chamar de medicao.** Meça o objeto completo.
7. **Precisao falsa em tokens.** Config usa 2.75 chars/token para memoria; texto
   tecnico em PT com acento varia. Diga "estimativa", nunca um numero exato.
8. **`agent.max_turns: 150` e teto duro.** Num laco longo, grave estado antes
   de chegar la.
9. **`memory` tem 2200 chars e o profile 1375.** Quando enche, consolide; nao
   acrescente.

---

## Referencias cruzadas

- `state-on-disk` — a metade "disco" desta skill, com mais rigor (FIO-ATIVO,
  DIARIO append-only, INVENTARIO por varredura).
- `agent-orchestration-guide` — tambem escrito para Claude Code; leia as tabelas
  como conceito, nao como API. O que existe aqui e `delegate_task` + `execute_code`.
- `karpathy-coding-rules` — a regra de validacao (modelo que "bate" nao valida;
  selo sobre parser bugado prova so a corrupcao) e o par natural do L2/L3.
