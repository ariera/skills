# Wagtail Search & API v2 — Reference

## Search basics

- Two-step model: **index** content (declare `search_fields`), then **search** via `queryset.search(query)`.
- Pre-indexed: `Page`, `Image`, `Document`. Custom models opt in via `index.Indexed` mixin.
- `.search()` returns a `SearchResults` (not a queryset). Apply all `.filter()` / `.live()` / `.order_by()` BEFORE `.search()`.
- Backends: database (default), Elasticsearch 7/8/9, OpenSearch 2/3, or custom.

## Backend config

`WAGTAILSEARCH_BACKENDS`:

```python
WAGTAILSEARCH_BACKENDS = {
    'default': {
        'BACKEND': 'wagtail.search.backends.database',
    }
}
```

| Backend dotted path | Notes |
|---|---|
| `wagtail.search.backends.database` | Default. PostgreSQL FTS / SQLite FTS5. Add `django.contrib.postgres` to `INSTALLED_APPS` for PG. |
| `wagtail.search.backends.elasticsearch7` | ES 7.x (`pip install "elasticsearch>=7,<8"`) |
| `wagtail.search.backends.elasticsearch8` | ES 8.x |
| `wagtail.search.backends.elasticsearch9` | ES 9.x |
| `wagtail.search.backends.opensearch2` | OpenSearch 2.x (`pip install "opensearch-py>=2,<3"`) |
| `wagtail.search.backends.opensearch3` | OpenSearch 3.x |

Common backend options:

| Key | Purpose | Default |
|---|---|---|
| `BACKEND` | Dotted path | required |
| `URLS` | Cluster endpoints | — |
| `INDEX_PREFIX` | Index name prefix | `''` |
| `TIMEOUT` | Request timeout (s) | `10` |
| `OPTIONS` | kwargs to ES/OS client constructor | `{}` |
| `INDEX_SETTINGS` | Override ES analyzer/tokenizer/filter | `{}` |
| `AUTO_UPDATE` | Auto-index on save | `True` |
| `ATOMIC_REBUILD` | ES/OS: alias-swap on `update_index` (zero-downtime) | `True` |

Elasticsearch example:

```python
WAGTAILSEARCH_BACKENDS = {
    'default': {
        'BACKEND': 'wagtail.search.backends.elasticsearch9',
        'URLS': ['https://localhost:9200'],
        'INDEX_PREFIX': 'mysite_',
        'TIMEOUT': 5,
        'OPTIONS': {},
        'INDEX_SETTINGS': {},
        'ATOMIC_REBUILD': True,
    }
}
```

OpenSearch with TLS client certs:

```python
WAGTAILSEARCH_BACKENDS = {
    "default": {
        "BACKEND": "wagtail.search.backends.opensearch3",
        "INDEX_PREFIX": "wagtail_",
        "URLS": ["https://localhost:9200"],
        "OPTIONS": {
            "verify_certs": True,
            "ca_certs": "/path/to/root-ca.pem",
            "client_cert": "/path/to/user.pem",
            "client_key": "/path/to/user-key.pem",
        },
    },
}
```

AWS OpenSearch (IAM auth):

```python
from elasticsearch import RequestsHttpConnection
from requests_aws4auth import AWS4Auth

WAGTAILSEARCH_BACKENDS = {
    'default': {
        'BACKEND': 'wagtail.search.backends.opensearch3',
        'INDEX_PREFIX': 'wagtail_',
        'TIMEOUT': 5,
        'HOSTS': [{
            'host': 'YOURCLUSTER.REGION.es.amazonaws.com',
            'port': 443,
            'use_ssl': True,
            'verify_certs': True,
            'http_auth': AWS4Auth('AK', 'SK', 'REGION', 'es'),
        }],
        'OPTIONS': {'connection_class': RequestsHttpConnection},
    }
}
```

When `AUTO_UPDATE = False`, run `./manage.py update_index` regularly (cron). With `ATOMIC_REBUILD = False`, search is unavailable during rebuild.

## Indexing models

```python
from django.db import models
from wagtail.search import index

class Book(index.Indexed, models.Model):
    title = models.CharField(max_length=255)
    genre = models.CharField(max_length=255, choices=GENRE_CHOICES)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
    published_date = models.DateTimeField()

    search_fields = [
        index.SearchField('title', boost=2),
        index.AutocompleteField('title'),
        index.FilterField('genre'),
        index.FilterField('published_date'),
        index.RelatedFields('author', [
            index.SearchField('name'),
            index.FilterField('date_of_birth'),
        ]),
    ]
```

