# Changelog

Histórico de versões da página. Este arquivo vai virar público em algum
ponto — escreva cada entrada como se já fosse.

## Regras

- A versão exibida no rodapé do site corresponde sempre à **primeira
  entrada datada** desta lista.
- A seção **Em andamento** fica no topo e descreve a próxima versão
  enquanto ela está sendo feita. Ela nunca tem data. No commit que
  publica, ela vira `## vX.Y — {data}`, fica só o que de fato foi ao ar, e
  a versão do rodapé é atualizada junto — nunca antes.
- Uma entrada por versão. Título no formato `## vX.Y — D de mês de AAAA`,
  seguido de uma frase que resume a versão, seguida dos itens.
- Os itens descrevem o que mudou **na página**, na linguagem de quem a
  visita: seção nova, mudança visual, comportamento. Mudança em `docs/`,
  `content/` ou no workflow só entra se alterar o que o visitante vê.
- Números de versão: `0.x` enquanto o site ainda está ganhando as seções
  básicas. `1.0` quando todas as seções previstas estiverem no ar.

## v0.2 — 16 de setembro de 2026

Segunda página: Trabalho, em https://dlld.me/trabalho/.

- Página `/trabalho/`: o que faço hoje, como cheguei aqui (três entradas,
  em narrativa) e links
- Navegação no cabeçalho das duas páginas: Perfil e Trabalho
- Folha de estilo de impressão: "salvar como PDF" sai limpo, com a data de
  atualização junto — a página Trabalho é o currículo
- Só as páginas, os assets e o CNAME vão pro ar; a matéria-prima do
  repositório deixa de ser publicada

## v0.1 — 12 de setembro de 2026

Primeira versão pública, no ar em https://dlld.me.

- Página única de perfil: foto, nome, apresentação e ficha (nascimento,
  nacionalidade, origem, local)
- Cabeçalho com marca textual; slot de navegação presente e vazio
- Rodapé com versão, data de atualização automática e autoria
- Direção visual "ficha técnica": Newsreader sobre IBM Plex Mono,
  off-white quente, azul-tinta como único acento
- Deploy automático via GitHub Actions a cada push na `main`
- Domínio dlld.me verificado e ligado, HTTPS com certificado do GitHub
