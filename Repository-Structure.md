# Repository Structure

## Directory Layout

```
homelab-marketplace/
├── apps/                      # App definitions
│   └── utility/               # Custom utility apps
│       └── homelab-agent/
├── schemas/                   # Validation schemas
│   └── app.schema.json
├── scripts/                   # Helper scripts
│   ├── create-app.sh         # Create new app scaffold
│   └── validate-app.sh       # Validate single app
├── .github/
│   └── workflows/            # CI/CD pipelines
├── manifest.json             # App registry
├── renovate.json             # Auto-update config
├── CONTRIBUTING.md           # Contribution guide
├── SECURITY.md               # Security policy
└── README.md
```

## About This Marketplace

This marketplace contains **only custom apps** not available in the [CasaOS App Store](https://github.com/IceWhaleTech/CasaOS-AppStore). For common self-hosted applications (Jellyfin, Nextcloud, Pi-hole, Portainer, Grafana, etc.), use CasaOS directly.

## App Directory

Each app lives in `apps/<category>/<app-id>/`:

```
apps/utility/homelab-agent/
└── app.yaml                   # App definition
```

The `app.yaml` filename and parent directory name must match the `id` field.

## Categories

| Category | Description |
|----------|-------------|
| `utility` | Custom management and infrastructure tools |

Additional categories can be added as needed for new custom apps.

## Key Files

| File | Purpose |
|------|---------|
| `manifest.json` | Registry of all apps (auto-generated) |
| `schemas/app.schema.json` | JSON Schema for validation |
| `renovate.json` | Automated Docker image updates |
| `CODEOWNERS` | Required reviewers for PRs |

## Adding an App

```bash
./scripts/create-app.sh <category> <app-id>
```

See [App Definition](App-Definition) for the YAML format.
