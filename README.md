# Docker Basics

A beginner-friendly Node.js and Express API running in Docker. The app
demonstrates containerizing a JavaScript service with a Dockerfile and Docker
Compose.

## Features

- Express API with a JSON health/message endpoint
- Node.js 20 Alpine Docker image
- Docker Compose development configuration
- Hot reload through `node --watch`

## Project Structure

```text
Docker-basics/
|-- readme.md
`-- Docker/
    |-- Dockerfile
    |-- docker-compose.yml
    |-- package.json
    |-- package-lock.json
    `-- server.js
```

## Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose
- Node.js 20 or newer (for running without Docker)

## Run with Docker Compose

Create an environment file in `Docker/`:

```env
PORT=8000
```

The Compose file currently uses `env_file: .env`, so Docker Compose requires
this file to exist.

Then start the service:

```bash
cd Docker
docker compose up --build
```

Open <http://localhost:8000>.

Stop the containers:

```bash
docker compose down
```

## Run with Docker

Build the image from the project directory:

```bash
cd Docker
docker build -t docker-basics .
docker run --rm -p 8000:8000 --env-file .env docker-basics
```

## Run Locally

```bash
cd Docker
npm install
npm run dev
```

The `dev` script watches `server.js` and restarts when it changes.

## API

### `GET /`

Returns the status of the running API.

Example response:

```json
{
  "success": true,
  "message": "Hello! Your Express backend is running inside a Docker container."
}
```
