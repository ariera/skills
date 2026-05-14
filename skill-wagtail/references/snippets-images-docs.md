# Wagtail Snippets, Images, Documents, Embeds, Tagging — Reference

## Snippets

Snippets are Django models that don't inherit `Page`. Use for headers, footers, sidebars, reusable content. No tree position, no URL by default.

### Basic registration (decorator)

```python
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.snippets.models import register_snippet

@register_snippet
class Advert(models.Model):
    url = models.URLField(null=True, blank=True)
    text = models.CharField(max_length=255)
    panels = [FieldPanel("url"), FieldPanel("text")]

    def __str__(self):
        return self.text
```

### Modern: SnippetViewSet (recommended for any customization)

```python
# wagtail_hooks.py
from wagtail.snippets.models import register_snippet
from wagtail.snippets.views.snippets import SnippetViewSet
from .models import Advert

class AdvertViewSet(SnippetViewSet):
    model = Advert
    icon = "tag"
    menu_label = "Adverts"
    menu_name = "adverts"
    menu_order = 200
    add_to_admin_menu = True       # default False
    add_to_settings_menu = False
    list_display = ("text", "url", "live")
    list_filter = ("live",)
    list_per_page = 25
    search_fields = ("text", "url")
    search_backend_name = "default"  # falsy => Django ORM
    ordering = ("text",)
    panels = [FieldPanel("url"), FieldPanel("text")]
    copy_view_enabled = True
    inspect_view_enabled = False
    inspect_view_fields = ("text", "url")
    chooser_per_page = 10
    url_prefix = "adverts"          # (was base_url_path, deprecated)
    url_namespace = "adverts"       # (was admin_url_namespace, deprecated)

register_snippet(AdvertViewSet)
```

`register_snippet` accepts the model directly, or a `SnippetViewSet` subclass. If both `model.panels` and `viewset.panels` exist, viewset wins.

### SnippetViewSet attributes (full)

| Attribute | Purpose | Default |
|---|---|---|
| `model` | Required model class | — |
| `icon` | Icon name | `"snippet"` |
| `menu_label` | Sidebar label | `verbose_name_plural` |
| `menu_name` | URL-safe internal name | slug of label |
| `menu_order` | Position | 8999 |
| `add_to_admin_menu` | Show in main menu | False |
| `add_to_settings_menu` | Show under Settings | False |
| `list_display` | Index columns; str/callable/`Column` | `("__str__",)` |
| `list_filter` | Filter spec | None |
| `list_per_page` | Pagination | 20 |
| `list_export` | Fields exportable | — |
| `search_fields` | Index search fields | — |
| `search_backend_name` | "default" or "" for ORM | "default" |
| `ordering` | Default sort tuple | — |
| `sort_order_field` | Integer reorder field | — |
| `panels` | Panel list (overrides model panels) | — |
| `edit_handler` | Custom edit handler | — |
| `form_fields` / `exclude_form_fields` | Auto-form fields | — |
| `copy_view_enabled` | Enable copy | True |
| `inspect_view_enabled` | Enable inspect view | False |
| `inspect_view_fields` / `inspect_view_fields_exclude` | What inspect shows | — |
| `chooser_per_page` | Chooser pagination | 10 |
| `template_prefix` | Template path prefix | — |
| `index_template_name`, `create_template_name`, `edit_template_name`, `delete_template_name`, `history_template_name`, `inspect_template_name` | Per-view overrides | — |
| `index_view_class`, `add_view_class`, `edit_view_class`, `delete_view_class`, `copy_view_class`, `inspect_view_class`, `history_view_class`, `revisions_view_class`, `revisions_compare_view_class`, `unpublish_view_class`, `lock_view_class`, `unlock_view_class`, `usage_view_class`, `chooser_viewset_class` | Override individual views | Wagtail defaults |

### Methods to override

```python
class AdvertViewSet(SnippetViewSet):
    def get_queryset(self, request):
        return Advert.objects.filter(archived=False)

    def get_edit_handler(self):
        return TabbedInterface([
            ObjectList(self.panels, heading="Content"),
            ObjectList([FieldPanel("seo_title")], heading="SEO"),
        ]).bind_to_model(self.model)
```

