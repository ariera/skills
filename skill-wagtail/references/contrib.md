# Wagtail Supporting Features — Reference

i18n, forms, settings, testing, permissions, contrib modules.

## Internationalization (i18n)

### Core settings

```python
USE_I18N = True
WAGTAIL_I18N_ENABLED = True

LANGUAGE_CODE = "en"

# Frontend-available languages (Django)
LANGUAGES = [
    ("en", "English"),
    ("fr", "French"),
    ("es", "Spanish"),
]

# Languages content can be authored in (Wagtail)
WAGTAIL_CONTENT_LANGUAGES = LANGUAGES
```

- `LANGUAGES` controls frontend; `WAGTAIL_CONTENT_LANGUAGES` controls authoring. Typically identical.
- Add `"wagtail.locales"` to `INSTALLED_APPS` for the Locale management UI.

### Locale model & translatable fields

Every translatable record (pages & `TranslatableMixin` snippets) gets:

| Field | Purpose |
|---|---|
| `locale` | FK to `wagtail.models.Locale` |
| `translation_key` | UUID shared by all translations of the same content |
| `unique_together` | `(translation_key, locale)` |

`Locale.language_code` holds a BCP-47 tag.

### Translatable snippets / non-page models

```python
from wagtail.models import TranslatableMixin
from wagtail.snippets.models import register_snippet

@register_snippet
class Advert(TranslatableMixin, models.Model):
    name = models.CharField(max_length=255)
```

For migrating existing data without `translation_key`/`locale`:

```python
# Step 1: temporary base, no unique constraint
from wagtail.models import BootstrapTranslatableMixin

class Advert(BootstrapTranslatableMixin, models.Model):
    name = models.CharField(max_length=255)

# Step 2: data migration
from wagtail.models import BootstrapTranslatableModel
operations = [BootstrapTranslatableModel("myapp.Advert")]

# Step 3: swap back to TranslatableMixin and migrate
```

### Translatable pages (built into `Page`)

```python
fr_locale = Locale.objects.get(language_code="fr")
fr_page = page.copy_for_translation(locale=fr_locale, copy_parents=True, alias=False)

for t in page.get_translations(inclusive=False).live():
    print(t.locale.language_code, t.url)

fr_page = page.get_translation(fr_locale)
localized = page.localized   # shortcut for active language
```

### Locale-aware querysets

```python
Page.objects.filter(locale__language_code="en")
BlogPage.objects.filter(locale=Locale.get_active())
Page.objects.filter(translation_key=page.translation_key)
```

### URL routing with `i18n_patterns`

```python
from django.conf.urls.i18n import i18n_patterns

urlpatterns = [
    path("django-admin/", admin.site.urls),
    path("admin/", include(wagtailadmin_urls)),
    path("documents/", include(wagtaildocs_urls)),
]

urlpatterns += i18n_patterns(
    path("search/", search_views.search, name="search"),
    path("", include(wagtail_urls)),
    prefix_default_language=False,
)

MIDDLEWARE = [..., "django.middleware.locale.LocaleMiddleware", ...]
```

### Templates

```django
{% load wagtailcore_tags i18n %}

{% get_current_language as LANGUAGE_CODE %}

{# All published translations, with hreflang #}
{% for t in page.get_translations.live %}
  <a href="{% pageurl t %}" rel="alternate" hreflang="{{ t.locale.language_code }}">
    {{ t.locale.language_name_local }}
  </a>
{% endfor %}

{# Switch links from LANGUAGES #}
{% for code, name in LANGUAGES %}
  {% get_language_info for code as lang %}
  {% language code %}
    <a href="{% pageurl page.localized %}" hreflang="{{ code }}">
      {{ lang.name_local }}
    </a>
  {% endlanguage %}
{% endfor %}
```

Requires `django.template.context_processors.i18n` in `TEMPLATES`.

### `wagtail.contrib.simple_translation`

