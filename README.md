# RSS Feed Mirror Reverse Proxy
## Pre-Requisites
- Docker
- Docker Compose (optional)

## Installation
Ensure the Docker daemon is running on your system, then follow these steps

### With Compose
```bash
docker compose up -d
docker compose down # to stop the container
```

### Without Compose
```bash
docker build -t rss-mirror-proxy .
docker run -d -p 8080:80 rss-mirror-proxy
docker stop <container_id> # to stop the container
```

## Usage
Once the container is running, you can access the RSS-Feed Mirror Reverse Proxy at `http://localhost:8080/`. The mirrored RSS feed in the code is accessible at http://localhost:8080/ibm/vulnerabilities