Custom views: subclass `IndexView` etc.:

```python
from wagtail.admin.views.generic.models import IndexView

class AdvertIndexView(IndexView):
    def get_context_data(self, **kwargs):
        ctx = super().get_context_data(**kwargs)
        ctx["extra"] = "value"
        return ctx

class AdvertViewSet(SnippetViewSet):
    model = Advert
    index_view_class = AdvertIndexView
```

### SnippetViewSetGroup

```python
from wagtail.snippets.views.snippets import SnippetViewSetGroup

class MarketingGroup(SnippetViewSetGroup):
    items = (AdvertViewSet, BannerViewSet)
    menu_label = "Marketing"
    menu_icon = "folder-open-inverse"
    menu_name = "marketing"
    menu_order = 300
    add_to_admin_menu = True

register_snippet(MarketingGroup)
```

### Using snippets in pages / StreamField

```python
class HomePage(Page):
    advert = models.ForeignKey(
        "app.Advert", null=True, blank=True,
        on_delete=models.SET_NULL, related_name="+",
    )
    content_panels = Page.content_panels + [FieldPanel("advert")]
```

StreamField (chooser block):

```python
from wagtail.snippets.blocks import SnippetChooserBlock

body = StreamField([("advert", SnippetChooserBlock("app.Advert"))])
```

Template:

```django
{% load wagtailsnippets_tags %}
{% include_snippet page.advert %}
{{ page.advert.text }} <a href="{{ page.advert.url }}">link</a>
```

### Optional snippet mixins

Apply in order (left to right): `WorkflowMixin, DraftStateMixin, LockableMixin, RevisionMixin, TranslatableMixin, PreviewableMixin, index.Indexed`, then `models.Model` / `ClusterableModel`.

| Mixin | Module | Adds |
|---|---|---|
| `PreviewableMixin` | `wagtail.models` | Live preview panel; override `get_preview_template(request, mode_name)` and/or `serve_preview()`; `preview_modes`, `get_preview_context()` |
| `RevisionMixin` | `wagtail.models` | Revision history; required for draft/workflow; `save_revision()` API; if model has M2M, inherit `ClusterableModel` and use `ParentalManyToManyField` |
| `DraftStateMixin` | `wagtail.models` | live/draft status; requires `RevisionMixin`; adds Publish action, `PublishingPanel`, `expire_at`; needs `publish` permission |
| `LockableMixin` | `wagtail.models` | Lock/unlock UI; needs `lock`/`unlock` perms; place before `RevisionMixin` |
| `WorkflowMixin` | `wagtail.models` | Moderation workflow; requires both `RevisionMixin` and `DraftStateMixin` |
| `TranslatableMixin` | `wagtail.models` | Locale + translation_key |
| `index.Indexed` | `wagtail.search.index` | Search indexing; `search_fields = [...]`; auto-enables chooser search box |

Example combining them:

```python
from wagtail.models import (
    DraftStateMixin, RevisionMixin, LockableMixin,
    WorkflowMixin, PreviewableMixin, TranslatableMixin,
)
from wagtail.search import index
from modelcluster.models import ClusterableModel
from wagtail.admin.panels import PublishingPanel

class FAQ(
    WorkflowMixin, DraftStateMixin, LockableMixin,
    RevisionMixin, TranslatableMixin, PreviewableMixin,
    index.Indexed, ClusterableModel,
):
    question = models.CharField(max_length=255)
    answer = RichTextField()

    panels = [
        FieldPanel("question"),
        FieldPanel("answer"),
        PublishingPanel(),
    ]
    search_fields = [
        index.SearchField("question"),
        index.AutocompleteField("question"),
        index.FilterField("live"),
    ]

    def get_preview_template(self, request, mode_name):
        return "snippets/faq_preview.html"
```

After adding `RevisionMixin` / `DraftStateMixin`: run `makemigrations` + `migrate`. Existing instances should call `save_revision()` once.

## Images

### `{% image %}` template tag

