
# smd-app (feature branch)
# smd-app

## Run with Docker

1. Copy the settings file and choose a password for the database:

       cp .env.example .env      # then edit .env

2. Start everything:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000
   (documentation at http://localhost:8000/docs).
4. Load the CSV file into the database (replace `<password>` with the one in `.env`):

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

The data is kept in the volume `pgdata`, so it survives `docker compose down`
and `docker compose up`. `docker compose down -v` deletes it.