---
name: django-manage-cli
description: Comprehensive guidance for Django `manage.py` and `django-admin` command workflows. Use when users ask to run, debug, or automate Django project operations such as creating apps/projects, migrations, development server usage, admin user setup, static file collection, test execution, fixture import/export, database shell access, command output inspection, or creating custom management commands.
---

# Django Manage Cli

Provide reliable, low-risk execution of everyday Django CLI tasks from project bootstrap through routine development and release prep.

Prioritize official Django command behavior and safe sequencing. Use command previews for destructive operations.

## Quick Start Workflow

1. Find the project root by locating `manage.py`.
2. Activate the local virtualenv if present (`source .venv/bin/activate`).
3. Confirm settings module/environment when needed.
4. Run the smallest command that answers the request.
5. For potentially destructive commands (`flush`, `migrate app zero`, `sqlflush`), explain impact and require explicit user confirmation.

## Command Selection Guide

Map user intent to command families:

- Start project/app: `startproject`, `startapp`
- Run dev server: `runserver`
- Schema changes: `makemigrations`, `migrate`, `showmigrations`, `sqlmigrate`, `squashmigrations`
- App/data checks: `check`, `shell`, `dbshell`
- Users/admin: `createsuperuser`, `changepassword`
- Data movement: `dumpdata`, `loaddata`
- Test/quality: `test`
- Static assets/release prep: `collectstatic`
- One-off automation: custom management command (`<app>/management/commands/<name>.py`)

## Standard Sequences

Use these default sequences unless the user asks otherwise.

### 1) Start Local Development
```bash
source .venv/bin/activate
python manage.py migrate
python manage.py runserver
```

### 2) Add or Change Models
```bash
source .venv/bin/activate
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations
```

If SQL inspection is requested:
```bash
source .venv/bin/activate
python manage.py sqlmigrate <app_label> <migration_number>
```

### 3) Validate Before Merge/Deploy
```bash
source .venv/bin/activate
python manage.py check
python manage.py test
python manage.py collectstatic --noinput
```

## Everyday Patterns

### Migrations and Database State
- Use `makemigrations` to generate new migration files from model changes.
- Use `migrate` to apply unapplied migrations.
- Use `showmigrations` to inspect applied/pending status.
- Use `squashmigrations` only after coordinating team rollout and historical compatibility.

### Development Server and Debug
- Use `runserver` for local dev only.
- Use `runserver 0.0.0.0:8000` for containerized/shared host access.
- Use `shell` for quick ORM or service checks.

### Fixtures and Seed Data
- Use `dumpdata` to export fixtures.
- Use `loaddata` to import fixtures.
- Confirm model/app labels and natural key usage when portability matters.

### Users and Access
- Use `createsuperuser` to initialize admin access.
- Use `changepassword` for user password resets.

### Static Files
- Use `collectstatic --noinput` in production-like workflows.
- Do not run `collectstatic` on every edit in local development unless explicitly needed.

## Operational Guardrails

- Prefer dry-run style inspection commands before mutating commands when possible.
- Echo exact command and scope before destructive changes.
- Keep app labels explicit for migration/data commands when targeting one app.
- Capture and summarize command output, including tracebacks and remediation.
- If command behavior differs across Django versions, verify the local version first:
  ```bash
  source .venv/bin/activate
  python manage.py --version
  ```

## References

Read [references/manage-command-recipes.md](references/manage-command-recipes.md) for grouped command recipes and option-level guidance inspired by Django’s official command reference.
