# Auditoria por subagente cego: afirmacoes da skill de orquestracao

Data: 2026-12-13. Alvo: `skills/hermes-orchestration/SKILL.md` contra
`~/.hermes/hermes-agent/website/docs/user-guide/features/delegation.md`
(Hermes Agent v0.23.6).

## Metodo

Subagente unico `delegate_task`, folha, `output_schema` exigindo JSON com
`veredito` em {SUSTENTADA, PARCIAL, INSUSTENTADA} e a linha exata do doc de
prova. Brief: leia os dois arquivos, audite 6 afirmacoes, seja severo, marque
INSUSTENTADA se a skill exagerar alem do texto.

O filho NAO sabia qual resposta eu esperava. Ele recebeu a lista de afirmacoes e
o caminho dos arquivos, nada mais.

## Resultado

| # | Afirmacao | Veredito | Linha do doc |
|---|---|---|---|
| 1 | `max_iterations` default 250 por filho | SUSTENTADA | 399 |
| 2 | `max_concurrent_children` default 10, sem teto | SUSTENTADA | 220 |
| 3 | `max_spawn_depth` 1; profundidade 2 gera orquestrador que espera e sintetiza | SUSTENTADA | 636, 11, 218 |
| 4 | worktree: pruned / archived / `inspection_failed` | PARCIAL | 776 |
| 5 | one-shot cap 2, espera dentro da chamada, schema sem parametros de controle | SUSTENTADA | 641 |
| 6 | filho nao herda skills; herda arquivos de contexto com SOUL.md excluido | SUSTENTADA | 92, 89 |

Total insustentadas: 0.

## O achado que mais importa (nao e sobre a skill)

A afirmacao 4 foi marcada PARCIAL porque o resumo que **eu** condensei no brief
dizia "com commits e arquivado", omitindo o caso *sujo sem commit*. A skill, no
corpo, dizia "Com commits **ou sujo**" — correto.

Fonte primaria, delegation.md 777-779:

> A worktree left with no commits and a clean tree is pruned automatically
> (`pruned: true`). A worktree holding commits or uncommitted edits is archived
> to a `refs/hermes/archive/…` ref and removed, with its branch kept.

Licao: um brief que resume o artefato audita o resumo, nao o artefato. O
subagente nao estava errado; a minha condensacao estava. Se o objetivo e auditar
um documento, passe o caminho e faca o filho ler, nunca a versao parafraseada.
Vale como regra geral, e e mais uma instancia do mesmo erro que a regra
anti-eco ja cobria: nao entregue a conclusao, entregue a fonte.

Detalhe corrigido na skill depois da auditoria: `worktrees.archive_dirty: false`
mantem o worktree sujo em disco em vez de arquivar.

## Nuance que o filho levantou e que ficou registrada

O `/review` (linha 362 do doc) briefa o revisor com ate oito skills que o pai
carregou. Isso **nao** contradiz "filhos nao herdam skills": e mecanismo
explicito do `/review`, nao heranca automatica de `delegate_task`.

## Por que este teste vale

Diferente de uma auto-verificacao, o filho nao tinha incentivo para concordar.
E o unico veredito negativo que ele deu apontou um erro meu, nao da skill — o
o que e a assinatura de uma auditoria que funciona.

Classificacao epistemica: [FATO] para os vereditos (linha do doc citada);
[FATO] para o erro de condensacao, verificado por leitura da linha 149 da skill.
