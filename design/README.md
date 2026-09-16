# Design

Os arquivos de origem do canvas do Claude Design ficam em `canvas/`.

Cada `.dc.html` é um artboard. `canvas.json` define a disposição deles.
Para alterar o canvas, editam-se esses arquivos e o canvas é publicado de novo
a partir deles — nunca se edita o HTML publicado diretamente.

Canvas publicado (v0.2 em diante): "Site dlld.me" —
https://claude.ai/artifact/MP8pPHRCsn9AzZKSHfD1PF
O canvas da v0.1 ("Perfil dlld.me", https://claude.ai/artifact/6FAHPoa5nJHT6fAQTbvxVz)
fica como registro; não recebe mais alterações.

- `Main.dc.html` — Perfil, largura de desktop (960)
- `Mobile.dc.html` — Perfil a 390px
- `Trabalho.dc.html` — Trabalho, largura de desktop (960)
- `TrabalhoMobile.dc.html` — Trabalho a 390px

A foto nos artboards aponta para um asset enviado ao canvas (`/_blob/…`), não
para um arquivo desta pasta. O original continua em `media/`, e a versão
otimizada em `assets/img/`.

## v0.2 — aba Trabalho

Mesma direção da v0.1. O que a página nova acrescenta ao vocabulário:

- Navegação no cabeçalho (`Perfil · Trabalho`), mono maiúsculo 12px; a página
  atual em tinta escura com sublinhado, a outra em cinza
- Seções como linhas de ficha: régua no topo, rótulo mono maiúsculo à esquerda
  (coluna de 220px, a mesma da ficha do Perfil), conteúdo à direita
- Corpo de texto em Newsreader 17px/1.65, coluna de no máximo 620px
- Entradas da trajetória: período em mono maiúsculo azul-tinta, título em
  Newsreader 26px, parágrafos
- No celular, os rótulos ficam acima do conteúdo; tamanhos seguem a v0.1

## v0.1 — direção escolhida: ficha técnica

Fundo off-white quente (`#f7f5f1`), nome em Newsreader (serifada) sobre IBM Plex
Mono nos dados, foto colorida, campos em linhas de ficha, azul-tinta (`#3d5f8a`)
como único acento.

Descartada: uma direção "terminal" (fundo quase-preto, JetBrains Mono, foto em
preto e branco). Boa identidade, mas fecha a leitura para quem não é da área —
e esta página não é só profissional.

Nota: até a v0.2, os `.dc.html` desta pasta ainda eram os da direção
descartada (terminal), não os da direção publicada. Foram substituídos pelos
artboards da ficha técnica em 16/09/2026.
