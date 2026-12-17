---
title: Database
description: SQLite, MySQL, MariaDB and PostgreSQL
order: 20
---

```yaml
database:
  driver: sqlite3
  address: ~
  port: ~
  username: ~
  password: ~
  name: /var/lib/gopad/gopad.sqlite3
  options: {}
```

SQLite is the default and perfectly fine for small setups. For anything bigger
use an external database, supported drivers are `sqlite3`, `mysql`, `mariadb`
and `postgres`:

```yaml
database:
  driver: postgres
  address: db.example.com
  port: "5432"
  username: gopad
  password: file:///run/secrets/db_password
  name: gopad
```

## Migrations

Migrations are executed by the server on startup. You can also manage them
manually:

```console
gopad-api database migrate
gopad-api database rollback
gopad-api database status
```
