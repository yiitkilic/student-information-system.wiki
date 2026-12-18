# Student Information System

This Wiki documents the Student Information System (SIS), an individual System Programming project implemented in C++17 with PostgreSQL and Docker.

## Quick links

- [Project Overview](Project-Overview)
- [System Architecture](System-Architecture)
- [Installation Guide](Installation-Guide)
- [Configuration](Configuration)
- [CLI User Manual](CLI-User-Manual)
- [Database and Transactions](Database-and-Transactions)
- [Docker Lifecycle](Docker-Lifecycle)
- [Testing and CI](Testing-and-CI)
- [Release and Demo](Release-and-Demo)

## Main capabilities

The command-line application supports adding, listing, updating, and deleting student records. PostgreSQL stores the data, and libpqxx 7.10.7 is used as the C++ database client. The application and database run in separate Docker containers connected through a private Docker network. A named volume keeps database data when containers are stopped and recreated.

The project uses Bash scripts for container lifecycle management. Docker Compose is not used.

## Repository

Source code, installation instructions, the manual, tests, and CI workflows are maintained in the [GitHub repository](https://github.com/yiitkilic/student-information-system).
