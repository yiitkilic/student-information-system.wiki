# Docker Lifecycle

The project uses two containers: the C++ application and PostgreSQL. They communicate over a private user-defined bridge network. PostgreSQL data is stored in a named volume mounted at `/var/lib/postgresql`.

## Start

```bash
./scripts/start.sh
```

The script creates missing Docker resources, starts PostgreSQL, waits for readiness with `pg_isready`, builds the application image, and starts the application container. Re-running the script is supported.

## Status

```bash
./scripts/status.sh
```

This reports the application/database containers and the project network and volume.

## Stop and preserve data

```bash
./scripts/stop.sh
```

This removes the application and database containers and the private network. The named database volume is preserved, so records remain available after the next startup.

## Reset and delete data

```bash
./scripts/reset.sh
```

**Warning:** reset removes the containers, network, and named database volume. All stored student records are permanently deleted.

Docker Compose is not used in this project.
