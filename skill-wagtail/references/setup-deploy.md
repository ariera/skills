# Wagtail Setup, Deployment & Ops — Reference

Wagtail stable (Django 4.2+ / 5.x, Python 3.x).

## Install & start project

```shell
# System prerequisites for image processing
# Debian/Ubuntu: apt-get install libjpeg-dev zlib1g-dev
# macOS: brew install libjpeg zlib

python -m venv .venv && source .venv/bin/activate
pip install wagtail

wagtail start mysite
cd mysite
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver     # site -> http://localhost:8000, admin -> /admin/
```

- `wagtail start <name> [<dest>]`; `--template=<url|path>` for a custom template archive.
- Production DB: PostgreSQL.
- Optional: Elasticsearch/OpenSearch for search; feature-detection libs for images.

## Zen of Wagtail (design ethos)

- Expect to write code; not a no-code builder.
- Separate roles: authors, admins, devs, designers.
- Keep content data separate from presentation.
- Prefer code over configuration UIs for developer-facing features.
- Model purposeful information architecture (specific page types > generic).
- Treat the admin as an editor's tool; tree structure is the canonical organisation.

## Required Django settings

```python
from pathlib import Path
BASE_DIR = Path(__file__).resolve().parent.parent.parent

SECRET_KEY = ...
ALLOWED_HOSTS = []
DEBUG = False

DATABASES = {"default": {"ENGINE": "django.db.backends.postgresql", ...}}

STATIC_URL  = "/static/"
STATIC_ROOT = BASE_DIR / "static"
MEDIA_URL   = "/media/"
MEDIA_ROOT  = BASE_DIR / "media"

DATA_UPLOAD_MAX_NUMBER_FIELDS = 10_000   # large StreamFields / nested forms

LANGUAGE_CODE = "en"
TIME_ZONE     = "UTC"
USE_I18N      = True
USE_TZ        = True

STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.ManifestStaticFilesStorage"},
}
```

## Wagtail-specific settings