- INSTALL: add `"wagtail.contrib.simple_translation"` to `INSTALLED_APPS`, then migrate.
- Adds a "Translate" action that copies a page/snippet into other locales as drafts.
- Permission: "Can submit translations".
- `WAGTAILSIMPLETRANSLATION_SYNC_PAGE_TREE = True` — auto-aliasing across all locales.
- For full translation workflow (PO files, machine translation), use `wagtail-localize` (provides `TranslatableField` / `SynchronizedField`).

### Headless API

- `?locale=fr` filter
- `?translation_of=<id>` returns translations of a page

## Form builder

### Setup

```python
INSTALLED_APPS = [..., "wagtail.contrib.forms"]
```

### Core classes

| Class | Role |
|---|---|
| `AbstractForm` | Form page without email delivery |
| `AbstractEmailForm` | Adds `to_address`, `from_address`, `subject` + email send |
| `AbstractFormField` | Single field definition |
| `AbstractFormSubmission` | Persisted submission row (`form_data` JSON) |
| `FormSubmissionsPanel` | Admin panel showing submission counts/links |

### Minimal FormPage

```python
from modelcluster.fields import ParentalKey
from wagtail.admin.panels import (
    FieldPanel, FieldRowPanel, InlinePanel, MultiFieldPanel
)
from wagtail.fields import RichTextField
from wagtail.contrib.forms.models import AbstractEmailForm, AbstractFormField
from wagtail.contrib.forms.panels import FormSubmissionsPanel


class FormField(AbstractFormField):
    page = ParentalKey(
        "FormPage", on_delete=models.CASCADE, related_name="form_fields"
    )


class FormPage(AbstractEmailForm):
    intro = RichTextField(blank=True)
    thank_you_text = RichTextField(blank=True)

    content_panels = AbstractEmailForm.content_panels + [
        FormSubmissionsPanel(),
        FieldPanel("intro"),
        InlinePanel("form_fields", label="Form fields"),
        FieldPanel("thank_you_text"),
        MultiFieldPanel([
            FieldRowPanel([
                FieldPanel("from_address", classname="col6"),
                FieldPanel("to_address", classname="col6"),
            ]),
            FieldPanel("subject"),
        ], "Email"),
    ]
```

### Templates

- `form_page.html` — receives `form`, `page`, `self`.
- `form_page_landing.html` — thank-you page, receives `form_submission`.

```django
<form method="POST">{% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Submit</button>
</form>
```

### Built-in field types (`AbstractFormField.field_type`)

`singleline`, `multiline`, `email`, `number`, `url`, `checkbox`, `checkboxes`, `dropdown`, `multiselect`, `radio`, `date`, `datetime`, `hidden`. `choices` is comma-separated string.

### Customization hooks

```python
# Change related_name
class FormPage(AbstractEmailForm):
    def get_form_fields(self):
        return self.custom_form_fields.all()

# Custom submission model
class CustomFormSubmission(AbstractFormSubmission):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)

class FormPage(AbstractEmailForm):
    def get_submission_class(self):
        return CustomFormSubmission

    def process_form_submission(self, form):
        return self.get_submission_class().objects.create(
            form_data=form.cleaned_data, page=self, user=form.user
        )

# Custom FormBuilder (widget swap)
from wagtail.contrib.forms.forms import FormBuilder

class CustomFormBuilder(FormBuilder):
    def create_email_field(self, field, options):
        options["widget"] = CustomEmailInputWidget
        return super().create_email_field(field, options)

class FormPage(AbstractEmailForm):
    form_builder = CustomFormBuilder

# CSV export columns
def get_data_fields(self):
    return [("submit_time", "Submission date"), *super().get_data_fields()]
```

### Email

`AbstractEmailForm.send_mail(form)` sends with `from_address`, `to_address` (comma-separated for multiple), `subject`. Override `render_email(form)` for body, or `send_mail` outright.

### Settings

- `WAGTAILFORMS_HELP_TEXT_ALLOW_HTML = True` — render `help_text` as HTML in admin.

### Multi-step forms

