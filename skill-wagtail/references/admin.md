# Wagtail Admin Extension — Reference

Targets Wagtail v6+. API stability for `extending/*` is weaker than core — re-verify on upgrades.

## wagtail_hooks.py basics

- Auto-discovered in every app in `INSTALLED_APPS`. Put all `@hooks.register` calls there.
- Two registration styles:

```python
from wagtail import hooks

@hooks.register('hook_name')
def my_callback(*args, **kwargs):
    ...

# Explicit ordering (lower runs earlier; negatives run before core)
@hooks.register('hook_name', order=1)
def later_callback(*args, **kwargs):
    ...

# Programmatic (e.g. AppConfig.ready())
hooks.register('hook_name', my_callback)
```

- Temporary registration (tests):

```python
from wagtail import hooks

@hooks.register_temporarily('before_edit_page', my_fn)
def test_thing(): ...

with hooks.register_temporarily([('hook_a', fn_a), ('hook_b', fn_b)]):
    ...
```

- Ordering: positive int runs after Wagtail's internal hooks; negative int runs before. Default order = `INSTALLED_APPS` order.
- Callbacks returning `HttpResponse` from `before_*` / `after_*` hooks short-circuit Wagtail's view.

## Hook reference (big table)

| Hook | When fired | Callback signature | Returns / notes |
|---|---|---|---|
| `register_admin_urls` | Admin URL config build | `() -> list[URLPattern]` | List of `django.urls.path(...)`. Mounted under `/admin/`. |
| `register_admin_viewset` | Admin init | `() -> ViewSet \| ViewSetGroup \| list` | Preferred over `register_admin_urls` for grouped views. |
| `register_admin_menu_item` | Admin init | `() -> MenuItem` | New sidebar entry. |
| `register_settings_menu_item` | Admin init | `() -> MenuItem` | Entry under Settings submenu. |
| `register_reports_menu_item` | Admin init | `() -> MenuItem` | Entry under Reports submenu. |
| `register_help_menu_item` | Admin init | `() -> MenuItem` | Entry under Help submenu. |
| `register_admin_search_area` | Admin init | `() -> SearchArea` | Search shortcut in admin header. |
| `register_account_menu_item` | Account page render | `(request) -> dict` | `{'url','label','help_text'}`. |
| `register_account_settings_panel` | Account settings render | class subclassing `BaseSettingsPanel` | See custom account settings. |
| `register_group_permission_panel` | Group edit form render | `() -> Form class` | Form with `save`, `is_valid`, `as_admin_panel`. |
| `register_permissions` | Group permission picker | `() -> Permission queryset` | Permissions selectable in Groups admin. |
| `register_user_listing_buttons` | User list row | `(user, request_user)` generator | Yield `Button`/`ListingButton`. |
| `register_page_listing_buttons` | Explorer row | `(page, user, next_url=None)` generator | Yield `ListingButton`. |
| `register_page_listing_more_buttons` | "More" dropdown | `(page, user, next_url=None)` generator | Yield `Button`. |
| `register_page_header_buttons` | Page editor / explorer header | `(page, user, view_name, next_url=None)` generator | `view_name` in `{'index','edit'}`. |
| `register_page_action_menu_item` | Page editor action menu | `() -> ActionMenuItem` | Subclass `ActionMenuItem`. |
| `register_snippet_listing_buttons` | Snippet list | `(snippet, user, next_url=None)` generator | |
| `register_snippet_action_menu_item` | Snippet editor action menu | `(model) -> ActionMenuItem` | |
| `register_bulk_action` | Admin init | class subclassing `BulkAction` | See custom bulk actions. |
| `register_log_actions` | Init | `(actions) -> None` | Mutate `actions` registry. |
| `register_rich_text_features` | Init | `(features) -> None` | Mutate `features` registry. |
| `register_image_operations` | Init | `() -> list[(name, Operation)]` | Filter operations for renditions. |
| `register_icons` | Init | `(icons) -> list[str]` | Append icon template names; returns full list. |
| `register_locale_actions` | i18n init | `(actions) -> list[(code, label, fn)]` | |
| `construct_main_menu` | Main menu render | `(request, menu_items)` | Mutate list; does NOT honour `is_shown` — to add, use `register_admin_menu_item`. |
| `construct_settings_menu` | Settings submenu render | `(request, menu_items)` | Mutate list. |
| `construct_reports_menu` | Reports submenu render | `(request, menu_items)` | Mutate list. |
| `construct_help_menu` | Help submenu render | `(request, menu_items)` | Mutate list. |
| `construct_homepage_panels` | Dashboard render | `(request, panels)` | Mutate list of `Component` instances. |
| `construct_homepage_summary_items` | Site summary bar | `(request, items)` | Mutate list of `SummaryItem`. |
| `construct_wagtail_userbar` | Front-end userbar render | `(request, items, page)` | Mutate items list. |
| `construct_page_action_menu` | After page action menu collected | `(menu_items, request, context)` | Cannot re-sort. |
| `construct_snippet_action_menu` | After snippet action menu collected | `(menu_items, request, context)` | |
| `construct_page_listing_buttons` | After explorer buttons collected | `(buttons, page, user, context=None)` | |
| `construct_snippet_listing_buttons` | After snippet buttons collected | `(buttons, snippet, user)` | |
| `construct_explorer_page_queryset` | Explorer render | `(parent_page, pages, request) -> qs` | |
| `construct_page_chooser_queryset` | Page chooser render | `(pages, request) -> qs` | |
| `construct_document_chooser_queryset` | Doc chooser render | `(documents, request) -> qs` | |
| `construct_image_chooser_queryset` | Image chooser render | `(images, request) -> qs` | |
| `construct_translated_pages_to_cascade_actions` | Unpublish w/ i18n | `(pages, action) -> dict` | Synced-tree only. |
| `before_create_page` | GET/POST on create view | `(request, parent_page, page_class)` | `HttpResponse` overrides. |
| `after_create_page` | After save | `(request, page)` | `HttpResponse` overrides redirect. |
| `before_edit_page` / `after_edit_page` | Edit view | `(request, page)` | |
| `before_delete_page` / `after_delete_page` | Delete view | `(request, page)` | Single-page only; not bulk. |
| `before_publish_page` / `after_publish_page` | Publish view | `(request, page)` | Not bulk; use signals for full coverage. |
| `before_unpublish_page` / `after_unpublish_page` | Unpublish view | `(request, page)` | |
| `before_copy_page` / `after_copy_page` | Copy view | `(request, page)` / `(request, page, new_page)` | |
| `before_move_page` / `after_move_page` | Move view | `(request, page, destination_page)` / `(request, page)` | |
| `before_convert_alias_page` / `after_convert_alias_page` | Alias convert | `(request, page)` | |
| `before_create_user` / `after_create_user` | User create | `(request)` / `(request, user)` | |
| `before_edit_user` / `after_edit_user` | User edit | `(request, user)` | |
| `before_delete_user` / `after_delete_user` | User delete | `(request, user)` | |
| `before_create_snippet` / `after_create_snippet` | Snippet create | `(request, model)` / `(request, instance)` | |
| `before_edit_snippet` / `after_edit_snippet` | Snippet edit | `(request, instance)` | |
| `before_delete_snippet` / `after_delete_snippet` | Snippet delete | `(request, instances)` | `instances` is a **list**. |
| `before_edit_setting` / `after_edit_setting` | Settings edit | `(request, instance)` | |
| `before_bulk_action` / `after_bulk_action` | Bulk action runs | `(request, action_type, objects, action_class_instance)` | |
| `before_serve_page` | Before `page.serve()` | `(page, request, serve_args, serve_kwargs)` | Return `HttpResponse` to skip. |
| `on_serve_page` | Page serve chain | `(next_serve_page) -> wrapper(...)` | Decorator-style middleware. |
| `before_serve_document` | Before doc served | `(document, request)` | Skipped if `WAGTAILDOCS_SERVE_METHOD='direct'`. |
| `insert_global_admin_css` | Every admin page | `()` | Return HTML `<link>` (use `format_html`). |
| `insert_global_admin_js` | Every admin page | `()` | Return HTML `<script>`. |
| `insert_editor_css` | Page/snippet/ModelViewSet edit | `()` | Also fires in styleguide. |
| `insert_editor_js` | Page/snippet/ModelViewSet edit | `()` | |
| `filter_form_submissions_for_user` | Form submission listing | `(user, queryset) -> qs` | Restrict access to form pages. |
| `describe_collection_contents` | Before collection delete | `(collection) -> dict \| None` | `{'count','count_text','url'?}`. |
| `get_avatar_url` | User avatar render | `(user, size) -> str \| None` | |

