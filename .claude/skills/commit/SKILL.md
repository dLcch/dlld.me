---
name: commit
description: Cria commits das mudanças atuais seguindo a convenção do projeto.
disable-model-invocation: true
argument-hint: "[dica para a mensagem]"
allowed-tools: Bash(git add *) Bash(git commit *)
---

Faça commit das mudanças atuais seguindo a seção "Commits" do CLAUDE.md.
Um assunto por commit.

1. Rode `git pull --ff-only`: a `main` recebe commits do Agora feitos fora desta máquina. Se falhar, pare e avise.
2. Veja o que mudou com `git status` e `git diff HEAD`.
3. Se houver mais de um assunto, separe em commits diferentes.
4. Adicione só os arquivos de cada assunto (`git add <arquivos>`), nunca `git add -A` ou `git add .`.
5. Use esta dica do usuário como base para a descrição, se não estiver vazia: $ARGUMENTS
6. Não faça push. O push na `main` publica o site.
7. Ao final, mostre o `git log --oneline` dos commits criados.