Use Django `Paginator` over `form.fields` inside an overridden `serve(request)`; stash intermediate data in `request.session`; call `process_form_submission` only at the final step.

## Site & generic settings

### Setup

```python
INSTALLED_APPS = [..., "wagtail.contrib.settings"]

TEMPLATES[0]["OPTIONS"]["context_processors"] += [
    "wagtail.contrib.settings.context_processors.settings",
]
```

### Two base classes

| Class | Scope |
|---|---|
| `BaseSiteSetting` | Per-`Site` row (multisite) |
| `BaseGenericSetting` | Singleton across whole project |

### Defining a setting

```python
from wagtail.contrib.settings.models import (
    BaseGenericSetting, BaseSiteSetting, register_setting,
)

@register_setting(icon="globe")
class SocialMediaSettings(BaseGenericSetting):
    facebook = models.URLField(blank=True)
    twitter = models.URLField(blank=True)
    panels = [FieldPanel("facebook"), FieldPanel("twitter")]


@register_setting
class ImportantPages(BaseSiteSetting):
    donate_page = models.ForeignKey(
        "wagtailcore.Page", null=True, on_delete=models.SET_NULL, related_name="+"
    )
    sign_up_page = models.ForeignKey(
        "wagtailcore.Page", null=True, on_delete=models.SET_NULL, related_name="+"
    )
    select_related = ["donate_page", "sign_up_page"]   # avoid N+1

    edit_handler = TabbedInterface([
        ObjectList([FieldPanel("donate_page")], heading="Donate"),
        ObjectList([FieldPanel("sign_up_page")], heading="Sign up"),
    ])
```

### Access — Python

```python
SocialMediaSettings.load(request_or_site=request)
ImportantPages.for_request(request=request)
ImportantPages.for_site(site=user.origin_site)
```

### Access — Django templates

```django
{# Context processor #}
{{ settings.app_label.SocialMediaSettings.facebook }}
{{ settings.app_label.ImportantPages.donate_page }}

{# Without context processor #}
{% load wagtailsettings_tags %}
{% get_settings %}
{{ settings.app_label.SocialMediaSettings.facebook }}

{% get_settings as wagtail_settings %}
{{ wagtail_settings.app_label.SocialMediaSettings.facebook }}

{# Cached, type-correct page URL shortcut #}
{{ settings.app_label.ImportantPages.page_url.donate_page }}
```

### Access — Jinja2

```python
"extensions": ["wagtail.contrib.settings.jinja2tags.settings"]
```

```jinja2
{{ settings("app_label.SocialMediaSettings").facebook }}
{{ settings("app_label.ImportantPages", use_default_site=True).donate_page }}
```

### Preview

```python
from wagtail.models import PreviewableMixin

@register_setting
class SocialMediaSettings(PreviewableMixin, BaseGenericSetting):
    preview_modes = [("home", "Home")]
    def get_preview_template(self, preview_mode):
        return "settings/social_media.html"
```

## Testing

### `WagtailPageTestCase`

```python
from wagtail.test.utils import WagtailPageTestCase
from myapp.models import HomePage, BlogIndexPage, BlogPage
```

| Assertion | Purpose |
|---|---|
| `assertCanCreateAt(parent_model, child_model)` | Parent class allows child |
| `assertCanNotCreateAt(parent_model, child_model)` | Inverse |
| `assertCanCreate(parent, child_model, data, publish=True)` | POST flow creates a page |
| `assertAllowedParentPageTypes(child_model, [Parents])` | Exact allowed parents |
| `assertAllowedSubpageTypes(parent_model, [Children])` | Exact allowed children |
| `assertPageIsRoutable(page, route_path="/")` | Routing does not 404 |
| `assertPageIsRenderable(page, route_path="/", query_data=None, post_data=None, user=None, accept_404=False, accept_redirect=False)` | Renders without 500 |
| `assertPageIsEditable(page, post_data=None, user=None)` | Edit view loads & saves |
| `assertPageIsPreviewable(page, mode="", post_data=None, user=None)` | Preview view works |

### Form-data helpers (`wagtail.test.utils.form_data`)