| Setting | Description | Default |
|---|---|---|
| `WAGTAIL_SITE_NAME` | Human-readable site name | (required) |
| `WAGTAILADMIN_BASE_URL` | Absolute base URL (no trailing slash); used in emails, previews | (required for prod) |
| `WAGTAIL_APPEND_SLASH` | Append trailing slash to page URLs | `True` |
| `WAGTAIL_ALLOW_UNICODE_SLUGS` | Allow non-Latin chars in slugs | `True` |
| `WAGTAIL_I18N_ENABLED` | Enable translation/i18n | `False` |
| `WAGTAIL_CONTENT_LANGUAGES` | `[(code, name), ...]` for translated content | `[]` |
| `WAGTAILIMAGES_IMAGE_MODEL` | Custom image model `"app.Model"` | builtin `wagtailimages.Image` |
| `WAGTAILIMAGES_INDEX_PAGE_SIZE` | Admin listing page size | `30` |
| `WAGTAILIMAGES_MAX_UPLOAD_SIZE` | Bytes | `10 * 1024 * 1024` (10 MB) |
| `WAGTAILIMAGES_MAX_IMAGE_PIXELS` | DoS guard | `128_000_000` |
| `WAGTAILIMAGES_JPEG_QUALITY` | JPEG quality | `76` |
| `WAGTAILIMAGES_WEBP_QUALITY` | WebP quality | `80` |
| `WAGTAILIMAGES_AVIF_QUALITY` | AVIF quality | `61` |
| `WAGTAILIMAGES_FORMAT_CONVERSIONS` | Map `{src: dst}` | `{}` |
| `WAGTAILDOCS_DOCUMENT_MODEL` | Custom document model | builtin |
| `WAGTAILDOCS_EXTENSIONS` | Whitelist of upload extensions | unrestricted |
| `WAGTAILDOCS_CONTENT_TYPES` | `{ext: mime}` for `serve_view` | builtin |
| `WAGTAILDOCS_SERVE_METHOD` | `"direct"` / `"redirect"` / `"serve_view"` | `"redirect"` (S3) / `"serve_view"` (local) |
| `WAGTAILEMBEDS_FINDERS` | List of embed finder dicts | oEmbed |
| `WAGTAILEMBEDS_RESPONSIVE_HTML` | Wrap embeds in responsive HTML | `True` |
| `WAGTAILSEARCH_BACKENDS` | Backend config dict | DB backend |
| `WAGTAILSEARCH_HITS_MAX_AGE` | Days to keep search hit log | `7` |
| `WAGTAILADMIN_LOGIN_URL` | URL for unauth admin requests | builtin |
| `WAGTAILADMIN_RICH_TEXT_EDITORS` | Editor config per name | `{"default": {"WIDGET": "wagtail.admin.rich_text.DraftailRichTextArea"}}` |
| `WAGTAILADMIN_RECENT_EDITS_LIMIT` | Dashboard recent-edits count | `5` |
| `WAGTAIL_AUTOSAVE_INTERVAL` | Editor autosave (ms; 0 disables) | `500` |
| `WAGTAIL_AUTO_UPDATE_PREVIEW` | Live preview auto refresh | `True` |
| `WAGTAIL_AUTO_UPDATE_PREVIEW_INTERVAL` | Refresh interval ms (0 = manual) | `500` |
| `WAGTAIL_USER_EDIT_FORM` | Custom user edit form path | `"wagtail.users.forms.UserEditForm"` |
| `WAGTAIL_USER_CREATION_FORM` | Custom user creation form | `"wagtail.users.forms.UserCreationForm"` |
| `WAGTAIL_USER_CUSTOM_FIELDS` | Extra user fields | `[]` |
| `WAGTAILUSERS_PASSWORD_ENABLED` | Show password fields in user admin | `True` |
| `WAGTAILUSERS_PASSWORD_REQUIRED` | Require password on user creation | `True` |
| `WAGTAIL_PASSWORD_MANAGEMENT_ENABLED` | Users can change password | `True` |
| `WAGTAIL_PASSWORD_RESET_ENABLED` | Reset via email | mirrors above |
| `WAGTAIL_EMAIL_MANAGEMENT_ENABLED` | Users can change email | `True` |
| `WAGTAIL_GRAVATAR_PROVIDER_URL` | Avatar service URL; `None` disables | `"//www.gravatar.com/avatar"` |
| `WAGTAIL_FRONTEND_LOGIN_URL` | Login URL for private/restricted pages | builtin |
| `WAGTAIL_FRONTEND_LOGIN_TEMPLATE` | Template for private-page login | builtin |
| `WAGTAIL_PASSWORD_REQUIRED_TEMPLATE` | Template for password-protected pages | builtin |
| `WAGTAILDOCS_PASSWORD_REQUIRED_TEMPLATE` | For password-protected docs | builtin |
| `WAGTAILADMIN_NOTIFICATION_FROM_EMAIL` | Moderation/notification email | `DEFAULT_FROM_EMAIL` |
| `WAGTAILADMIN_NOTIFICATION_USE_HTML` | Send HTML emails | `False` |
| `WAGTAILADMIN_NOTIFICATION_INCLUDE_SUPERUSERS` | Notify superusers on moderation | `True` |
| `WAGTAIL_WORKFLOW_ENABLED` | Moderation workflow flag | `True` |
| `WAGTAIL_MODERATION_ENABLED` | Legacy flag | `True` |
| `WAGTAIL_WORKFLOW_REQUIRE_REAPPROVAL_ON_EDIT` | Edits restart approvals | `False` |
| `WAGTAIL_WORKFLOW_CANCEL_ON_PUBLISH` | Cancel workflow on publish | `True` |
| `WAGTAIL_FINISH_WORKFLOW_ACTION` | Dotted path for finish | `"wagtail.workflows.publish_workflow_state"` |
| `WAGTAIL_USAGE_COUNT_ENABLED` | Legacy; modern installs use Reference Index | `False` |
| `WAGTAIL_USER_TIME_ZONES` | Restrict TZ choices | all zoneinfo |
| `WAGTAIL_DATE_FORMAT`, `WAGTAIL_DATETIME_FORMAT`, `WAGTAIL_TIME_FORMAT` | Admin pickers | locale-based |
| `WAGTAIL_TAG_SPACES_ALLOWED` | Allow spaces in tag names | `True` |
| `WAGTAIL_TAG_LIMIT` | Max tags per object | `None` |
| `TAGGIT_CASE_INSENSITIVE` | Case-insensitive tags | `False` |
| `WAGTAILAPI_BASE_URL` | API base + cache invalidation | unset |
| `WAGTAILAPI_LIMIT_MAX` | API list page size cap | `20` |
| `WAGTAILAPI_SEARCH_ENABLED` | Enable `?search=` on API | `True` |
| `WAGTAILSNIPPETS_MENU_SHOW_ALL` | Always show "Snippets" item | `False` |
| `WAGTAIL_ENABLE_UPDATE_CHECK` | Check for new Wagtail release | `True` |
| `WAGTAIL_ENABLE_WHATS_NEW_BANNER` | Dashboard release banner | `True` |
| `WAGTAILFRONTENDCACHE` | Cache backend dict | unset |
| `WAGTAILREDIRECTS_AUTO_CREATE` | Create redirects on slug/path change | `True` |

