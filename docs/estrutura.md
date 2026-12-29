# Estrutura do site

Mapa do que existe e do que está previsto. Cada seção nova entra aqui antes
de virar código.

## No ar

### Cabeçalho
O logo, que leva ao Perfil, e a navegação: `Perfil`, `Trabalho` e `Agora`, a
página atual marcada.

### Perfil
A página inicial. Único bloco de conteúdo da v0.1.

- Foto
- Nome
- Apresentação (pai do Léo, marido da Fernanda, arquiteto de produtos e sistemas)
- Ficha: nascimento (1987), nacionalidade, origem, local

### Trabalho (v0.4)
Segunda página, em `/trabalho/`. Foco no que estou construindo hoje. Copy em
`content/trabalho.md`, aprovada em 28/12/2026. Nesta ordem:

- **Abertura** — o que estou construindo (Dr Paws), a origem, a empresa e os
  sócios, com link para o Dr Paws
- **Descobrir o que construir**, **Começar pelo mais difícil**, **Fazer
  acontecer** — como o trabalho anda
- **Antes disso** — trajetória só profissional, em dois parágrafos; o
  Professor Noslen é uma menção

As regras da copy estão no fim do próprio `trabalho.md`. Não existe
currículo para download; a folha de impressão (`@media print`) resolve quem
precisar de um PDF. Foi direto para o HTML, com prévia em imagem aprovada
antes; os artboards da Trabalho no canvas ainda são os da v0.2.

A versão da v0.2, com a trajetória longa, foi ao ar em 16/09/2026 e saiu em
28/12/2026. Está no histórico do git (`git show 77d718e:trabalho/index.html`).

### Changelog (v0.3)
Terceira página, em `/changelog/`: o histórico de versões, público. A
fonte é `docs/CHANGELOG.md`; o HTML é gerado no deploy — não existe
`changelog/index.html` no repositório.

Chega-se a ele pelo rodapé: a versão (`v0.3`) é link em todas as páginas.
Não entra na navegação — o changelog é sobre a página, não sobre mim;
Perfil e Trabalho continuam sendo as seções.

Cada versão é uma linha de ficha: o número da versão no rótulo à esquerda
(a mesma coluna de 220px), e à direita a data, a frase que resume a versão
e os itens. A seção "Em andamento", se estiver no arquivo no momento de um
push, aparece no ar do mesmo jeito, sem data — é honesto e não custa nada.

O que a v0.3 mudou fora da página nova:

- Existe um passo de build: `bin/build` monta o `_site/` (o que o workflow
  fazia inline), gera as páginas que nascem de markdown e injeta versão e
  data nos HTML. O workflow só chama o script; na máquina ele roda igual,
  para conferir antes do push
- A versão do rodapé deixa de ser escrita à mão: o build lê a primeira
  entrada datada do `CHANGELOG.md` e injeta `{{VERSION}}` em todas as
  páginas. Rodapé e changelog batem por construção
- A versão do rodapé é link para `/changelog/`
- As regras de escrita do changelog saíram do arquivo (foram para o
  README), para que o arquivo seja só o que vai ao ar. Comentários HTML
  no markdown são descartados pelo build — servem para notas de produção
- O esqueleto da página fica em `templates/changelog.html`: um template
  por página gerada, por enquanto
- Vai pro ar o que o git conhece: o build lista as páginas com
  `git ls-files` (versionadas ou ainda não adicionadas, mas não ignoradas)
  e tira as pastas de matéria-prima. Uma sobra de sessão na pasta, ou um
  `_site/` antigo, não entra mais por acidente

O que o piloto de markdown → HTML deixou decidido para o Blog:

- Conversão com o pacote `markdown` do Python (pinado no workflow); sem
  gerador estático, sem config, sem `node_modules`
- O markdown genérico vira prosa (`.prose`); a forma da página é do
  template e do CSS. Quando a forma pede estrutura que o markdown não dá
  (agrupar cada versão numa linha de ficha), um passo específico e nomeado
  no `bin/build` faz isso — não um dialeto de markdown
- Um template por página gerada. Generalizar (template comum, front
  matter, índice de textos) fica para quando houver a segunda página
  gerada, que é o Blog

Artboard da página no canvas "Site dlld.me": ainda não existe. A página
foi direto para o HTML porque só usa vocabulário que a Trabalho já tinha;
o artboard entra depois, como registro.