## Custom admin views (ViewSet/ViewSetGroup)

### Bare URL + view (older style)

```python
# views.py
from django.shortcuts import render
def index(request):
    return render(request, 'myapp/calendar/index.html', {})
```

```python
# wagtail_hooks.py
from django.urls import path, reverse
from wagtail import hooks
from wagtail.admin.menu import MenuItem
from .views import index

@hooks.register('register_admin_urls')
def register_calendar_url():
    return [path('calendar/', index, name='calendar')]

@hooks.register('register_admin_menu_item')
def register_calendar_menu_item():
    return MenuItem('Calendar', reverse('calendar'), icon_name='date')
```

### ViewSet (preferred)

```python
from wagtail.admin.viewsets.base import ViewSet
from django.urls import path
from .views import index, month

class CalendarViewSet(ViewSet):
    name = "calendar"
    add_to_admin_menu = True
    menu_label = "Calendar"
    icon = "date"

    def get_urlpatterns(self):
        return [
            path('', index, name='index'),
            path('month/', month, name='month'),
        ]

@hooks.register("register_admin_viewset")
def register_viewset():
    return CalendarViewSet()
```

URL reverse: `reverse('calendar:index')`.

### ViewSetGroup

```python
from wagtail.admin.viewsets.base import ViewSetGroup

class AgendaViewSetGroup(ViewSetGroup):
    menu_label = "Agenda"
    menu_icon = "table"
    items = (CalendarViewSet(), EventViewSet)   # instances or classes

@hooks.register("register_admin_viewset")
def register_viewset():
    return AgendaViewSetGroup()
```

### Useful `ViewSet` attributes

`name`, `url_prefix`, `url_namespace`, `icon`, `menu_icon`, `menu_label`, `menu_name`, `menu_order` (default `8999`), `menu_url`, `add_to_admin_menu`, `add_to_settings_menu`, `menu_item_class`, `menu_hook`. Methods: `on_register()`, `get_urlpatterns()`, `get_url_name(view_name)`, `get_menu_item(order=None)`.

### `ModelViewSet` (modern replacement for wagtail-modeladmin)

