# Release and Demo

## Published application image

The public Docker Hub image is `yiitkilic/sis-project-app`. Both `v1.0` and `latest` tags were published and checked by the release automation.

```bash
docker pull yiitkilic/sis-project-app:v1.0
docker pull yiitkilic/sis-project-app:latest
```

The repository also contains a GitHub `v1.0` release. Publishing credentials are stored as GitHub Actions secrets and are not part of the repository.

## Live demo outline

1. Explain the C++ CLI, PostgreSQL, two-container design, private network, named volume, and Bash orchestration.
2. Run `./scripts/start.sh` twice and show `./scripts/status.sh`.
3. Run `./sis --help`.
4. Demonstrate add, list, update, and delete with a disposable student record.
5. Show invalid input and duplicate handling.
6. Demonstrate that `stop.sh` followed by `start.sh` preserves a record.
7. Explain the 48 CTest assertions, ShellCheck, and GitHub Actions.

A timed walkthrough and expected Q&A are in `docs/DEMO_SCRIPT.md`.

## Verified and remaining work

The repository records successful main CI, Docker Hub publication, the public `v1.0` release, and a local WSL/Docker lifecycle smoke test on 18 December 2026. The remaining account-owner check, actual Wiki/Projects activity, and Blackboard upload must be completed separately and must not be marked complete until performed.

The corrected course schedule lists 18 December 2026 for Blackboard submission and 22–29 December 2026 for presentations.
