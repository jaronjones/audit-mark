# Audit Mark

Password-protected multi-library Markdown publisher.

## Features

- FastAPI app with async routes
- Pydantic manifest models
- Pre-generated HTML from Markdown
- Multiple document libraries (`content/<library>/**/*.md`)
- Per-page table of contents with heading links
- Global library dropdown in the UI
- Tailwind CSS + DaisyUI styling
- Docker-first deployment

## Quick Start

### 1) Install Python deps

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Build CSS

```bash
npm install
npm run build:css
```

### 3) Configure env vars

```bash
export APP_PASSWORD='changeme'
export APP_SECRET_KEY='replace-with-random-secret'
export CONTENT_DIR='content'
export SITE_DIR='site'
```

### 4) Build docs

```bash
python -m app build
```

### 5) Run app

```bash
python -m app serve
```

Open `http://localhost:8000`.

## Content Structure

```text
content/
  library-one/
    getting-started.md
  library-two/
    policy.md
```

Each top-level directory under `content/` is treated as a document library.

## Routes

- `GET /login`
- `POST /login`
- `POST /logout`
- `GET /`
- `GET /libraries`
- `GET /docs/{library_slug}/{doc_slug}`
- `GET /healthz`

## Docker

```bash
docker build -t audit-mark:latest .
docker run --rm -p 8000:8000 \
  -e APP_PASSWORD='changeme' \
  -e APP_SECRET_KEY='replace-with-random-secret' \
  audit-mark:latest
```

## Makefile shortcuts

- `make css`
- `make build`
- `make serve`
- `make test`
- `make docker-build`
- `make docker-run`