### Agora (v0.5)
Em `/now/`. A "now page" (nownownow.com/about): no que estou focado
neste ponto da vida, organizada pelo trabalho contínuo e lida do vivo para
o estável: **Esta semana** (fotos e links de até sete dias, mais os
assuntos que estão na minha cabeça), **Rotina** (o que se repete),
**Objetivo** (o que se mede, cada item com a sua medida) e
**Responsabilidade** (o que nunca acaba). Gerada no deploy a partir de
`content/now.md`, `content/now-links.md` e `assets/img/now/`; entra na
navegação; a data do topo é a do último commit nessas fontes. Regras da
copy: objetivos sempre pela ótica pessoal; a família
abre a Responsabilidade; o texto é do Diego, sem polir

A v0.5 nasceu com Objetivo e Responsabilidade; a v0.6 trouxe Esta semana, a
Rotina (em desenvolvimento) e os subtítulos. O build descarta o que passou de
7 dias, da página e do `_site/`, e roda todo dia pelo agendamento.

### Rodapé
- Versão da página (ex.: `v0.3`) — lida do `CHANGELOG.md` pelo build; é
  link para `/changelog/`
- "atualizada em {data}" — gerada automaticamente a partir do último commit
- `© {ano} Diego Domingues`

## Previsto

- Trajetória de vida — seção do Perfil, não só profissional
- Blog — textos que eu escrever, cada um com sua data e seu endereço, listados
  numa página. A tubulação markdown → HTML existe desde a v0.3 (`bin/build`);
  falta generalizar o template e decidir o índice dos textos
- Stack e ferramentas — não como seção própria (vira inventário); ferramenta
  em uso aparece na prosa, e ferramenta que estou aprendendo é objetivo do
  Agora
- PDF gerado pelo CI a partir da página, se algum dia um processo exigir
  arquivo de verdade

## Infraestrutura

- Repositório: https://github.com/dLcch/dlld.me
- Publicação: GitHub Pages, origem "GitHub Actions" (necessária para a data
  e a versão automáticas do rodapé). O workflow roda `bin/build`, que monta
  `_site/` só com as páginas, as páginas geradas de markdown, `assets/` e
  `CNAME`; `content/`, `docs/`, `design/`, `templates/` e `media/` não sobem
- O build precisa de `python3` (3.9+), `git` e do pacote `markdown`
- Endereço: https://dlld.me (www redireciona para o domínio limpo)
- Endereço alternativo: https://dlcch.github.io/dlld.me/
- Domínio: dlld.me, registrado e com DNS na GoDaddy
- Certificado HTTPS emitido pelo GitHub, cobrindo dlld.me e www.dlld.me

### Domínio verificado

O GitHub recusava `dlld.me` como domínio personalizado com a mensagem
"already taken": outra conta havia reivindicado o domínio no passado,
provavelmente um dono anterior. Resolvido pela verificação de domínio em
github.com/settings/pages (registro TXT `_github-pages-challenge-dLcch`),
concluída em 12/09/2026. O domínio agora está travado nesta conta — ninguém
mais consegue apontá-lo para outro site no GitHub.

**Não remover o registro TXT de verificação.** Se ele sumir do DNS, a
verificação cai e o domínio volta a ficar disponível para qualquer um.

DNS configurado na GoDaddy:

| Tipo | Nome | Valor |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | dlcch.github.io |
| TXT | _github-pages-challenge-dLcch | (fornecido pelo GitHub) |

O registro A do WebsiteBuilder da GoDaddy foi removido. Os registros NS, SOA,
`_domainconnect` e `TXT _dmarc` permanecem intocados.

## Decisões tomadas

