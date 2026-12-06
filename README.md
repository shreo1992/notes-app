![CI](https://github.com/shreo1992/notes-app/actions/workflows/ci.yml/badge.svg)


# Containerized Notes API
Flask notes API backed by Redis, containerized with Docker and Docker Compose.

## Architecture
- web: Flask app on port 5000, endpoints /health and /notes
- redis: Redis 7, reached over the Docker Compose network by service name

## Run
docker compose up --build

## Test
curl localhost:5000/health
curl -X POST localhost:5000/notes -H "Content-Type: application/json" -d '{"text":"first note"}'
curl localhost:5000/notes
