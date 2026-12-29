# dlld.me

Site pessoal de Diego Domingues.

## Como isso funciona

Vai pro ar o que `bin/build` monta em `_site/`: as páginas (`*.html`),
as páginas geradas a partir de markdown (o changelog e o Agora), `assets/`
e o `CNAME`. O que está em `content/`, `media/`, `design/`, `docs/` e
`templates/` é matéria-prima e fica de fora.

```
index.html      a página inicial (Perfil)
trabalho/       a página Trabalho
CNAME           amarra o domínio dlld.me ao GitHub Pages
assets/         css, imagens otimizadas e fontes que as páginas carregam
bin/build       monta o site: copia as páginas, gera as de markdown, injeta versão e data
bin/foto        prepara as fotos de media/inbox/ para o Agora (precisa de Pillow e pillow-heif)
bin/link        acrescenta um link ao Agora
bin/assunto     acrescenta um assunto ao Agora
templates/      esqueleto HTML das páginas geradas (um por página)
content/        a copy em markdown — fonte da verdade dos textos
docs/           changelog (vira /changelog/ no ar), mapa de estrutura, branding, journal
BACKLOG.md      o trabalho priorizado até a v1.0 (não vai pro ar)
media/          originais (fotos em alta, etc). Não versionado.
design/         canvas do Claude Design e referências visuais
```

Cabeçalho e rodapé são copiados à mão entre as páginas escritas à mão — não
há build de framework. Com duas páginas isso é aceitável; com cinco, vira
problema.

## Publicação

Todo push na branch `main` dispara o workflow `.github/workflows/deploy.yml`,
que roda `bin/build` e publica o `_site/` no GitHub Pages.

Não edite a data nem a versão do rodapé na mão — as duas são injetadas
pelo build: a data vem do último commit, a versão vem da primeira entrada
datada de `docs/CHANGELOG.md`.

## Conferir antes do push

O build roda igual na sua máquina. Precisa de `python3` (3.9+), `git` e do
pacote `markdown` (`python3 -m pip install markdown`).

```
bin/build
python3 -m http.server -d _site 8000     # http://localhost:8000
```

A data que aparece localmente é a do último commit, não a de agora.

## Atualizar o Agora

Fotos em `media/inbox/`, links e assuntos na conversa da sessão semanal; as
skills `/foto` e `/link` fazem o resto. Fotos, links e assuntos saem sozinhos depois de
7 dias. É conteúdo, não versão. Para ver a página em outro dia:
`DLLD_HOJE=2027-01-05 bin/build`.

## Ao mudar de versão

Enquanto a versão está sendo feita, o que muda vai entrando na seção
"Em andamento" de `docs/CHANGELOG.md`. No commit que publica, ela vira
`## vX.Y — D de mês de AAAA` e fica só com o que de fato foi ao ar. Só isso:
a versão do rodapé é lida dessa entrada pelo build.

No mesmo commit, as anotações da versão em `docs/journal.md` são triadas:
cada uma vira regra no `CLAUDE.md`, mudança numa skill ou item do
`BACKLOG.md`, ou fica de fora. As anotações continuam no journal como
registro.

O changelog é público (https://dlld.me/changelog/), então cada entrada é
escrita para quem visita o site:

- **Em andamento** fica no topo e descreve a próxima versão enquanto ela
  está sendo feita. Nunca tem data. Se houver um push no meio do caminho,
  ela aparece no ar assim mesmo, sem data.
- Uma entrada por versão. Título no formato `## vX.Y — D de mês de AAAA`,
  seguido de uma frase que resume a versão, seguida dos itens.
- Os itens descrevem o que mudou **na página**, na linguagem de quem a
  visita: seção nova, mudança visual, comportamento. Mudança em `docs/`,
  `content/`, `templates/` ou no build só entra se alterar o que o
  visitante vê.
- Números de versão: `0.x` enquanto o site ainda está ganhando as seções
  básicas. `1.0` quando todas as seções previstas estiverem no ar.
- Comentários HTML (`<!-- -->`) no markdown não vão pro ar — servem para
  notas de produção.
