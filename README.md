# dlld.me

Site pessoal de Diego Domingues.

## Como isso funciona

Vai pro ar o que o workflow monta em `_site/`: as páginas (`*.html`),
`assets/` e o `CNAME`. O que está em `content/`, `media/`, `design/` e
`docs/` é matéria-prima e fica de fora.

```
index.html      a página inicial (Perfil)
trabalho/       a página Trabalho
CNAME           amarra o domínio dlld.me ao GitHub Pages
assets/         css, imagens otimizadas e fontes que as páginas carregam
content/        a copy em markdown — fonte da verdade dos textos
media/          originais (fotos em alta, etc). Não versionado.
design/         canvas do Claude Design e referências visuais
docs/           changelog, mapa de estrutura, briefing de branding
```

Cabeçalho e rodapé são copiados à mão entre as páginas — não há build de
framework. Com duas páginas isso é aceitável; com cinco, vira problema.

## Publicação

Todo push na branch `main` dispara o workflow `.github/workflows/deploy.yml`,
que monta `_site/`, injeta a data do último commit no rodapé de todas as
páginas e publica no GitHub Pages.

Não edite a data do rodapé na mão — ela é gerada.

## Ao mudar de versão

Enquanto a versão está sendo feita, o que muda vai entrando na seção
"Em andamento" de `docs/CHANGELOG.md`. No commit que publica:

1. Em `docs/CHANGELOG.md`, "Em andamento" vira `## vX.Y — {data}`
2. Atualize o número da versão no rodapé de todos os `*.html`
3. Commit e push

A versão do rodapé e a primeira entrada datada do changelog têm que
bater sempre.
