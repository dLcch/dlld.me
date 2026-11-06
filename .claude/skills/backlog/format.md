# Formato do BACKLOG.md

Seções, nesta ordem. Dentro de cada seção, a posição é a prioridade: o primeiro item vem antes.
As cinco seções estão sempre no arquivo. Se uma ficar vazia (por exemplo, quando todos os itens dela sobem de horizonte ou são fechados), mantenha o título dela.

1. **Agora**: no máximo 3 itens, todos com "Por quê" e "Pronto quando".
2. **Próximo**: itens com "Por quê". O "Pronto quando" entra quando o item sobe para Agora.
3. **Depois**: uma linha por item basta.
4. **Ideias**: caixa de entrada, sem triagem, uma linha cada.
5. **Descartados**: uma linha cada, com o motivo.

## Item

- Título nomeia a mudança, de preferência começando com verbo. Tipo em inglês, como no commit: feat, fix, refactor, chore, docs.
- Cabe numa sessão de trabalho e num commit. Se não couber, divida em fatias que entregam algo utilizável de ponta a ponta (por exemplo, uma página completa com um texto só), não em etapas soltas como "desenhar" e depois "codar".

## Exemplo

Ilustrativo; não descreve itens reais.

```markdown
# Backlog

## Agora
- **gerar o Blog com um texto** (feat)
  - Por quê: é a próxima seção prevista; a tubulação markdown → HTML existe desde a v0.3 e só serviu o changelog.
  - Pronto quando: `bin/build` gera `/blog/` com a lista e a página de um texto de `content/blog/`, com data; conferir rodando o build e abrindo as duas páginas a 960px e a 390px.

## Próximo
- **generalizar o template das páginas geradas** (refactor)
  - Por quê: com o Blog, passam a existir duas páginas geradas, e um template por página duplica cabeçalho e rodapé.

## Depois
- **gerar o PDF da Trabalho no CI** (feat)

## Ideias
- imagem de compartilhamento própria (Open Graph)

## Descartados
- seção Stack e ferramentas (vira inventário; a stack aparece na prosa de "Hoje").
```
