# CI commune LUCTY

Deux workflows réutilisables sont disponibles pour tous les dépôts de l'organisation.
Un dépôt n'a besoin que de quelques lignes pour les utiliser.

## Projet Node / TypeScript

Crée `.github/workflows/ci.yml` dans ton dépôt :

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  ci:
    uses: Lucty-Hosting/.github/.github/workflows/ci-node.yml@main
    with:
      run-build: true        # optionnel
      # package-manager: pnpm  # npm (défaut) | yarn | pnpm
      # working-directory: apps/web
```

Il installe les dépendances, puis lance `lint`, `test` et (si demandé) `build`.
Un script absent du `package.json` est simplement ignoré.

## Projet Python

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  ci:
    uses: Lucty-Hosting/.github/.github/workflows/ci-python.yml@main
    with:
      run-lint: false        # mets false tant que `ruff check .` échoue
      # extra-install: pip install -e ".[dev]"   # dépendances de test supplémentaires
```

Il installe `requirements.txt`, lance `ruff` puis `pytest` (aucun test trouvé = pas d'erreur).

## Bon à savoir
- Ces workflows sont appelés avec `@main` : une amélioration ici profite à tous les dépôts.
- Pour figer une version, utilise un tag (`@v1`) une fois la CI stabilisée.
- Pas de secret dans ces fichiers : le dépôt est **public**.
