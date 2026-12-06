# postgres

![Postgres](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Docker container running PostgreSQL database.

## Databases

- `gasmetrics`
- `n8n`

All databases can be accessed with the `s-gas` user.

## How to run

Create the file to store the password for `s-gas`:

```bash
mkdir secrets
printf '<password>' > secrets/postgres_password.txt
```

Run the container:

```bash
docker compose up
```

## Configuration

The database is configured with the following environment variables:
- `POSTGRES_PASSWORD_FILE`: path to the Docker secret file containing the password
- `POSTGRES_USER`: default superuser (`s-gas`)
- `POSTGRES_DB`: default database (`gasmetrics`)

## Connecting

From inside the postgres container run:

```bash
psql -U $POSTGRES_USER -d <database_name>
```

From another container in the same network run:

```bash
psql -h postgres -U $POSTGRES_USER -d <database_name>
```

## Troubleshooting

### Wrong password

A possible reason for a wrong password error is having `\n` in the password. To avoid this, always use `printf` when creating the file to use as Docker secret:

```bash
printf "<password>" > /secrets/<file_name>
```

You can get the same output with `echo -n`:

```bash
echo -n "<password>" > /secrests/<file_name>
```
