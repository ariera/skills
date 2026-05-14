# Wagtail Page Models — Reference

Wagtail 5+/6+/stable. Imports: `wagtail.models`, `wagtail.fields`, `wagtail.admin.panels`, `wagtail.search.index`.

## Page basics

Every page subclasses `wagtail.models.Page`. Inherited fields you must NOT redefine: `title`, `slug`, `seo_title`, `search_description`, `show_in_menus`, `live`, `first_published_at`, `last_published_at`, `latest_revision_created_at`, `url_path`, `path`, `depth`, `numchild`, `owner`, `locked`, `content_type`.

```python
from django.db import models
from wagtail.models import Page
from wagtail.fields import RichTextField
from wagtail.admin.panels import FieldPanel
from wagtail.search import index

class BlogPage(Page):
    intro = models.CharField(max_length=250, blank=True)
    body = RichTextField(blank=True)
    date = models.DateField("Post date")
    feed_image = models.ForeignKey(
        "wagtailimages.Image",
        null=True, blank=True,
        on_delete=models.SET_NULL,
        related_name="+",
    )

    content_panels = Page.content_panels + [
        FieldPanel("date"),
        FieldPanel("intro"),
        FieldPanel("body"),
    ]

    search_fields = Page.search_fields + [
        index.SearchField("intro"),
        index.SearchField("body"),
        index.FilterField("date"),
    ]

    class Meta:
        verbose_name = "blog page"
```

- `title`/`slug` come from `Page` — do not add them. Default `Page.content_panels` includes the title via `TitleFieldPanel`.
- Never use Django `Meta.ordering` on Page subclasses (breaks tree ordering) — use `.order_by()` on the queryset.
- `class Meta: abstract = True` is allowed; subclasses inherit fields/panels.

## Common fields

| Field | Module | Notes |
|---|---|---|
| `RichTextField` | `wagtail.fields` | WYSIWYG; `features=[...]` |
| `StreamField` | `wagtail.fields` | Block-based; pass `[(name, block), ...]` + `use_json_field=True` |
| `ForeignKey("wagtailimages.Image", ...)` | django | `on_delete=SET_NULL`, `related_name="+"` |
| `ForeignKey("wagtaildocs.Document", ...)` | django | Same |
| `ParentalKey` | `modelcluster.fields` | Child models pointing to parent Page |
| Standard Django fields | django | CharField, DateField, BooleanField, URLField, etc. |

Image FK pattern:

```python
feed_image = models.ForeignKey(
    "wagtailimages.Image", null=True, blank=True,
    on_delete=models.SET_NULL, related_name="+",
)
```

## Panels

`from wagtail.admin.panels import (...)`.

| Panel | Signature | Use |
|---|---|---|
| `FieldPanel` | `FieldPanel(field_name, widget=None, disable_comments=None, permission=None, read_only=False, required_on_save=None, heading=None, classname=None, help_text=None, icon=None, attrs=None)` | Standard field |
| `MultiFieldPanel` | `MultiFieldPanel(children=(), heading=None, classname=None, permission=None, help_text=None, icon=None)` | Group; `classname="collapsed"` collapses |
| `InlinePanel` | `InlinePanel(relation_name, panels=None, label="", min_num=None, max_num=None, heading=None, classname=None, help_text=None, icon=None)` | Edit related via `ParentalKey` reverse name |
| `FieldRowPanel` | `FieldRowPanel(children=(), heading=None, classname=None, permission=None)` | Horizontal row; `classname="col6"` on children |
| `HelpPanel` | `HelpPanel(content="", template="wagtailadmin/panels/help_panel.html", heading=None, classname=None, icon=None)` | Static text/HTML |
| `PageChooserPanel` | `PageChooserPanel(field_name, page_type=None, can_choose_root=False)` | For FK to Page; `page_type="app.Model"` or list |
| `TitleFieldPanel` | `TitleFieldPanel(field_name="title", apply_if_live=False, classname="title", placeholder=True, targets=["slug"])` | Default; auto-syncs slug |
| `PublishingPanel` | `PublishingPanel()` | In default `Page.settings_panels` |
| `MultipleChooserPanel` | `MultipleChooserPanel(relation_name, chooser_field_name, panels=None, ...)` | Bulk chooser |
| `ObjectList` | `ObjectList(children=(), heading="", classname=None)` | Single tab |
| `TabbedInterface` | `TabbedInterface([ObjectList, ...])` | Top-level edit handler |

