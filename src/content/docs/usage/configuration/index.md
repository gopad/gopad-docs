---
title: Configuration
description: How to configure the Gopad API server
order: 10
---

Gopad can be configured via a YAML configuration file, environment variables or
flags. The packages ship a commented example at `/etc/gopad/api.yaml`.

## Environment variables

Every key of the configuration file maps to an environment variable with the
prefix `GOPAD_API_`, nested keys are joined by underscores:

| Config key        | Environment variable        |
| ----------------- | --------------------------- |
| `server.host`     | `GOPAD_API_SERVER_HOST`     |
| `database.driver` | `GOPAD_API_DATABASE_DRIVER` |
| `upload.path`     | `GOPAD_API_UPLOAD_PATH`     |
| `token.secret`    | `GOPAD_API_TOKEN_SECRET`    |

Secrets can be loaded from a file with `file://path/to/secret` or provided
base64 encoded with `base64://...` instead of passing them in plain text.

## Full example

```yaml
server:
  addr: 0.0.0.0:8080
  host: http://localhost:8080
  root: "/"
  cert: ~
  key: ~
  docs: true

metrics:
  addr: 0.0.0.0:8000
  token: ~
  pprof: false

log:
  level: info
  pretty: true
  color: true

cleanup:
  enabled: true
  interval: 30m
```

The sections for the [server](/usage/configuration/server/),
[database](/usage/configuration/database/),
[uploads](/usage/configuration/uploads/) and
[authentication](/usage/configuration/authentication/) are described on their
own pages.
