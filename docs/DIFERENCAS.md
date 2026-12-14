# Diferencas medidas entre agent-self-awareness (original) e hermes-self-awareness

Data: 2026-12-13. Host: Hermes Agent v0.23.6 (2026.9.24), Python 3.14.9,
modelo `deepseek-v4.1-flash-free`, provider custom.

## Metodo

1. Leitura integral das duas SKILL.md.
2. Cada afirmacao operacional da original foi confrontada com uma fonte primaria
   do runtime: `~/.hermes/config.yaml`, docs do Hermes
   (`website/docs/user-guide/features/delegation.md`, `context-files.md`,
   `reference/slash-commands.md`) ou teste executado.
3. As afirmacoes que so um teste podia dirimir foram testadas com subagente.

Nao usei fonte de segunda mao para nada que entrasse na skill final.

## O que foi preservado sem mudanca

Agnostico de harness, correto, mantido palavra por palavra na versao nativa:

- Verificacao em tres niveis (L1 auto-verificacao, L2 subagente cego,
  L3 adversarial).
- Auditoria de suposicao de 7 itens.
- Formato de escalada `State / Observed / Uncertainty / Question`.
- Regra de delegacao: saida que inunda o contexto e nunca sera relida pertence
  a um filho.
- "Nunca confie no que deveria ser verdade, so no que pode observar agora."

## O que foi corrigido

| # | Afirmacao original | Correcao na nativa | Evidencia |
|---|---|---|---|
| 1 | "Qualidade degrada em 75%; checkpoint em 60%" | o agente nao mede o proprio contexto. Risco real: compactacao lossy em `threshold 0.92` + cobranca repetida de saida grande (`proactive_prune_tokens: 0`) | config.yaml linhas 692-870 |
| 2 | "Checkpoint em `.claude/checkpoint.md`" | caminho inexistente no Hermes. Checkpoint por evento observavel, em arquivo do projeto | skill `state-on-disk`; `/checkpoints` e outra coisa (snapshot de arquivo antes de operacao destrutiva) |
| 3 | Tabela de ferramentas com `Agent`, `Workflow`, `ScheduleWakeup`, `mcp__*` | substituida pelas reais: `read_file`, `search_files`, `write_file`, `patch`, `terminal`, `process_manage`, `execute_code`, `delegate_task`, `web_extract`, `tool_search`/`describe`/`call`, `cronjob_manage` | tools real deste runtime |
| 4 | "checkpoint a cada ~15 chamadas" | contagem de chamadas nao e confiavel e se perde na compactacao. Ancorar em eventos: primeira escrita, truncamento, aviso de loop, `schema_valid: false`, fim de turno | projeto ja perdeu marcos assim |
| 5 | (ausente) | secao "o que voce NAO consegue verificar": contexto proprio, progresso de filho, efeito duradouro de write remoto, CI verde sem leitura fresca, estimativa que "bate" com medicao | — |

## O que foi acrescentado a partir do runtime real

- Sinais de alarme nativos: `truncated_by: bytes` + `next_offset`, caminho de
  spillover, avisos de `tool_loop_guardrails` (2/3/2 suaves, 5/8/5 duros),
  `schema_valid: false`, `pending_steer`/`missed_steer`, aviso de orcamento do
  filho.
- Heranca real de subagente: herda toolsets e arquivos de contexto do workspace
  (`.hermes.md` > AGENTS.md > CLAUDE.md > .cursorrules; SOUL.md excluido), NAO
  herda historico, arquivos ja lidos nem skills carregadas. Bloqueados no filho:
  `delegate_task`, `clarify`, `memory`, `send_message`, `cronjob_manage`.
- `steer` responde `queued`, nao `delivered`. Resultado de background chega so
  entre turnos.
- Tetos: `agent.max_turns` 150, `delegation.max_iterations` 250,
  `max_spawn_depth` 1, `oneshot_max_children` 2.

## Teste empirico executado

Subagente unico, `output_schema` exigindo JSON, brief apontando o arquivo mas
nunca o valor esperado.

```
skill_text_visible: false
compression_threshold: "0.92"
line_number: 732
hermes_self_awareness_dir_exists: true
```

Interpretacao:

- Confirmada a afirmacao "filhos nao herdam skills do pai" (o filho respondeu
  `false` e nao inventou trecho).
- Confirmado que um L2 cego verifica numero sem que o pai sopre a resposta.
- Confirmado que `output_schema` e contrato efetivo (valido sem retry).

## Custo por chamada (ordem de grandeza, nao medicao)

A skill original sugere delegar o que e grande. O teste mostrou ~30 s de parede
para uma auditoria de 4 chamadas de ferramenta. Isso e barato para uma
verificacao unica e caro se usado como laco por item. Para N itens mecanicos,
`execute_code` em um unico filho e nao N filhos.

Classificacao epistemica deste documento: tudo acima e [FATO] medido no host,
exceto onde marcado como ordem de grandeza.
