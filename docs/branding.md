# Branding

Registro da identidade que está no ar. A direção ("ficha técnica") foi
escolhida na v0.1; o porquê e a direção descartada estão em
`design/README.md`. Os valores abaixo são os de `assets/css/main.css`. Se
um dos dois mudar, o outro muda junto.

## Direção

Ficha técnica: campos em linhas de ficha, réguas finas, rótulos pequenos
em mono maiúsculo, um único acento de cor. É uma página para ser lida, e
não só por quem é da área. Por isso o fundo é claro e a foto é colorida.

## Paleta

| Papel | Variável | Valor |
|---|---|---|
| Fundo | `--bg` | `#f7f5f1` (off-white quente) |
| Régua | `--rule` | `#ddd8d0` |
| Régua suave | `--rule-soft` | `#ede9e3` |
| Tinta (títulos, nome) | `--ink` | `#191716` |
| Texto corrido | `--ink-body` | `#4e4943` |
| Valores da ficha | `--ink-value` | `#302d2a` |
| Secundário (nav inativa, rodapé) | `--ink-muted` | `#8c857c` |
| Rótulos | `--ink-label` | `#a8a096` |
| Acento (links, marca, versão) | `--accent` | `#3d5f8a` (azul-tinta) |
| Acento no hover | `--accent-dark` | `#27436a` |

O azul-tinta é o único acento. Não há modo escuro: a página declara
`color-scheme: light`. Na impressão, o fundo vira branco e o texto, preto.

## Tipografia

- **Newsreader** (serifada, Google Fonts): nome, apresentação, corpo de
  texto, títulos das entradas. Corpo em 17px/1.65, coluna de até 620px.
- **IBM Plex Mono** (Google Fonts): marca, navegação, rótulos, dados da
  ficha, rodapé. É a fonte base do `body`.
- Rótulos e navegação em mono maiúsculo, 11–12px, com espaçamento entre
  letras.

## Layout

- Rótulos numa coluna de 220px à esquerda, conteúdo à direita; no celular,
  o rótulo sobe para cima do conteúdo.
- Réguas horizontais atravessam a tela; o conteúdo para em 1100px.

## Marca

- Marca textual `dlld.me`, das iniciais de **D**iego **L**ucchin **L**opes
  **D**omingues: mono 13px, peso 500, maiúscula, em azul-tinta.
- Favicon (`assets/img/favicon.svg`): um "d" serifado em azul-tinta sobre
  o off-white.

## Foto

Retrato colorido, recortado em quadrado, sobre fundo cinza neutro. O
original está em `media/` e as versões otimizadas (400 e 800px, WebP com
fallback JPG) em `assets/img/`.

## Compartilhamento (Open Graph)

Não há imagem de compartilhamento própria. Todas as páginas usam a foto
(`assets/img/diego-800.jpg`) com `twitter:card` `summary`.

## Tom de voz

Primeira pessoa, frases diretas, sem molde de LinkedIn. O critério do que
entra está na própria página ("Aqui fica o que eu achar que vale ser
público"). As regras de apuração da copy (só datas confirmadas, sem ranking
nem número deduzido) estão no fim de `content/trabalho.md` e na tabela de
decisões de `docs/estrutura.md`.
