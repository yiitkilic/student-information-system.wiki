# Testing and Continuous Integration

The project has three CTest executables:

- `sis_unit_tests`: 12 input-validation checks.
- `sis_cli_parser_tests`: 15 command-line parser checks.
- `sis_integration_tests`: 21 PostgreSQL integration checks.

This is 48 assertions across validation, parsing, database constraints, CRUD behavior, duplicate handling, and transaction rollback.

## Local build and unit tests

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

## PostgreSQL integration tests

Configure with `-DSIS_ENABLE_INTEGRATION_TESTS=ON` and set `TEST_DATABASE_URL` to a disposable PostgreSQL database, as shown in `INSTALL.md`.

## Shell checks and Docker smoke tests

```bash
shellcheck scripts/*.sh tests/*.sh sis
bash tests/docker_smoke.sh
```

The Docker smoke test checks repeatable startup, container/network/volume setup, CLI help, invalid input, CRUD, duplicate handling, persistence after stop/start, and volume removal after reset.

## GitHub Actions

The CI workflow installs the pinned libpqxx version, configures and builds the project, runs CTest and ShellCheck, runs the Docker lifecycle smoke test, and creates the Blackboard ZIP artifact. The latest recorded main-branch CI run is #115, which completed successfully for commit `5424e0b19b69d589d8615f20b17104efae54b343` on 18 December 2026.
