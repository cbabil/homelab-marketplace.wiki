# Homelab Marketplace

Curated Docker app definitions for self-hosted infrastructure.

## Quick Links

- [App Categories](App-Categories) - Browse all apps
- [App Definition](App-Definition) - YAML format reference
- [Repository Structure](Repository-Structure) - How the repo is organized
- [Contributing Guide](https://github.com/cbabil/homelab-marketplace/blob/master/CONTRIBUTING.md)

## Featured Apps

| App | Category | Description |
|-----|----------|-------------|
| [Pi-hole](Pi-hole) | Networking | Network-wide ad blocking |
| [Grafana](https://github.com/cbabil/homelab-marketplace/tree/master/apps/monitoring/grafana) | Monitoring | Metrics visualization |
| [Portainer](Portainer) | Utility | Docker management UI |
| [n8n](n8n) | Automation | Workflow automation |

## Getting Started

### Install an app

```bash
homelab install pihole
```

### Add a new app

```bash
./scripts/create-app.sh <category> <app-id>
```

See [App Definition](App-Definition) for the YAML format.

## Resources

- [GitHub Repository](https://github.com/cbabil/homelab-marketplace)
- [Security Policy](https://github.com/cbabil/homelab-marketplace/blob/master/SECURITY.md)
- [Releases](https://github.com/cbabil/homelab-marketplace/releases)
