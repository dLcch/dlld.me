# Estrutura do site

Mapa do que existe e do que está previsto. Cada seção nova entra aqui antes
de virar código.

## No ar

### Cabeçalho
Só a marca textual `dlld.me`. A navegação da v0.2 (`Perfil` e `Trabalho`)
saiu em 28/12/2026 junto com a página Trabalho; volta quando houver uma
segunda seção.

### Perfil
A página inicial. Único bloco de conteúdo da v0.1.

- Foto
- Nome
- Apresentação (pai do Léo, marido da Fernanda, arquiteto de soluções com IA)
- Ficha: nascimento (1987), nacionalidade, origem, local

### Trabalho (v0.2) — fora do ar desde 28/12/2026
**Vai ser refeita por completo.** O que segue é o registro de como ela era.
O HTML está no histórico do git (`git show 77d718e:trabalho/index.html`) e
a copy antiga continua em `content/trabalho.md`.

Segunda página, em `/trabalho/`. A home continua sendo o "quem sou",
pessoal e profissional convivendo; a aba é onde o profissional pode se
estender sem transformar a home num LinkedIn.

Copy em `content/trabalho.md` (revisada em 16/09/2026). Nesta ordem:

- **Abertura** — dois parágrafos: o que sou hoje (arquiteto de soluções
  com IA) e de onde venho (produtor audiovisual, cofundador do Professor
  Noslen, saída em 2022 com ~4,5 milhões de inscritos)
- **Hoje** — RDR Sistemas de IA (sócios: Renan, irmão, e Rosa, amigo de
  infância); Dr Paws como principal produto e único em produção; origem
  nas conversas com a Fernanda; a atuação (concepção de produto e
  arquitetura de sistemas); outras soluções em desenvolvimento; link para
  o Dr Paws
- **Como cheguei aqui** — trajetória narrativa em três entradas:
  *Os primeiros trabalhos* (Projeção Áudio e Vídeo aos 14, Nova Zelândia
  aos 19, volta em 2009), *Salamandras Áudio e Vídeo · 2010* e
  *Professor Noslen · 2015–2022*
- **Links** — GitHub e Dr Paws; LinkedIn entra quando houver URL

Regras da copy, registradas no rodapé do próprio `trabalho.md`: só datas
confirmadas (2009, 2010, 2015, 2016, 2018, 2022 — sem anos deduzidos de
idade e sem data de fundação da RDR); "cerca de 4,5 milhões" sem ranking;
o encerramento da sociedade e a viagem à Itália ficam fora.

Não existe currículo para download. A página é o currículo, sempre atual;
a folha de estilo de impressão (`@media print`) resolve quem precisar de
um PDF, com a data do rodapé impressa junto.

O que a v0.2 mudou fora da página nova:

- A navegação existe: `Perfil` e `Trabalho` no `<nav>` das duas páginas,
  a atual marcada com `aria-current="page"`
- O site tem dois HTMLs; cabeçalho e rodapé ficam duplicados (aceitável
  com duas páginas, vira problema com cinco)
- O workflow monta `_site/` só com as páginas, `assets/` e `CNAME`, e
  injeta a data em todos os `*.html`
- Em `/trabalho/index.html` os assets ficam em `../assets/`
- Folha de impressão (`@media print`) no `main.css`, para as duas páginas

`docs/branding.md` foi reescrito como registro do que está no ar (paleta,
tipografia, marca, foto, tom), em vez de pendência.

Processo usado: copy em `content/` → artboard no Claude Design → HTML.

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

### Rodapé
- Versão da página (ex.: `v0.3`) — lida do `CHANGELOG.md` pelo build; é
  link para `/changelog/`
- "atualizada em {data}" — gerada automaticamente a partir do último commit
- `© {ano} Diego Domingues`

## Previsto

- Trabalho — reformulação completa da seção; formato e conteúdo em aberto
- Blog — textos que eu escrever, cada um com sua data e seu endereço, listados
  numa página. A tubulação markdown → HTML existe desde a v0.3 (`bin/build`);
  falta generalizar o template e decidir o índice dos textos
- Stack e ferramentas — não como seção própria (vira inventário); a stack
  aparece dentro da prosa de "Hoje"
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