```django
{% load wagtailimages_tags %}
{% image page.photo width-400 %}
{% image page.photo fill-200x200-c50 class="hero" alt="Custom" %}
{% image page.photo width-400 as tmp %}
<img src="{{ tmp.url }}" width="{{ tmp.width }}" height="{{ tmp.height }}" alt="{{ tmp.alt }}">
```

Rendition attrs: `.url`, `.full_url` (needs `WAGTAILADMIN_BASE_URL`), `.width`, `.height`, `.alt`, `.attrs` (renders `src/width/height/alt`), `.background_position_style`, `.focal_point` (centroid.x/y, width, height), `.image` (original).

### Filter/resize operations

| Filter | Example | Behavior |
|---|---|---|
| `original` | `original` | Native size |
| `width-N` | `width-640` | Resize so width = N |
| `height-N` | `height-480` | Resize so height = N |
| `max-WxH` | `max-1000x500` | Fit inside box; preserves aspect |
| `min-WxH` | `min-500x200` | Cover box; may exceed |
| `fill-WxH` | `fill-200x200` | Resize+crop to exact dims (uses focal point) |
| `fill-WxH-cN` | `fill-200x200-c50` | Crop closer to focal point; 0=loose, 100=tight |
| `scale-N` | `scale-50` | Resize to N% of original |
| `format-X` | `format-jpeg`, `format-png`, `format-webp`, `format-avif`, `format-gif` | Force output format |
| `format-X-lossless` | `format-avif-lossless`, `format-webp-lossless` | Lossless variant |
| `bgcolor-RGB` | `bgcolor-fff`, `bgcolor-000` | Flatten alpha onto solid color |
| `jpegquality-N` | `jpegquality-85` | JPEG quality 1-100 |
| `webpquality-N` | `webpquality-87` | WEBP quality |
| `avifquality-N` | `avifquality-73` | AVIF quality |
| `preserve-svg` | `preserve-svg` | Skip raster ops on SVG |

Chain with `|` in Python: `image.get_rendition("fill-300x150|jpegquality-60")`. In template, chain with spaces: `{% image x fill-300x150 jpegquality-60 %}`.

### Multi-format / responsive tags

```django
{% picture page.photo format-{avif,webp,jpeg} width-400 %}
{% srcset_image page.photo width-{200,400,800} sizes="(max-width: 600px) 400px, 80vw" %}
```

### Pages & StreamField

```python
from wagtail.images import get_image_model_string

class HomePage(Page):
    hero = models.ForeignKey(
        get_image_model_string(), null=True, blank=True,
        on_delete=models.SET_NULL, related_name="+",
    )
    content_panels = Page.content_panels + [FieldPanel("hero")]
```

StreamField:

```python
from wagtail.images.blocks import ImageBlock, ImageChooserBlock

body = StreamField([
    ("hero", ImageBlock()),               # NEW: includes alt text + decorative flag
    ("logo", ImageChooserBlock()),        # LEGACY
])
```

`ImageBlock` is recommended: returns an object with `.image`, `.alt_text`, `.decorative`; supports `{% image block_value width-400 %}` directly; BC-compatible with `ImageChooserBlock` data (auto-converts on resave).

### Renditions in Python

```python
img = page.photo
r = img.get_rendition("fill-300x150|jpegquality-60")
r.url; r.width; r.height; r.alt; r.image.title

rs = img.get_renditions("width-600", "height-400", "fill-300x186|jpegquality-60")
rs["width-600"].url

existing = img.find_existing_rendition("width-600")  # raises if missing
new = img.create_rendition("width-600")
f = img.generate_rendition_file("width-600")
```

Cache: Wagtail uses `renditions` cache (falls back to `default`). Regenerate all: `./manage.py wagtail_update_image_renditions --purge`.

### Prefetching renditions (perf)

```python
Image.objects.filter(...).prefetch_renditions("fill-700x586", "max-940x680")

EventPage.objects.live().select_related("listing_image").prefetch_related(
    "listing_image__renditions"
)

from django.db.models import Prefetch
filters = ("fill-700x586", "max-940x680")
EventPage.objects.prefetch_related(Prefetch(
    "listing_image", queryset=Image.objects.prefetch_renditions(*filters)
))
```

