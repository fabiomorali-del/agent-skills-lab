# agent-skills-lab

Skills de agente portaveis entre harnesses, com as premissas de cada uma
verificadas em vez de herdadas.

O repositorio existe por um motivo concreto: uma skill que descreve ferramentas
que nao existem no seu runtime e pior que nenhuma skill. Ela ensina o agente a
pedir o que nao tem e a ignorar o que tem. Cada skill aqui declara para qual
harness foi escrita e qual parte dela foi medida no host.

## Skills

| Skill | Harness alvo | Estado |
|---|---|---|
| `skills/hermes-self-awareness` | Hermes Agent (testado em v0.23.6) | nativa, premissas verificadas em 2026-12-13 |
| `skills/hermes-orchestration` | Hermes Agent (testado em v0.23.6) | nativa, 6 afirmacoes auditadas por subagente cego |
| `skills/agent-self-awareness-original` | Claude Code (documento herdado) | preservada sem alteracao, como referencia historica |

## O que muda entre as duas

A skill original foi escrita para Claude Code. Tres afirmacoes dela nao valem no
Hermes e uma delas induz erro ativo:

| Afirmacao original | Realidade no Hermes | Fonte |
|---|---|---|
| "Estime o contexto; qualidade cai em 75%" | o agente nao le a propria janela. `/context` e `/usage` sao slash commands do humano. A compactacao dispara em `compression.threshold`, nao ha degradacao em 75% | `~/.hermes/config.yaml`, `compression:` |
| "Checkpoint a cada ~15 chamadas em `.claude/checkpoint.md`" | esse caminho nao existe. Checkpoint e por evento observavel, gravado em arquivo do projeto | `docs/` do projeto, skill `state-on-disk` |
| "Ferramentas: `Agent`, `Workflow`, `ScheduleWakeup`" | nao existem. O runtime expoe `delegate_task`, `execute_code`, `cronjob_manage`, `terminal` | `delegate_task`, docs do Hermes |

O nucleo de verificacao da original (tres niveis, auditoria de suposicao,
formato de escalada) e agnostico de harness e foi mantido intacto.

## Numeros medidos no host

De `~/.hermes/config.yaml` (Hermes Agent v0.23.6, Python 3.14.9):

```
compression.threshold          0.92
                        piso   0.75   modelos < 512K
target_ratio                   0.20
protect_last_n                 20
protect_first_n                3
max_attempts                   3
proactive_prune_tokens         0      desligado
idle_compact_after_seconds     0      desligado
agent.max_turns                150
delegation.max_iterations      250
delegation.max_concurrent_children  10 (default, sem teto)
delegation.max_spawn_depth     1      arvore plana
memory.memory_char_limit       2200   (~800 tokens)
memory.user_char_limit         1375   (~500 tokens)
```

## Afirmacoes testadas empiricamente

Teste de 2026-12-13, com um subagente `delegate_task` cego (brief so dizia
*onde* procurar, nunca o valor esperado) e `output_schema`:

| Afirmacao | Metodo | Resultado |
|---|---|---|
| Filhos nao herdam as skills carregadas pelo pai | o filho foi perguntado se via o texto da skill e se conseguia citar um trecho | `skill_text_visible: false`, sem alucinacao de conteudo |
| Um filho cego consegue verificar um numero do config | brief apontou o arquivo, nao o valor | reportou `0.92` na linha `732`, identico ao valor real |
| `output_schema` e um contrato efetivo | JSON exigido no brief | valido na primeira tentativa, sem retry |

Falha reproduzivel a evitar: se o brief tivesse dito "o valor e 0.92, confirme",
o teste nao teria valor nenhum. Passe o caminho, nunca a resposta.

Segundo teste (mesmo dia), na skill de orquestracao: 6 afirmacoes auditadas
contra `delegation.md`, 5 SUSTENTADAS e 1 PARCIAL, 0 insustentadas. A unica
parcial expos um erro **meu**: condensei o artefato no brief e o filho acabou
auditando o meu resumo, nao o documento. Detalhe em
`docs/AUDITORIA-ORCHESTRATION.md`.

## Como usar

As skills sao copias vivas das que rodam em `~/.hermes/skills/`. Editar o repo
nao muda o runtime; sincronize explicitamente:

```bash
cp skills/hermes-self-awareness/SKILL.md \
   ~/.hermes/skills/productivity/hermes-self-awareness/SKILL.md
```

Verificacao de que a copia e a mesma que roda:

```bash
sha256sum skills/hermes-self-awareness/SKILL.md \
          ~/.hermes/skills/productivity/hermes-self-awareness/SKILL.md

sha256sum skills/hermes-orchestration/SKILL.md \
          ~/.hermes/skills/productivity/hermes-orchestration/SKILL.md
```

## Licenca

MIT.
