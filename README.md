# Portfólio técnico de Matheus Paiva

O conteúdo em português está em `docs/`. Cada tradução em inglês fica ao lado do original, com o sufixo `.en.md`. A navegação dos dois idiomas usa os caminhos-base em `mkdocs.yml`.

Com Python 3.14 ou superior e Poetry, instale as dependências e inicie a prévia local.

```sh
poetry install --no-root
poetry run mkdocs serve --dev-addr 127.0.0.1:8000
```

Acesse `http://127.0.0.1:8000/` para português ou `http://127.0.0.1:8000/en/` para inglês.

Para validar em um diretório temporário separado do snapshot versionado em `site/`:

```sh
portfolio_build_dir="$(mktemp -d)"
poetry run mkdocs build --strict --site-dir "$portfolio_build_dir"
```
