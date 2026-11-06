# Rodapé

Três informações, uma linha, tipografia pequena. Nenhuma delas é escrita à
mão: no HTML ficam placeholders, que o `bin/build` substitui. **Não editar
na mão.**

1. **Versão da página** — ex.: `v0.3`
   Placeholder `{{VERSION}}`. O build lê a primeira entrada datada de
   `docs/CHANGELOG.md` ("Em andamento" não conta). É link para
   `/changelog/`.

2. **Data de atualização** — "atualizada em 16 de setembro de 2026"
   Placeholders `{{UPDATED_AT}}` (por extenso) e `{{UPDATED_AT_ISO}}`
   (no `datetime` do `<time>`). O build usa a data do último commit, no
   fuso de São Paulo.

3. **Autoria** — `© {ano} Diego Domingues`
   Placeholder `{{YEAR}}`: o ano da data de atualização.
