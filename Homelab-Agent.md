# Homelab Agent

Agent for remote server management, monitoring, and deployment orchestration.

## Overview

The Homelab Agent runs on remote servers to enable:
- Remote server management from the Homelab dashboard
- System monitoring and metrics collection
- Docker container orchestration
- Secure communication with the Homelab backend

## Installation

```bash
homelab install homelab-agent
```

Or via the Homelab dashboard: **Servers > Select Server > Install Agent**

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `HOMELAB_SERVER_URL` | Yes | URL of the Homelab backend server |
| `AGENT_REGISTRATION_CODE` | Yes | Registration code from Homelab server |
| `TZ` | No | Timezone (default: UTC) |

## Requirements

- Docker installed on target server
- Network connectivity to Homelab backend
- Minimal resources: 32MB RAM, 0.1 CPU, 50MB storage

## Ports

| Port | Protocol | Description |
|------|----------|-------------|
| 8080 | TCP | Agent API (placeholder) |

## Volumes

| Container Path | Host Path | Description |
|----------------|-----------|-------------|
| `/data` | `./data` | Agent data and configuration |

## Links

- [Source Code](https://github.com/cbabil/homelab-marketplace/tree/main/apps/utility/homelab-agent)
- [Report Issue](https://github.com/cbabil/homelab-marketplace/issues)

---

[Back to App Categories](App-Categories) · [Back to Home](Home)
