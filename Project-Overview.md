# Project Overview

## Goal

The goal of this project is to build a small Student Information System that demonstrates C++ programming, relational database access, containerization, automation scripts, testing, and continuous integration.

## Functional scope

- Add a student with an ID, name, surname, department, and email.
- List stored students.
- Update one or more fields of an existing student.
- Delete a student by ID.
- Reject invalid input and duplicate identifiers or email addresses.

## Technology

- C++17
- PostgreSQL 18
- libpqxx 7.10.7
- CMake
- Docker and Bash
- GitHub Actions and CTest

## Main design choices

The application uses parameterized SQL and transaction-managed writes. The database runs in its own container and stores its files in a named Docker volume. A private user-defined bridge network connects the application and database containers. Docker Compose is intentionally not used because it is prohibited by the project requirements.

## Repository layout

`include/` contains public headers, `src/` contains the C++ implementation, `tests/` contains unit/integration/smoke tests, `scripts/` contains lifecycle and helper scripts, and `.github/workflows/` contains CI and release automation.