## INSTALLED_APPS / MIDDLEWARE

```python
INSTALLED_APPS = [
    # Your apps first (template overrides, model swap)
    "home",
    "search",

    # Wagtail core + contrib
    "wagtail.contrib.forms",
    "wagtail.contrib.redirects",
    "wagtail.embeds",
    "wagtail.sites",
    "wagtail.users",
    "wagtail.snippets",
    "wagtail.documents",
    "wagtail.images",
    "wagtail.search",
    "wagtail.admin",
    "wagtail",

    # Third-party deps required by Wagtail
    "modelcluster",
    "taggit",

    # Django
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
]

MIDDLEWARE = [
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "django.middleware.security.SecurityMiddleware",

    "wagtail.contrib.redirects.middleware.RedirectMiddleware",
]
```

Notes:
- `wagtail.contrib.sites` = the multi-site app. `Site` model lives there.
- `SiteMiddleware` is no longer required — Wagtail uses `Site.find_for_request(request)`.
- `RedirectMiddleware` should run after `CommonMiddleware` so it catches 404s.

## URL config

```python
from django.conf import settings
from django.conf.urls.static import static
from django.contrib import admin
from django.urls import include, path, re_path

from wagtail.admin import urls as wagtailadmin_urls
from wagtail import urls as wagtail_urls
from wagtail.documents import urls as wagtaildocs_urls

urlpatterns = [
    path("django-admin/", admin.site.urls),
    path("admin/", include(wagtailadmin_urls)),
    path("documents/", include(wagtaildocs_urls)),
    path("search/", include("search.urls")),

    # Wagtail page-serving catch-all MUST be last
    re_path(r"", include(wagtail_urls)),
]

if settings.DEBUG:
    from django.contrib.staticfiles.urls import staticfiles_urlpatterns
    urlpatterns += staticfiles_urlpatterns()
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

- `wagtail_urls` catch-all must come last.
- To prefix all pages: `path("pages/", include(wagtail_urls))`.

## Adding Wagtail to existing Django

1. `pip install wagtail`; add apps above to `INSTALLED_APPS` (your apps first).
2. Add `wagtail.contrib.redirects.middleware.RedirectMiddleware`.
3. Insert URL includes; ensure `wagtail_urls` is the final entry.
4. Add `WAGTAIL_SITE_NAME`, `WAGTAILADMIN_BASE_URL`, `STATIC_ROOT`, `MEDIA_ROOT`, `DATA_UPLOAD_MAX_NUMBER_FIELDS = 10_000`.
5. `python manage.py migrate` — creates `wagtailcore_page` tree, default root + welcome page, and one `Site`.
6. Swap image/document models early if needed (before first migrate):
   ```python
   from wagtail.images.models import AbstractImage, AbstractRendition, Image
   class CustomImage(AbstractImage):
       caption = models.CharField(max_length=255, blank=True)
       admin_form_fields = Image.admin_form_fields + ("caption",)
   class CustomRendition(AbstractRendition):
       image = models.ForeignKey(CustomImage, related_name="renditions", on_delete=models.CASCADE)
       class Meta: unique_together = (("image","filter_spec","focal_point_key"),)
   ```
   Then `WAGTAILIMAGES_IMAGE_MODEL = "myapp.CustomImage"`.

## Project template structure

```
mysite/
├── manage.py
├── requirements.txt
├── Dockerfile
├── home/                     # starter app with HomePage model + migration + templates
│   ├── models.py
│   ├── migrations/
│   └── templates/home/home_page.html
├── search/                   # search view + template
│   ├── views.py
│   ├── urls.py
│   └── templates/search/search.html
└── mysite/                   # project package
    ├── settings/
    │   ├── __init__.py
    │   ├── base.py
    │   ├── dev.py
    │   └── production.py
    ├── static/css|js/
    ├── templates/
    │   ├── base.html
    │   ├── 404.html
    │   └── 500.html
    ├── urls.py
    └── wsgi.py