### Focal points

Set automatically (feature detection) or manually. Adjust crop tightness with `fill-WxH-cN`.

```django
<div style="background-image:url({{ r.url }}); background-position: {{ r.background_position_style }}"></div>
data-fx="{{ r.focal_point.centroid.x }}" data-fy="{{ r.focal_point.centroid.y }}"
```

### Feature detection (auto focal point)

```python
WAGTAILIMAGES_FEATURE_DETECTION_ENABLED = True
# pip install opencv-python    # general
# pip install rustface         # face only (alt)
```

Manual: `image.get_suggested_focal_point()`.

### Image serve view (dynamic external URLs)

```python
# urls.py (before wagtail page-serve)
from wagtail.images.views.serve import ServeView
re_path(r"^images/([^/]*)/(\d*)/([^/]*)/[^/]*$",
        ServeView.as_view(), name="wagtailimages_serve")

# Python:
from wagtail.images.views.serve import generate_image_url
url = generate_image_url(image, "fill-100x100")
```

```django
{% load wagtailimages_tags %}
{% image_url page.photo "fill-100x100|jpegquality-40" %}
```

Redirect action: `ServeView.as_view(action="redirect")` (302). Sendfile: subclass `SendFileView` for nginx X-Accel-Redirect.

### Output format conversions

```python
# Defaults: avif->png, bmp->png, webp->png, heic->jpeg
WAGTAILIMAGES_FORMAT_CONVERSIONS = {
    "avif": "avif",   # keep
    "bmp": "jpeg",
    "webp": "webp",
}
```

### Image-related settings

```python
WAGTAILIMAGES_IMAGE_MODEL = "images.CustomImage"
WAGTAILIMAGES_RENDITION_STORAGE = "renditions"
WAGTAILIMAGES_MAX_UPLOAD_SIZE = 10 * 1024 * 1024  # 10MB default
WAGTAILIMAGES_MAX_IMAGE_PIXELS = 128_000_000      # 128MP default
WAGTAILIMAGES_EXTENSIONS = ["avif","gif","jpg","jpeg","png","webp","svg"]
WAGTAILIMAGES_FORMAT_CONVERSIONS = {...}
WAGTAILIMAGES_FEATURE_DETECTION_ENABLED = True
WAGTAILADMIN_BASE_URL = "https://example.com"    # for .full_url
```

### Animated GIFs

Pillow does not animate GIFs. Install Wand + ImageMagick:
```bash
pip install Wand
# + apt install imagemagick  (or brew install imagemagick)
```
Wagtail auto-routes GIF resize ops to Wand; other formats stay on Pillow.

### Customize rich-text image HTML

```python
# wagtail_hooks.py
from wagtail.images.formats import Format, register_image_format
from django.utils.html import format_html

class CaptionedImageFormat(Format):
    def image_to_html(self, image, alt_text, extra_attributes=None):
        html = super().image_to_html(image, alt_text, extra_attributes)
        return format_html("<figure>{}<figcaption>{}</figcaption></figure>", html, alt_text)

register_image_format(CaptionedImageFormat(
    "captioned-fullwidth", "Captioned full-width", "richtext-image full-width", "width-800"
))
```
Note: only shows on rendered page, not in Draftail editor.

## Custom image filters/operations

```python
# wagtail_hooks.py
from PIL import ImageFilter
from wagtail import hooks
from wagtail.images.image_operations import FilterOperation

class BlurOperation(FilterOperation):
    def construct(self, radius):
        self.radius = int(radius)

    def run(self, willow, image, env):
        willow.image = willow.image.filter(ImageFilter.GaussianBlur(radius=self.radius))
        return willow

    vary_fields = []   # Image-model fields that invalidate renditions if changed

@hooks.register("register_image_operations")
def register_image_operations():
    return [("blur", BlurOperation)]
```

Template: `{% image page.photo width-400 blur-7 %}`. Numeric suffix → `construct()` arg. `willow` is a `WillowImage`; `image` is the `Image` model; `env` is a dict for inter-op state.

## Custom image model