```python
from wagtail.test.utils.form_data import (
    nested_form_data, rich_text, streamfield, inline_formset,
)

self.assertCanCreate(root, ContentPage, nested_form_data({
    "title": "About us",
    "body": rich_text("<p>Hello</p>"),
    "stream": streamfield([
        ("text", "Hello"),
        ("heading", "World"),
    ]),
    "lines": inline_formset([{"text": "A"}, {"text": "B"}]),
}))
```

`nested_form_data({"parent": {"child": "x"}})` → `{"parent-child": "x"}`.

### Creating pages directly

```python
from wagtail.models import Page, Site
from wagtail.rich_text import RichText

class MyPageTest(WagtailPageTestCase):
    @classmethod
    def setUpTestData(cls):
        root = Page.get_first_root_node()
        Site.objects.create(
            hostname="testserver", root_page=root,
            is_default_site=True, site_name="testserver",
        )
        home = HomePage(title="Home")
        root.add_child(instance=home)
        cls.page = MyPage(title="My Page", slug="mypage")
        home.add_child(instance=cls.page)

        cls.page.body.extend([
            ("heading", "H"),
            ("paragraph", RichText("<p>P</p>")),
        ])
        cls.page.save()
```

### `WagtailTestUtils` mixin

```python
from wagtail.test.utils import WagtailTestUtils

class Tests(WagtailTestUtils, TestCase):
    def setUp(self):
        self.user = self.login()        # superuser by default
        # self.create_test_user() / self.create_superuser()
```

Helpers: `.login(user=None, password="password")`, `.create_user()`, `.create_superuser()`, `.create_test_user_for_editing()`.

### Images & documents in tests

```python
from wagtail.images.tests.utils import get_test_image_file
from wagtail.images import get_image_model

image = get_image_model().objects.create(
    title="Test", file=get_test_image_file(filename="t.png"),
)
```

`get_test_image_file(filename=..., colour="white", size=(640, 480))`.

### Fixtures

Use `dumpdata` for snapshots. Hand-written fixtures must include Treebeard fields (`path`, `numchild`, `depth`, `url_path`) and the right `content_type_id`.

## Permissions & privacy

### Page permissions (`GroupPagePermission`)

Permissions cascade down the tree from the page they are granted on.

| Codename | Effect |
|---|---|
| `add_page` | Create subpages; edit/delete own pages |
| `change_page` | Edit any descendant |
| `publish_page` | Publish/unpublish; required to delete live pages |
| `bulk_delete_page` | Delete subtrees |
| `lock_page` | Lock pages |
| `unlock_page` | Override others' locks |

```python
from wagtail.models import GroupPagePermission

GroupPagePermission.objects.create(
    group=editors_group,
    page=section_root,
    permission_type="add",  # or "change", "publish", "bulk_delete", "lock", "unlock"
)
```

### Checking permissions in code

```python
perms = page.permissions_for_user(request.user)
perms.can_edit()
perms.can_publish()
perms.can_delete()
perms.can_add_subpage()
perms.can_move()
```

### Collections — `GroupCollectionPermission`

For images & documents:

| Codename | Models |
|---|---|
| `add_image` / `change_image` / `choose_image` | Images |
| `add_document` / `change_document` / `choose_document` | Documents |

```python
from wagtail.models import GroupCollectionPermission

GroupCollectionPermission.objects.create(
    group=group,
    collection=collection,
    permission=Permission.objects.get(codename="add_image"),
)
```

### Collection management permissions

`add_collection`, `change_collection`, `delete_collection` (empty only).

### Custom permissions via hook

```python
from wagtail import hooks
from django.contrib.auth.models import Permission

@hooks.register("register_permissions")
def register_custom_perms():
    return Permission.objects.filter(
        content_type__app_label="myapp", codename__in=["can_do_thing"]
    )
```

Bootstrap a custom permission:

