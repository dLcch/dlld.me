# Estrutura do site

Mapa do que existe e do que está previsto. Cada seção nova entra aqui antes
de virar código.

## No ar

### Cabeçalho
Marca textual `dlld.me` e, desde a v0.2, a navegação: `Perfil` e
`Trabalho`, a página atual marcada.

### Perfil
A página inicial. Único bloco de conteúdo da v0.1.

- Foto
- Nome
- Apresentação (pai do Léo, marido da Fernanda, arquiteto de soluções com IA)
- Ficha: nascimento (1987), nacionalidade, origem, local

### Trabalho (v0.2)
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

Pendência que ficou: `docs/branding.md` diz que a v0.1 não tem identidade,
mas a direção "ficha técnica" já decidiu paleta e tipografia. Reescrever
como registro do que existe, não como pendência.

Processo usado: copy em `content/` → artboard no Claude Design → HTML.

### Rodapé
- Versão da página (ex.: `v0.2`)
- "atualizada em {data}" — gerada automaticamente a partir do último commit
- `© {ano} Diego Domingues`

## Previsto

- Escritos — exige decidir como markdown vira página sem framework; mexe na
  decisão "site estático sem build" e merece uma versão só dela
- Stack e ferramentas — não como seção própria (vira inventário); a stack
  aparece dentro da prosa de "Hoje"
- PDF gerado pelo CI a partir da página, se algum dia um processo exigir
  arquivo de verdade

## Infraestrutura

- Repositório: https://github.com/dLcch/dlld.me
- Publicação: GitHub Pages, origem "GitHub Actions" (necessária para a data
  automática do rodapé). O workflow monta `_site/` só com as páginas,
  `assets/` e `CNAME`; `content/`, `docs/`, `design/` e `media/` não sobem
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
| 2026-09-16 | O capítulo Professor Noslen termina em uma linha ("Em 2022, vendi minha participação") | O site não é lugar de acertar contas; detalhe do conflito rouba a atenção do que foi construído e abre flanco jurídico. A versão completa, se vier, é texto de Escritos |
| 2026-09-16 | Nomes de terceiros permitidos: Noslen e o canal, sócios da RDR (Renan e Rosa), Fernanda como origem do Dr Paws | O nome do canal é público e verificável; sem ele o case perde força. Play9 e Olé foram autorizadas, mas a copy final não as cita |
| 2026-09-16 | Na trajetória, só datas confirmadas; sem anos deduzidos de idade nem ranking do canal | Dado deduzido publicado vira erro com assinatura; "o maior do segmento" sem apuração é afirmação que alguém vai conferir |
| 2026-09-16 | Changelog com seção "Em andamento" no topo; entrada datada só no commit que publica | O rodapé espelha a primeira entrada datada; datar antes de ir ao ar quebra isso. O changelog vai ser público, então cada entrada já é escrita para o visitante |
