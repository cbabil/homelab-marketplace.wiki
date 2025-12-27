# n8n

Workflow automation tool for connecting apps and automating tasks.

## Overview

n8n is a free and open-source workflow automation tool. It allows you to connect various services and automate tasks using a visual node-based editor. Similar to Zapier or Make, but self-hosted.

## Quick Start

```yaml
version: "3"
services:
  n8n:
    image: n8nio/n8n:1.70.3
    ports:
      - "5678:5678"
    volumes:
      - ./data:/home/node/.n8n
    environment:
      TZ: UTC
      N8N_SECURE_COOKIE: "false"
    restart: unless-stopped
```

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `TZ` | No | Timezone (e.g., `America/New_York`) |
| `N8N_SECURE_COOKIE` | No | Set to `true` when using HTTPS |
| `WEBHOOK_URL` | No | Public URL for receiving webhooks |

## Common Use Cases

1. **Home automation** - Trigger actions based on events from Home Assistant, MQTT, etc.
2. **Notifications** - Send alerts to Slack, Discord, or email based on conditions
3. **Data sync** - Keep databases, spreadsheets, and services in sync

## Troubleshooting

### Webhooks not working
Ensure `WEBHOOK_URL` is set to your public URL. For local testing, use a tunnel like ngrok.

### Data persistence issues
Verify the `./data` volume is mounted correctly and has proper permissions:
```bash
sudo chown -R 1000:1000 ./data
```

---

**Resources:**
- [Official Documentation](https://docs.n8n.io/)
- [GitHub Repository](https://github.com/n8n-io/n8n)

[Back to Categories](App-Categories) | [Back to Home](Home)