```python
from wagtail.admin.viewsets.model import ModelViewSet
from wagtail import hooks
from .models import Person

class PersonViewSet(ModelViewSet):
    model = Person
    form_fields = ["first_name", "last_name"]
    icon = "user"
    add_to_admin_menu = True
    list_display = ["first_name", "last_name"]
    list_filter = ["last_name"]
    list_export = ["first_name", "last_name"]
    search_fields = ["first_name", "last_name"]
    copy_view_enabled = False
    inspect_view_enabled = True
    template_prefix = "myapp/people/"

person_viewset = PersonViewSet("person")   # arg = name

@hooks.register("register_admin_viewset")
def register_viewset():
    return person_viewset
```

Key `ModelViewSet` attributes: `model`, `form_fields`/`exclude_form_fields`, `panels`/`edit_handler`, `ordering`, `sort_order_field`, `list_per_page` (20), `list_display`, `list_filter`, `list_export`, `filterset_class`, `export_headings`, `export_filename`, `search_fields`, `search_backend_name`, `copy_view_enabled` (True), `inspect_view_enabled` (False), `inspect_view_fields`/`inspect_view_fields_exclude`, `pk_path_converter` (`"int"|"uuid"|"str"`), `add_to_reference_index` (True), `index_view_class`, `add_view_class`, `edit_view_class`, `delete_view_class`, `usage_view_class`, `history_view_class`, `copy_view_class`, `inspect_view_class`.

Methods: `get_form_class(for_update=False)`, `get_edit_handler()`, `get_permissions_to_register()`.

### Sort-order field for drag-and-drop reorder

```python
class Employee(models.Model):
    full_name = models.CharField(max_length=100)
    sort_order = models.IntegerField(default=0, blank=True, db_index=True)

class EmployeeViewSet(ModelViewSet):
    model = Employee
    form_fields = ["full_name"]
    list_display = ["full_name"]
    sort_order_field = "sort_order"
    ordering = ["sort_order"]
```

Backfill migration:

```python
def populate_sort_order(apps, schema_editor):
    Employee = apps.get_model('myapp', 'Employee')
    for i, e in enumerate(Employee.objects.order_by('id')):
        e.sort_order = i
        e.save()
```

### `ChooserViewSet`

```python
from wagtail.admin.viewsets.chooser import ChooserViewSet

class PersonChooserViewSet(ChooserViewSet):
    model = "myapp.Person"      # or class
    icon = "user"
    choose_one_text = "Choose a person"
    choose_another_text = "Choose another person"
    edit_item_text = "Edit this person"
    form_fields = ["first_name", "last_name"]
    url_filter_parameters = ["country"]
    preserve_url_parameters = ["multiple", "country"]

person_chooser_viewset = PersonChooserViewSet("person_chooser")

PersonChooserWidget = person_chooser_viewset.widget_class
PersonChooserBlock  = person_chooser_viewset.get_block_class(
    name="PersonChooserBlock", module_path="myapp.blocks")
```

Linked-field filtering:

```python
FieldPanel('author', widget=PersonChooserWidget(linked_fields={
    'country': '#id_country',
    # equivalents:
    # 'country': {'selector': '#id_country'}
    # 'country': {'id': 'id_country'}
    # 'country': {'match': r'^id_blog_person_relationship-\d+-', 'append': 'country'}
}))
```

Non-Django data source (using `queryish`):

```python
import re
from queryish.rest import APIModel

class Pokemon(APIModel):
    class Meta:
        base_url = "https://pokeapi.co/api/v2/pokemon/"
        detail_url = "https://pokeapi.co/api/v2/pokemon/%s/"
        fields = ["id", "name"]
        pagination_style = "offset-limit"

class PokemonChooserViewSet(ChooserViewSet):
    model = Pokemon
    choose_one_text = "Choose a pokemon"
```

`ChooserViewSet` attributes: `model`, `icon`, `choose_one_text`, `choose_another_text`, `edit_item_text`, `per_page`, `preserve_url_parameters` (default `['multiple']`), `url_filter_parameters`, `create_action_label`, `create_action_clicked_label`, `creation_tab_label`, `search_tab_label`, `creation_form_class`, `form_fields`/`exclude_form_fields`, `register_widget` (True), `widget_class`, `widget_telepath_adapter_class`, `base_widget_class`, `base_block_class`. View classes: `choose_view_class`, `choose_results_view_class`, `chosen_view_class`, `chosen_multiple_view_class`, `create_view_class`. Methods: `get_object_list()`, `get_block_class(name, module_path)`.

### Generic views (used by ModelViewSet under the hood)

Importable from `wagtail.admin.views.generic`:
- `IndexView` — listing with filter/search/export.
- `CreateView`, `EditView`, `DeleteView` — form-driven.
- `HistoryView` — audit log listing for an object.
- `UsageView` — where an object is referenced.
- `InspectView` — read-only detail (opt-in).

Override via `ModelViewSet.*_view_class` attributes.

## Custom menu items