```

- `settings/local.py` (optional, gitignored): per-machine overrides at end of `dev.py`/`production.py`.
- `DJANGO_SETTINGS_MODULE` typically `mysite.settings.dev` locally, `mysite.settings.production` in prod.

## Management commands

| Command | Purpose |
|---|---|
| `wagtail start <name> [dest]` | Scaffold project |
| `wagtail updatemodulepaths` | Rewrite imports after Wagtail upgrades |
| `migrate` | Required after every Wagtail upgrade |
| `createsuperuser` | First admin login |
| `runserver` | Dev server |
| `update_index [--backend=<name>] [--chunk_size=N] [--schema-only]` | Rebuild search index |
| `search_garbage_collect` | Purge old `Query`/`QueryDailyHits` rows |
| `fixtree [--noinput] [--full]` | Repair treebeard inconsistencies |
| `move_pages <from_id> <to_id>` | Move all children of `from` under `to` |
| `replace_text <from> <to>` | Bulk-replace text across all `Page` fields |
| `rebuild_references_index` | Repopulate `ReferenceIndex` |
| `show_references_index` | Print summary |
| `publish_scheduled` | Publish/unpublish per scheduled times; cron every minute |
| `create_log_entries_from_revisions` | Backfill `PageLogEntry` from `Revision` (one-shot) |
| `purge_revisions [--days=N] [--pages] [--non-pages]` | Delete superseded revisions |
| `purge_embeds` | Drop cached `Embed` rows |
| `set_url_paths` | Recompute `Page.url_path` for whole tree |
| `wagtail_update_image_renditions [--purge-only]` | Regenerate (or purge) all image renditions |
| `convert_mariadb_uuids` | UUID column conversion for MariaDB 10.7+ |

Cron suggestions:

```
*    *  * * *   manage.py publish_scheduled
0    3  * * *   manage.py search_garbage_collect
0    4  * * 0   manage.py purge_revisions --days=30
```

## Signals

`from wagtail.signals import <name>`.

| Signal | Sender | Args |
|---|---|---|
| `page_published` | `Page` subclass | `instance, revision, **kwargs` |
| `page_unpublished` | `Page` subclass | `instance, **kwargs` |
| `published` | model class | `instance, revision, **kwargs` (any `DraftStateMixin` model) |
| `unpublished` | model class | `instance, **kwargs` |
| `pre_page_move` | `Page` subclass | `instance, parent_page_before, parent_page_after, url_path_before, url_path_after, **kwargs` |
| `post_page_move` | same | same args (post-state) |
| `page_slug_changed` | `Page` subclass | `instance, instance_before` |
| `init_new_page` | `wagtail.admin.views.pages.create.CreateView` | `page, parent_page` |
| `workflow_submitted` / `workflow_approved` / `workflow_rejected` / `workflow_cancelled` | `WorkflowState` | `instance, user, **kwargs` |
| `task_submitted` / `task_approved` / `task_rejected` / `task_cancelled` / `task_skipped` | `TaskState` | `instance, user, **kwargs` |
| `copy_for_translation_done` | `CopyForTranslationAction` / `CopyPageForTranslationAction` | `source_obj, target_obj` |

Example:

```python
from django.dispatch import receiver
from wagtail.signals import page_published
from myapp.models import BlogPage

