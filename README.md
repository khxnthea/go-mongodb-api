# Go + MongoDB API

A small REST API starter written in Go with MongoDB persistence.

## Requirements

- Go 1.23 or later
- Docker Compose (or a MongoDB server)

## Run with Docker Compose

```powershell
docker compose up --build
```

The API listens on `http://localhost:8080`; MongoDB is available on port `27017`.

## Run locally

Start MongoDB, then run:

```powershell
$env:MONGODB_URI = "mongodb://localhost:27017"
$env:MONGODB_DATABASE = "app"
go run .
```

Environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `MONGODB_URI` | `mongodb://localhost:27017` | MongoDB connection URI |
| `MONGODB_DATABASE` | `app` | Database name |
| `HTTP_ADDR` | `:8080` | HTTP listen address |

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Check API and MongoDB availability |
| `GET` | `/api/items` | List items |
| `POST` | `/api/items` | Create an item |
| `GET` | `/api/items/{id}` | Get an item |
| `PUT` | `/api/items/{id}` | Replace an item's name and description |
| `DELETE` | `/api/items/{id}` | Delete an item |

Example create request:

```json
{
  "name": "Example",
  "description": "A sample item"
}
```

Run checks with `go test ./...` and `go vet ./...`. GitHub Actions runs both on pushes and pull requests to `main`.
