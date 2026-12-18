# CLI User Manual

The `./sis` wrapper executes the Student Information System CLI inside the running application container. Start the containers first with `./scripts/start.sh`.

## Help

```bash
./sis --help
```

## Add

```bash
./sis add --id 1001 --name Ali --surname Yilmaz --dept CSE --email ali@example.edu
```

## List

```bash
./sis list
```

## Update

At least one field besides the ID must be provided:

```bash
./sis update --id 1001 --email ali.yilmaz@example.edu
```

## Delete

```bash
./sis delete --id 1001
```

## Validation

Student IDs must be positive integers. Required text fields cannot be empty, and email addresses are validated. Duplicate IDs and email addresses are rejected. Missing options, duplicate command-line options, and malformed values produce error messages.

Use disposable test IDs and do not insert personal student data into a demo environment.
