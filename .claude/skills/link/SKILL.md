---
name: link
description: 'Acrescenta à página Agora (/now) um link (artigo, notícia, blog, post do X) ou um assunto que está na cabeça do Diego, commita e envia. Use quando ele colar um link para o Agora ou escrever "assunto: ..." ou "assunto privado: ..." (este vai só para o projeto, nunca para o site).'
argument-hint: "<url> [frase] | assunto: ..."
---

Antes de tudo: trabalhe no clone da nuvem (ver "Conteúdo do Agora" no `CLAUDE.md`), com `git pull --ff-only`. Se o pull falhar, pare e mostre o motivo.

## Link

1. Se ele não disse por que o link interessou, faça uma pergunta só: "o que te chamou a atenção?". Se ele disser "só o link", siga sem frase. Nunca escreva a frase por ele.
2. Rode `bin/link URL --frase "..."`. O título vem da página. No X não vem: peça o título a ele e passe em `--titulo`.
3. Confira o título. Se vier genérico ou com o nome do site sobrando, corrija a linha em `content/now-links.md`.

## Assunto

Assunto é o que ele está pensando, sem link. Rode `bin/assunto "..."`, que grava em `content/now-assuntos.md` com a data de hoje e vence em 7 dias, como os links. Nas palavras dele: corrija só erro de digitação e gramática, porque a escrita é treino dele. Assuntos se somam na página. O que venceu fica no arquivo: não apague. Se ele voltar a um assunto que já está lá, diga quando apareceu antes e lembre que pode virar texto do Blog.

## Assunto privado

"assunto privado: ..." nunca entra neste repositório, que é público: nem em `content/`, nem em mensagem de commit, nem em journal. Grave só no documento `claude/retrospectiva/assuntos-privados.md` do projeto do Claude: leia o documento, acrescente no topo da lista `- AAAA-MM-DD · texto`, com as palavras dele, e grave de volta com tudo o que já estava lá. Sem acesso ao projeto, não grave em lugar nenhum e avise. Não há commit nem push. Na dúvida se um assunto é privado, pergunte antes de publicar.

## Fechar

Só para link e assunto público.


Commite e envie seguindo "Conteúdo do Agora" no `CLAUDE.md`. Só `content/now-links.md` ou `content/now-assuntos.md` entra no commit. Exemplo: `now: adiciona um link`. Responda com a linha que entrou e até quando fica no ar.
