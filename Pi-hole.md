# Pi-hole

Network-wide ad blocking via your own DNS server.

## Overview

Pi-hole is a DNS sinkhole that blocks ads and trackers at the network level. Once configured, all devices on your network automatically benefit from ad blocking without needing individual browser extensions.

## Quick Start

```yaml
version: "3"
services:
  pihole:
    image: pihole/pihole:2024.07.0
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8080:80/tcp"
    volumes:
      - ./etc-pihole:/etc/pihole
      - ./etc-dnsmasq.d:/etc/dnsmasq.d
    environment:
      TZ: UTC
      WEBPASSWORD: your-secure-password
    restart: unless-stopped
```

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `TZ` | No | Timezone (e.g., `America/New_York`) |
| `WEBPASSWORD` | Yes | Admin password for web interface |

## Common Use Cases

1. **Whole-home ad blocking** - Point your router's DNS to Pi-hole
2. **Privacy protection** - Block tracking domains
3. **Parental controls** - Block inappropriate domains via blocklists

## Troubleshooting

### Port 53 already in use
On Linux, disable systemd-resolved:
```bash
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

### Web UI not accessible
Ensure port 8080 is not used by another service. Check with:
```bash
sudo lsof -i :8080
```

---

**Resources:**
- [Official Documentation](https://docs.pi-hole.net/)
- [GitHub Repository](https://github.com/pi-hole/pi-hole)

[Back to Categories](App-Categories) | [Back to Home](Home)