@receiver(page_published, sender=BlogPage)
def on_blog_published(sender, instance, revision, **kwargs):
    notify_subscribers(instance)
```

`page_published` fires on every publish (initial + republish). Inspect `revision.previous_revision_id` for first publish.

## Multi-site

Architecture:

| Mode | DB | Media | Process | Use case |
|---|---|---|---|---|
| Multi-site | 1 | 1 | 1 | Sites share content, snippets, users |
| Multi-instance | N | N | N | Strict isolation |
| Multi-tenancy | 1 | 1 | 1 | Logical isolation (limited native support) |

Site model:

```python
from wagtail.models import Site
# Fields: hostname, port (default 80), site_name, root_page (FK -> Page), is_default_site (bool)

site = Site.find_for_request(request)        # resolves by Host header + port
site.root_url                                # "https://www.example.com"
site.root_page.specific
```

- One Site must have `is_default_site=True`.
- Each Site's `root_page` defines its URL namespace.
- Cross-site link: `{% pageurl page %}` returns relative when same site, absolute otherwise.
- `Page.in_menu()` filter:
  ```python
  site.root_page.get_children().live().in_menu()
  ```
- Per-site settings via `wagtail.contrib.settings`:
  ```python
  @register_setting
  class SocialMediaSettings(BaseSiteSetting):
      twitter = models.URLField(blank=True)
  ```

Routing: Host+port → find Site → walk page tree from `root_page` matching path segments. `Page.route(request, path_components)` is the override hook.

## Performance & caching

Querysets:

```python
# Bad: N+1 due to type resolution
for p in Page.objects.live().child_of(home):
    print(p.specific.intro)

# Good: pre-fetch specific subclasses + FK joins
qs = (
    Page.objects.live().public().child_of(home)
    .specific()
    .select_related("owner")
    .prefetch_related("tagged_items__tag")
)
```

- `.live()` first; `.public()` to exclude restricted; `.specific()` upgrades to subclasses with one extra query per `ContentType`.
- For image-heavy lists:
  ```python
  Image.objects.filter(...).prefetch_renditions("fill-100x100", "fill-400x400")
  # or
  Page.objects.prefetch_related(
      Prefetch("hero_image__renditions", queryset=Rendition.objects.filter(filter_spec="fill-1200x600"))
  )
  ```
- Pass `request` (or `current_site`) into URL methods:
  ```python
  page.get_url(request=request)
  page.get_full_url(request=request)
  ```

Cache backend (avoid LocMem/FileBased in production):

```python
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://127.0.0.1:6379/1",
        "OPTIONS": {"CLIENT_CLASS": "django_redis.client.DefaultClient"},
    },
    "renditions": {
        "BACKEND": "django.core.cache.backends.memcached.PyMemcacheCache",
        "LOCATION": "127.0.0.1:11211",
        "KEY_PREFIX": "renditions",
        "TIMEOUT": 600,
    },
}
```

Template fragment caching — use Wagtail's tags (not Django's, to avoid leaking drafts):

```django
{% load wagtailcore_tags %}
{% wagtailpagecache 600 "homepage_hero" %}
    {% include "blocks/hero.html" %}
{% endwagtailpagecache %}

