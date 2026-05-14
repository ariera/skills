---
name: skill-wagtail
description: Use when working with a Wagtail CMS (Django-based) codebase — editing/creating Page subclasses, StreamField blocks, snippets, image/document models, the admin (hooks, viewsets, panels, buttons), search, the REST API v2, i18n, form pages, contrib modules, project setup, signals, or deployment. Triggers on imports from `wagtail.*` and mentions of Wagtail concepts (Page, RichTextField, StreamField, ChooserBlock, Snippet, wagtail_hooks, Draftail, RoutablePageMixin, etc.). Not for plain Django apps.
---

# Wagtail Skill

Wagtail is a Django-based CMS organized around a single tree of `Page` instances, with `StreamField` for structured content, `Snippet`s for reusable non-page records, and a heavily extensible admin. This skill is a reference index. Load topic files only when needed — they are large.

## Reference index

Read on demand. Do not load all files.

| Working on… | File |
|---|---|
| Page subclasses, fields, panels, templates, URL routing, querysets, RoutablePageMixin, previews, revisions | `references/pages.md` |
| StreamField, blocks (built-in + custom), StructBlock/StreamBlock/ListBlock, BoundBlock, StreamField migrations, validation, RichText, Draftail extension | `references/streamfield.md` |
| Snippets (`@register_snippet`, `SnippetViewSet`, mixins), Images (`{% image %}` filters, custom image model, renditions, focal points), Documents, Embeds, Tagging | `references/snippets-images-docs.md` |
| `wagtail_hooks.py`, the full hook reference, `ViewSet`/`ViewSetGroup`/`ModelViewSet`/`ChooserViewSet`, custom panels, action menus, reports, bulk actions, branding, custom user model, audit log, workflows, client-side/Stimulus | `references/admin.md` |
| Search backends (database/Elasticsearch/OpenSearch), `index.Indexed`, search fields, `.search()` API, autocomplete, the v2 REST API setup + endpoints + custom viewsets, headless patterns | `references/search-api.md` |
| Internationalization (Locale, `TranslatableMixin`, `copy_for_translation`), Form builder pages, contrib settings (site/generic), Testing (`WagtailPageTestCase`, form-data helpers), Permissions & privacy, Redirects, Sitemaps, Search promotions, Frontend cache, TableBlock/TypedTableBlock | `references/contrib.md` |
| Install/start a project, required Django settings, full Wagtail settings catalog, `INSTALLED_APPS`/middleware, URL config, project template structure, management commands, signals, multi-site, performance & caching, Jinja2 support, deployment (WSGI, S3, security, search), accessibility, AMP | `references/setup-deploy.md` |

Source of truth: https://docs.wagtail.org/en/stable/

## Survival kit

Universal patterns. If the task is more than trivial, also read the relevant reference file.

### Key imports

```python
from wagtail.models import Page, Site, Locale, Orderable
from wagtail.fields import RichTextField, StreamField
from wagtail.admin.panels import (
    FieldPanel, MultiFieldPanel, InlinePanel, FieldRowPanel,
    HelpPanel, PageChooserPanel, TabbedInterface, ObjectList,
)
from wagtail.search import index
from wagtail import blocks, hooks
from wagtail.images.blocks import ImageBlock, ImageChooserBlock
from wagtail.snippets.blocks import SnippetChooserBlock
from wagtail.documents.blocks import DocumentChooserBlock
from wagtail.embeds.blocks import EmbedBlock
from wagtail.snippets.models import register_snippet
```

### Minimal page model

```python
from django.db import models

class BlogPage(Page):
    intro = models.CharField(max_length=250, blank=True)
    body = RichTextField(blank=True)
    feed_image = models.ForeignKey(
        "wagtailimages.Image", null=True, blank=True,
        on_delete=models.SET_NULL, related_name="+",
    )

    content_panels = Page.content_panels + [
        FieldPanel("intro"),
        FieldPanel("body"),
        FieldPanel("feed_image"),
    ]
    search_fields = Page.search_fields + [
        index.SearchField("intro"),
        index.SearchField("body"),
    ]
```

Never redeclare `title`/`slug` — they come from `Page`. Always **extend** `Page.content_panels`, `Page.promote_panels`, `Page.settings_panels`, `Page.search_fields`.

### StreamField essentials

