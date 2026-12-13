# orbita-product-docs

Documentação de produto do Órbita.

## Git hooks

Hooks versionados em `.githooks/` bloqueiam commits diretos em `main` e `develop`, e pushes que atualizam ou apagam essas branches. Este repositório não tem `npm install`, então ative os hooks uma vez por clone:

```bash
git config core.hooksPath .githooks
```

Eles são uma proteção local: `--no-verify` os ignora. A proteção de branch no remoto é a barreira de verdade.
