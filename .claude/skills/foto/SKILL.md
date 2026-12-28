---
name: foto
description: 'Processa as fotos de `media/inbox/` para a página Agora (/now): roda `bin/foto`, confere o resultado, commita e envia. Use quando o Diego avisar que colocou fotos na inbox ou anexar fotos na conversa para o Agora.'
---

1. Trabalhe no clone da nuvem (ver "Conteúdo do Agora" no `CLAUDE.md`), com `git pull --ff-only`. Traga para `media/inbox/` do clone as fotos que estão na `media/inbox/` do Mac.
2. Foto anexada na conversa: copie o arquivo original para `media/inbox/`. Se não der para copiar, peça que ele coloque lá.
3. Garanta as dependências: `python3 -m pip install Pillow pillow-heif`.
4. Rode `bin/foto`. Ele limpa os metadados, gera as versões da web, registra as datas e arquiva os originais em `media/now/`. Não edite `fotos.json` à mão nem copie original para `assets/`.
5. Olhe cada foto nova (a versão `-800.jpg`). Se aparecer documento, tela com dado de cliente, endereço, placa, criança sem camisa, criança que não seja da família ou alguém que talvez não saiba que vai aparecer, mostre e pergunte antes de commitar: o histórico do git é público e permanente.
6. Commite e envie seguindo "Conteúdo do Agora" no `CLAUDE.md`. Só `assets/img/now/` entra no commit. Exemplo: `now: adiciona duas fotos`.
7. No Mac, mova os originais publicados para `media/now/` e os que ficaram de fora para `media/nao-publicadas/`, e rode `git pull --ff-only`.
8. Responda em poucas linhas: o que entrou, até quando fica no ar, o que ficou de fora e por quê.