All panels accept: `heading`, `classname`, `help_text`, `icon`, `attrs`.

### Defaults

```python
# Page.content_panels (effectively):
[TitleFieldPanel("title")]

# Page.promote_panels:
[
    MultiFieldPanel([FieldPanel("slug"), FieldPanel("seo_title"), FieldPanel("search_description")],
                    heading="For search engines"),
    MultiFieldPanel([FieldPanel("show_in_menus")], heading="For site menus"),
]

# Page.settings_panels:
[PublishingPanel(), ...]
```

Always extend, don't replace: `content_panels = Page.content_panels + [...]`.

### Overriding tabs (edit_handler)

```python
from wagtail.admin.panels import TabbedInterface, ObjectList, FieldPanel

class MyPage(Page):
    body = RichTextField()
    content_panels = Page.content_panels + [FieldPanel("body")]
    custom_panels = [FieldPanel("body")]
    promote_panels = Page.promote_panels

    edit_handler = TabbedInterface([
        ObjectList(content_panels, heading="Content"),
        ObjectList(custom_panels, heading="Custom"),
        ObjectList(promote_panels, heading="Promote"),
        ObjectList(Page.settings_panels, heading="Settings", classname="settings"),
    ])
```

Setting `edit_handler` overrides `content_panels`/`promote_panels`/`settings_panels` — they are ignored.

## Subpage/parent rules

```python
class BlogIndex(Page):
    subpage_types = ["blog.BlogPage"]       # only allowed children
    parent_page_types = ["home.HomePage"]   # only allowed parents
    max_count = 1                           # site-wide instance cap
    max_count_per_parent = 5                # per-parent cap
```

| Attr | Type | Meaning |
|---|---|---|
| `subpage_types` | `list[str]` | Allowed children. `[]` = no children |
| `parent_page_types` | `list[str]` | Allowed parents. `[]` = cannot be created at all |
| `max_count` | `int` | Total instances across the site |
| `max_count_per_parent` | `int` | Per parent page |
| `page_description` | `str` | Shown in admin page-type chooser |

Strings are `"app_label.ModelName"`.

## Orderable + InlinePanel (child related models)

```python
from django.db import models
from modelcluster.fields import ParentalKey
from wagtail.models import Orderable, Page
from wagtail.admin.panels import FieldPanel, InlinePanel

class BlogPageRelatedLink(Orderable):
    page = ParentalKey(
        "blog.BlogPage", on_delete=models.CASCADE, related_name="related_links",
    )
    name = models.CharField(max_length=255)
    url = models.URLField()
    panels = [FieldPanel("name"), FieldPanel("url")]

class BlogPage(Page):
    content_panels = Page.content_panels + [
        InlinePanel("related_links", label="Related links"),
    ]
```

- Parent FK must be `ParentalKey` (not `ForeignKey`).
- `Orderable` provides `sort_order` + admin drag-reorder.
- `related_name` is what `InlinePanel("related_name")` references.
- Reusable abstract: define fields in `class Meta: abstract = True`, subclass with concrete `ParentalKey`.

## Templates & context

Template lookup: `<app_label>/<model_name_snake_case>.html` (`BlogPage` → `blog/blog_page.html`). Override:

```python
class BlogPage(Page):
    template = "blog/custom_blog.html"
    ajax_template = "blog/blog_ajax.html"

    def get_template(self, request, *args, **kwargs):
        if request.GET.get("variant") == "alt":
            return "blog/blog_alt.html"
        return super().get_template(request, *args, **kwargs)
```

Context override:

```python
def get_context(self, request, *args, **kwargs):
    context = super().get_context(request, *args, **kwargs)
    context["entries"] = BlogPage.objects.child_of(self).live().order_by("-date")
    return context
```

Template variables:

| Var | Notes |
|---|---|
| `{{ page }}` | Current page (also `{{ self }}` in older code) |
| `{{ request }}` | Django request; `request.is_preview`, `request.preview_mode` |

Common tags/filters:

```django
{% load wagtailcore_tags wagtailimages_tags %}

{% pageurl page %}                       {# relative within site #}
{% fullpageurl page %}                   {# absolute #}
{% slugurl "some-slug" %}                {# lookup by slug #}
{% pageurl page.get_parent fallback='home' %}

{{ page.body|richtext }}

{% image page.feed_image fill-800x600 %}
{% image page.feed_image width-400 as img %}
{% picture page.feed_image format-{avif,webp,jpeg} fill-800x600 %}
{% srcset_image page.feed_image fill-{400x300,800x600} sizes="100vw" %}

{% wagtail_site as current_site %}
{% wagtailuserbar "top-right" %}

{% wagtailpagecache 500 "key" %}...{% endwagtailpagecache %}
```

For StreamField: `{% include_block page.body %}`, or loop with `{% for block in page.body %}{% include_block block %}{% endfor %}`.

## URL routing

URL composition: `site_root_url + page.url_path`. `url_path` is derived from slug + ancestor slugs; updated automatically on save/move.

### get_url / get_full_url / get_url_parts

```python
page.get_url(request=None, current_site=None)     # relative if same site, else absolute
page.get_full_url(request=None)                   # always absolute
page.get_url_parts(request=None)                  # -> (site_id, root_url, page_path)
```

Override `get_url_parts` to change a page's URL:

```python
def get_url_parts(self, request=None):
    site_id, root_url, page_path = super().get_url_parts(request=request)
    return (site_id, root_url, page_path + "extra/")
```

### custom_url

Setting `custom_url` short-circuits URL generation (used by `RoutablePageMixin`). Non-`None` `custom_url` makes `get_url` use it directly.

### set_url_path

```python
page.set_url_path(parent)  # recomputes self.url_path from parent.url_path + self.slug
```

Called automatically on save/move. Override for non-standard `url_path`:

```python
def set_url_path(self, parent):
    self.url_path = (parent.url_path if parent else "/") + self.slug + "/"
    return self.url_path
```

### route() and serve()

`route(request, path_components)` walks the tree; if `path_components` is non-empty, the default looks up a child with matching slug. Override to handle sub-paths on a single page:

```python
from wagtail.url_routing import RouteResult
from django.http import Http404

class Echoer(Page):
    def route(self, request, path_components):
        if path_components:
            return RouteResult(self, kwargs={"path_components": path_components})
        if self.live:
            return RouteResult(self)
        raise Http404

    def serve(self, request, path_components=[]):
        return render(request, self.template, {
            "page": self,
            "echo": " ".join(path_components),
        })
```

`serve(request, *args, **kwargs)` returns `HttpResponse`. Override for custom rendering:

```python
def serve(self, request):
    if request.GET.get("format") == "ical":
        resp = HttpResponse(export(self), content_type="text/calendar")
        resp["Content-Disposition"] = f"attachment; filename={self.slug}.ics"
        return resp
    return super().serve(request)
```

## RoutablePageMixin

```python
from wagtail.contrib.routable_page.models import RoutablePageMixin, path, re_path
from wagtail.models import Page

class EventIndex(RoutablePageMixin, Page):
    intro = RichTextField(blank=True)

    @path("")  # default — replaces normal page view
    def current_events(self, request):
        return self.render(request, context_overrides={
            "title": "Current events",
            "events": self.get_current_events(),
        })

    @path("past/")
    @path("archive/")                          # multiple decorators allowed
    def past_events(self, request):
        return self.render(
            request,
            context_overrides={"events": self.get_past_events()},
            template="events/past.html",
        )

    @path("year/<int:year>/")
    def events_for_year(self, request, year):
        return self.render(request, context_overrides={"year": year})

    @re_path(r"^year/(\d+)/count/$", name="year_count")
    def count_for_year(self, request, year):
        return JsonResponse({"count": 42})
```

- Add `RoutablePageMixin` **before** `Page` in MRO.
- `@path("")` overrides the default page serve.
- `self.render(request, context_overrides=None, template=None)` renders the page's normal template with extra context.

Reverse:

```python
page.reverse_subpage("events_for_year", args=(2015,))
page.reverse_subpage("year_count", kwargs={"year": 2015})
page.get_url() + page.reverse_subpage("events_for_year", args=(2015,))
```

Template tag:

```django
{% load wagtailroutablepage_tags %}
{% routablepageurl page "events_for_year" 2015 %}
{% routablefullpageurl page "events_for_year" 2015 %}
```

## Page queryset

`Page.objects` returns a `PageQuerySet` (instances of base class). Specific subclass managers (`BlogPage.objects`) return only that type.