```python
# images/models.py
from django.db import models
from wagtail.images.models import Image, AbstractImage, AbstractRendition

class CustomImage(AbstractImage):
    caption = models.CharField(max_length=255, blank=True)
    description = models.TextField(blank=True)

    admin_form_fields = Image.admin_form_fields + ("caption", "description")

    @property
    def default_alt_text(self):
        return getattr(self, "description", None) or self.title

class CustomRendition(AbstractRendition):
    image = models.ForeignKey(
        CustomImage, on_delete=models.CASCADE, related_name="renditions"
    )

    class Meta:
        unique_together = (("image", "filter_spec", "focal_point_key"),)
```

```python
WAGTAILIMAGES_IMAGE_MODEL = "images.CustomImage"
```

Always reference via helpers (never direct import in FKs to allow swapping):

```python
from wagtail.images import get_image_model, get_image_model_string
ImageModel = get_image_model()
"images.CustomImage" == get_image_model_string()
```

Custom upload paths:

```python
def get_upload_to(self, filename):
    return f"images/{self.created_at:%Y/%m}/{filename}"
```

### Cleanup signal (delete file when rendition row deleted)

```python
from django.db.models.signals import post_delete
from django.dispatch import receiver
from .models import CustomRendition

@receiver(post_delete, sender=CustomRendition)
def delete_rendition_file(sender, instance, **kwargs):
    instance.file.delete(save=False)
```

Migration note: switching to a custom image model does NOT copy existing images. Do this on a fresh project, or write a manual data migration.

## Documents

### Basic FK from a page

```python
from wagtail.documents import get_document_model_string

class ResourcesPage(Page):
    handbook = models.ForeignKey(
        get_document_model_string(), null=True, blank=True,
        on_delete=models.SET_NULL, related_name="+",
    )
    content_panels = Page.content_panels + [FieldPanel("handbook")]
```

Template:
```django
<a href="{{ page.handbook.url }}">{{ page.handbook.title }}</a> ({{ page.handbook.file_size|filesizeformat }})
```

`Document.url` resolves per `WAGTAILDOCS_SERVE_METHOD`. Also `.file.url` (raw storage URL, bypasses perm checks).

### StreamField

```python
from wagtail.documents.blocks import DocumentChooserBlock
body = StreamField([("doc", DocumentChooserBlock())])
```

### Settings

```python
WAGTAILDOCS_DOCUMENT_MODEL = "documents.CustomDocument"

WAGTAILDOCS_SERVE_METHOD = "redirect"
# "direct"     – storage backend URL (no perm check; cacheable on CDN)
# "redirect"   – Django view checks perms then 302 to storage URL
# "serve_view" – Django serves content via sendfile

WAGTAILDOCS_EXTENSIONS = ["pdf","docx","xlsx","pptx","csv","txt","zip"]
WAGTAILDOCS_CONTENT_TYPES = {"pdf": "application/pdf", ...}
WAGTAILDOCS_INLINE_CONTENT_TYPES = ["application/pdf"]
```

## Custom document model

```python
# documents/models.py
from django.db import models
from wagtail.documents.models import Document, AbstractDocument

class CustomDocument(AbstractDocument):
    source = models.CharField(max_length=255, blank=True)
    admin_form_fields = Document.admin_form_fields + ("source",)
```

```python
WAGTAILDOCS_DOCUMENT_MODEL = "documents.CustomDocument"
```

Helpers (always use for FKs):
```python
from wagtail.documents import get_document_model, get_document_model_string
```

Same migration caveat as custom image model.

## Embeds

### Template

```django
{% load wagtailembeds_tags %}
{% embed "https://www.youtube.com/watch?v=Ffu-2jEdLPw" %}
{% embed page.video_url max_width=600 %}
```

### StreamField

```python
from wagtail.embeds.blocks import EmbedBlock
body = StreamField([
    ("video", EmbedBlock(max_width=800, max_height=400,
                         help_text="Paste a YouTube/Vimeo URL")),
])
```

### Python API