```python
from wagtail.admin.menu import (
    MenuItem, Menu, SubmenuMenuItem, AdminOnlyMenuItem,
)
from django.urls import reverse

@hooks.register('register_admin_menu_item')
def register_calendar_menu_item():
    return MenuItem(
        'Calendar', reverse('calendar'),
        icon_name='date',
        order=200,         # default 1000; lower = higher
        classname='',
        name='calendar',   # used in `construct_main_menu`
    )

# Submenu / nested
@hooks.register('register_admin_menu_item')
def register_calendar_submenu_item():
    submenu = Menu(items=[
        MenuItem('Calendar', reverse('calendar'), icon_name='date'),
        MenuItem('Current month', reverse('calendar-month'), icon_name='date'),
    ])
    return SubmenuMenuItem('Calendar', submenu, icon_name='date')

# Admin-only (superuser) variant
@hooks.register('register_reports_menu_item')
def admin_report():
    return AdminOnlyMenuItem("Server log", reverse('server_log'),
                             icon_name='warning', order=700)
```

To hide/remove items already in the menu:

```python
@hooks.register('construct_main_menu')
def hide_snippets_for_editors(request, menu_items):
    if not request.user.is_superuser:
        menu_items[:] = [i for i in menu_items if i.name != 'snippets']
```

## Custom dashboard

Add a panel to the home page:

```python
from wagtail.admin.ui.components import Component
from wagtail import hooks

class WelcomePanel(Component):
    order = 50
    template_name = 'myapp/panels/welcome.html'

    def get_context_data(self, parent_context):
        ctx = super().get_context_data(parent_context)
        ctx['username'] = parent_context['request'].user.username
        return ctx

@hooks.register('construct_homepage_panels')
def add_welcome_panel(request, panels):
    panels.append(WelcomePanel())
```

Add a summary item:

```python
from wagtail.admin.site_summary import SummaryItem

class EventsSummary(SummaryItem):
    order = 500
    template_name = 'myapp/summary/events.html'

    def get_context_data(self, parent_context):
        ctx = super().get_context_data(parent_context)
        ctx['total'] = EventPage.objects.count()
        return ctx

    def is_shown(self):
        return self.request.user.has_perm('myapp.view_event')

@hooks.register('construct_homepage_summary_items')
def add_events_summary(request, items):
    items.append(EventsSummary(request))
```

## Customizing edit handlers

```python
from wagtail.admin.panels import (
    TabbedInterface, ObjectList,
    FieldPanel, MultiFieldPanel, FieldRowPanel, InlinePanel,
    HelpPanel, TitleFieldPanel, PageChooserPanel,
    MultipleChooserPanel, FormSubmissionsPanel, PublishingPanel,
)

class BlogPage(Page):
    content_panels = [
        TitleFieldPanel('title', classname="title"),
        FieldPanel('date'),
        FieldPanel('body'),
        InlinePanel('related_links', label="Related links"),
    ]
    promote_panels = Page.promote_panels
    settings_panels = Page.settings_panels + [PublishingPanel()]

    edit_handler = TabbedInterface([
        ObjectList(content_panels, heading='Content'),
        ObjectList(Page.promote_panels, heading='Promote'),
        ObjectList(Page.settings_panels, heading='Settings'),
        ObjectList([FieldPanel('approval')],
                   heading='Admin only', permission="superuser"),
    ])
```

`permission` accepts a permission codename or `"superuser"`.

### Panel constructor parameters (common)

- `FieldPanel(field_name, widget=None, disable_comments=False, permission=None, read_only=False, required_on_save=False, attrs=None, classname='', heading='', help_text='', icon='')`
- `MultiFieldPanel(children, heading='', classname='', permission=None, attrs=None)`
- `InlinePanel(relation_name, panels=None, label='', min_num=None, max_num=None, attrs=None, heading='', classname='')` — emits DOM events `w-formset:ready`, `w-formset:added`, `w-formset:removed`.
- `FieldRowPanel(children, classname='')` — use `col1`..`col12` classname on children.
- `HelpPanel(content='', template=None, heading='', classname='')`
- `PageChooserPanel(field_name, page_type=None, can_choose_root=False)`
- `TitleFieldPanel(field_name, apply_if_live=True, classname='', placeholder='', targets=['slug'])`
- `MultipleChooserPanel(relation_name, chooser_field_name=..., panels=None, ...)`
- `FormSubmissionsPanel()` — for `AbstractEmailForm` pages.
- `PublishingPanel()`, `CommentPanel()`, `PrivacyModalPanel()` — pre-defined wrappers.

## Custom panels

Subclass `wagtail.admin.panels.Panel`. Render via inner `BoundPanel` (a Component).

```python
from wagtail.admin.panels import Panel

class ReadOnlyPanel(Panel):
    def __init__(self, attr, *args, **kwargs):
        self.attr = attr
        super().__init__(*args, **kwargs)

    def clone_kwargs(self):
        kwargs = super().clone_kwargs()
        kwargs['attr'] = self.attr
        return kwargs

    class BoundPanel(Panel.BoundPanel):
        template_name = 'myapp/panels/read_only.html'

        def get_context_data(self, parent_context=None):
            ctx = super().get_context_data(parent_context)
            ctx['value'] = getattr(self.instance, self.panel.attr, '')
            ctx['label'] = self.panel.attr
            return ctx
```

Lifecycle methods on `Panel`:
- `bind_to_model(model)` — returns a clone with `.model` set.
- `on_model_bound()` — override for model-aware init.
- `get_form_class()` — returns the ModelForm.
- `get_form_options()` — child panels return `{'fields': [...], 'widgets': {...}}` etc.
- `get_bound_panel(instance, form, request)` — returns `BoundPanel`.
- `clone()` / `clone_kwargs()` — for cloning into bound state.

`BoundPanel` implements the `Component` API (`render_html`, `get_context_data`, `template_name`, `media`).

