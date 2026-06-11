# Test Demo: 1Pass `.env` Masking

1. Modify .env environment and vault names
2. Execute with `op run` wrap:

```sh
pnpm install
op run --env-file=.env -- pnpm nx run test:echo
```
