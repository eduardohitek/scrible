# CLAUDE.md

Contexto e convenções deste repositório para sessões do Claude Code. Complementa o `README.md` (stack, setup, tasks) — não repete.

## Propósito do projeto

scrible é um editor de markdown com preview em tempo real (incluindo mermaid) e autosave direto no arquivo, feito com Tauri v2 + React/TypeScript, inicialmente para macOS.

## Fluxo de trabalho

O backlog vive nas issues do GitHub (`eduardohitek/scrible`). Funcionalidades novas entram como **specs** (ver a seção "Specs"); os milestones `v0.1 — MVP` e `v0.2` são legado e não recebem issues novas. O trabalho avança uma issue (ou sub-issue) por vez:

1. **Antes de planejar a implementação de uma issue, consultar `DECISIONS.md`** — verificar se alguma decisão anterior (formato de erro, convenção de path, estrutura de store, etc.) impacta a issue atual. O arquivo tem cerca de 160 KB: buscar com `grep -n` pelo número da issue, pelas issues de `Dependências` e pelos termos do assunto, e ler só as seções encontradas.
2. Rodar a sabatina quando houver decisão em aberto. Se a issue e o `DECISIONS.md` já resolvem tudo, apresentar o plano em poucas linhas e começar. Neste repositório, isto prevalece sobre a instrução global de sempre rodar a sabatina; uma dúvida que surja durante a execução e mude o resultado continua abrindo uma.
3. Criar uma branch a partir de `main` atualizada. Nunca commitar direto em `main`.
   - Issues: `feat/{numero-da-issue}-{slug}`. Numa spec, o número é o da **sub-issue**, não o da spec pai.
   - Trabalho de processo sem issue associada: `chore/{slug}`.
4. Implementar e verificar:
   - Durante a implementação, rodar só os testes do que mudou. Antes do PR, rodar uma vez `mise run lint`, `mise run typecheck` e `mise run test`, mais a verificação manual via `mise run dev` quando houver UI. Repetir só o que falhou ou foi afetado por uma correção.
   - Em mudança arriscada (autosave, watcher de arquivos, risco de perda de dados) ou bug difícil de reproduzir, verificar o quanto for preciso.
   - Antes de abrir o PR, pedir a revisão do diff a um subagente novo quando ele passar de ~300 linhas ou tocar em salvamento, watcher ou acesso a arquivos no Rust. Avaliar cada achado por conta própria, corrigir os problemas reais e parar em no máximo duas rodadas. PRs de release ficam de fora.
   - Bug ou melhoria fora do escopo da issue: não mexer; listar na mensagem final para o usuário decidir.
5. Assim que o plano estiver implementado e verificado, commitar, dar push e abrir o PR — não é preciso esperar pedido explícito a cada vez. No corpo do PR (não só na mensagem de commit), usar sempre a palavra-chave em **inglês** `Closes #N` (não `Fecha #N`) quando o PR fechar uma issue — é a única forma que o GitHub reconhece para auto-fechar.
6. Ao concluir uma issue cujas decisões possam afetar issues futuras, **atualizar `DECISIONS.md`** antes de considerar o trabalho fechado.
7. Atualizações de `CLAUDE.md` ou `DECISIONS.md` entram **na branch da alteração que as motivou** — não criar uma branch nem um PR separado só para isso, mesmo quando a atualização for retroativa (cobrindo uma issue anterior).

## Economia de contexto

- Ler arquivos por trecho: localizar com `grep -n` e abrir só o intervalo necessário. Arquivo inteiro só quando a tarefa altera boa parte dele.
- Filtrar a saída de comandos longos (testes, builds, `gh`) para o que decide o próximo passo, como o resumo e as falhas.
- Delegar ao subagente `Explore` as buscas que varrem muitos arquivos, para receber só a conclusão.

## Specs

Uma **spec** é uma entrega (issue com label `spec`, sem milestone) dividida em sub-issues testáveis. **1 sub-issue = 1 branch = 1 PR** (`Closes #<sub-issue>`), e a `main` precisa continuar liberável após cada merge. Para criar, refinar ou dividir uma spec, usar a skill `/spec`.

## Release

O bump de versão nunca commita direto na `main`: usar a skill `/release`, que também documenta o pipeline e o fallback.

## Decisões de arquitetura

Ver `DECISIONS.md` para o log completo, por issue, do que foi decidido e quais issues futuras cada decisão afeta.