| Data | Decisão | Motivo |
|---|---|---|
| 2026-09-12 | Site estático sem build de framework | Zero manutenção, carrega instantâneo, nada pra quebrar |
| 2026-09-12 | Copy separada do HTML em `content/` | Reescrever texto sem caçar frase dentro de tag |
| 2026-09-12 | Ano de nascimento em vez de data completa | Data completa é dado usado em verificação de identidade |
| 2026-09-12 | Data do rodapé gerada pelo CI | Uma data escrita na mão vira mentira em duas semanas |
| 2026-09-12 | Direção visual: ficha técnica, não terminal escuro | A página não é só profissional; o visual não pode fechar a leitura |
| 2026-09-12 | Família na frase de apresentação, não na ficha | Gente numa linha de tabela vira inventário |
| 2026-09-12 | O site não tem molde: o critério é "vale ser público?" | Declarado na própria página, terceira linha da apresentação |
| 2026-09-12 | Caminhos de assets relativos, não absolutos | Absolutos quebram em qualquer endereço que não seja a raiz do domínio |
| 2026-09-16 | v0.2 é a aba Trabalho, não o branding | A v0.1 já decidiu o visual; o que falta no site é a primeira seção além do perfil |
| 2026-09-16 | Área profissional em página própria (`/trabalho/`), não em seção da home | A home segue misturando pessoal e profissional; a aba se estende sem virar LinkedIn |
| 2026-09-16 | Trajetória em narrativa, não em tabela empresa-cargo-período | Cargo em linha de tabela vira inventário e mede o que não tem (diploma); a narrativa é a credencial |
| 2026-09-16 | Sem currículo para download | PDF à mão vira duas fontes de verdade que divergem; currículo é o documento mais "de molde" que existe; carrega dados que o site escolheu não expor |
| 2026-09-16 | O capítulo Professor Noslen termina em uma linha ("Em 2022, vendi minha participação") | O site não é lugar de acertar contas; detalhe do conflito rouba a atenção do que foi construído e abre flanco jurídico. A versão completa, se vier, é texto do Blog |
| 2026-09-16 | Nomes de terceiros permitidos: Noslen e o canal, sócios da RDR (Renan e Rosa), Fernanda como origem do Dr Paws | O nome do canal é público e verificável; sem ele o case perde força. Play9 e Olé foram autorizadas, mas a copy final não as cita |
| 2026-09-16 | Na trajetória, só datas confirmadas; sem anos deduzidos de idade nem ranking do canal | Dado deduzido publicado vira erro com assinatura; "o maior do segmento" sem apuração é afirmação que alguém vai conferir |
| 2026-09-16 | Changelog com seção "Em andamento" no topo; entrada datada só no commit que publica | O rodapé espelha a primeira entrada datada; datar antes de ir ao ar quebra isso. O changelog vai ser público, então cada entrada já é escrita para o visitante |
| 2026-09-16 | Changelog em página própria (`/changelog/`), ligada só pelo rodapé | É sobre a página, não sobre mim: na navegação viraria uma seção como Perfil e Trabalho. A versão no rodapé já é onde se pergunta "o que mudou?" |
| 2026-09-16 | A página é gerada no deploy a partir do markdown — não HTML commitado, nem escrito à mão | Uma fonte da verdade. HTML gerado dentro do repositório fica defasado quando se esquece de rodar o script; à mão, a duplicação cresce a cada versão e não pilota nada para o Blog |
| 2026-09-16 | O build é um script (`bin/build`), não um gerador estático | "Sem build de framework" continua valendo: nada de gerador, config ou `node_modules`. Um script legível que faz três coisas; o workflow já transformava HTML (a data), isso só dá nome e lugar ao passo |
| 2026-09-16 | Versão do rodapé lida do changelog pelo build | "Rodapé e changelog têm que bater" era regra de disciplina, com um passo manual em cada HTML; agora é impossível divergir |
| 2026-09-16 | Changelog direto para o HTML, sem artboard antes | A página só usa vocabulário que a Trabalho já tinha; o render local substitui a rodada de design. O artboard entra no canvas depois, como registro |
| 2026-09-16 | Um template por página gerada | Generalizar antes de existir a segunda página gerada é adivinhar; o Blog decide o template comum |
| 2026-09-16 | A seção de textos se chama Blog, não "Escritos" | "Escritos" não dizia o que a seção é — nem para o dono do site. Blog é a palavra que todo mundo entende; o molde que ela sugere (ritmo, feed) não muda o critério do que entra, que continua sendo "vale ser público?" |
| 2026-09-16 | O build lista as páginas com `git ls-files`, e só então tira as pastas de matéria-prima | O `find` pegava qualquer `.html` que estivesse na pasta (sobras de sessão, `_site/` antigo); o `.gitignore` já diz o que não é do site. Publicado = versionado |
| 2026-11-06 | Backlog, `/agora`, `/journal` e `/commit` adaptados do método do reposicionamento do Dr. Paws, com a versão como ciclo em vez de sprints | O site já tem um ciclo, a versão, com abertura ("Em andamento") e fechamento (o commit que publica); sprints com planning, review e retrospectiva pesariam mais do que o site precisa |
| 2026-12-28 | Trabalho sai do ar antes de ser refeita, e a navegação sai junto | O Diego não gosta da seção como está e quer reformulá-la por completo; navegação com um item só não leva a lugar nenhum |
| 2026-12-28 | Trajetória profissional, curta, no fim da Trabalho; trajetória de vida no Perfil, depois | A versão antiga gastava quase metade do texto no Professor Noslen e espremia o presente. São duas perguntas diferentes: o que já fiz, e quem sou |
| 2026-12-28 | "Arquiteto de Produtos e Sistemas" no lugar de "Arquiteto de Soluções com IA"; a IA fica subentendida | IA não é mais diferencial. Pelo mesmo motivo, a Trabalho não tem seção sobre o Claude: é ferramenta, não trabalho |
| 2026-12-28 | Agora (`/now`) organizado pelo trabalho contínuo (rotina, responsabilidade, objetivo), não por áreas | As três categorias envelhecem em ritmos diferentes (semanas, meses, anos); por área, a página inteira envelhece de uma vez |
| 2026-12-28 | Ordem do vivo para o estável: Esta semana, Rotina, Objetivo, Responsabilidade | Quem chega vê primeiro o que está acontecendo; o que não muda fica no fim, como base |
| 2026-12-28 | "Esta semana" não é uma quarta categoria: é a prova das rotinas | Fotos, links e assuntos são o que as rotinas produziram nos últimos dias; sem isso, a página seria só declaração |
| 2026-12-28 | Objetivos sempre pessoais; o profissional entra pela ótica pessoal, com uma medida e sem prazo obrigatório | A página é minha e não pode depender do ok dos sócios; metas e pilotos do Dr Paws seguem fora, como na Trabalho |
| 2026-12-28 | A família abre a Responsabilidade | O plano era deixá-la só nas fotos e na prosa; no rascunho do Diego ela é a própria responsabilidade |
| 2026-12-28 | Foto e link vencem em sete dias, pelo build; foto pela data em que foi tirada (EXIF) ou, sem EXIF, pela data em que foi postada; um build agendado por dia | A regra "nada com mais de uma semana" é mecânica, não disciplina; sem o agendamento, uma foto velha ficaria no ar até o próximo push, e com um semanal ficaria até quase 14 dias |
| 2026-12-28 | Foto entra no repositório sem metadados; o original fica em `media/`, fora do git | O repositório é público e o histórico é permanente; foto de celular carrega GPS no EXIF |
| 2026-12-28 | Carrossel em CSS (`scroll-snap`), sem JavaScript e sem passar sozinho; link, não embed | O site não tem JS; carrossel automático é vocabulário de empresa, e embed carrega script de terceiros |
| 2026-12-28 | Atualizar o Agora não gera versão; a data do topo vem do último commit nas fontes da página | A versão é o nascimento da página; depois é conteúdo. Data escrita à mão vira mentira em duas semanas |
| 2026-12-28 | Fotos e links processados pelo Claude com scripts do repositório (`bin/foto`, `bin/link`) e skills (`/foto`, `/link`), a partir de `media/inbox/` e de links colados numa sessão dedicada; o conteúdo do Agora é commitado e enviado pelo Claude logo depois, sem `/commit` | Uma sessão nova não tem a memória da conversa; procedimento em código faz igual sempre. Agilidade na manutenção semanal; versão do site continua exigindo `/commit` |
| 2026-12-28 | Agora entra na navegação; a primeira versão vai direto para o HTML e o artboard fica para as fotos | Fala de mim, como Perfil e Trabalho. Só com texto, a página usa o vocabulário que já existe; as fotos é que são novidade |
| 2026-12-28 | Subtítulo em cada seção do Agora: que passa, que se repete, que se mede, que nunca acaba | A definição de cada categoria é o que explica a página a quem chega |
| 2026-12-28 | Rotina aparece antes de ter conteúdo, como "Em desenvolvimento" | Sem ela, o trabalho contínuo fica com uma perna faltando |
| 2026-12-28 | "Esta semana" aprovada sobre a página renderizada, sem artboard antes | O render com as fotos reais mostrou mais do que um artboard mostraria; o canvas fica para registro |
| 2026-12-28 | Foto de criança sem camisa ou de quem não sabe que vai aparecer fica fora do Agora | O repositório é público e o histórico é permanente |
| 2026-12-28 | O logo substitui o texto "dlld.me" no cabeçalho, sozinho e em preto | O cubo aparece primeiro e as iniciais são descoberta; o texto ao lado as entrega. Em azul, pareceria link |
| 2026-12-28 | O ícone da aba usa o desenho original, sem versão simplificada para 16px | Nesse tamanho as letras somem, mas o cubo ainda se reconhece |
| 2026-12-28 | Cartão de compartilhamento com logo e nome, no lugar da foto e sem o endereço | O link compartilhado mostrava a foto crua; o endereço entregaria as iniciais ao lado do logo |
| 2026-12-29 | Assunto também vence em 7 dias, com data própria em `content/now-assuntos.md` | O Diego quer a mesma regra dos links; como texto solto em `now.md`, não tinha data e ficaria para sempre |
