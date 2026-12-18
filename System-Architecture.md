# System Architecture

## Components

1. **CLI application:** a C++17 executable that parses commands, validates user input, and calls the database layer.
2. **Database layer:** uses libpqxx 7.10.7 to connect to PostgreSQL and execute parameterized SQL.
3. **PostgreSQL container:** stores student records and enforces database constraints.
4. **Docker network:** a private user-defined bridge network allows the application container to reach PostgreSQL by its container name.
5. **Named volume:** persists PostgreSQL data independently of the database container lifecycle.
6. **Bash scripts:** create, start, inspect, stop, reset, and publish project resources without Docker Compose.

## Data flow

The user runs `./sis <command>`. The wrapper executes the CLI inside the application container. The CLI validates arguments, opens a database connection, performs the requested operation, and commits or aborts the transaction. The result is printed in the terminal and operations are logged.

## Isolation and persistence

The application and database are separate containers. The database volume is mounted at `/var/lib/postgresql`. `stop.sh` removes containers and the private network but preserves the named volume. `reset.sh` also removes the volume and permanently deletes stored records.
