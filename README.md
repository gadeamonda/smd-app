# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

The API, a PostgreSQL database and the web page, in containers:

1. Copy `.env.example` to `.env` and choose a password for the database:

       cp .env.example .env

2. Start everything:

       docker compose up --build

3. Load the transactions of the CSV file into PostgreSQL (with the password of `.env`):

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

4. Open the page at http://localhost:8080. The API is at http://localhost:8000/api.

The data is kept in the volume `pgdata`: it survives `docker compose down`, and `docker compose down -v` deletes it.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

gadeamonda