{% wagtailcache 600 "sidebar" request.site.id %}
    ...
{% endwagtailcache %}
```

- `{% wagtailpagecache %}` automatically incorporates the page's cache key; bypassed in preview / for editors.
- Override `Page.get_cache_key_components()` to inject extra invalidation triggers.
- `page.cache_key` is a manual cache-key string; invalidates on republish.

Image performance:
- `{% image_url %}` / `generate_image_url()` defer rendition creation.
- Add `loading="lazy" decoding="async"` (configurable via `WAGTAILIMAGES_LOADING_ATTR_VALUE`).
- Use `{% srcset_image %}` / `{% picture %}` for responsive images.

Frontend cache invalidation (`wagtail.contrib.frontend_cache`):

```python
INSTALLED_APPS += ["wagtail.contrib.frontend_cache"]

WAGTAILFRONTENDCACHE = {
    "varnish": {
        "BACKEND": "wagtail.contrib.frontend_cache.backends.HTTPBackend",
        "LOCATION": "http://localhost:8080",
    },
    "cloudflare": {
        "BACKEND": "wagtail.contrib.frontend_cache.backends.CloudflareBackend",
        "EMAIL": "user@example.com",
        "API_TOKEN": "...",
        "ZONEID": "...",
    },
}
```

- On publish/unpublish/move Wagtail PURGEs the page's URLs from all configured backends.
- Helpers: `purge_page_from_cache(page)`, `purge_url_from_cache(url)`.

## Reference index

Tracks where snippets / images / documents / pages are referenced; powers "usage" views and informs deletion warnings.

```python
from django.apps import AppConfig

class MyAppConfig(AppConfig):
    name = "myapp"
    def ready(self):
        from wagtail.models import ReferenceIndex
        from .models import Author
        ReferenceIndex.register_model(Author)

# Skip a particular FK
class BlogPage(Page):
    related = models.ForeignKey("documents.Document", null=True, on_delete=models.SET_NULL)
    related.wagtail_reference_index_ignore = True
```

```python
from wagtail.models import ReferenceIndex
refs = ReferenceIndex.get_references_to(obj)       # incoming
out  = ReferenceIndex.get_references_for_object(obj)  # outgoing
```

Maintenance:

```
python manage.py rebuild_references_index
python manage.py show_references_index
```

Best-effort, not strict integrity.

## Jinja2 support

```python
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [BASE_DIR / "templates"],
        "APP_DIRS": True,
        "OPTIONS": {"context_processors": [
            "django.template.context_processors.debug",
            "django.template.context_processors.request",
            "django.contrib.auth.context_processors.auth",
            "django.contrib.messages.context_processors.messages",
            "wagtail.contrib.settings.context_processors.settings",
        ]},
    },
    {
        "BACKEND": "django.template.backends.jinja2.Jinja2",
        "APP_DIRS": True,
        "OPTIONS": {
            "extensions": [
                "wagtail.jinja2tags.core",
                "wagtail.admin.jinja2tags.userbar",
                "wagtail.images.jinja2tags.images",
                "wagtail.contrib.settings.jinja2tags.settings",
                "wagtail.contrib.routable_page.jinja2tags.routablepage",
            ],
        },
    },
]
```

- Jinja templates go in `<app>/jinja2/<app>/<template>.html` (NOT `templates/`).
- `page` (not `self`) is current page; `value` in StreamBlock templates; `field_panel` in panel templates.

| Jinja | DTL equivalent | Notes |
|---|---|---|
| `{{ pageurl(page) }}` | `{% pageurl page %}` | Site-relative URL |
| `{{ fullpageurl(page) }}` | `{% fullpageurl page %}` | Absolute URL |
| `{{ slugurl("about") }}` | `{% slugurl 'about' %}` | URL by slug |
| `{{ image(page.image, "fill-1024x300") }}` | `{% image page.image fill-1024x300 %}` | renders `<img>` |
| `{{ image(page.image, "fill-200x200", class_="thumb") }}` | `{% image ... class="thumb" %}` | attrs pass-through |
| `{{ image_url(page.image, "fill-200x200") }}` | `{% image_url ... %}` | URL only |
| `{{ srcset_image(...) }}` / `{{ picture(...) }}` | `{% srcset_image %}` / `{% picture %}` | responsive |
| `{{ wagtailuserbar() }}` | `{% wagtailuserbar %}` | Editor toolbar |
| `{{ value\|richtext }}` | `{{ value\|richtext }}` | Resolves embeds + links |
| `{{ wagtail_site() }}` | `{% wagtail_site %}` | Returns active `Site` |
| `{% include_block block %}` | `{% include_block block %}` | StreamField rendering |
| `{{ settings("app.SettingsModel") }}` | `{% get_settings %}` then `settings.app.SettingsModel` | Site settings |
| `{{ routablepageurl(page, "view_name") }}` | `{% routablepageurl page "view_name" %}` | RoutablePage URLs |

## Core models cheatsheet

```python
from wagtail.models import Page, Site, Locale, Revision, Collection