```python
from django.contrib.auth.models import Permission
from django.contrib.contenttypes.models import ContentType
from wagtail.admin.models import Admin

ct = ContentType.objects.get_for_model(Admin)
Permission.objects.create(content_type=ct, codename="can_do_something",
                          name="Can do something")
```

### Field/panel-level

```python
FieldPanel("internal_notes", permission="myapp.can_view_internal_notes")
MultiFieldPanel([...], permission="superuser")
```

### Generic per-model permissions

Snippets & custom models use Django's `app_label.{add,change,delete,view}_modelname`.

### Privacy / view restrictions

`PageViewRestriction.restriction_type` from `wagtail.models.BaseViewRestriction`:

| Constant | Meaning |
|---|---|
| `NONE` | Public |
| `LOGIN` | Any authenticated user |
| `PASSWORD` | Shared password (plaintext — not for sensitive content) |
| `GROUPS` | Member of one of listed groups |

```python
from wagtail.models import BaseViewRestriction

class BlogPage(Page):
    def get_default_privacy_setting(self, request):
        moderators = Group.objects.get(name="Moderators")
        return {"type": BaseViewRestriction.GROUPS, "groups": [moderators]}
```

Settings:

```python
WAGTAIL_FRONTEND_LOGIN_TEMPLATE = "myapp/login.html"
WAGTAIL_FRONTEND_LOGIN_URL = "/accounts/login/"
WAGTAIL_PASSWORD_REQUIRED_TEMPLATE = "myapp/password_required.html"
WAGTAILDOCS_PASSWORD_REQUIRED_TEMPLATE = "docs/password_required.html"

# Disable shared-password mechanism entirely
WAGTAIL_PRIVATE_PAGE_OPTIONS = {"SHARED_PASSWORD": False}
WAGTAILDOCS_PRIVATE_COLLECTION_OPTIONS = {"SHARED_PASSWORD": False}
```

Page-level template override:

```python
class VideoPage(Page):
    password_required_template = "video/password_required.html"
```

## Redirects

```python
INSTALLED_APPS = [..., "wagtail.contrib.redirects"]
MIDDLEWARE = [..., "wagtail.contrib.redirects.middleware.RedirectMiddleware"]
```

```python
from wagtail.contrib.redirects.models import Redirect

Redirect.add_redirect(
    old_path="/old/url",
    redirect_to=target_page_or_str,
    is_permanent=True,
    page_route_path=None,
    site=None,
    automatically_created=False,
)
```

- Auto-creates permanent redirects when a page is moved or slug changes. Disable with `WAGTAILREDIRECTS_AUTO_CREATE = False`.
- API: register `RedirectsAPIViewSet` from `wagtail.contrib.redirects.api`:

```python
from wagtail.contrib.redirects.api import RedirectsAPIViewSet
api_router.register_endpoint("redirects", RedirectsAPIViewSet)
# GET /api/v2/redirects/  ;  /api/v2/redirects/find/?html_path=/x
```

- Bulk import: `./manage.py import_redirects --src=file.csv --site=example.com --permanent`.

## Sitemaps

```python
INSTALLED_APPS = [..., "django.contrib.sitemaps"]
```

```python
# urls.py
from wagtail.contrib.sitemaps.views import sitemap

urlpatterns = [
    path("sitemap.xml", sitemap),
    path("", include(wagtail_urls)),   # AFTER sitemap.xml
]
```

Per-page customization:

```python
class MyPage(Page):
    def get_sitemap_urls(self, request=None):
        return [{
            "location": self.full_url,
            "lastmod": self.last_published_at,
            "changefreq": "weekly",
            "priority": 0.5,
        }]
    # Return [] to exclude.
```

For sitemap indexes, use `index` view from `wagtail.contrib.sitemaps.views`, not Django's.

## Search promotions

```python
INSTALLED_APPS = [..., "wagtail.contrib.search_promotions"]
```

```python
from wagtail.contrib.search_promotions.models import Query

query = Query.get(search_query)
query.add_hit()
results = query.editors_picks.all()
```

