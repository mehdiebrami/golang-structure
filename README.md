# golang-structure

A pragmatic Go project scaffold with HTTP server, config, logging, Makefile, and Dockerfile.

## Project Structure

```
.
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── config/
│   │   └── config.go
│   ├── handlers/
│   │   └── health.go
│   ├── logger/
│   │   └── logger.go
│   └── server/
│       └── routes.go
├── configs/
│   └── config.yaml
├── Makefile
├── Dockerfile
└── go.mod
```

## Getting Started

- Run locally:

```
make run
```

- Build binary:

```
make build
```

- Run tests:

```
make test
```

- Build Docker image:

```
docker build -t golang-structure:local .
```

## Configuration

- File: `configs/config.yaml` (optional)
- Environment variables (override, prefixed): `APP_ENV`, `APP_HTTP_PORT`, `APP_READ_TIMEOUT`, etc.

## Health Endpoint

- `GET /healthz` returns `{ "status": "ok" }` with 200.
