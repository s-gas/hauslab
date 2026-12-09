# n8n

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Workflow automation tool.

## How to setup

The container requires 2 secrets in order to run: `postgres_password` and `n8n_encryption_key`.

The first secret (`postgres_password`) should already exist in the `postgres` directory under `postgres/secrets/postgres_password.txt`.

The second one (`n8n_encryption_key`) needs to be created. In this directory (`n8n`), run:

```bash
mkdir secrets
openssl rand -hex 32 > secrets/n8n_encryption_key.txt
```

> `n8n` will trim the newline from the encryption key.

## Port

The service listens on port `5678`.