```django
{% load wagtailsearchpromotions_tags %}
{% get_search_promotions search_query as search_promotions %}

{% for p in search_promotions %}
  {% if p.page %}
    <a href="{% pageurl p.page %}">{{ p.page.title }}</a>
  {% else %}
    <a href="{{ p.external_link_url }}">{{ p.external_link_text }}</a>
  {% endif %}
  <p>{{ p.description }}</p>
{% endfor %}
```

- `./manage.py searchpromotions_garbage_collect` — purges old query hits.
- `WAGTAILSEARCH_HITS_MAX_AGE` (days, default 7).

## Frontend cache

```python
INSTALLED_APPS = [..., "wagtail.contrib.frontend_cache"]
```

### `WAGTAILFRONTENDCACHE` backends

| Backend | Class |
|---|---|
| Varnish/Squid (PURGE) | `wagtail.contrib.frontend_cache.backends.HTTPBackend` |
| Cloudflare | `wagtail.contrib.frontend_cache.backends.CloudflareBackend` |
| AWS CloudFront | `wagtail.contrib.frontend_cache.backends.CloudfrontBackend` |
| Azure CDN | `wagtail.contrib.frontend_cache.backends.AzureCdnBackend` |
| Azure Front Door | `wagtail.contrib.frontend_cache.backends.AzureFrontDoorBackend` |

```python
WAGTAILFRONTENDCACHE = {
    "varnish": {
        "BACKEND": "wagtail.contrib.frontend_cache.backends.HTTPBackend",
        "LOCATION": "http://localhost:8000",
        "HOSTNAMES": ["example.com"],   # limit purges
    },
    "cloudflare": {
        "BACKEND": "wagtail.contrib.frontend_cache.backends.CloudflareBackend",
        "BEARER_TOKEN": "token",
        "ZONEID": "zone-id",
    },
    "cloudfront": {
        "BACKEND": "wagtail.contrib.frontend_cache.backends.CloudfrontBackend",
        "DISTRIBUTION_ID": "ABC",
    },
}
```

### Programmatic purging

```python
from wagtail.contrib.frontend_cache.utils import PurgeBatch

batch = PurgeBatch()
batch.add_url("/blog/?page=2")
batch.add_page(some_page)
batch.add_pages(BlogPage.objects.live())
batch.purge()
```

### Custom paths per page

```python
class BlogIndexPage(Page):
    def get_cached_paths(self):
        yield "/"
        for n in range(1, self.paginator.num_pages + 1):
            yield f"/?page={n}"
```

### Hook into publish signal

```python
from django.dispatch import receiver
from wagtail.signals import page_published

@receiver(page_published, sender=BlogPage)
def purge_indexes(instance, **kwargs):
    batch = PurgeBatch()
    for idx in BlogIndexPage.objects.live():
        if instance in idx.get_blog_items().object_list:
            batch.add_page(idx)
    batch.purge()
```

## TableBlock / TypedTableBlock

### `TableBlock` (Handsontable)

```python
INSTALLED_APPS = [..., "wagtail.contrib.table_block"]
```

```python
from wagtail.contrib.table_block.blocks import TableBlock

table_options = {
    "startRows": 3, "startCols": 3,
    "colHeaders": True, "rowHeaders": False,
    "minSpareRows": 0, "height": 216,
    "stretchH": "all",          # 'none' | 'last' | 'all'
    "contextMenu": ["row_above", "row_below", "remove_row", "alignment"],
    "editor": "text", "renderer": "text",
    "autoColumnSize": False, "mergeCells": False, "language": "en",
}

class DemoStreamBlock(StreamBlock):
    table = TableBlock(table_options=table_options)
```

Render: `{% include_block self.table %}`. Cell-alignment classes: `htLeft`, `htCenter`, `htRight`, `htTop`, `htMiddle`, `htBottom`.

### `TypedTableBlock` (mixed-column types)

```python
INSTALLED_APPS = [..., "wagtail.contrib.typed_table_block"]
```

