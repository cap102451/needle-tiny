# needle-tiny

![CI](https://img.shields.io/github/actions/workflow/status/cap102451/needle-tiny/ci.yml?branch=main&label=CI) ![Go](https://img.shields.io/badge/go-1.21+-00ADD8) ![GoDoc](https://img.shields.io/badge/godoc-reference-00ADD8) ![License](https://img.shields.io/github/license/cap102451/needle-tiny?color=blue)

needle-tiny is a Go HTTP service featuring gorilla/mux routing, an in-memory item store with sync.RWMutex, request logging and panic recovery middleware chains, and graceful shutdown on SIGINT/SIGTERM. The server exposes /api/health and /api/items endpoints. Includes Dockerfile and CI workflow.

## Features

- /api/items endpoint with thread-safe in-memory CRUD storage (sync.RWMutex)
- Multi-stage Dockerfile: golang:1.21-alpine builder, alpine:3.19 final
- HTTP server with gorilla/mux routing and standard net/http handlers
- Request logging middleware with method, path, and duration
- Panic recovery middleware with stack trace printing
- Single binary deployment -- no external runtime dependencies

## Prerequisites

- Go 1.21 or higher
- Docker (optional, for containerized deployment)

## Installation

```bash
go get https://github.com/cap102451/needle-tiny
# or build from source
git clone https://github.com/cap102451/needle-tiny.git
cd needle-tiny && go build -o bin/server cmd/server/main.go
# or run with Docker
docker build -t needle-tiny . && docker run -p 8080:8080 needle-tiny
```

## Usage

```bash
# Run the server (defaults to :8080)
go run cmd/server/main.go
# => Server starting on :8080

# Build a production binary
go build -o bin/server cmd/server/main.go

# Run with a custom port
PORT=3000 ./bin/server

# Health check
curl http://localhost:8080/api/health
# => {"status":"ok","timestamp":"2024-01-15T10:30:00Z"}

# Run tests
go test ./... -v

# Build with Docker
docker build -t needle-tiny .
docker run -p 8080:8080 needle-tiny
```

## Project Structure

```
needle-tiny/
├── cmd/server/main.go
├── internal/
│   ├── handler/handler.go
│   └── middleware/middleware.go
├── go.mod  go.sum  Dockerfile  Makefile  .env.example
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
go test ./... -v
# with coverage
go test ./... -cover -coverprofile=coverage.out
```

## FAQ

**Is this production-ready?**
Yes, needle-tiny includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, needle-tiny is licensed under the GPL-3.0. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/cap102451/needle-tiny/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/cap102451/needle-tiny/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maya kim.
