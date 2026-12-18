# Database and Transactions

## PostgreSQL

Student records are stored in PostgreSQL. The C++ application connects through libpqxx 7.10.7. The database service runs in a separate Docker container and is reachable from the application over the private project network.

## Student data

A student record contains:

- `id`: positive integer identifier.
- `name`: first name.
- `surname`: last name.
- `department`: department or program name.
- `email`: contact email address.

The database enforces uniqueness for the student identifier and email address, and a check constraint rejects non-positive IDs.

## Safe database operations

The database layer uses parameterized SQL rather than concatenating user input into SQL statements. Write operations use transactions: successful changes are committed, while failed operations are rolled back. Duplicate identifiers/emails and attempts to update a record with an email already used by another student are handled without leaving partial changes.

## Integration tests

The integration suite runs against a disposable PostgreSQL database configured with `TEST_DATABASE_URL`. Do not point integration tests at a database containing records that must be preserved.
