# PostgreSQL

A standalone PostgreSQL database server.

- **Upstream project**:
  [PostgreSQL Docker image](https://github.com/docker-library/postgres)
- **Documentation**:
  [PostgreSQL on homelab-alpha.nl](https://homelab-alpha.nl/docker/compose-info/postgresql/)

## Quick Start

> [!NOTE]
>
> Requires Docker Compose 2.24.0 or later.

1. Copy `config/postgresql.conf` to `/docker/postgresql/config/postgresql.conf`.
   Docker creates the other directories under `/docker/postgresql/` on the first
   start.

2. Change the values in `.env` (Docker Compose CLI) or `stack.env` (Portainer),
   at least the passwords.

3. Start the stack:

   ```bash
   docker compose up -d
   ```

## Connection

PostgreSQL has no web interface. The port is published on the host only
(`127.0.0.1`), so connect from the host itself:

```bash
psql --host 127.0.0.1 --port 5432 --username admin
```

## Upgrading to a New Major Version

PostgreSQL cannot read the data of another major version. The Compose file
therefore has the major version in the data path
(`/docker/postgresql/19/production/db`), so a new version starts with an empty
database and the old data stays where it is.

Move the databases with a dump:

1. Make a dump while the old version still runs:

   ```bash
   docker exec postgresql_db pg_dumpall --username admin > postgresql_dump.sql
   ```

2. Stop the stack, and use the Compose file with the new version:

   ```bash
   docker compose down
   docker compose up -d
   ```

3. Restore the dump when the container is healthy:

   ```bash
   docker exec -i postgresql_db psql --username admin --dbname postgres < postgresql_dump.sql
   ```

   The error `role "admin" already exists` is expected.

> [!IMPORTANT]
>
> Check the restored databases before you remove the folder of the old version
> or the dump. The dump holds all data and the password hashes, so keep it
> private.

If the new version already runs with an empty database, set the image back to
the old version and the data path to the old folder, and start with step 1.

> [!NOTE]
>
> Earlier versions of this Compose file used the image of PostgreSQL 19 with the
> data path of version 18. When you started PostgreSQL 19 for the first time
> with that file, its data is in `/docker/postgresql/18/production/db/19`. Move
> it before you start the stack with the new path:
>
> ```bash
> docker compose down
> sudo mkdir -p /docker/postgresql/19/production/db
> sudo mv /docker/postgresql/18/production/db/19 /docker/postgresql/19/production/db/
> ```

## Default Login Credentials

**Username**: The value of `POSTGRES_SUPERUSER_NAME` (default `admin`).

**Password**: The value of `POSTGRES_SUPERUSER_PASSWORD` in the `.env` or
`stack.env` file.
