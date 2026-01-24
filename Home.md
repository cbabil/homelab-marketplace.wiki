# Homelab Marketplace

Custom Docker app definitions for Homelab infrastructure.

> **Note:** This marketplace contains only custom apps not available in the [CasaOS App Store](https://github.com/IceWhaleTech/CasaOS-AppStore). For common self-hosted applications, use CasaOS directly.

## Quick Links

- [App Categories](App-Categories) - Browse all apps
- [App Definition](App-Definition) - YAML format reference
- [Repository Structure](Repository-Structure) - How the repo is organized
- [Contributing Guide](https://github.com/cbabil/homelab-marketplace/blob/master/CONTRIBUTING.md)

## Apps

| App | Category | Description |
|-----|----------|-------------|
| [Homelab Agent](Homelab-Agent) | Utility | Agent for remote server management and monitoring |

## Getting Started

### Install an app

```bash
homelab install homelab-agent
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
