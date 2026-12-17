---
title: Usage
description: Start Gopad and sign in for the first time
order: 1
---

If you have not installed Gopad yet, start with the
[installation documentation](/install/).

## Start the server

```console
gopad-api server
```

The web UI and the API are available at
[http://localhost:8080](http://localhost:8080). With the default configuration
Gopad uses a SQLite database and stores the uploads on the local filesystem.

## First sign in

On the first start Gopad creates an initial administrator:

| Setting  | Default           |
| -------- | ----------------- |
| Username | `admin`           |
| Password | `admin`           |
| Email    | `admin@localhost` |

> **Change this!** Set your own credentials and a random token secret before
> you expose Gopad to any network, see the
> [authentication](/usage/configuration/authentication/) settings.

## Commands

```console
gopad-api server            # start the integrated server
gopad-api health            # perform health checks
gopad-api database migrate  # execute database migrations
gopad-api database rollback # rollback database migrations
gopad-api database status   # show the status of migrations
gopad-api database cleanup  # cleanup expired content
gopad-api gen cert          # generate SSL certificates
gopad-api -h                # show all commands and flags
```

## Operations

- **Metrics** are exposed on `0.0.0.0:8000` and can be protected with a token.
- **API documentation** is served by the server itself unless you disable
  `server.docs`.
- **Cleanup** of expired content runs periodically in the background, see
  `cleanup.interval`.

Continue with the [configuration](/usage/configuration/) to adjust Gopad to your
environment.
