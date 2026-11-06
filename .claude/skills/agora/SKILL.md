---
name: agora
description: 'Implementa um item da seção "Agora" do `BACKLOG.md`: lê o item, apresenta um plano de ação (como, por que e onde), conversa até haver acordo, implementa depois do ok, confere o "Pronto quando", registra no changelog o que o visitante vai ver e fecha o item. Use quando o usuário pedir para implementar ou tocar um item de "Agora" do backlog.'
argument-hint: "[trecho do título do item]"
disable-model-invocation: true
---

## Passo 1: escolher o item

1. O item vem de "Agora" do `BACKLOG.md` da raiz. Se $ARGUMENTS estiver vazio, pegue o primeiro item de "Agora": a posição é a prioridade. Senão, pegue o item de "Agora" cujo título contém o trecho dado.
2. Avise e pare se:
   - "Agora" estiver vazia: sugira `/backlog priorizar` ou `/backlog refinar`;
   - nenhum item, ou mais de um, combinar com o trecho: mostre os títulos dos itens de "Agora". Um item de fora de "Agora" só é tocado depois de subir para lá;
   - o item não tiver "Pronto quando": sugira `/backlog refinar`.

## Passo 2: entender

1. Leia o `CLAUDE.md` e o `README.md` da raiz, o `docs/estrutura.md` (o mapa do site e a tabela de decisões) e o `docs/CHANGELOG.md`.
2. Leia os arquivos que o item cita ou vai afetar. Se mexe em copy, leia o arquivo correspondente em `content/` e as regras da copy no rodapé de `content/trabalho.md`. Se mexe no visual, leia o `docs/branding.md` e o `design/README.md`.
3. Seção nova entra no `docs/estrutura.md` antes de virar código. O processo registrado é copy em `content/` → artboard no Claude Design → HTML; se o item pular uma etapa, diga qual e por quê no plano.
4. Se o item contradiz o `CLAUDE.md` ou uma decisão de `docs/estrutura.md`, aponte a contradição e pare.
5. Se algo estiver ambíguo, pergunte. Não invente motivo, conteúdo nem critério, e nunca invente dado, data ou fato sobre o Diego.

## Passo 3: plano de ação e acordo

Mostre:

- o item: título, "Por quê" e "Pronto quando";
- onde: os arquivos a criar ou alterar e o que muda em cada um;
- como e por quê: como a mudança se encaixa no site, com o que se conecta e o que muda no funcionamento do todo (build, páginas, cabeçalho e rodapé duplicados à mão);
- o que o visitante vai ver: a linha proposta para "Em andamento" do `docs/CHANGELOG.md`, ou "nada" se a mudança não aparece na página;
- decisões em aberto, cada uma com uma recomendação;
- como vai conferir o "Pronto quando".

Se o item não couber num commit, proponha dividi-lo com `/backlog refinar` em vez de seguir.

Peça aprovação e espere. Nada é editado antes do ok.

Se o usuário tiver dúvida, comentário, sugestão ou discordar, converse e ajuste o plano até haver acordo. Só então implemente.

## Passo 4: implementar

Siga o plano aceito. Se precisar desviar dele de forma relevante, mostre o desvio e espere o ok.

Se o acordo mudou o escopo ou o "Pronto quando", atualize o item no `BACKLOG.md`.

Não mexa em nada fora do escopo do item. Ideias que surgirem no caminho viram sugestão de `/backlog anotar`, não mudança.

## Passo 5: conferir

Rode `bin/build` e faça a conferência descrita no "Pronto quando" (render local, leitura de arquivo ou busca). Mostre o resultado.

Se não passar, corrija ou diga o que falta. Não feche o item.

## Passo 6: fechar

1. Se a mudança aparece na página, acrescente a linha combinada em "Em andamento" do `docs/CHANGELOG.md`, seguindo as regras do README ("Ao mudar de versão"). Se a seção não existir, crie-a no topo, sem data. Não date a versão: isso é do commit que publica.
2. Remova o item do `BACKLOG.md`, como na operação "Fechar" da skill `backlog`: não marque como feito nem mova para outra seção. Se a seção ficar vazia, mantenha o título dela.
3. Resuma o que mudou, arquivo por arquivo.
4. Sugira rodar `/commit` com uma dica de mensagem no padrão do `CLAUDE.md`, usando o tipo do item como tipo do commit. Exemplo: `/commit feat: gera o blog com o primeiro texto`. Não faça o commit.