## Custom action menus

A page or snippet editor's action menu (Save / Publish dropdown).

```python
from wagtail.admin.action_menu import ActionMenuItem
from wagtail import hooks

class GuacamoleMenuItem(ActionMenuItem):
    name = 'action-guacamole'
    label = "Guacamole"
    icon_name = 'cogs'
    classname = 'action-secondary'

    def get_url(self, context):
        return "https://example.com/?id=%d" % context['page'].id

    def is_shown(self, context):
        # context['view'] in {'create','edit','revisions_revert'}
        return context['view'] == 'edit' and context['request'].user.is_superuser

@hooks.register('register_page_action_menu_item')
def register_guacamole_menu_item():
    return GuacamoleMenuItem(order=10)

# Mutate menus after they are collected
@hooks.register('construct_page_action_menu')
def remove_submit_to_moderator(menu_items, request, context):
    menu_items[:] = [i for i in menu_items if i.name != 'action-submit']
```

Same pattern for snippets: `register_snippet_action_menu_item(model)` / `construct_snippet_action_menu`.

## Custom reports

```python
# views.py
from wagtail.admin.views.reports import ReportView, PageReportView
from wagtail.models import Page

class UnpublishedChangesReportView(PageReportView):
    page_title = "Pages with unpublished changes"
    header_icon = "doc-empty-inverse"
    index_url_name = "unpublished_changes_report"
    index_results_url_name = "unpublished_changes_report_results"
    list_export = PageReportView.list_export
    export_headings = {**PageReportView.export_headings}

    def get_queryset(self):
        return Page.objects.filter(has_unpublished_changes=True)

    def dispatch(self, request, *args, **kwargs):
        from wagtail.admin.auth import permission_denied
        if not request.user.is_superuser:
            return permission_denied(request)
        return super().dispatch(request, *args, **kwargs)
```

```python
# wagtail_hooks.py
from django.urls import path, reverse
from wagtail import hooks
from wagtail.admin.menu import AdminOnlyMenuItem
from .views import UnpublishedChangesReportView

@hooks.register('register_reports_menu_item')
def register_unpublished_changes_report_menu_item():
    return AdminOnlyMenuItem(
        "Pages with unpublished changes",
        reverse('unpublished_changes_report'),
        icon_name=UnpublishedChangesReportView.header_icon,
        order=700,
    )

@hooks.register('register_admin_urls')
def register_unpublished_changes_report_url():
    return [
        path('reports/unpublished-changes/',
             UnpublishedChangesReportView.as_view(),
             name='unpublished_changes_report'),
        path('reports/unpublished-changes/results/',
             UnpublishedChangesReportView.as_view(results_only=True),
             name='unpublished_changes_report_results'),
    ]
```

`ReportView` provides one-column listing + spreadsheet export. `PageReportView` adds default page columns. Override `get_queryset`; supply `list_export`, `export_headings`.

## Custom bulk actions

```python
from wagtail import hooks
from wagtail.admin.views.bulk_action import BulkAction
# Also: PageBulkAction, ImageBulkAction, DocumentBulkAction, UserBulkAction
# from wagtail.snippets.bulk_actions.snippet_bulk_action import SnippetBulkAction

@hooks.register('register_bulk_action')
class CustomArchiveAction(BulkAction):
    display_name = "Archive"
    aria_label = "Archive selected objects"
    action_type = "archive"
    template_name = "myapp/bulk_actions/confirm_archive.html"
    models = [MyModel]
    action_priority = 50
    classes = {"serious"}

    @classmethod
    def execute_action(cls, objects, **kwargs):
        n = 0
        for obj in objects:
            obj.archived = True
            obj.save(update_fields=['archived'])
            n += 1
        return n, 0   # (num_parent_objects, num_child_objects)

    def check_perm(self, obj):
        return self.request.user.has_perm('myapp.archive_mymodel')

    def get_success_message(self, num_parent, num_child):
        return f"{num_parent} object(s) archived"

    def get_execution_context(self):
        return {'actor_id': self.request.user.id}

    def get_context_data(self, **kwargs):
        ctx = super().get_context_data(**kwargs)
        ctx['extra'] = '...'
        return ctx
```

URL is constructed from `models` and `action_type`.

## Workflows & tasks

```python
from django.conf import settings
from django.db import models
from wagtail.models import Task, TaskState

class UserApprovalTaskState(TaskState):
    pass

class UserApprovalTask(Task):
    user = models.ForeignKey(settings.AUTH_USER_MODEL,
                             on_delete=models.SET_NULL, null=True)

    admin_form_fields = Task.admin_form_fields + ['user']
    admin_form_readonly_on_edit_fields = (
        Task.admin_form_readonly_on_edit_fields + ['user']
    )

    task_state_class = UserApprovalTaskState

    def get_actions(self, obj, user):
        # (action_name, verbose_name, requires_modal_data)
        if user == self.user:
            return [
                ('approve', "Approve", False),
                ('reject',  "Reject",  False),
                ('cancel',  "Cancel",  False),
            ]
        return []

    def on_action(self, task_state, user, action_name, **kwargs):
        if action_name == 'cancel':
            return task_state.workflow_state.cancel(user=user)
        return super().on_action(task_state, user, action_name, **kwargs)

    def get_form_for_action(self, action):
        return super().get_form_for_action(action)

    def user_can_access_editor(self, obj, user):
        return user == self.user

    def locked_for_user(self, obj, user):
        return user != self.user
```

