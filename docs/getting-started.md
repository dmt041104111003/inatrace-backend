# Getting started

Running the INATrace backend on a development machine. Configuration is covered separately in [Configuration](configuration.md).

## Requirements
* Java `25`
* Maven `3.8.5`
* Docker with Compose, or a dedicated PostgreSQL 18 database with UTF-8 encoding

## Optional
* Mailpit, to catch the e-mails the backend sends (the compose file below starts it)

## How to run
1. Clone the repository

2. Import as maven project to your preferred IDE

3. Prepare environment
   1. [Create database](#create-database)
   2. (*OPTIONAL*) [Email testing](#email-testing)
   3. [Spring configuration](configuration.md)

4. Run `INATraceBackendApplication.java`

### Create database

`compose-dev.yaml` in the project root starts the development infrastructure, PostgreSQL and
[Mailpit](#email-testing):

```
docker compose -f compose-dev.yaml up -d
```

PostgreSQL listens on `localhost:5432`, with database, user and password `inatrace` for local development only. Set `POSTGRES_USER=inatrace`, `POSTGRES_PASSWORD=inatrace` and `POSTGRES_SSLMODE=disable` **only for this local Compose database**. For a new, disposable local database set `INATRACE_DDL_MODE=update` explicitly. Tables
are created by Hibernate on application startup. Flyway is disabled in the supplied
template; countries, facility types, measurement units and other reference data must
be provisioned separately from a prepared PostgreSQL database before using the app.
Hibernate does not replace seed data or upgrade migrations. The data is kept
in a Docker volume between restarts:

```
docker compose -f compose-dev.yaml down       # stop, keeping the data
docker compose -f compose-dev.yaml down -v    # stop and erase the data
```

### Email testing

[Mailpit](https://mailpit.axllent.org/) is an email testing tool for developers. It runs
an SMTP server on port `1025` which intercepts messages and displays them in a GUI. The
same `compose-dev.yaml` starts it.

The GUI is available at [`localhost:8025`](http://localhost:8025). Point the
[SMTP settings](configuration.md#smtp) at `localhost:1025` and set
`INATrace.mail.sendingEnabled = true`; any username and password are accepted.