| Method | Effect |
|---|---|
| `.live()` | `live=True` |
| `.not_live()` | `live=False` |
| `.public()` | Exclude pages in private (password-protected) sections |
| `.not_public()` | Only private |
| `.in_menu()` | `show_in_menus=True` |
| `.not_in_menu()` | `show_in_menus=False` |
| `.child_of(page)` | Direct children |
| `.not_child_of(page)` | |
| `.descendant_of(page, inclusive=False)` | All descendants |
| `.not_descendant_of(page, inclusive=False)` | |
| `.ancestor_of(page, inclusive=False)` | All ancestors |
| `.not_ancestor_of(page, inclusive=False)` | |
| `.sibling_of(page, inclusive=True)` | Same parent |
| `.not_sibling_of(page, inclusive=True)` | |
| `.type(*models)` | Instance of model or subclass |
| `.not_type(*models)` | |
| `.exact_type(*models)` | Exact match, no subclasses |
| `.not_exact_type(*models)` | |
| `.first_common_ancestor(include_self=False, strict=False)` | Closest shared ancestor |
| `.specific(defer=False)` | Resolve to subclass instances in min queries |
| `.defer_streamfields()` | Skip StreamField decode |
| `.unpublish()` | Bulk unpublish |

Examples:

```python
homepage.get_children().live().in_menu()
EventPage.objects.descendant_of(events_index).live().order_by("-date")
Page.objects.type(BlogPage).live().specific()
Page.objects.ancestor_of(current_page).child_of(homepage).first()  # current section
Page.objects.descendant_of(page, inclusive=True).unpublish()
```

### specific / specific_class / specific_deferred

```python
page = Page.objects.get(slug="foo")     # Page instance (base fields only)
page.specific                            # full subclass instance (extra query, cached)
page.specific_class                      # the class, no DB hit
page.specific_deferred                   # subclass instance with subclass fields deferred
qs.specific()                            # batch-resolve specific instances
qs.specific(defer=True)                  # equivalent to specific_deferred per row
```

`.specific` runs **one extra query per call** unless `.specific()` on a queryset was used. Result is cached on the instance.

### Custom managers

```python
from wagtail.models import PageManager, PageQuerySet

class EventQuerySet(PageQuerySet):
    def future(self):
        return self.filter(start_date__gte=timezone.now().date())

EventManager = PageManager.from_queryset(EventQuerySet)

class EventPage(Page):
    objects = EventManager()
```

Custom manager **must** subclass `PageManager` (not `Manager`).

## Page methods

### Tree navigation

| Method | Returns |
|---|---|
| `page.get_parent(update=False)` | Parent Page |
| `page.get_children()` | PageQuerySet of direct children |
| `page.get_descendants(inclusive=False)` | All descendants |
| `page.get_ancestors(inclusive=False)` | Ancestors (root first) |
| `page.get_siblings(inclusive=True)` | Siblings |
| `page.get_next_sibling()` / `get_prev_sibling()` | |
| `page.is_descendant_of(other)` / `is_ancestor_of(other)` | bool |

### Rendering hooks

| Method | Purpose |
|---|---|
| `get_context(request, *args, **kwargs)` | Build template context |
| `get_template(request, *args, **kwargs)` | Return template path |
| `get_admin_display_title()` | Title shown in admin |
| `serve(request, *args, **kwargs)` | Build response |
| `route(request, path_components)` | URL routing |
| `get_url(request=None, current_site=None)` | URL |
| `get_full_url(request=None)` | Absolute URL |
| `get_url_parts(request=None)` | `(site_id, root_url, page_path)` |
| `set_url_path(parent)` | Recompute `url_path` |

### Admin display title

```python
def get_admin_display_title(self):
    return f"{self.title} ({self.date:%Y-%m-%d})"
```

### Revisions

| Method/attr | Purpose |
|---|---|
| `page.save_revision(user=None, submitted_for_moderation=False, approved_go_live_at=None, changed=True, log_action=False, previous_revision=None, clean=True)` | Create draft revision; returns `Revision` |
| `page.latest_revision` | FK to most recent `Revision` |
| `page.latest_revision_created_at` | Timestamp |
| `page.has_unpublished_changes` | True if draft exists ahead of live |
| `revision.publish(user=None)` | Publish a revision |
| `page.copy(recursive=False, to=None, update_attrs=None, copy_revisions=True, keep_live=True, user=None, process_child_object=None, exclude_fields=None, log_action="wagtail.copy", reset_translation_key=True, _mpnode_attrs=None)` | Duplicate page |
| `page.copy_for_translation(locale, copy_parents=False, alias=False, exclude_fields=None)` | Localized copy |
| `page.unpublish(set_expired=False, commit=True, user=None, log_action="wagtail.unpublish")` | Unpublish |
| `page.move(target, pos=None, user=None)` | Move in tree |