Tasks register themselves automatically when subclasses of `Task` are imported.

## Audit log

```python
from wagtail.log_actions import log

log(instance=page,
    action='mypackage.custom_action',
    user=request.user,
    uuid=None,                 # groups related entries
    title=str(page),
    data={'make': {'it': 'so'}})
```

Custom log actions:

```python
from wagtail import hooks
from wagtail.log_actions import LogFormatter

@hooks.register('register_log_actions')
def register_my_actions(actions):
    actions.register_action(
        'mypackage.custom_action',
        label="Custom action",
        message="Performed custom action on '%(title)s'",
    )

    @actions.register_action('mypackage.custom_action_2')
    class CustomActionFormatter(LogFormatter):
        action = 'mypackage.custom_action_2'
        label = "Custom action 2"

        def format_message(self, log_entry):
            try:
                return f"Did {log_entry.data['what']}"
            except KeyError:
                return "Did something"
```

Register a custom log model:

```python
@hooks.register('register_log_actions')
def register_models(actions):
    actions.register_model(MyModel, MyModelLogEntry)
```

`LogContext` for batched logging:

```python
from wagtail.log_actions import LogContext

with LogContext(user=request.user):
    log(page, 'wagtail.edit')
    log(page, 'wagtail.publish')
```

Built-in log stores: `PageLogEntry`, `ModelLogEntry`, abstract `BaseLogEntry`.

## Customizing user form / login / branding

### Settings

```python
WAGTAIL_SITE_NAME = "My CMS"
WAGTAILADMIN_BASE_URL = "https://admin.example.com"
WAGTAILADMIN_LOGIN_URL = "/admin/login/"
WAGTAILADMIN_USER_LOGIN_FORM = "myapp.forms.MyLoginForm"
WAGTAILADMIN_USER_PASSWORD_RESET_FORM = "myapp.forms.MyPasswordResetForm"
WAGTAILADMIN_GLOBAL_PAGE_EDIT_CSS = "css/my-page-edit-overrides.css"
WAGTAIL_PASSWORD_REQUIRED_TEMPLATE = "myapp/password_required.html"
WAGTAIL_USER_EDIT_FORM = "myapp.forms.CustomUserEditForm"
WAGTAIL_USER_CREATION_FORM = "myapp.forms.CustomUserCreationForm"
WAGTAIL_USER_CUSTOM_FIELDS = ["country", "status"]
```

### Template-based branding

Create `templates/wagtailadmin/` in an app **listed before `wagtail.admin`** in `INSTALLED_APPS`.

```django
{# templates/wagtailadmin/base.html #}
{% extends "wagtailadmin/base.html" %}
{% load static %}
{% block branding_logo %}
    <img src="{% static 'images/custom-logo.svg' %}" alt="Custom" width="80" />
{% endblock %}
```

Branding blocks: `branding_logo`, `branding_favicon`, `branding_title`, `branding_login`, `branding_welcome`.

### Avatar

```python
@hooks.register('get_avatar_url')
def custom_avatar(user, size):
    return user.profile.avatar_url
```

Or override default image: `static/wagtailadmin/images/default-user-avatar.png` in an app before `wagtail.admin`.

### CSS theming (via `insert_global_admin_css`)

```css
:root {
    --w-font-sans: Inter, sans-serif;
    --w-font-mono: "Fira Code", monospace;
    --w-color-secondary-hue: 180;
    --w-density-factor: 0.9;
}
:root, .w-theme-light { --w-color-primary: #003366; }
.w-theme-dark { --w-color-primary: #66ccff; }
```

### Custom user model (full pattern)

```python
# myapp/models.py
from django.contrib.auth.models import AbstractUser
class User(AbstractUser):
    country = models.CharField(max_length=255)

# settings.py
AUTH_USER_MODEL = 'myapp.User'

# myapp/forms.py
from wagtail.users.forms import UserEditForm, UserCreationForm

class CustomUserEditForm(UserEditForm):
    class Meta(UserEditForm.Meta):
        fields = UserEditForm.Meta.fields | {"country"}

class CustomUserCreationForm(UserCreationForm):
    class Meta(UserCreationForm.Meta):
        fields = UserCreationForm.Meta.fields | {"country"}

# myapp/viewsets.py
from wagtail.users.views.users import UserViewSet as WagtailUserViewSet

class UserViewSet(WagtailUserViewSet):
    def get_form_class(self, for_update=False):
        return CustomUserEditForm if for_update else CustomUserCreationForm

# myproject/apps.py
from wagtail.users.apps import WagtailUsersAppConfig
class CustomUsersAppConfig(WagtailUsersAppConfig):
    user_viewset = "myapp.viewsets.UserViewSet"

# INSTALLED_APPS: replace 'wagtail.users' with 'myproject.apps.CustomUsersAppConfig'
```

### Custom group views

```python
# myapp/forms.py
from wagtail.users.forms import GroupForm as WagtailGroupForm
class GroupForm(WagtailGroupForm):
    adgroups = forms.ModelMultipleChoiceField(queryset=ADGroup.objects.all(),
                                              required=False)
    class Meta(WagtailGroupForm.Meta):
        fields = WagtailGroupForm.Meta.fields + ("adgroups",)
    def save(self, commit=True):
        instance = super().save()
        instance.adgroups.set(self.cleaned_data["adgroups"])
        return instance

# myapp/viewsets.py
from wagtail.users.views.groups import GroupViewSet as WagtailGroupViewSet
class GroupViewSet(WagtailGroupViewSet):
    def get_form_class(self, for_update=False):
        return GroupForm

# myproject/apps.py
class CustomUsersAppConfig(WagtailUsersAppConfig):
    group_viewset = "myapp.viewsets.GroupViewSet"
```

