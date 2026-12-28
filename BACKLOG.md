# Backlog

## Agora
- **mostrar "Esta semana" na página Agora** (feat)
  - Por quê: é a camada viva da página; `bin/foto` e `bin/link` já guardam fotos e links, falta o build mostrá-los.
  - Pronto quando: o build monta o carrossel e a lista a partir de `assets/img/now/fotos.json` e `content/now-links.md`, descarta o que passou de sete dias (a foto vencida também não vai para o `_site/`) e some com a seção quando não há nada; build diário agendado no workflow; rotina no README; conferir com uma foto vencida e uma válida; artboard no canvas antes do HTML.

## Próximo
- **tirar a duplicação à mão de cabeçalho e rodapé** (refactor)
  - Por quê: com o Agora, o cabeçalho passa a existir em quatro arquivos; a próxima página paga de novo.

## Depois

## Ideias
- escrever a Rotina do Agora e dar medida a Jira e Claude nos objetivos
- generalizar o template das páginas geradas para o Blog (template comum, front matter)
- decidir o índice dos textos do Blog
- incluir o LinkedIn nos links da Trabalho quando houver URL
- setas no carrossel do Agora (dez linhas de JS, se o dedo e o trackpad não bastarem)
- legendas nas fotos do Agora (o registro já tem lugar)
- inscrever o dlld.me/now no nownownow.com

## Descartados
