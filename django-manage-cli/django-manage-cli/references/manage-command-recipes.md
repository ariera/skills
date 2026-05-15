# Django `manage.py` Command Recipes

This reference is based on Django’s official command reference and related how-to docs.

## Official Documentation

- https://docs.djangoproject.com/en/5.2/ref/django-admin/
- https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/

## Bootstrap and Project Setup

```bash
django-admin startproject mysite
cd mysite
python manage.py startapp myapp
```

Use `django-admin` to create a project and `manage.py` inside a project for project-aware commands.

## Migration Lifecycle

Create migrations:
```bash
python manage.py makemigrations
python manage.py makemigrations <app_label>
```

Inspect migration state:
```bash
python manage.py showmigrations
python manage.py showmigrations <app_label>
```

Apply migrations:
```bash
python manage.py migrate
python manage.py migrate <app_label>
python manage.py migrate <app_label> <migration_name>
```

Inspect generated SQL:
```bash
python manage.py sqlmigrate <app_label> <migration_number>
```

Squash old migrations:
```bash
python manage.py squashmigrations <app_label> <start_migration> <end_migration>
```

## Local Development

Run local server:
```bash
python manage.py runserver
python manage.py runserver 0.0.0.0:8000
```

Open interactive shell:
```bash
python manage.py shell
```

Run system checks:
```bash
python manage.py check
python manage.py check --deploy
```

## Users and Admin

```bash
python manage.py createsuperuser
python manage.py changepassword <username>
```

## Data Import and Export

Export fixtures:
```bash
python manage.py dumpdata <app_label.ModelName> --indent 2 > fixtures.json
```

Load fixtures:
```bash
python manage.py loaddata fixtures.json
```

Open DB shell:
```bash
python manage.py dbshell
```

## Testing and Quality

```bash
python manage.py test
python manage.py test <app_label>
python manage.py test <app_label.tests.TestClass.test_method>
```

## Static Files

```bash
python manage.py collectstatic --noinput
```

## Risky Commands (Require Explicit User Approval)

```bash
python manage.py flush
python manage.py sqlflush
python manage.py migrate <app_label> zero
```

Always explain data impact before running these.

## Custom Management Commands

Create command module in:

```text
<app>/management/commands/<command_name>.py
```

Then run:

```bash
python manage.py <command_name>
```

Use custom commands for repeatable project-specific operations that should not live in ad hoc scripts.