Group permission display order:

```python
def ready(self):
    from wagtail.users.permission_order import register
    register("gadgets.SprocketType", order=150)
```

### Custom account settings panel

```python
from wagtail.admin.views.account import BaseSettingsPanel
from wagtail import hooks

class CustomSettingsForm(forms.ModelForm):
    class Meta:
        model = get_user_model()
        fields = ["country"]

@hooks.register('register_account_settings_panel')
class CustomSettingsPanel(BaseSettingsPanel):
    name = 'custom'            # lowercase, no symbols
    title = "Custom settings"
    order = 500
    form_class = CustomSettingsForm
    form_object = 'user'       # 'user' or 'profile'
```

## Permissions

```python
from django.contrib.auth.models import Permission
from wagtail import hooks

@hooks.register('register_permissions')
def register_event_permissions():
    return Permission.objects.filter(
        content_type__app_label='myapp',
        codename__in=['add_event', 'change_event', 'delete_event', 'publish_event'],
    )
```

In a `ModelViewSet`, permissions are auto-registered.

To filter listing buttons by permission:

```python
from wagtail.admin import widgets as wagtailadmin_widgets

@hooks.register('register_page_listing_buttons')
def page_buttons(page, user, next_url=None):
    if user.has_perm('myapp.audit_page'):
        yield wagtailadmin_widgets.ListingButton(
            'Audit', f'/admin/audit/{page.id}/',
            icon_name='view', priority=10,
        )
```

## Forms

`WagtailAdminModelForm` gives best widgets per field automatically:

```python
from wagtail.admin.forms.models import WagtailAdminModelForm

class FeaturedImageForm(WagtailAdminModelForm):
    class Meta:
        model = FeaturedImage
```

Register a custom widget for a field type globally:

```python
class MyAppConfig(AppConfig):
    name = 'myapp'

    def ready(self):
        from django.db.models import ForeignKey
        from wagtail.admin.forms.models import register_form_field_override
        from .models import Video
        from .widgets import VideoChooser
        register_form_field_override(ForeignKey, to=Video,
                                     override={'widget': VideoChooser})
```

## Template components

`wagtail.admin.ui.components.Component` is the base. Must provide `render_html(parent_context=None) -> SafeString` and optionally a `media`.

```python
from wagtail.admin.ui.components import Component
from django.utils.html import format_html

class WelcomePanel(Component):
    template_name = 'myapp/panels/welcome.html'

    def get_context_data(self, parent_context):
        ctx = super().get_context_data(parent_context)
        ctx['username'] = parent_context['request'].user.username
        return ctx

    class Media:
        css = {'all': ('myapp/css/welcome.css',)}
        js  = ('myapp/js/welcome.js',)

# Fully inline:
class InlinePanel(Component):
    def render_html(self, parent_context):
        return format_html("<h1>{}</h1>", "Hello")
```

Render in a template:

```django
{% load wagtailadmin_tags %}
{% component panel %}
{% component panel with username=request.user.username %}
{% component panel with username=request.user.username only %}
{% component panel as panel_html %}
{{ panel_html }}
```

UI components shipped: `{% fragment %}`, `{% dialog %}`, `{% dialog_toggle %}`, `{% dropdown %}`, `{% dropdown_button %}`, `{% tooltip %}`. They map to Stimulus controllers `w-dialog`, `w-dropdown`, `w-tooltip`.

## Rich text features

```python
from wagtail import hooks

@hooks.register('register_rich_text_features')
def register_user_link(features):
    features.register_link_type(UserLinkHandler)        # LinkHandler subclass
    features.register_embed_type(MyEmbedHandler)        # EmbedHandler subclass
    features.register_editor_plugin('draftail', 'h1',
                                    draftail_features.BlockFeature(...))
    features.register_converter_rule('contentstate', 'h1', { ... })
    features.default_features.append('h1')
```

Two converters: `ContentstateConverter` (Draftail/Draft.js) and `EditorHTMLConverter` (HTML-with-data-attrs).

## Client-side / Stimulus

Inject JS/CSS:

```python
from django.utils.html import format_html, format_html_join
from django.templatetags.static import static

@hooks.register('insert_global_admin_css')
def global_css():
    return format_html('<link rel="stylesheet" href="{}">',
                       static('css/extra.css'))

@hooks.register('insert_global_admin_js')
def global_js():
    return format_html('<script src="{}"></script>',
                       static('js/extra.js'))

@hooks.register('insert_editor_js')
def editor_js():
    files = ['js/word-count-controller.js']
    return format_html_join(
        '\n', '<script src="{0}"></script>',
        ((static(f),) for f in files),
    )
```

Client globals:
- `window.wagtail.app` — Stimulus `WagtailApplication`.
- `window.StimulusModule` — Stimulus core (`Controller`).
- React/Draftail: `window.React`, `window.ReactDOM`, `window.FocusTrapReact`, `window.CSSTransitionGroup`, `window.DraftJS`, `window.Draftail`, `window.draftail.{DraftUtils, ModalWorkflowSource, ImageModalWorkflowSource}`, `window.wagtail.components.{Icon, Portal}`.