Page.objects.live()                 # is_live=True
        .public()                   # not restricted
        .specific()                 # downcast to subclasses
        .child_of(parent)
        .descendant_of(parent)
        .in_menu()
        .not_type(EventPage)
        .order_by("-first_published_at")

page.specific            # downcast single instance
page.url                 # cached relative URL
page.full_url            # absolute (needs WAGTAILADMIN_BASE_URL or site root)
page.get_url(request=request)
page.get_full_url(request=request)
page.get_children() / get_descendants() / get_ancestors() / get_siblings()
page.get_parent()
page.copy(update_attrs={...}, to=parent)
page.move(target, pos="last-child")
page.save_revision().publish()
page.unpublish()

Site.find_for_request(request)
Site.objects.get(is_default_site=True)
```

## Deployment

Required for production:
- `DEBUG = False`
- `ALLOWED_HOSTS = ["example.com", "www.example.com"]`
- `WAGTAILADMIN_BASE_URL = "https://example.com"` (emails, preview, sitemap)
- `SECRET_KEY` from env
- `CSRF_TRUSTED_ORIGINS = ["https://example.com"]` (Django 4+)

HTTPS / security:

```python
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
CSRF_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
SECURE_HSTS_SECONDS = 31_536_000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_REFERRER_POLICY = "strict-origin-when-cross-origin"
X_FRAME_OPTIONS = "DENY"
```

WSGI app server (recommended over ASGI):

```shell
gunicorn mysite.wsgi:application \
    --workers=$(( 2 * $(nproc) + 1 )) \
    --bind=0.0.0.0:8000 \
    --access-logfile=- --error-logfile=- \
    --timeout=60
```

Static files:

```shell
python manage.py collectstatic --noinput
```

- Serve `STATIC_ROOT` via web server / CDN.
- `ManifestStaticFilesStorage` is recommended.
- Whitenoise pattern: `whitenoise.middleware.WhiteNoiseMiddleware` after `SecurityMiddleware`.

Media / file storage (S3):

```python
INSTALLED_APPS += ["storages"]
STORAGES = {
    "default": {
        "BACKEND": "storages.backends.s3.S3Storage",
        "OPTIONS": {
            "bucket_name": "mysite-media",
            "region_name": "eu-west-1",
            "querystring_auth": False,
            "file_overwrite": False,           # REQUIRED
        },
    },
    "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.ManifestStaticFilesStorage"},
}
AWS_S3_FILE_OVERWRITE = False                  # also set legacy var
```

- With remote storage: `WAGTAILDOCS_SERVE_METHOD = "redirect"` for doc views to 302 to storage URL.
- `"serve_view"` only when permission checks needed on private docs.

Email:

```python
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "smtp.example.com"
DEFAULT_FROM_EMAIL = "noreply@example.com"
WAGTAILADMIN_NOTIFICATION_FROM_EMAIL = "cms-notify@example.com"
```

Database:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "mysite", "USER": "mysite", "PASSWORD": "...",
        "HOST": "db", "PORT": "5432",
        "CONN_MAX_AGE": 60,
    }
}
```

Search (Elasticsearch 8 example):

