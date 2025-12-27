# Repository Structure

## Directory Layout

```
homelab-marketplace/
├── apps/                      # App definitions
│   ├── automation/
│   ├── media/
│   ├── monitoring/
│   ├── networking/
│   ├── security/
│   ├── storage/
│   └── utility/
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

## App Directory

Each app lives in `apps/<category>/<app-id>/`:

```
apps/media/jellyfin/
└── app.yaml                   # App definition
```

The `app.yaml` filename and parent directory name must match the `id` field.

## Categories

| Category | Description |
|----------|-------------|
| `automation` | Workflow and task automation |
| `media` | Streaming and media servers |
| `monitoring` | Metrics, logs, and alerting |
| `networking` | DNS, proxies, VPNs |
| `security` | Authentication and access control |
| `storage` | File storage and sync |
| `utility` | Dashboards and management tools |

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
