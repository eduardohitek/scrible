---
name: spec
description: >
  Formato e regras das specs do scrible e de suas sub-issues no GitHub. Use ao criar, refinar ou
  dividir uma funcionalidade em spec, ou ao criar sub-issues.
---

# Specs

Uma **spec** representa **uma entrega** (algo que justifica uma release por si só) e é composta de sub-tasks menores e testáveis.

- **Spec** = issue do GitHub com label `spec`, sem milestone. Corpo: `Objetivo` / `Decisões da sabatina` / `Fora de escopo` / `Critérios de aceite da entrega` / `Dependências`.
- **Sub-task** = sub-issue nativa do GitHub vinculada à spec, com o label de área (`área:*`). Corpo: `Objetivo` / `O que fazer` / `Como testar` / `Dependências`. Cada sub-issue traz seus próprios testes — "Como testar" é o critério de pronto dela.
- Refinar uma funcionalidade em spec passa pela sabatina; as decisões dela vão para o corpo da spec. Na hora de implementar uma sub-issue, o plano formal segue o fluxo acima (ler `DECISIONS.md`, sabatina só do que ficou em aberto).
- **1 sub-issue = 1 branch = 1 PR** (`Closes #<sub-issue>`). A spec fecha quando a última sub-issue fechar.
- Ordenar as sub-issues de modo que a `main` continue liberável após cada merge — nenhum merge deixa comportamento visível pela metade. A release sai quando a spec inteira estiver pronta.
- Partes compartilhadas entre specs (ex.: código comum a vários SOs) ficam numa sub-issue de uma delas; as outras a listam em `Dependências`. Se a ordem de execução mudar, a sub-issue migra para a spec que vier primeiro.

Criar sub-issue via CLI: `gh issue create ...` e depois `gh api repos/eduardohitek/scrible/issues/<spec>/sub_issues -F sub_issue_id=<id>` — `id` é o id interno (`gh issue view N --json id` não serve; use `gh api repos/eduardohitek/scrible/issues/N --jq .id`).
