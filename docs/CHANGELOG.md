<!-- Este arquivo vira a página https://dlld.me/changelog/ no deploy
     (bin/build). Tudo o que está aqui é público — menos comentários como
     este, que o build descarta. Regras de escrita: README.md, seção
     "Ao mudar de versão". -->

# Changelog

O que mudou por aqui, versão a versão. A versão do rodapé é sempre a mais recente desta lista.

## v0.7 — 28 de dezembro de 2026

O site ganhou o meu logo.

- O logo entra no cabeçalho, no lugar do texto "dlld.me", e no ícone da
  aba do navegador
- Quem salva o site na tela inicial do celular vê o logo como ícone
- O link compartilhado mostra um cartão com o logo e o meu nome, em vez
  da foto

## v0.6 — 28 de dezembro de 2026

Esta semana, na página Agora: <https://dlld.me/now/>.

- Fotos recentes, para passar com o dedo, e os links que me interessaram;
  tudo sai da página depois de 7 dias
- Cada seção ganhou um subtítulo que diz o que ela é
- Rotina aparece, ainda em desenvolvimento

## v0.5 — 28 de dezembro de 2026

Página nova: Agora, em <https://dlld.me/now/>.

- No que estou focado neste ponto da vida: o que se mede e o que nunca
  acaba
- Agora entra na navegação, ao lado de Perfil e Trabalho

## v0.4 — 28 de dezembro de 2026

Página Trabalho refeita, em <https://dlld.me/trabalho/>.

- O foco passa a ser o que estou construindo hoje; a trajetória
  profissional fica no fim, em dois parágrafos
- No Perfil, a apresentação passa a dizer "Arquiteto de Produtos e
  Sistemas"

## v0.3 — 16 de setembro de 2026

Changelog público, em <https://dlld.me/changelog/>.

- Página `/changelog/`: o histórico de versões — esta aqui
- A versão no rodapé de todas as páginas virou link para ele
- A página é gerada no deploy a partir do markdown do repositório — o
  primeiro trecho da tubulação que vai servir o Blog

## v0.2 — 16 de setembro de 2026

Segunda página: Trabalho, em `/trabalho/`.

- Página `/trabalho/`: o que faço hoje, como cheguei aqui (três entradas,
  em narrativa) e links
- Navegação no cabeçalho das duas páginas: Perfil e Trabalho
- Folha de estilo de impressão: "salvar como PDF" sai limpo, com a data de
  atualização junto — a página Trabalho é o currículo
- Só as páginas, os assets e o CNAME vão pro ar; a matéria-prima do
  repositório deixa de ser publicada

## v0.1 — 12 de setembro de 2026

Primeira versão pública, no ar em <https://dlld.me>.

- Página única de perfil: foto, nome, apresentação e ficha (nascimento,
  nacionalidade, origem, local)
- Cabeçalho com marca textual; slot de navegação presente e vazio
- Rodapé com versão, data de atualização automática e autoria
- Direção visual "ficha técnica": Newsreader sobre IBM Plex Mono,
  off-white quente, azul-tinta como único acento
- Deploy automático via GitHub Actions a cada push na `main`
- Domínio dlld.me verificado e ligado, HTTPS com certificado do GitHub
