# Portainer

Lightweight container management UI for Docker and Kubernetes.

## Overview

Portainer CE (Community Edition) provides a web-based UI for managing Docker containers, images, networks, and volumes. It simplifies container management without needing to use the command line.

## Quick Start

```yaml
version: "3"
services:
  portainer:
    image: portainer/portainer-ce:2.21.4
    ports:
      - "9443:9443"
      - "8000:8000"
    volumes:
      - ./data:/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: unless-stopped
```

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `TZ` | No | Timezone (e.g., `America/New_York`) |

### Required Volumes

| Path | Description |
|------|-------------|
| `/var/run/docker.sock` | Docker socket for container management (read-only) |
| `/data` | Portainer settings and data |

## Common Use Cases

1. **Container management** - Start, stop, restart containers via web UI
2. **Log viewing** - View container logs without SSH access
3. **Stack deployment** - Deploy docker-compose stacks from the UI

## Troubleshooting

### Cannot connect to Docker
Ensure the Docker socket is mounted and readable:
```bash
ls -la /var/run/docker.sock
```

### HTTPS certificate warning
Portainer uses a self-signed certificate by default. You can add a custom certificate or use a reverse proxy with Let's Encrypt.

---

**Resources:**
- [Official Documentation](https://docs.portainer.io/)
- [GitHub Repository](https://github.com/portainer/portainer)

[Back to Categories](App-Categories) | [Back to Home](Home)
