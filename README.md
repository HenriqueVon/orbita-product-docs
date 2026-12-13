# orbita-product-docs

Product documentation for Órbita.

## Git hooks

Versioned hooks in `.githooks/` block direct commits to `main` and `develop`, and pushes that update or delete them. This repository has no `npm install`, so enable them once per clone:

```bash
git config core.hooksPath .githooks
```

They are a local guard rail: `--no-verify` skips them. Branch protection on the remote is the real barrier.