```python
from wagtail.embeds.embeds import get_embed
from wagtail.embeds.exceptions import EmbedException
try:
    e = get_embed("https://www.youtube.com/watch?v=...")
    e.html, e.title, e.thumbnail_url, e.width, e.height, e.type  # photo|video|link|rich
except EmbedException:
    pass
```

### Configuring finders

```python
from wagtail.embeds.oembed_providers import youtube, vimeo

WAGTAILEMBEDS_FINDERS = [
    {"class": "wagtail.embeds.finders.facebook",
     "app_id": "...", "app_secret": "..."},
    {"class": "wagtail.embeds.finders.instagram",
     "app_id": "...", "app_secret": "..."},
    {"class": "wagtail.embeds.finders.oembed",
     "providers": [youtube, vimeo],
     "options": {"scheme": "https"}},
    {"class": "wagtail.embeds.finders.oembed"},  # catch-all
]
```

Embedly:
```python
WAGTAILEMBEDS_FINDERS = [{"class": "wagtail.embeds.finders.embedly", "key": "API_KEY"}]
```

Custom provider:
```python
custom = {
    "endpoint": "https://video.example.com/oembed",
    "urls": [r"^https?://(?:www\.)?video\.example\.com/.+$"],
}
```

### Custom finder class

```python
from wagtail.embeds.finders.base import EmbedFinder

class MyFinder(EmbedFinder):
    def __init__(self, **options):
        self.options = options

    def accept(self, url):
        return "myhost.com" in url

    def find_embed(self, url, max_width=None):
        return {
            "title": "...",
            "author_name": "...",
            "provider_name": "MyHost",
            "type": "video",
            "thumbnail_url": "...",
            "width": 640, "height": 360,
            "html": "<iframe src='...'></iframe>",
        }
```
Register: `WAGTAILEMBEDS_FINDERS = [{"class": "path.to.MyFinder"}]`.

### Embed model + maintenance

`Embed` model caches results. Safe to truncate/`./manage.py purge_embeds`; regenerates on next render. Use `omitscript: True` (Facebook/Instagram options) to strip `<script>` tags.

## Tagging

Uses `django-taggit` + `django-modelcluster`. Modelcluster keeps tags in memory until save (needed for previews/revisions).

### Page tagging

```python
from django.db import models
from modelcluster.fields import ParentalKey
from modelcluster.contrib.taggit import ClusterTaggableManager
from taggit.models import TaggedItemBase
from wagtail.models import Page
from wagtail.admin.panels import FieldPanel

class BlogPageTag(TaggedItemBase):
    content_object = ParentalKey(
        "blog.BlogPage", on_delete=models.CASCADE, related_name="tagged_items"
    )

class BlogPage(Page):
    tags = ClusterTaggableManager(through=BlogPageTag, blank=True)
    promote_panels = Page.promote_panels + [FieldPanel("tags")]
```

### Querying

```python
tag = request.GET.get("tag")
qs = BlogPage.objects.live()
if tag:
    qs = qs.filter(tags__name=tag)
```

Template:
```django
{% for tag in page.tags.all %}
  <a href="{% pageurl blog_index %}?tag={{ tag }}">{{ tag }}</a>
{% endfor %}
```

### Custom tag model (isolated tag pool)

```python
from taggit.models import TagBase, ItemBase

class BlogTag(TagBase):
    class Meta:
        verbose_name = "blog tag"
    free_tagging = False   # restrict editors to pre-existing tags

class TaggedBlog(ItemBase):
    tag = models.ForeignKey(BlogTag, related_name="tagged_blogs",
                            on_delete=models.CASCADE)
    content_object = ParentalKey("blog.BlogPage",
                                 on_delete=models.CASCADE,
                                 related_name="tagged_items")

class BlogPage(Page):
    tags = ClusterTaggableManager(through=TaggedBlog, blank=True)
```

Register `BlogTag` as a snippet to allow admins to manage/delete tags.

### Snippet tagging

With `RevisionMixin`: use `ClusterTaggableManager` + `TaggedItemBase` on a `ClusterableModel`.
Without `RevisionMixin`: plain `TaggableManager` from `taggit` is fine.

## Image API viewset (headless)