```python
WAGTAILSEARCH_BACKENDS = {
    "default": {
        "BACKEND": "wagtail.search.backends.elasticsearch8",
        "URLS": ["http://es:9200"],
        "INDEX": "mysite",
        "TIMEOUT": 5,
        "OPTIONS": {},
        "INDEX_SETTINGS": {},
        "ATOMIC_REBUILD": True,
    },
}
```

After deploy or backfill: `python manage.py update_index`.

Hosting:
- Wagtail-aware PaaS: CodeRed Cloud, Divio.
- Python PaaS: Fly.io, Heroku, Render.
- IaaS: AWS / Azure / GCP / DigitalOcean / Linode (nginx + gunicorn + Postgres + Redis + S3).

Cron jobs:

```
*  * * * *   manage.py publish_scheduled
0  3 * * *   manage.py search_garbage_collect
0  4 * * 0   manage.py purge_revisions --days=30
```

## Content personalization

- Native: conditional rendering inside a custom `StructBlock` by reading `request` in `get_context()` (segment by auth state, UTM, time, referrer).
- Per-route variants via `RoutablePageMixin`.
- Private pages: per-page restriction.
- Full A/B testing / segmentation: use `wagtail-personalisation`.

## AMP

- `/amp/` URL prefix that wraps standard page serving in an AMP context.
- `asgiref.Local` threads AMP state (`activate_amp_mode`, `amp_mode_active`).
- Context processor exposes `amp_mode_active`.
- `PageAMPTemplateMixin` routes to `<template>_amp.html` variants.
- Override `Rendition.img_tag()` for `<amp-img>`.

## Accessibility

- Built-in Axe-core based content checker in the user bar / preview.
- Customize via `wagtail.admin.userbar.AccessibilityItem`.
- Modelling: make alt text optional per usage, fallback to image `description`; require captions on tables; restrict heading levels in rich text features.
- Editor guidance: `HelpPanel`, `help_text`, Draftail feature restrictions.
- Add-ons: `wagtail-accessibility` (tota11y), `wagtail-readinglevel`.

## Gotchas

- `wagtail_urls` catch-all must be the **last** entry in `urlpatterns`.
- `WAGTAILADMIN_BASE_URL` must be set (no trailing slash) for absolute URLs in emails / previews / sitemaps.
- Swap custom Image / Document / User models **before** first `migrate`; later requires data migrations.
- `Page` instances from base querysets are not subclasses — `.specific` (one query) or `.specific()` on queryset.
- Chain `.live()` early; `.specific()` last.
- Django's `{% cache %}` leaks unpublished/preview content. Always use `{% wagtailpagecache %}` / `{% wagtailcache %}`.
- `LocMemCache` and `FileBasedCache` don't work across worker processes — use Redis/Memcached.
- `AWS_S3_FILE_OVERWRITE = False` (or `file_overwrite: False`) is REQUIRED — otherwise re-uploads silently overwrite previous files.
- `WAGTAILDOCS_SERVE_METHOD = "serve_view"` proxies file bytes through Django; use `"redirect"` for public docs on remote storage.
- `RedirectMiddleware` must come after `CommonMiddleware`; only fires on 404s.
- `Site.find_for_request` matches on `Host` header + port; reverse proxies must forward original Host.
- Multi-site: exactly one `Site` should be `is_default_site=True`.
- `DATA_UPLOAD_MAX_NUMBER_FIELDS` must be raised (10_000+) for big StreamFields.
- After upgrading Wagtail: run `migrate`, then `update_index`, then `rebuild_references_index`.
- `publish_scheduled` must run as cron; otherwise scheduled go-live/expiry never happens.
- Rich text fields store internal HTML; render with `|richtext`.
- `WAGTAIL_I18N_ENABLED` flips on a Locale-aware tree; retrofitting requires data migration.
- WSGI is recommended; Wagtail has no native async views.
- `ManifestStaticFilesStorage` strongly recommended in prod.
- Reference index is best-effort.
- `wagtail.contrib.sites` ≠ `django.contrib.sites`.
- `taggit` and `modelcluster` are not optional.