```python
from wagtail.contrib.typed_table_block.blocks import TypedTableBlock
from wagtail import blocks
from wagtail.images.blocks import ImageChooserBlock

class DemoBlock(blocks.StreamBlock):
    table = TypedTableBlock([
        ("text", blocks.CharBlock()),
        ("numeric", blocks.FloatBlock()),
        ("rich_text", blocks.RichTextBlock()),
        ("image", ImageChooserBlock()),
        ("country", blocks.ChoiceBlock(choices=[
            ("be", "Belgium"), ("fr", "France")])),
    ])
```

Authors pick column types when designing the table. Renders as `<table>` via `{% include_block %}`.

Custom validation:

```python
from wagtail.contrib.typed_table_block.blocks import TypedTableBlockValidationError

class ScoresTable(TypedTableBlock):
    def clean(self, value):
        cleaned = super().clean(value)
        cell_errors = {0: {1: ValidationError("Must be positive")}}
        if cell_errors:
            raise TypedTableBlockValidationError(cell_errors=cell_errors)
        return cleaned
```

## Gotchas

- **`LANGUAGES` vs `WAGTAIL_CONTENT_LANGUAGES`** — frontend availability vs authorable locales.
- **`TranslatableMixin` on existing data** — direct switch breaks unique constraint. Use `BootstrapTranslatableMixin` + `BootstrapTranslatableModel` migration first.
- **Locale-prefixed URLs** — sitemap & redirects URL patterns must sit *outside*/*before* `i18n_patterns(include(wagtail_urls))`, or Wagtail will swallow them.
- **`copy_for_translation` defaults** — `alias=False` makes a real draft; `alias=True` creates an alias page that mirrors the source. `copy_parents=True` required when ancestors don't yet exist in target locale.
- **FormPage `ParentalKey` related_name** — must match `get_form_fields` (default `form_fields`). If changed, override `get_form_fields`.
- **`AbstractEmailForm` vs `AbstractForm`** — switching mid-project leaves `to_address`/`from_address`/`subject` columns behind.
- **`WAGTAILFORMS_HELP_TEXT_ALLOW_HTML`** — only enable when admin authors are trusted.
- **`BaseGenericSetting` is a singleton** — never put per-site fields on it. `BaseSiteSetting.load()` does not exist — use `for_request` / `for_site`.
- **Settings template access** — needs the context processor *or* `{% get_settings %}`; missing both = empty value silently.
- **`select_related` on settings** — strongly recommended for `Page` FKs.
- **Testing pages** — `Page.objects.create()` does not work; always use `parent.add_child(instance=page)`. Create at least one `Site` row.
- **`assertCanCreate` data** — wrap nested/streamfield content in `nested_form_data(...)` + `rich_text` / `streamfield` / `inline_formset`.
- **`GroupPagePermission.permission_type`** uses *short* values (`"add"`, `"change"`, …), not Django's full codenames.
- **Published-page deletion** requires `publish_page` permission in addition to delete rights.
- **`PageViewRestriction.PASSWORD`** stores plaintext — never use for sensitive data; disable via `WAGTAIL_PRIVATE_PAGE_OPTIONS = {"SHARED_PASSWORD": False}`.
- **`get_default_privacy_setting`** returns a dict; supplying `groups` for `PASSWORD` (or vice versa) raises at save time.
- **Auto-redirects** trigger only on slug/move; URL pattern changes need manual rows or `import_redirects`.
- **Sitemap order in urlconf** — `path("sitemap.xml", sitemap)` must precede `include(wagtail_urls)`.
- **Frontend cache `HOSTNAMES`** — without it, every backend purges every URL.
- **`get_cached_paths`** yields paths relative to the page; helper builds full URLs.
- **`legacy_richtext`** must be listed *before* `wagtail` in `INSTALLED_APPS` to override the `|richtext` filter.
- **`TableBlock` content is plain text** — use `TypedTableBlock` with a `RichTextBlock` column for formatting.
- **`TypedTableBlock` columns are fixed by the developer**.
- **`simple_translation` is minimal** — for PO files / machine translation, switch to `wagtail-localize`.