```python
# api.py
from wagtail.api.v2.router import WagtailAPIRouter
from wagtail.images.api.v2.views import ImagesAPIViewSet

api_router = WagtailAPIRouter("wagtailapi")
api_router.register_endpoint("images", ImagesAPIViewSet)
```

## Gotchas

- **Custom Image/Document model migration**: switching `WAGTAILIMAGES_IMAGE_MODEL` / `WAGTAILDOCS_DOCUMENT_MODEL` on an existing project does NOT migrate existing rows. Set up before first upload, or write a data migration. Always use `get_image_model_string()` / `get_document_model_string()` in FKs.
- **Snippet mixin order matters**: `WorkflowMixin` requires both `RevisionMixin` + `DraftStateMixin`. `DraftStateMixin` requires `RevisionMixin`. Place `LockableMixin` before `RevisionMixin`. Last bases: `index.Indexed`, then `ClusterableModel` / `models.Model`.
- **RevisionMixin + M2M**: must inherit `ClusterableModel` and use `ParentalManyToManyField`, otherwise revisions silently drop M2M values.
- **After adding RevisionMixin / DraftStateMixin**: run migrations and call `instance.save_revision()` on existing rows.
- **DraftStateMixin in templates**: `Snippet.objects.all()` returns drafts too. Filter with `.live()` when rendering on the front-end.
- **`register_snippet` location**: put in `wagtail_hooks.py`, not at model-import time, to avoid AppRegistryNotReady.
- **`base_url_path` / `admin_url_namespace` are deprecated**: use `url_prefix` / `url_namespace`.
- **`SnippetChooserBlock("app.Model")` is lazy**: pass the dotted string (not the class) to avoid import-order issues.
- **`ImageBlock` vs `ImageChooserBlock`**: new code → `ImageBlock`. Existing `ImageChooserBlock` data auto-converts on next save when migrated to `ImageBlock`.
- **`{% image %}` requires a filter spec**: bare `{% image page.photo %}` is invalid; use `original` for native size.
- **Format conversion defaults drop alpha when targeting `jpeg`**: combine `format-jpeg` with `bgcolor-fff`.
- **Animated GIFs require Wand + ImageMagick installed system-wide**.
- **Focal-point crops too tight**: lower the `cN` value (`fill-200x200-c0` = no aggressive crop).
- **Rendition caching**: Wagtail uses a `renditions` cache; if stale, run `./manage.py wagtail_update_image_renditions --purge`.
- **Custom rendition cleanup**: deleting rendition rows does NOT delete files unless a `post_delete` signal calls `instance.file.delete(save=False)`.
- **`WAGTAILIMAGES_RENDITION_STORAGE`**: accepts a STORAGES alias (Django 4.2+) or a `Storage` subclass.
- **Custom image filter `vary_fields`**: list Image-model fields that should invalidate renditions when changed; otherwise renditions are cached forever per filter spec.
- **Document URLs**: `document.url` respects `WAGTAILDOCS_SERVE_METHOD` (perm checks); `document.file.url` bypasses Wagtail entirely.
- **`WAGTAILDOCS_SERVE_METHOD = "direct"`** disables Wagtail collection privacy on documents.
- **Inline vs attachment**: only MIME types in `WAGTAILDOCS_INLINE_CONTENT_TYPES` get `Content-Disposition: inline` under `serve_view`.
- **Embeds for Facebook/Instagram** require a Meta App with the "oEmbed Read" feature since Oct 2020.
- **Embed finder order matters**: finders run sequentially; place specific finders before generic `oembed`.
- **`get_embed` raises `EmbedException`** — wrap call sites.
- **Tags + revisions**: plain `taggit.TaggableManager` does NOT survive revisions/preview — use `ClusterTaggableManager` + `ClusterableModel` whenever the model has `RevisionMixin` (or is a `Page`).
- **`free_tagging = False`** on a custom `TagBase` prevents editors creating new tags inline.
- **`{% image %}` `as` variable returns a Rendition**, not the original Image; use `tmp.image` for original metadata.
- **`background_position_style` is CSP-safe**: returns just `x% y%` value; put it in `<style nonce>` or `data-` attr rather than inline `style=`.