### Timestamps

| Field | Meaning |
|---|---|
| `first_published_at` | Set on first publish; stable on republish |
| `last_published_at` | Updated on every publish |
| `latest_revision_created_at` | Updated whenever a draft is saved (also on publish) |

### Workflow

| Attr | Meaning |
|---|---|
| `page.workflow_in_progress` | bool — workflow active |
| `page.current_workflow_state` | `WorkflowState` or `None` |
| `page.current_workflow_task` | Current task |
| `page.locked` | bool |
| `page.locked_by`, `page.locked_at` | Who/when |

## Preview

```python
class BlogPage(Page):
    preview_modes = [
        ("", "Default"),
        ("email", "Email preview"),
    ]

    def get_preview_template(self, request, mode_name):
        if mode_name == "email":
            return "blog/blog_email.html"
        return super().get_preview_template(request, mode_name)

    def get_preview_context(self, request, mode_name):
        ctx = super().get_preview_context(request, mode_name)
        if mode_name == "email":
            ctx["is_email"] = True
        return ctx

    def serve_preview(self, request, mode_name):
        # Full override (rarely needed)
        return self.serve(request)
```

- Default `preview_modes = [("", _("Default"))]`.
- `request.is_preview` is `True` in preview; `request.preview_mode` carries `mode_name`.
- If only the template differs, just override `get_preview_template`.

## Gotchas

- **`parent_page_types` / `subpage_types` are not retroactive.** They only restrict admin creation of new pages; existing pages stay where they are. Migrations don't move them.
- **`Page.objects.get(...)` returns a base `Page` instance** — child-model fields aren't accessible. Use `.specific` or `.specific()` on the queryset, or query the subclass manager.
- **`.specific` triggers one extra query per call** unless `.specific()` was already applied. In templates, prefer `qs.specific()`.
- **`.specific_deferred` lazy-loads each subclass field** on access — efficient for lists when most fields aren't read, expensive if you touch many.
- **Don't add `title` or `slug` to a Page subclass** — they come from `Page`. Default `TitleFieldPanel` already syncs slug.
- **Don't use `Meta.ordering`** on Page subclasses (breaks tree ordering). Use `.order_by()` explicitly.
- **`ParentalKey` (not `ForeignKey`) is required** for child models edited via `InlinePanel`. `ForeignKey` won't save inline.
- **Child models need `on_delete=models.CASCADE`** on the `ParentalKey`.
- **Always extend default panels:** `content_panels = Page.content_panels + [...]`. Replacing loses the title field.
- **Setting `edit_handler` ignores `content_panels` / `promote_panels` / `settings_panels`** — compose them manually inside `TabbedInterface`.
- **`StreamField` requires `use_json_field=True`** in modern Wagtail.
- **`related_name="+"` on image/document FKs** — prevents reverse accessor pollution.
- **`max_count` / `max_count_per_parent` are enforced only in admin**, not on `.save()`.
- **`get_url()` requires a `request` for cross-site cases** — without it, URLs may be relative or guess the wrong site.
- **`url_path` ends with `/`** and includes a leading `/` (e.g. `/home/blog/post/`). Not the same as the public URL.
- **Search index changes need `update_index`** management command.
- **`copy()` keeps live by default** (`keep_live=True`).
- **`page.live` can be `True` while `has_unpublished_changes=True`** — published version exists plus pending drafts.
- **`RoutablePageMixin` must come before `Page`** in inheritance order.
- **`@path("")` overrides the normal page view** — without it, the page renders its template at the root URL but sub-routes still work.
- **In templates, prefer `{% pageurl page %}` over `{{ page.url }}`** — handles multi-site and missing values gracefully.
- **`Orderable` adds a `sort_order` field** — don't add your own.
- **`first_published_at` is preserved across republish**; use `last_published_at` for "updated" displays.
- **Permission checks aren't applied to `Page.objects` queries** — use `.live().public()` for public-facing views.
