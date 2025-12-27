# App Definition Format

Each app is defined in an `app.yaml` file following this schema.

## Required Fields

```yaml
id: app-name                    # Unique ID (lowercase, hyphens allowed)
name: App Name                  # Display name
description: Brief description  # 20-200 chars, starts with capital, ends with . or !
version: "1.0.0"               # Semantic version
category: media                 # See categories below
tags:                          # 1-10 tags for filtering
  - streaming
  - entertainment
icon: https://...              # HTTPS URL to icon
repository: https://github...  # Source code URL
documentation: https://...     # Official docs URL

docker:
  image: org/image:tag         # Pinned version (no :latest)

requirements:
  memory: "512MB"              # 128MB-64GB
  cpu: "0.5"                   # 0.1-16 cores
  storage: "1GB"               # 1MB-9TB
```

## Docker Configuration

```yaml
docker:
  image: organization/image:1.0.0

  ports:
    - container: 8080
      host: 8080
      protocol: tcp           # tcp or udp
      description: Web UI

  volumes:
    - container: /config
      host: ./config          # Relative, absolute, or ${VAR}
      mode: rw                # rw or ro
      description: Configuration

  environment:
    - name: TZ
      value: UTC
      required: false
      description: Timezone

  networks:
    - proxy

  restart: unless-stopped     # no, always, on-failure, unless-stopped
```

## Optional Fields

```yaml
featured: true                 # Show on homepage
deprecated: false              # Mark as deprecated

maintainers:                   # GitHub usernames
  - "@username"

healthcheck:
  endpoint: /health
  port: 8080
  protocol: http              # http, https, tcp
  interval: 30
  timeout: 10
  retries: 3

screenshots:
  - url: https://.../screenshot.png
    alt: Dashboard view

requirements:
  arch:                       # Supported architectures
    - amd64
    - arm64
```

## Categories

`automation` `media` `monitoring` `networking` `security` `storage` `utility`

## Validation

Apps are validated against a [JSON Schema](https://github.com/cbabil/homelab-marketplace/blob/master/schemas/app.schema.json). Run locally:

```bash
./scripts/validate-app.sh <app-id>
```

## Example

See [Jellyfin](https://github.com/cbabil/homelab-marketplace/blob/master/apps/media/jellyfin/app.yaml) for a complete example.