Pages: extend, never replace, parent `search_fields`:

```python
from wagtail.models import Page
from wagtail.search import index

class BlogPage(Page):
    body = RichTextField()
    date = models.DateField()

    search_fields = Page.search_fields + [
        index.SearchField('body'),
        index.AutocompleteField('body'),
        index.FilterField('date'),
    ]
```

Disable indexing: set `search_fields = []`. Disable auto-update for a model: `search_auto_update = False`.

## Search fields

| Field | Purpose | Key kwargs |
|---|---|---|
| `index.SearchField(name)` | Full-text target | `boost` (float), `es_extra` (dict; raw ES mapping) |
| `index.AutocompleteField(name)` | Partial/prefix match | `boost`, `es_extra` |
| `index.FilterField(name)` | Indexed but not full-text; usable in `.filter()` post-search | — |
| `index.RelatedFields(name, fields=[...])` | Index FK/reverse-relation child fields | nested fields |

- `boost` default: 2 on Page `title`, 1 elsewhere. Higher = ranks higher.
- `name` may be a model field, attribute, or callable (e.g. `get_status_display`).
- Page title boost: built-in; do not re-declare.

Indexing a `get_*_display`:

```python
search_fields = Page.search_fields + [
    index.SearchField('get_is_private_display'),
    index.FilterField('is_private'),
]
```

Nested `RelatedFields` (multi-level):

```python
search_fields = [
    index.SearchField('title'),
    index.RelatedFields('author', [
        index.SearchField('name'),
        index.RelatedFields('country', [
            index.FilterField('code'),
        ]),
    ]),
]
```

## Performing searches

Always filter first, then search:

```python
EventPage.objects.live().descendant_of(events_index).search("Event")
EventPage.objects.filter(date__gt=timezone.now()).search("Hello world!")
```

`.search()` signature:

| Param | Effect | Default |
|---|---|---|
| `query` | str or `SearchQuery` instance | required |
| `fields=['title']` | Restrict to listed `SearchField` names | all |
| `operator='and'\|'or'` | Multi-term combination | ES: `or`, DB: `and` |
| `partial_match=True` | Fallback DB backend substring match (deprecated; use `AutocompleteField`) | — |
| `order_by_relevance=True` | Set `False` to preserve queryset `.order_by()` | `True` |

Examples:

```python
EventPage.objects.search("Event", fields=["title"])
Page.objects.search("Hello world", operator="and")
EventPage.objects.order_by('date').search("Event", order_by_relevance=False)
```

**Rule of thumb:** use `'or'` when ordering by relevance; `'and'` when ordering by anything else.

Query classes (`wagtail.search.query`):

```python
from wagtail.search.query import PlainText, Phrase, Fuzzy, Boost

Page.objects.search(PlainText("Hello world"))
Page.objects.search(Phrase("Hello world"))         # exact phrase
Page.objects.search(Fuzzy("Hallo"))                # ES only
Page.objects.search(Boost(Phrase("Hello world"), 10.0) | Phrase("Hello earth"))

# Boolean composition with & | ~
Page.objects.search(PlainText("Hello") & (PlainText("world") | PlainText("earth")))
```

| Class | Purpose | Backend support |
|---|---|---|
| `PlainText(text, operator='and'\|'or')` | Word-tokenized query | all |
| `Phrase(text)` | Exact phrase | all (DB: limited) |
| `Fuzzy(text, operator=...)` | Edit-distance/similarity | Elasticsearch only |
| `Boost(subquery, boost)` | Multiplicative rank weight | all |
| `&`, `\|`, `~` | AND/OR/NOT composition | all |

Autocomplete (requires `AutocompleteField` on model):

```python
EventPage.objects.live().autocomplete("Eve")
EventPage.objects.live().autocomplete("Eve", fields=["title"])
```

Direct backend access (multi-model search):

```python
from wagtail.search.backends import get_search_backend
s = get_search_backend()
s.search("Great", Book)
s.search("Great", Book.objects.filter(published_date__year__lt=1900))
```

Faceting (group counts by `FilterField`):

```python
Page.objects.search("Test").facet("content_type_id")
# OrderedDict([('2', 4), ('1', 2)])  # id -> count, desc
```

Annotate per-result score (ES backends):

