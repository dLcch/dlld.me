---
name: commit
description: Cria commits das mudanças atuais seguindo a convenção do projeto.
disable-model-invocation: true
argument-hint: "[dica para a mensagem]"
allowed-tools: Bash(git add *) Bash(git commit *)
---

Faça commit das mudanças atuais seguindo a seção "Commits" do CLAUDE.md.
Um assunto por commit.

1. Veja o que mudou com `git status` e `git diff HEAD`.
2. Se houver mais de um assunto, separe em commits diferentes.
3. Adicione só os arquivos de cada assunto (`git add <arquivos>`), nunca `git add -A` ou `git add .`.
4. Use esta dica do usuário como base para a descrição, se não estiver vazia: $ARGUMENTS
5. Não faça push. O push na `main` publica o site.
6. Ao final, mostre o `git log --oneline` dos commits criados.
