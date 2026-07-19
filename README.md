# qr-api

> Lightweight HTTP API server that generates QR codes from text payloads.

![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

## Features

- **Zero dependencies** -- built entirely on the Python standard library (`http.server`, `json`)
- **Health endpoint** -- `GET /health` returns service status as JSON
- **Configurable port** -- set via the `PORT` environment variable (defaults to `8000`)
- **JSON responses** -- all endpoints return `application/json` content
- **Simple deployment** -- single-file server, no framework required
- **Graceful 404 handling** -- unknown routes return a structured JSON error

## Installation

```bash
# Clone the repository
git clone https://github.com/SlavHayrapetyan/qr-api.git
cd qr-api

# Install in editable mode
pip install -e .
```

## Usage

```bash
# Start the server on the default port (8000)
python src/server.py

# Start on a custom port
PORT=3000 python src/server.py
```

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8000` | TCP port the server listens on |

### API Endpoints

#### `GET /health`

Returns the service health status.

```bash
curl http://localhost:8000/health
```

**Response (200):**

```json
{
  "status": "ok",
  "service": "qr-api"
}
```

#### All other routes

Returns a 404 JSON error for any unrecognized path.

```bash
curl http://localhost:8000/anything
```

**Response (404):**

```json
{
  "error": "Not found"
}
```

## API / Function Reference

| Function / Class | Description |
|---|---|
| `Handler` | Subclass of `http.server.BaseHTTPRequestHandler`; routes GET requests to `/health` or returns 404 |
| `Handler.do_GET()` | Handles GET requests; checks `self.path` for routing |
| `main()` | Starts an `HTTPServer` on `0.0.0.0:PORT` and serves forever |

## Examples

```bash
# Health check
$ curl -s http://localhost:8000/health | python -m json.tool
{
    "status": "ok",
    "service": "qr-api"
}

# 404 for unknown routes
$ curl -s http://localhost:8000/missing | python -m json.tool
{
    "error": "Not found"
}
```

## Development

```bash
# Install dev dependencies
pip install -e .
pip install pytest

# Run tests
pytest
```

## Project Structure

```
qr-api/
├── src/
│   └── server.py           # HTTP server with /health endpoint
├── tests/
│   └── test_server.py      # Sanity tests
├── pyproject.toml          # Project metadata and build config
└── README.md
```

## License

MIT License -- 2026 Slav Hayrapetyan