```python
body = StreamField(
    [
        ("heading", blocks.CharBlock(form_classname="title")),
        ("paragraph", blocks.RichTextBlock()),
        ("image", ImageBlock()),                # prefer over ImageChooserBlock
    ],
    blank=True,
    use_json_field=True,                        # required in Wagtail 6+
)
```

Render in a template:
```django
{% load wagtailcore_tags %}
{% include_block page.body %}
```

### Image FK (prefer for swappable models)

```python
from wagtail.images import get_image_model_string

hero = models.ForeignKey(
    get_image_model_string(), null=True, blank=True,
    on_delete=models.SET_NULL, related_name="+",
)
```

### Child models via `InlinePanel`

```python
from modelcluster.fields import ParentalKey

class BlogRelatedLink(Orderable):
    page = ParentalKey("blog.BlogPage", on_delete=models.CASCADE, related_name="related_links")
    name = models.CharField(max_length=255)
    url = models.URLField()
    panels = [FieldPanel("name"), FieldPanel("url")]

class BlogPage(Page):
    content_panels = Page.content_panels + [
        InlinePanel("related_links", label="Related links"),
    ]
```

`ParentalKey` (not `ForeignKey`) is required; `Orderable` adds `sort_order`.

### Registering a snippet

```python
# wagtail_hooks.py (auto-discovered per installed app)
from wagtail.snippets.models import register_snippet
from wagtail.snippets.views.snippets import SnippetViewSet

class AdvertViewSet(SnippetViewSet):
    model = Advert
    icon = "tag"
    list_display = ("text", "url")
    search_fields = ("text", "url")

register_snippet(AdvertViewSet)
```

### Admin hook (cheat sheet)

```python
from wagtail import hooks

@hooks.register("after_publish_page")
def on_publish(request, page):
    ...
```

Full hook reference is in `references/admin.md`.

### Project URL config

```python
urlpatterns = [
    path("django-admin/", admin.site.urls),
    path("admin/", include(wagtailadmin_urls)),
    path("documents/", include(wagtaildocs_urls)),
    # ... your own routes ...
    re_path(r"", include(wagtail_urls)),        # MUST be last
]
```

### Required production settings

```python
WAGTAIL_SITE_NAME = "My CMS"
WAGTAILADMIN_BASE_URL = "https://example.com"   # no trailing slash
DATA_UPLOAD_MAX_NUMBER_FIELDS = 10_000          # large StreamFields
```

## Universal gotchas

- **`Page.objects.get(...)` returns the base `Page`** — subclass fields are unavailable. Use `.specific`, `qs.specific()`, or query the subclass manager (`BlogPage.objects.get(...)`).
- **Always extend defaults**: `content_panels = Page.content_panels + [...]`. Replacing them loses the title field.
- **`StreamField` requires `use_json_field=True`** in modern Wagtail. Older code without it raises a system check.
- **`wagtail_urls` catch-all must be the LAST entry** in `urlpatterns`; anything after it is unreachable.
- **`WAGTAILADMIN_BASE_URL` must be set in production** — used for emails, previews, sitemaps, headless API URLs.
- **`subpage_types` / `parent_page_types` are admin-only and not retroactive** — they don't move existing pages and are not enforced on `.save()`.
- **`ParentalKey` (not `ForeignKey`) is required** for child models edited via `InlinePanel`. Use `modelcluster.fields.ParentalKey`.
- **Swap custom Image/Document/User models BEFORE the first `migrate`**; switching later requires a data migration.
- **`.specific` triggers one query per call** — prefer `qs.specific()` over per-row access in lists.
- **`page.url` may be empty** — prefer `{% pageurl page %}` (handles multi-site, missing values).
- **Don't use `Django`'s `{% cache %}`** for page output — use `{% wagtailpagecache %}` so previews/drafts don't leak.
- **`wagtail_hooks.py` is auto-discovered only if the app is in `INSTALLED_APPS`** — forgetting silently drops hooks.
- **After Wagtail upgrades**: run `migrate`, then `update_index`, then `rebuild_references_index`.
- **`publish_scheduled` requires a cron** (every minute) — without it, scheduled publish/expire never fires.
- **Both `modelcluster` and `taggit` must be in `INSTALLED_APPS`** — Wagtail won't boot otherwise.
