# lab8-cicd

A small tasks API built to practise CI/CD: Node and Express in front of PostgreSQL, containerised with Docker, with a GitHub Actions pipeline.

## What it does

`app.js` serves two endpoints on port 3000:

| Endpoint | Behaviour |
| --- | --- |
| `GET /tasks` | Returns every task, ordered by id |
| `POST /tasks` | Inserts a task from `{ name, status }` and returns the new row |

It connects through a `pg` pool using `DATABASE_URL`.

## Running it

```bash
docker compose up --build
```

Compose brings up two services:

- `app`: built from the `dockerfile` (node:18-alpine), port 3000, waiting for the database to report healthy
- `db`: `postgres:15-alpine` with user `taskuser`, password `taskpass`, database `taskdb`, a healthcheck, and `pgdata` for storage

`init.sql` creates the `tasks` table and seeds it with seven rows, and is mounted into the database's init directory so it runs on first start.

## The pipeline

`.github/workflows` holds the Actions workflow, last touched to deploy with Docker Compose.

## Note

`node_modules/` is committed to the repository, so the install step is already present; `package.json` (`Cloud Queens lab8 CICD`) pins `express` and `pg`.

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
