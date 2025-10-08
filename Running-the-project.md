1. In root project, copy `.env.local.exemple`
```sh
cp .env.local.exemple .env.local
```

2. Change `.env.local` content (`DATABASE_PASSWORD` & `GRAFANA_ADMIN_PASSWORD`)
```dotenv
POSTGRES_USER=postgres
POSTGRES_PASSWORD= # ...
POSTGRES_DB=postgres

# ...

GRAFANA_ADMIN_PASSWORD= # ...
```

3. Execute with Docker
```sh
docker compose up --build -d
```
Wait that all containers started

4. Access application
- Frontend is accessible on http://localhost:5173
- Backend (Swagger UI) is accessible on http://localhost:8000