Register a Stimulus controller:

```javascript
class WordCountController extends window.StimulusModule.Controller {
    static values = { max: { default: 10, type: Number } };

    connect() { this.setupOutput(); this.updateCount(); }

    updateCount(event) {
        const value = (event ? event.target.value : this.element.value) || '';
        this.output.textContent =
            `${value.split(' ').length} / ${this.maxValue} words`;
    }

    disconnect() { this.output && this.output.remove(); }
}
window.wagtail.app.register('word-count', WordCountController);
```

Use it on a panel widget:

```python
FieldPanel('introduction', widget=forms.TextInput(attrs={
    'data-controller': 'word-count',
    'data-word-count-max-value': 5,
    'data-action': 'word-count#updateCount paste->word-count#updateCount',
}))
```

Custom widget with Stimulus + `Media`:

```python
import json
from django.forms import Media, TextInput

class ColorWidget(TextInput):
    def __init__(self, attrs=None, swatches=[], theme='large'):
        self.swatches = swatches; self.theme = theme
        super().__init__(attrs=attrs)

    def build_attrs(self, *args, **kwargs):
        attrs = super().build_attrs(*args, **kwargs)
        attrs['data-controller'] = 'color'
        attrs['data-color-theme-value'] = self.theme
        attrs['data-color-swatches-value'] = json.dumps(self.swatches)
        return attrs

    @property
    def media(self):
        return Media(js=['js/color-controller.js'], css={'all': [...]})
```

## Editor API (client-side)

Access the edit form:

```javascript
const editForm = document.querySelector('form[data-edit-form]');
const data = new FormData(editForm);
```

Panel registry — `window.wagtail.editHandler`:
- `panel.type` — Python class name string.
- `panel.prefix` — unique id used in HTML IDs.
- `panel.getPanelByName(name)` — descendant; null if not found.
- `PanelGroup.children` — array (ObjectList / TabbedInterface / FieldRowPanel / MultiFieldPanel).
- `FieldPanel.getBoundWidget()` — bound widget. Not available for some third-party widgets lacking a telepath `getByName` adapter.
- `FieldPanel.getErrorMessage()` / `setErrorMessage(msg|null)`.
- `InlinePanel.addForm()` — append a blank inline form.

Preview controller:

```javascript
const preview = window.wagtail.app.queryController('w-preview');
preview.extractContent();
preview.extractMetrics(content);
preview.runContentChecks();
```

## Icon registration

```python
@hooks.register('register_icons')
def register_icons(icons):
    return icons + ['myapp/icons/calendar.svg']
```

SVGs must be in `<symbol id="icon-...">` form.

## Gotchas

- `wagtail_hooks.py` is auto-discovered only if the app is in `INSTALLED_APPS`.
- `before_*` / `after_*` page/snippet hooks only fire for **single-object editor views**. Bulk actions and programmatic changes bypass them. Use Django signals (`post_save`, `wagtail.signals.{page_published, page_unpublished}`) for full coverage.
- `construct_main_menu` runs after items are filtered for visibility but **does not re-check `is_shown`** on items you add — use `register_admin_menu_item` for new items.
- `construct_*_action_menu` cannot change order. Reorder by rearranging the list itself.
- `MenuItem.name` is essential for `construct_*` removal hooks.
- `ViewSet` URL names are namespaced under `ViewSet.name`: reverse with `viewset_name:view_name`.
- For `ChooserViewSet`, `model="app.Model"` (string) avoids circular imports; `widget_class`/`get_block_class()` are accessed off the **instance**, not the class.
- `ModelViewSet` instance ctor arg (`PersonViewSet("person")`) sets the URL/menu `name` — positional, not kwarg.
- `sort_order_field` requires the integer column to exist on every row (data migration).
- Custom log models must be both `register_action`'d **and** `register_model`'d.
- `BaseSettingsPanel.name` must be lowercase, no symbols. Builtin panel orders are multiples of 100.
- Custom user model must be set up **before first migration**: `AUTH_USER_MODEL = 'myapp.User'` and `myapp` listed above `wagtail.users` in `INSTALLED_APPS`.
- Custom `WagtailUsersAppConfig` must replace `'wagtail.users'` in `INSTALLED_APPS` — don't keep both.
- Branding template overrides require the app to be **before** `wagtail.admin` in `INSTALLED_APPS`.
- `insert_editor_js` does NOT fire on the dashboard; use `insert_global_admin_js` for global behaviour.
- `BulkAction.models` must be exact classes; subclasses are not matched.
- `BulkAction.execute_action` is a `@classmethod` and must return `(num_parent_objects, num_child_objects)`.
- `Task` action tuples are `(action_name, verbose_name, requires_modal_data)`; if `requires_modal_data=True` implement `get_form_for_action(action)`.
- The `extending/*` APIs are **not** covered by the same stability guarantees as the rest of Wagtail — re-test on minor-version upgrades.
- Avoid jQuery — slated for removal. Prefer Stimulus + DOM events.
- `register_rich_text_features` callbacks must register both a converter rule (`contentstate` for Draftail) **and** an editor plugin.
- Hooks ordering: positive `order=` puts your callback **after** Wagtail's; negative **before**.
- `Component.Media` follows Django form Media syntax.
- `BoundPanel` is a `Component`; supply `template_name` on the inner class, not the outer Panel.
- `filter_form_submissions_for_user` must return a `Page` queryset (not Submission queryset).