```python
events = EventPage.objects.search("Event").annotate_score("_score")
for e in events:
    print(e.title, e._score)
```

Parse user query strings with `key:value` filters:

```python
from wagtail.search.utils import parse_query_string
filters, query = parse_query_string('my query "phrase" key:value1 key:value2', operator='and')
filters.getlist('key')  # ['value1', 'value2']
```

Promoted search results (Editor's Picks) — `wagtail.contrib.search_promotions`:

```python
from django.shortcuts import render
from wagtail.models import Page
from wagtail.contrib.search_promotions.models import Query

def search(request):
    search_query = request.GET.get('query', None)
    if search_query:
        search_results = Page.objects.live().search(search_query)
        Query.get(search_query).add_hit()
    else:
        search_results = Page.objects.none()
    return render(request, 'search_results.html', {
        'search_query': search_query,
        'search_results': search_results,
    })
```

Template tag for promotions:

```django
{% load wagtailsearchpromotions_tags %}
{% get_search_promotions search_query as search_picks %}
{% for pick in search_picks %}
  <a href="{% pageurl pick.page %}">{{ pick.page.title }}</a>
  <p>{{ pick.description }}</p>
{% endfor %}
```

Index management:

```bash
./manage.py update_index                  # rebuild full index
./manage.py update_index --backend=default
./manage.py update_index --schema-only    # ES: recreate mapping, no data
./manage.py update_index --chunk_size=500
```

Recommended: run weekly + after bulk imports or `search_fields` changes.

## Custom search backends

Subclass `BaseSearchBackend` from `wagtail.search.backends.base` and implement `search()`, `reset_index()`, `add_type()`, `add()`, `add_bulk()`, `delete()`. Register via `WAGTAILSEARCH_BACKENDS`. Each backend should subclass `BaseSearchQueryCompiler` and `BaseSearchResults` and expose them as `query_compiler_class` / `results_class`.

## API v2 setup

`INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # ...
    'wagtail.api.v2',
    'rest_framework',  # optional, enables browsable UI
]
```

Create `api.py` next to your `urls.py`:

```python
from wagtail.api.v2.router import WagtailAPIRouter
from wagtail.api.v2.views import PagesAPIViewSet
from wagtail.images.api.v2.views import ImagesAPIViewSet
from wagtail.documents.api.v2.views import DocumentsAPIViewSet

api_router = WagtailAPIRouter('wagtailapi')
api_router.register_endpoint('pages', PagesAPIViewSet)
api_router.register_endpoint('images', ImagesAPIViewSet)
api_router.register_endpoint('documents', DocumentsAPIViewSet)
```

Wire into `urls.py` ABOVE the Wagtail page-serving route:

```python
from django.urls import path
from .api import api_router

urlpatterns = [
    path('api/v2/', api_router.urls),
    # ...
    path('', include(wagtail_urls)),  # LAST
]
```

Settings:

| Setting | Purpose | Default |
|---|---|---|
| `WAGTAILAPI_BASE_URL` | Absolute base URL; required for cache invalidation + document URLs | falls back to request hostname |
| `WAGTAILAPI_LIMIT_MAX` | Max `?limit=` value | `20`; `None` = unlimited |
| `WAGTAILAPI_SEARCH_ENABLED` | Enable `?search=` on endpoints | `True` |

Expose model fields to API:

```python
from wagtail.api import APIField
from wagtail.images.api.fields import ImageRenditionField

class BlogPage(Page):
    body = RichTextField()
    feed_image = models.ForeignKey('wagtailimages.Image', null=True, on_delete=models.SET_NULL)

    api_fields = [
        APIField('published_date'),
        APIField('body'),
        APIField('feed_image'),
        APIField('authors'),
        APIField(
            'feed_image_thumbnail',
            serializer=ImageRenditionField('fill-100x100', source='feed_image'),
        ),
    ]
```

Rich text serializer (renders DB format to HTML):

```python
from rest_framework.fields import CharField
from wagtail.rich_text import expand_db_html

class RichTextSerializer(CharField):
    def to_representation(self, instance):
        return expand_db_html(super().to_representation(instance))

api_fields = [APIField('body', serializer=RichTextSerializer())]
```

ImageRenditionField examples:

```python
APIField('thumbnail',        serializer=ImageRenditionField('fill-300x300',       source='image'))
APIField('preview',          serializer=ImageRenditionField('max-800x600',        source='image'))
APIField('banner',           serializer=ImageRenditionField('width-1200',         source='image'))
APIField('compressed_thumb', serializer=ImageRenditionField('fill-200x200|jpegquality-60', source='image'))
```

## API endpoints

Three built-in endpoints (read-only):

| Endpoint | Listing | Detail | Special |
|---|---|---|---|
| Pages | `GET /api/v2/pages/` | `GET /api/v2/pages/{id}/` | `GET /api/v2/pages/find/?html_path=/blog/` |
| Images | `GET /api/v2/images/` | `GET /api/v2/images/{id}/` | — |
| Documents | `GET /api/v2/documents/` | `GET /api/v2/documents/{id}/` | — |

Response envelope (listing):

```http
GET /api/v2/pages/ HTTP/1.1

HTTP/1.1 200 OK
Content-Type: application/json

{
  "meta": {"total_count": 42},
  "items": [
    {"id": 2, "meta": {"type": "home.HomePage", "detail_url": "...", "html_url": "..."}, "title": "Home"}
  ]
}
```

Default fields:

| Endpoint | Body | Meta |
|---|---|---|
| All | `id` | `type`, `detail_url` |
| Pages | `title` | `slug`, `show_in_menus`, `seo_title`, `search_description`, `first_published_at`, `html_url`, `parent` (detail only), `alias_of` |
| Images | `title` | `tags`, `width`, `height` |
| Documents | `title` | `tags`, `download_url` |

`find` endpoint returns `302` to detail URL or `404`:

```http
GET /api/v2/pages/find/?html_path=/blog/post-1/
HTTP/1.1 302 Found
Location: /api/v2/pages/15/
```

## Page filtering

| Param | Meaning | Example |
|---|---|---|
| `type` | Filter to a page model; unlocks its `api_fields` | `?type=blog.BlogPage` |
| `fields` | Add/remove/reshape returned fields | `?fields=body,authors(name)` |
| `fields=*` | All available fields | `?fields=*` |
| `fields=-x` | Remove a default field | `?fields=-seo_title` |
| `fields=_,x` | Only specified (drop defaults) | `?fields=_,title` |
| `fields=rel(a,b)` | Nest relation fields | `?fields=feed_image(width,height)` |
| `child_of` | Direct children of page id | `?child_of=2` |
| `descendant_of` | All descendants | `?descendant_of=2` |
| `ancestor_of` | Ancestors of given id | `?ancestor_of=15` |
| `order` | Sort asc; `-` for desc; `random` | `?order=-first_published_at` |
| `search` | Full-text query | `?search=james+joyce` |
| `search_operator` | `and` or `or` | `?search_operator=and` |
| `locale` | i18n locale code | `?locale=en-us` |
| `translation_of` | Translations of id | `?translation_of=15` |
| `site` | Limit to site hostname[:port] | `?site=example.com` |
| `slug` | Exact slug match | `?slug=about` |
| `html_path` | (find endpoint) | `?html_path=/about/` |
| `limit` / `offset` | Pagination | `?limit=20&offset=40` |
| Any indexed field | Exact match | `?show_in_menus=true` |

Examples:

```http
GET /api/v2/pages/?type=blog.BlogPage&fields=published_date,body,authors(name)
GET /api/v2/pages/?child_of=2&show_in_menus=true
GET /api/v2/pages/?search=James+Joyce&order=-first_published_at&search_operator=and
GET /api/v2/pages/?offset=20&limit=20
GET /api/v2/pages/?order=random
```

Notes:
- `?order=random` is incompatible with `offset`.
- Filtering on custom fields requires `?type=` first.
- `fields=*` and explicit fields can combine.

## Custom API endpoints

Subclass any built-in viewset:

```python
from wagtail.api.v2.views import PagesAPIViewSet
from rest_framework.renderers import JSONRenderer
from rest_framework.permissions import IsAuthenticated

class CustomPagesAPIViewSet(PagesAPIViewSet):
    name = "pages"
    renderer_classes = [JSONRenderer]
    permission_classes = (IsAuthenticated,)

    model = BlogPage   # restrict to one model

    body_fields = PagesAPIViewSet.body_fields + ["custom_top_level"]
    meta_fields = PagesAPIViewSet.meta_fields + ["custom_meta"]
    nested_default_fields = PagesAPIViewSet.nested_default_fields + ["seo_title"]

    def get_queryset(self):
        qs = super().get_queryset()
        return qs.filter(live=True).public()

api_router.register_endpoint("pages", CustomPagesAPIViewSet)
```

| Override | Effect |
|---|---|
| `model` | Restrict viewset to a specific page model |
| `body_fields` | Top-level fields returned |
| `meta_fields` | Fields under `meta` |
| `nested_default_fields` | Fields shown when this object appears as a nested relation |
| `listing_default_fields` | Fields on listing endpoint |
| `detail_only_fields` | Fields only on detail view |
| `known_query_parameters` | Whitelist additional query params (avoid 400s) |
| `filter_backends` | Add DRF filter backends |
| `permission_classes` | DRF permissions |
| `renderer_classes` | DRF renderers |
| `get_queryset()` | Base queryset |

Token auth setup:

```python
INSTALLED_APPS += ['rest_framework.authtoken']
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication"
    ],
}
```

Token auth in production REQUIRES HTTPS.

## Headless patterns

| Concern | Status | Approach |
|---|---|---|
| REST API | Built-in | `wagtail.api.v2` (above) |
| GraphQL | Third-party | `wagtail-grapple`, `strawberry-wagtail` |
| Draft preview | Workaround | `wagtail-headless-preview` package |
| Multi-site | Limited | Frontend must pass `?site=` |
| Form submissions | Unsupported | Custom DRF endpoint required |
| Password-protected pages | Excluded from API | — |
| Rich text | Workaround | Render via `expand_db_html` server-side or parse client-side |
| Next.js | Community guide | No official plugin |
| Nuxt.js | OK | No specific integration |
| Gatsby | GraphQL | `gatsby-source-wagtail` |
| Netlify | Plugin | `wagtail-netlify` triggers rebuilds on publish |
| Vercel | No plugin | Standard SSR works |
| Wagtail userbar in headless | Supported | CORS-enabled Django view |

Typical headless checklist:
1. Configure `wagtail.api.v2` endpoints.
2. Set `WAGTAILAPI_BASE_URL` to the canonical API origin.
3. Declare `api_fields` on every page/snippet model surfaced to the frontend.
4. Use `RichTextSerializer` or wagtail-grapple to deliver rendered HTML.
5. Use `ImageRenditionField` to deliver pre-resized image URLs.
6. Install `wagtail-headless-preview` for draft preview.
7. Frontend uses `/api/v2/pages/find/?html_path=...` to resolve URLs.
8. Enable CORS (`django-cors-headers`) for the frontend origin.

## Gotchas

- **Filter before `.search()`**: `.search()` returns `SearchResults`, not a queryset.
- **Don't replace `Page.search_fields`**: always extend.
- **`partial_match=True` is fallback DB only**: use `index.AutocompleteField` + `.autocomplete()`.
- **Default operator differs**: ES = `or`, DB = `and`. Specify explicitly.
- **`Fuzzy` is ES-only**: silently degrades on database backend.
- **`AUTO_UPDATE=False` requires cron**: stale index otherwise.
- **`ATOMIC_REBUILD=False`** causes downtime during `update_index`.
- **PostgreSQL DB backend** needs `'django.contrib.postgres'` in `INSTALLED_APPS`.
- **Faceting** requires the field to be a `FilterField`.
- **`api_fields` must be set** on each page model for custom fields to appear; `?type=app.Model` required.
- **`?type` is per-model**: cannot mix custom fields from multiple page types in one listing.
- **`api_router.urls` must precede `wagtail_urls`** in `urlpatterns`.
- **`WAGTAILAPI_BASE_URL` missing** → document URLs fall back to current request hostname.
- **`WAGTAILAPI_LIMIT_MAX=None`** allows unbounded pagination — DoS risk.
- **`?order=random`** cannot be combined with `?offset=`.
- **`find/?html_path=`** returns a 302 — clients must follow.
- **Password-protected and unpublished pages are excluded** from API regardless of auth.
- **Multi-site headless**: API auto-detects site from `Host`; send `?site=hostname` when needed.
- **Draft mode**: stock API only serves published content. Use `wagtail-headless-preview`.
- **Rich text in API**: raw output is Wagtail's internal HTML-ish format — expand via `expand_db_html`.
- **Token auth** must run only over HTTPS in production.
- **`update_index` after model/field changes**: editing `search_fields` doesn't auto-reindex existing rows.
- **`search_auto_update = False`** disables signal-driven reindex for that model only.
- **Index name collisions**: when sharing ES cluster across environments, set `INDEX_PREFIX` per env.
