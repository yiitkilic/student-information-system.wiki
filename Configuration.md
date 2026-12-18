# Configuration

The project reads local configuration from `.env`. Start by copying the template:

```bash
cp .env.example .env
```

## Environment variables

- `POSTGRES_DB`: PostgreSQL database name.
- `POSTGRES_USER`: PostgreSQL user.
- `POSTGRES_PASSWORD`: local database password; replace the example value with a strong password.
- `APP_IMAGE`: local application image name.
- `DOCKERHUB_IMAGE`: Docker Hub repository used by the publishing script.
- `DOCKERHUB_TAG`: version tag used for publishing (the project release uses `v1.0`).
- `DB_CONTAINER`, `APP_CONTAINER`: container names.
- `DOCKER_NETWORK`: private Docker network name.
- `DOCKER_VOLUME`: persistent PostgreSQL volume name.

The scripts also support defaults for container, network, volume, and image names. A local `.env` file must never be committed. `.env.example` contains placeholders only.

## Docker Hub credentials

The automated publishing workflow uses GitHub Actions secrets named `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. Credentials must not be placed in source files or committed to Git.
