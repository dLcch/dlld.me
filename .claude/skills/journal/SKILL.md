---
name: journal
description: 'Acrescenta uma anotação com data ao `docs/journal.md`, na seção da versão em andamento: observações feitas durante o trabalho, em geral ideias de melhoria do método (regras, skills, build), para serem triadas quando a versão for publicada. Use só quando o usuário pedir para anotar algo no journal; não anote por iniciativa própria.'
argument-hint: "[anotação]"
allowed-tools: Read Write(docs/journal.md) Edit(docs/journal.md)
---

O `docs/journal.md` tem uma seção por versão, da mais recente para a mais antiga:

```markdown
# Journal

## v0.4

- AAAA-MM-DD: <anotação>.
```

1. Ache a versão em andamento: se a primeira seção do `docs/journal.md` é uma versão que ainda não tem entrada datada no `docs/CHANGELOG.md`, é ela. Senão, é a próxima depois da última versão datada do changelog, somando um ao número depois do ponto (v0.3 → v0.4); crie a seção dela no topo, logo abaixo do título.
2. A anotação vem de $ARGUMENTS ou do pedido do usuário. Se não houver nenhum dos dois, pergunte o que anotar. Se a anotação pedir trabalho concreto, sugira também `/backlog anotar`.
3. Se o `docs/journal.md` não existe, crie-o com o título `# Journal` e a seção da versão em andamento.
4. Acrescente no fim da seção uma linha com a data de hoje e a anotação, nas palavras do usuário. Não reescreva nem apague as entradas anteriores.
5. Mostre a linha acrescentada. Não faça commit.

A triagem acontece no commit que publica a versão (README, "Ao mudar de versão"): cada anotação da seção vira regra no `CLAUDE.md`, mudança numa skill ou item do `BACKLOG.md`, ou fica de fora. As anotações continuam no arquivo como registro.
