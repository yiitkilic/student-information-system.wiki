# Installation Guide

These steps target Ubuntu 22.04 or newer. Windows users can use Ubuntu under WSL 2 with Docker Desktop WSL integration enabled.

## Base dependencies

```bash
sudo apt update
sudo apt install -y build-essential ca-certificates cmake git libpq-dev pkg-config postgresql-client shellcheck
```

## Clone the repository

```bash
git clone https://github.com/yiitkilic/student-information-system.git
cd student-information-system
```

## Install the pinned database client library

```bash
./scripts/install-libpqxx.sh
pkg-config --modversion libpqxx
```

The expected version is `7.10.7`.

## Docker and environment

Install/start Docker or Docker Desktop, verify it with `docker run --rm hello-world`, then create the local environment file:

```bash
cp .env.example .env
```

Set a strong `POSTGRES_PASSWORD` in `.env`. Do not commit this file.

## Start the system

```bash
./scripts/start.sh
./sis --help
```

For unit, integration, ShellCheck, and Docker smoke-test commands, see [Testing and CI](Testing-and-CI) and the repository's `INSTALL.md`.
