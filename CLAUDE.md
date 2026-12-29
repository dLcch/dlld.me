# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

Site pessoal estático (https://dlld.me), em português. Sem framework, sem gerador estático, sem `node_modules`: HTML escrito à mão + um script de build em Python (`bin/build`). Publicado no GitHub Pages a cada push na `main` (`.github/workflows/deploy.yml`, que só instala `markdown==3.10.3` e roda `bin/build`) e uma vez por dia, para tirar do Agora o que passou de 7 dias.

## Comandos

```
python3 -m pip install markdown           # única dependência (python3 3.9+ e git também)
bin/build                                  # monta _site/
python3 -m http.server -d _site 8000       # conferir em http://localhost:8000
```

Não há testes nem lint. A conferência é o build passar e a página renderizada (desktop, ~390px e `@media print`).

## Como o build funciona (`bin/build`)

1. **Copia o que vai pro ar** para `_site/` (apagado e recriado): `CNAME`, `assets/` e os `*.html` que o git conhece (`git ls-files --cached --others --exclude-standard`), exceto os que estão nas pastas de matéria-prima (`content`, `media`, `design`, `docs`, `templates`, `bin`). Um `.html` ignorado pelo `.gitignore` ou dentro dessas pastas não é publicado.
2. **Gera páginas a partir de markdown**, listadas em `PAGINAS` (`docs/CHANGELOG.md` → `templates/changelog.html` → `/changelog/`; `content/now.md` → `templates/now.html` → `/now/`). O markdown vira HTML, comentários `<!-- -->` são descartados (são notas de produção), e uma transformação nomeada (`TRANSFORMACOES`) dá a forma da página antes de entrar no `{{CONTENT}}` do template. Não existe `changelog/index.html` no repositório.
3. **Injeta placeholders** em todos os HTML de `_site/`: `{{VERSION}}` (primeira entrada datada de `docs/CHANGELOG.md`), `{{UPDATED_AT}}`, `{{UPDATED_AT_ISO}}`, `{{YEAR}}` (data do último commit, fuso de São Paulo). Se sobrar qualquer `{{...}}`, o build falha.

Consequências:
- Nunca escrever à mão a versão nem a data do rodapé; elas são placeholders.
- A data local é a do último commit, não a de hoje.
- Princípio do projeto: quando o markdown não dá a estrutura que a página pede, cria-se um passo específico e nomeado no `bin/build`, não um dialeto de markdown. Um template por página gerada; generalizar (template comum, front matter, índice) fica para o Blog.

## Estrutura e convenções

- Páginas no ar: `index.html` (Perfil), `trabalho/index.html` (Trabalho), `/changelog/` e `/now/` (geradas). Cabeçalho e rodapé são **duplicados à mão** entre `index.html`, `trabalho/index.html`, `templates/changelog.html` e `templates/now.html`: mudar em um exige mudar nos quatro.
- Caminhos de assets são sempre **relativos** (`assets/...` na raiz, `../assets/...` nas subpáginas); absolutos quebram no endereço alternativo `dlcch.github.io/dlld.me/`.
- Navegação: `Perfil`, `Trabalho` e `Agora`, página atual com `aria-current="page"`. O changelog **não** entra na navegação; o acesso é pela versão no rodapé, que é link para `/changelog/`.
- CSS único em `assets/css/main.css` (inclui a folha de impressão; não há currículo em PDF para download).
- `content/*.md` é a fonte da verdade da copy (texto antes de virar HTML), e não é publicado. `content/trabalho.md` traz no fim as regras da copy (só datas confirmadas, sem ranking, assuntos que ficam de fora): respeitá-las ao mexer em texto.
- `docs/branding.md` registra paleta e tipografia com os mesmos valores das variáveis de `assets/css/main.css`. Se mudar um, mude o outro.
- `docs/estrutura.md` é o mapa do site e o registro de decisões (tabela "Decisões tomadas"). Uma seção nova entra lá antes de virar código.
- `design/canvas/*.dc.html` são artboards do Claude Design (ver `design/README.md`); são editados aqui e o canvas é republicado a partir deles. Direção visual "ficha técnica": off-white `#f7f5f1`, Newsreader + IBM Plex Mono, azul-tinta `#3d5f8a` como único acento, rótulos numa coluna de 220px.
- `media/`, `_site/` e `Claude outputs/` são ignorados pelo git.

## Changelog e versões (regras do README)

- `docs/CHANGELOG.md` é público. Enquanto uma versão está sendo feita, as mudanças entram numa seção `## Em andamento` no topo, sem data.
- No commit que publica, ela vira `## vX.Y — D de mês de AAAA` (mês por extenso, minúsculo; o build valida esse formato com regex), seguida de uma frase-resumo e dos itens.
- Itens descrevem o que mudou **na página**, para quem visita. Mudanças em `docs/`, `content/`, `templates/` ou no build só entram se alterarem o que o visitante vê.
- `0.x` enquanto o site ganha as seções básicas; `1.0` quando todas as previstas estiverem no ar.

## Método de trabalho

- `BACKLOG.md` (raiz, não vai pro ar): o trabalho concreto para chegar à v1.0. Mantido com `/backlog`; formato em `.claude/skills/backlog/format.md`. O "Previsto" de `docs/estrutura.md` é o mapa das seções futuras; o backlog é o trabalho para chegar lá.
- `/agora` implementa um item de "Agora": plano, ok, implementação, conferência (`bin/build` + "Pronto quando"), linha em "Em andamento" do changelog se o visitante vê a mudança, e o item sai do backlog.
- O ciclo é a versão. `/journal` anota observações em `docs/journal.md`, na seção da versão em andamento; a triagem é feita no commit que publica a versão.

## Commits

- Commit só quando o Diego chamar `/commit`. Nunca push: o push na `main` publica o site. Única exceção: o conteúdo do Agora, abaixo.
- Conventional Commits: `tipo(escopo opcional): descrição`. Tipo em inglês (`feat`, `fix`, `docs`, `refactor`, `chore`). Descrição em português, começando com verbo no presente ("adiciona", "corrige"), minúscula, sem ponto final, até ~50 caracteres. Corpo opcional, separado por uma linha em branco, explicando o porquê.
- O commit que publica uma versão também segue o padrão (ex.: `docs: publica a v0.4`). Commits anteriores a 2026-11-06 estão em formato livre e ficam como estão.
- Item do `BACKLOG.md` entregue sai do arquivo junto com a entrega; os dois vão no mesmo commit.

### Conteúdo do Agora (`/now`)

Fotos, links e assuntos (`/foto`, `/link`) são commitados logo depois de processados, sem `/commit`, com o tipo `now`: `now: adiciona duas fotos`. Na sessão semanal do Agora, o Claude também faz o push.

- Só entram no commit `assets/img/now/`, `content/now-links.md`, `content/now-assuntos.md` e `content/now.md`. Template, CSS, build e docs seguem a regra normal.
- Antes do push, `git log origin/main..HEAD --oneline`: se houver qualquer commit que não seja `now:`, não envie; avise o Diego, porque o push publicaria trabalho dele junto.
- O Mac não tem credencial de push. Processe, commite e envie a partir do clone do repositório na nuvem (`add_repo` com acesso `push`); depois atualize a pasta do Mac com `git pull --ff-only`.
- Se o push falhar por falta de credencial, não contorne: diga que o commit está pronto para ele enviar.
- Não gera versão nem entra no changelog.

## Infraestrutura

Domínio na GoDaddy, verificado no GitHub pelo registro TXT `_github-pages-challenge-dLcch`, que **não pode ser removido** (detalhes em `docs/estrutura.md`).
