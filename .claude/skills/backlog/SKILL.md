---
name: backlog
description: Mantém o `BACKLOG.md` da raiz, o backlog do site dlld.me (páginas, build, design, docs e estrutura do repositório), no formato combinado. Anota ideias, refina itens, reordena, revisa a saúde da lista e fecha itens entregues. Use quando o usuário pedir para anotar algo no backlog, organizar, priorizar ou revisar o backlog, ou ao concluir um trabalho que está nele.
argument-hint: "[anotar|refinar|priorizar|revisar|descartar|fechar] [item]"
allowed-tools: Read Write(BACKLOG.md) Edit(BACKLOG.md)
---

Mantenha o `BACKLOG.md` da raiz no formato descrito em `${CLAUDE_SKILL_DIR}/format.md`. Leia esse arquivo antes da primeira edição.
Se o `BACKLOG.md` estiver vazio ou não existir, crie-o com as cinco seções do formato.

## O que é este backlog

O trabalho concreto priorizado para avançar a meta orientadora: **chegar à v1.0, com todas as seções previstas no ar** (README, "Ao mudar de versão"). Inclui as páginas, o build, o design, os docs e as convenções deste repositório.

Não é o "Previsto" do `docs/estrutura.md`. O Previsto diz que seções o site vai ter; o backlog diz que trabalho fazer agora para chegar lá. Seção sem trabalho concreto ("ter um Blog") não é item; é linha do Previsto.

O `BACKLOG.md` é versionado no git e não vai pro ar (o `bin/build` só publica `.html`). O histórico de cada entrega fica no commit dela.

## A operação

A operação vem do pedido do usuário ou de $ARGUMENTS. Se não houver nenhum dos dois, faça a revisão.

- **Anotar:** acrescente a ideia em "Ideias", numa linha, nas palavras do usuário. Faça direto, sem perguntar.
- **Refinar:** proponha o "Por quê" e o "Pronto quando" de um item. Pergunte o que não souber; não invente motivo.
  - Por quê: como o item avança a meta orientadora ou a versão em andamento, numa frase. Por exemplo: destrava o Blog, tira um passo manual do build, evita que cabeçalho e rodapé divirjam entre as páginas.
  - Pronto quando: um estado do repositório ou da página que dá para conferir, mais como conferir. A conferência é o `bin/build` passar, a página renderizada (desktop, ~390px, impressão), a leitura de um arquivo ou uma busca. Exemplo: "`/blog/` lista os textos de `content/blog/` com data; conferir com `bin/build` e o render local".
  - Se o item mexe em copy, ele respeita as regras da copy (rodapé de `content/trabalho.md`) e a tabela de decisões de `docs/estrutura.md`. Seção nova entra no `docs/estrutura.md` antes de virar código. Não invente dado, data ou fato sobre o Diego.
  - Onde fica: refinar tira o item de "Ideias". Proponha o horizonte (Agora, Próximo ou Depois) junto com o texto.
- **Priorizar:** proponha a nova ordem por estes critérios, nesta ordem: primeiro o que bloqueia outros itens ou a versão em andamento; depois o que avança a meta orientadora; por fim o resto, do menor esforço para o maior. Mostre a mudança e espere o ok antes de editar.
- **Revisar:** só aponte, sem editar os itens. Procure mais de 3 itens em "Agora", item em "Agora" sem "Pronto quando", item grande demais para um commit, ideias acumuladas sem triagem, duplicatas, itens que não se justificam pela meta orientadora e seções que deveriam estar no Previsto do `docs/estrutura.md`.
- **Descartar:** mova o item para "Descartados", com o motivo em uma linha. Mostre e espere o ok.
- **Fechar:** ao concluir um item, remova-o do arquivo junto com a entrega, para que os dois entrem no mesmo commit quando o usuário pedir o commit. Não marque como feito nem mova para outra seção.

Nunca apague nem reordene itens sem mostrar a mudança, exceto ao fechar um item entregue.
