# Wagtail StreamField — Reference

Wagtail 6+ (`use_json_field` defaults to True).

## StreamField basics

```python
from django.db import models
from wagtail.models import Page
from wagtail.fields import StreamField
from wagtail import blocks
from wagtail.admin.panels import FieldPanel
from wagtail.images.blocks import ImageBlock

class BlogPage(Page):
    body = StreamField(
        [
            ('heading', blocks.CharBlock(form_classname="title")),
            ('paragraph', blocks.RichTextBlock()),
            ('image', ImageBlock()),
        ],
        blank=True,
        use_json_field=True,   # default True since 5; required in 6+
        min_num=1,
        max_num=20,
        block_counts={
            'heading': {'min_num': 1, 'max_num': 3},
            'image':   {'max_num': 5},
        },
        collapsed=False,
    )

    content_panels = Page.content_panels + [FieldPanel('body')]
```

| StreamField kwarg | Effect |
|---|---|
| `block_types` (1st arg) | list of `(name, block)` OR a single `StreamBlock` subclass instance |
| `use_json_field=True` | stores as `JSONField` (mandatory in 6+) |
| `blank=True` | allow empty stream |
| `null=True` | rarely needed for JSON; prefer `blank=True` only |
| `min_num`, `max_num` | constrain total top-level blocks |
| `block_counts={name: {min_num, max_num}}` | per-child constraints |
| `collapsed=False` | render collapsed in admin |
| `default=[]` | empty stream default (NOT `None`) |
| `search_index=True` | include in search; pass `False` on subblocks to exclude |
| `verbose_name`, `help_text` | standard Django |

- Names are snake_case; they become `block.block_type` and template hooks.
- Field access: `page.body` (StreamValue), `page.body[0]` (StreamChild/BoundBlock).
- `index.SearchField('body')` works because StreamField recursively implements `get_searchable_content`. Set `search_index=False` on blocks (e.g. `pull_quote`) to skip.

## Built-in field blocks

All accept: `default`, `label`, `required` (default True), `help_text`, `validators`, `form_classname`, `form_attrs`, `group`, `icon`, `template`, `search_index`, `required_on_save`.

| Block | Extra kwargs | Notes |
|---|---|---|
| `CharBlock` | `max_length`, `min_length` | single-line `<input type=text>` |
| `TextBlock` | `max_length`, `min_length`, `rows=1` | textarea |
| `EmailBlock` | — | validates email |
| `IntegerBlock` | `min_value`, `max_value` | int |
| `FloatBlock` | `min_value`, `max_value` | float |
| `DecimalBlock` | `min_value`, `max_value`, `max_digits`, `decimal_places` | `Decimal` |
| `RegexBlock` | `regex` (positional), `error_messages`, `max_length`, `min_length` | text validated by regex |
| `URLBlock` | `max_length`, `min_length` | validates URL |
| `BooleanBlock` | — | `required=True` means MUST be ticked; usually pass `required=False` |
| `DateBlock` | `format` | date picker |
| `TimeBlock` | `format` | time picker |
| `DateTimeBlock` | `format` | datetime picker |
| `RichTextBlock` | `editor`, `features=[…]`, `max_length`, `min_length` | value is `RichText` (auto-renders) |
| `RawHTMLBlock` | `max_length`, `min_length` | UNESCAPED — trust users only |
| `BlockQuoteBlock` | `max_length`, `min_length` | wraps in `<blockquote>` |
| `ChoiceBlock` | `choices` (list or callable), `widget` | dropdown |
| `MultipleChoiceBlock` | `choices`, `widget` | multi-select; value is list |
| `PageChooserBlock` | `page_type` (str/list `'app.Model'`), `can_choose_root=False` | page picker |
| `DocumentChooserBlock` | — | from `wagtail.documents.blocks` |
| `ImageChooserBlock` | — | from `wagtail.images.blocks`; value is `Image` |
| `ImageBlock` (new, 6+) | `required` | from `wagtail.images.blocks`; alt text + decorative flag, BC-compat with `ImageChooserBlock` |
| `SnippetChooserBlock` | `target_model` (positional, snippet class), `required` | from `wagtail.snippets.blocks` |
| `EmbedBlock` | `max_width`, `max_height`, `max_length`, `min_length` | from `wagtail.embeds.blocks`; value is `EmbedValue` |
| `StaticBlock` | `admin_text`, `template` | non-editable; renders fixed template/string |

```python
from wagtail import blocks
from wagtail.images.blocks import ImageBlock, ImageChooserBlock
from wagtail.documents.blocks import DocumentChooserBlock
from wagtail.snippets.blocks import SnippetChooserBlock
from wagtail.embeds.blocks import EmbedBlock

blocks.CharBlock(max_length=120, required=True, help_text="Heading text")
blocks.RichTextBlock(features=['bold', 'italic', 'link', 'h2', 'ol', 'ul'])
blocks.ChoiceBlock(choices=[('left','Left'),('right','Right')], default='left')
blocks.PageChooserBlock(page_type=['blog.BlogPage', 'news.NewsPage'])
SnippetChooserBlock(target_model='myapp.Author')
blocks.StaticBlock(admin_text='Latest 5 posts (auto)', template='blocks/latest_posts.html')
blocks.RegexBlock(regex=r'^\d{3}-\d{4}$', error_messages={'invalid': 'Use NNN-NNNN'})
```

Subclassing `ChoiceBlock` for reuse:

```python
class DrinksChoiceBlock(blocks.ChoiceBlock):
    choices = [('tea', 'Tea'), ('coffee', 'Coffee')]
    class Meta:
        icon = 'cup'
```

## Structural blocks (StructBlock / StreamBlock / ListBlock)

### StructBlock — fixed group of named sub-blocks

```python
class PersonBlock(blocks.StructBlock):
    first_name = blocks.CharBlock()
    surname    = blocks.CharBlock()
    photo      = ImageBlock(required=False)
    bio        = blocks.RichTextBlock()

    class Meta:
        icon = 'user'
        label = 'Person'
        template = 'myapp/blocks/person.html'
        form_classname = 'struct-block person-block'
        form_template = 'myapp/admin/person_form.html'   # rare; overrides admin form HTML
        group = 'People'
        label_format = '{first_name} {surname}'          # admin preview label
        collapsed = False
        value_class = MyStructValueSubclass               # see below
        preview_value = {'first_name': 'Ada', 'surname': 'Lovelace', 'bio': ''}
        preview_template = 'myapp/previews/person.html'
        description = 'A person card with photo and bio.'
```

Inline form (no subclass):

```python
('person', blocks.StructBlock([
    ('first_name', blocks.CharBlock()),
    ('surname',    blocks.CharBlock()),
    ('photo',      ImageBlock(required=False)),
], icon='user', template='myapp/blocks/person.html'))
```

Custom `StructValue` for computed properties:

```python
class LinkStructValue(blocks.StructValue):
    def url(self):
        page = self.get('page')
        external = self.get('external_url')
        return page.url if page else external

class LinkBlock(blocks.StructBlock):
    page = blocks.PageChooserBlock(required=False)
    external_url = blocks.URLBlock(required=False)
    text = blocks.CharBlock()

    class Meta:
        value_class = LinkStructValue
        icon = 'link'
```

Template: `{{ value.url }}`, `{{ value.text }}`.

### StreamBlock — mixed sequence of differently-typed children

```python
class CarouselBlock(blocks.StreamBlock):
    image = ImageBlock()
    video = EmbedBlock()
    quote = blocks.RichTextBlock(features=['bold','italic'])

    class Meta:
        icon = 'image'
        min_num = 1
        max_num = 10
        block_counts = {'video': {'max_num': 2}}
        collapsed = True
        form_classname = 'carousel'
        required = False
        label_format = 'Carousel ({count} items)'
```

Inline: `blocks.StreamBlock([('image', ImageBlock()), ('video', EmbedBlock())], min_num=1)`.

### ListBlock — repeating sequence of ONE block type

```python
blocks.ListBlock(
    blocks.CharBlock(label='Ingredient'),
    default=[],
    collapsed=False,
    min_num=1,
    max_num=20,
    form_classname='ingredients-list',
    search_index=True,
)

# Pass a StructBlock as the child:
class GalleryImage(blocks.StructBlock):
    image = ImageBlock()
    caption = blocks.CharBlock(required=False)

gallery = blocks.ListBlock(GalleryImage(), label='Gallery')
```

Value iteration: each item is the child's native value (NOT a BoundBlock). Use `value.bound_blocks` for BoundBlocks.

## Custom blocks

### Block.Meta attributes (any block)

| Attr | Use |
|---|---|
| `icon` | admin icon name (`'image'`, `'snippet'`, `'doc-full'`, `'user'`, …) |
| `label` | human label |
| `group` | category heading in chooser |
| `classname` | CSS class on rendered admin block |
| `form_classname` | CSS class on admin form HTML |
| `form_attrs` | dict of HTML attrs |
| `template` | template path for frontend rendering |
| `default` | default value (mind mutable defaults!) |
| `required` | enforce non-empty |
| `validators` | list of Django validators |
| `label_format` | placeholder string referencing children: `'{title}'` |
| `collapsed` | initially collapsed in admin |
| `search_index` | include in search content extraction |
| `preview_value`, `preview_template`, `description` | preview UI |
| `required_on_save` | FieldBlock-only; enforce required even on draft save |
| `value_class` | StructBlock-only; override value type |

### Subclassing `Block` directly

```python
from wagtail import blocks

class ColourBlock(blocks.Block):
    """Stores a 6-hex string; renders a coloured swatch."""
    value_class = str

    class Meta:
        icon = 'tag'
        template = 'blocks/colour.html'
        default = '#ffffff'

    def get_form_state(self, value):
        return value or ''

    def value_from_form(self, value):
        return value.strip().lower()

    def to_python(self, value):       # JSON load
        return value

    def get_prep_value(self, value):  # JSON serialize
        return value

    def bulk_to_python(self, values): # optimised batch load
        return [self.to_python(v) for v in values]

    def get_searchable_content(self, value):
        return []   # colours aren't text

    def get_api_representation(self, value, context=None):
        return value

    def clean(self, value):
        import re
        if not re.fullmatch(r'#[0-9a-f]{6}', value or ''):
            from django.core.exceptions import ValidationError
            raise ValidationError('Must be a #RRGGBB hex colour.')
        return value

    def render_basic(self, value, context=None):
        return f'<span style="background:{value}">&nbsp;</span>'

    def deconstruct(self):
        path, args, kwargs = super().deconstruct()
        return path, args, kwargs
```

### Subclassing `FieldBlock` (wrap a Django form field)

```python
from django import forms
from wagtail.blocks.field_block import FieldBlock

class CountryBlock(FieldBlock):
    def __init__(self, required=True, help_text=None, **kwargs):
        self.field = forms.ChoiceField(
            choices=[('uk','UK'),('de','DE'),('fr','FR')],
            required=required, help_text=help_text,
        )
        super().__init__(**kwargs)

    class Meta:
        icon = 'site'
```

`FieldBlock` subclasses set `self.field = <Django form field>` in `__init__`. Validation, rendering, serialization come for free.

### `get_context` / dynamic templates

```python
import datetime

class EventBlock(blocks.StructBlock):
    title = blocks.CharBlock()
    date  = blocks.DateBlock()

    def get_context(self, value, parent_context=None):
        ctx = super().get_context(value, parent_context=parent_context)
        ctx['is_today'] = (value['date'] == datetime.date.today())
        return ctx

    def get_template(self, value=None, context=None):
        if value and value['date'] > datetime.date.today():
            return 'blocks/future_event.html'
        return 'blocks/event.html'
```

### `get_api_representation` for the v2 API

```python
class LinkBlock(blocks.StructBlock):
    page = blocks.PageChooserBlock(required=False)
    text = blocks.CharBlock()

    def get_api_representation(self, value, context=None):
        return {
            'url': value['page'].url if value['page'] else None,
            'text': value['text'],
        }
```

## Templates & rendering

Render the whole field:

```django
{% load wagtailcore_tags %}
{% include_block page.body %}
```

Iterate with custom switching:

```django
{% load wagtailcore_tags %}
{% for block in page.body %}
  {% if block.block_type == 'heading' %}
    <h2>{{ block.value }}</h2>
  {% else %}
    <section class="block-{{ block.block_type }}" id="{{ block.id }}">
      {% include_block block %}
    </section>
  {% endif %}
{% endfor %}
```

Per-block template (receives `value` plus surrounding context):

```django
{# myapp/blocks/person.html #}
{% load wagtailimages_tags %}
<div class="person">
  {% if value.photo %}{% image value.photo width-400 %}{% endif %}
  <h2>{{ value.first_name }} {{ value.surname }}</h2>
  <div>{{ value.bio }}</div>
</div>
```

Rules:
- `render_basic(value, context)` is fallback when no `template` set.
- `render(value, context)` orchestrates: builds context via `get_context`, picks template via `get_template`, falls back to `render_basic`.
- Extra context: `{% include_block block with extra='foo' only %}` (`only` drops ambient).
- `{% include_block block.value %}` — renders raw value (skips block's template hook for FieldBlocks but not StructBlock/StreamBlock).

## StreamValue / BoundBlock

`page.body` is a `StreamValue`. Iterating yields `StreamChild` (a BoundBlock subclass).

```python
sv = page.body
for child in sv:
    child.block        # the Block instance
    child.block_type   # 'heading'
    child.value        # native value
    child.id           # stable uuid (str)

sv.raw_data
# -> [{'type': 'heading', 'value': 'Hi', 'id': '...'}, ...]
```

Mutation:

```python
page.body[0] = ('heading', 'New title')
page.body.append(('paragraph', '<p>more</p>'))
del page.body[-1]
page.save()
```

Lookups:

```python
page.body.blocks_by_name('heading')         # list of BoundBlocks
page.body.first_block_by_name('image')      # BoundBlock or None
```

```django
{% for h in page.body.blocks_by_name.heading %}{{ h.value }}{% endfor %}
```

`BoundBlock` API: `.block`, `.value`, `.id`, `.prefix` (form prefix), `.errors`.

StructBlock value access:
- `value['child']` or `value.child` → native value (not a BoundBlock).
- `value.bound_blocks['child']` → BoundBlock (use for `{% include_block %}` that respects child template).

```django
{% if value.heading == 'Party!' %}
  {% include_block value.bound_blocks.heading %}
{% endif %}
```

ListBlock value: a `ListValue` (list-like). Iteration yields native values; use `value.bound_blocks` for BoundBlocks.

## Migrations

Schema migrations for StreamField changes do NOT migrate stored data — the DB column is just JSON. Run data migrations explicitly.

### Empty data migration

```bash
python manage.py makemigrations --empty blog
```

### `MigrateStreamData` operation

```python
# blog/migrations/0007_rename_field1.py
from django.db import migrations
from wagtail.blocks.migrations.migrate_operation import MigrateStreamData
from wagtail.blocks.migrations.operations import (
    RenameStreamChildrenOperation,
    RenameStructChildrenOperation,
    RemoveStreamChildrenOperation,
    RemoveStructChildrenOperation,
    StreamChildrenToListBlockOperation,
    StreamChildrenToStreamBlockOperation,
    StreamChildrenToStructBlockOperation,
    AlterBlockValueOperation,
)

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0006_previous'),
        ('wagtailcore', '0069_log_entry_jsonfield'),
    ]
    operations = [
        MigrateStreamData(
            app_name='blog',
            model_name='BlogPage',
            field_name='body',
            operations_and_block_paths=[
                (RenameStreamChildrenOperation(old_name='field1', new_name='block1'), ''),
                (RenameStructChildrenOperation(old_name='caption', new_name='alt'), 'image'),
                (RemoveStreamChildrenOperation(name='legacy_quote'), ''),
            ],
            # also applies to revisions and live/draft pages
        ),
    ]
```

### Block-path syntax

Dot notation pointing at the PARENT block whose value the operation transforms:

| Path | Targets |
|---|---|
| `""` | top-level StreamBlock |
| `"hero"` | direct child `hero` |
| `"section.heading"` | `heading` child of struct/stream `section` |
| `"gallery.item.caption"` | `caption` inside ListBlock `gallery` (`item` = list-child wrapper) |

### Custom operation

```python
from wagtail.blocks.migrations.operations import BaseBlockOperation

class TruncateOperation(BaseBlockOperation):
    def __init__(self, length):
        super().__init__()
        self.length = length

    def apply(self, block_value):
        # shape depends on parent block kind:
        # - non-structural: raw value
        # - StreamBlock: list of {type, value, id}
        # - StructBlock: dict by field name
        # - ListBlock: list of {type:'item', value, id}
        return block_value[: self.length]

    @property
    def operation_name_fragment(self):
        return f'truncate_{self.length}'
```

### Legacy ListBlock format (pre-2.16)

```python
from wagtail.blocks.migrations.utils import formatted_list_child_generator

def apply(self, block_value):
    for child in formatted_list_child_generator(block_value):
        ...
```

### Converting `RichTextField` → `StreamField` (no schema change)

```python
import json
from django.core.serializers.json import DjangoJSONEncoder
from django.db import migrations
import wagtail.blocks, wagtail.fields

def fwd(apps, _):
    M = apps.get_model('demo', 'BlogPage')
    for p in M.objects.all():
        p.body = json.dumps([{'type': 'rich_text', 'value': p.body}], cls=DjangoJSONEncoder)
        p.save()

def rev(apps, _):
    M = apps.get_model('demo', 'BlogPage')
    for p in M.objects.all():
        if p.body:
            p.body = ''.join(c['value'] for c in json.loads(p.body) if c['type']=='rich_text')
            p.save()

class Migration(migrations.Migration):
    dependencies = [('demo', '0001_initial')]
    operations = [
        migrations.RunPython(fwd, rev),
        migrations.AlterField(
            'BlogPage', 'body',
            wagtail.fields.StreamField(
                [('rich_text', wagtail.blocks.RichTextBlock())],
                use_json_field=True,
            ),
        ),
    ]
```

To also migrate revisions: iterate `wagtailcore.Revision` filtered by `content_type_id` + `object_id` and rewrite `revision.content` JSON.

Third-party `wagtail-streamfield-migration-toolkit` offers auto-detection assist.

## Validation

`clean(value)` is invoked on every block during form processing. Return cleaned value or raise an error.

### Plain ValidationError (block-level)

```python
from django.core.exceptions import ValidationError

class TwitterHandleBlock(blocks.CharBlock):
    def clean(self, value):
        value = super().clean(value)
        if value and not value.startswith('@'):
            raise ValidationError('Twitter handles must start with @.')
        return value
```

### `StructBlockValidationError` — per-child errors

```python
from wagtail.blocks.struct_block import StructBlockValidationError

class LinkBlock(blocks.StructBlock):
    page = blocks.PageChooserBlock(required=False)
    external_url = blocks.URLBlock(required=False)
    text = blocks.CharBlock()

    def clean(self, value):
        result = super().clean(value)
        errors = {}
        if not (result['page'] or result['external_url']):
            errors['external_url'] = ValidationError('Provide a page OR URL.')
        if result['page'] and result['external_url']:
            errors['page'] = ValidationError('Use only one of page/URL.')
        if errors:
            raise StructBlockValidationError(
                block_errors=errors,
                non_block_errors=ValidationError('Fix the link block.'),
            )
        return result
```

### `StreamBlockValidationError` / `ListBlockValidationError`

Use numeric-index keys:

```python
from wagtail.blocks.stream_block import StreamBlockValidationError

class GalleryStream(blocks.StreamBlock):
    image = ImageBlock()

    def clean(self, value):
        cleaned = super().clean(value)
        errors = {}
        for i, child in enumerate(cleaned):
            if child.block_type == 'image' and not child.value:
                errors[i] = ValidationError('Image required.')
        if errors:
            raise StreamBlockValidationError(block_errors=errors)
        return cleaned
```

### Draft vs publish: `is_deferred_validation`

```python
def clean(self, value):
    result = super().clean(value)
    if not self.is_deferred_validation:
        if not result['title']:
            raise ValidationError('Title required for publish.')
    return result
```

- Set `required_on_save=True` on a `FieldBlock` to enforce required even on draft.
- `Page.full_clean()` does NOT validate StreamField — validation runs through the form's `BlockField`. Test with the admin form or `block.clean(value)` directly.

## Rich text & Draftail

### `RichTextField` vs `RichTextBlock`

| | `RichTextField` (`wagtail.fields`) | `RichTextBlock` (`wagtail.blocks`) |
|---|---|---|
| Storage | DB text column | inside StreamField JSON |
| Template render | `{{ page.body|richtext }}` (filter required) | `{{ value }}` auto-expands |
| Features kwarg | `features=[…]` | `features=[…]` |
| Use case | single rich-text body | one of many block types |

```python
from wagtail.fields import RichTextField

class MyPage(Page):
    summary = RichTextField(features=['bold','italic','link'], blank=True)
```

### Internal storage format

```html
<a linktype="page" id="3">Contact us</a>
<embed embedtype="image" id="10" alt="..." format="left"/>
```

Render outside a template:

```python
from wagtail.rich_text import expand_db_html
html = expand_db_html(page.summary)
```

### Default features list

Identifiers: `'h1'..'h6'`, `'bold'`, `'italic'`, `'link'`, `'ol'`, `'ul'`, `'hr'`, `'document-link'`, `'image'`, `'embed'`, `'code'`, `'superscript'`, `'subscript'`, `'strikethrough'`, `'blockquote'`.

```python
blocks.RichTextBlock(features=['bold','italic','link','ol','ul'])
```

### Adding to the default feature set globally

```python
from wagtail import hooks

@hooks.register('register_rich_text_features')
def make_h1_default(features):
    features.default_features.append('h1')
```

### Extending Draftail — custom inline style

```python
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import InlineStyleElementHandler
from wagtail import hooks

@hooks.register('register_rich_text_features')
def register_mark_feature(features):
    feature_name = 'mark'
    type_ = 'MARK'
    tag = 'mark'

    control = {
        'type': type_,
        'label': '☆',
        'description': 'Mark',
    }

    features.register_editor_plugin(
        'draftail', feature_name, draftail_features.InlineStyleFeature(control)
    )

    features.register_converter_rule('contentstate', feature_name, {
        'from_database_format': {tag: InlineStyleElementHandler(type_)},
        'to_database_format':   {'style_map': {type_: tag}},
    })

    features.default_features.append('mark')
```

### Custom block feature

```python
from wagtail.admin.rich_text.converters.html_to_contentstate import BlockElementHandler

@hooks.register('register_rich_text_features')
def register_helptext_feature(features):
    features.register_editor_plugin(
        'draftail', 'help-text',
        draftail_features.BlockFeature(
            {'type': 'help-text', 'label': 'Help', 'description': 'Help text'},
            css={'all': ['help-text.css']},
        ),
    )
    features.register_converter_rule('contentstate', 'help-text', {
        'from_database_format': {'div[class=help-text]': BlockElementHandler('help-text')},
        'to_database_format': {'block_map': {
            'help-text': {'element': 'div', 'props': {'class': 'help-text'}},
        }},
    })
```

### Custom entity feature (skeleton)

```python
from draftjs_exporter.dom import DOM
from wagtail.admin.rich_text.converters.html_to_contentstate import InlineEntityElementHandler

def stock_decorator(props):
    return DOM.create_element('span', {'data-stock': props['stock']}, props['children'])

class StockEntityElementHandler(InlineEntityElementHandler):
    mutability = 'IMMUTABLE'
    def get_attribute_data(self, attrs):
        return {'stock': attrs['data-stock']}

@hooks.register('register_rich_text_features')
def register_stock_feature(features):
    features.register_editor_plugin(
        'draftail', 'stock',
        draftail_features.EntityFeature(
            {'type': 'STOCK', 'label': '$', 'description': 'Stock symbol'},
            js=['stock.js'], css={'all': ['stock.css']},
        ),
    )
    features.register_converter_rule('contentstate', 'stock', {
        'from_database_format': {'span[data-stock]': StockEntityElementHandler('STOCK')},
        'to_database_format': {'entity_decorators': {'STOCK': stock_decorator}},
    })
```

Companion JS registers via `window.draftail.registerPlugin({type, source, decorator}, 'entityTypes')`.

| Kind | Multiple per range | Handler | Feature class |
|---|---|---|---|
| Inline style | yes | `InlineStyleElementHandler` | `InlineStyleFeature` |
| Block | no | `BlockElementHandler` | `BlockFeature` |
| Entity | no | `InlineEntityElementHandler` | `EntityFeature` |

## Common patterns

### Image + caption struct

```python
class CaptionedImage(blocks.StructBlock):
    image = ImageBlock()
    caption = blocks.CharBlock(required=False, max_length=255)
    attribution = blocks.CharBlock(required=False)

    class Meta:
        icon = 'image'
        template = 'blocks/captioned_image.html'
        label_format = 'Image: {caption}'
```

### Call-to-action

```python
class CTABlock(blocks.StructBlock):
    text  = blocks.CharBlock(max_length=80)
    page  = blocks.PageChooserBlock(required=False)
    url   = blocks.URLBlock(required=False)
    style = blocks.ChoiceBlock(choices=[('primary','Primary'),('secondary','Secondary')], default='primary')

    class Meta:
        icon = 'plus'
        template = 'blocks/cta.html'
        label_format = 'CTA: {text}'
        value_class = LinkStructValue
```

### Section with nested stream content

```python
class SectionBlock(blocks.StructBlock):
    heading = blocks.CharBlock()
    content = blocks.StreamBlock([
        ('paragraph', blocks.RichTextBlock()),
        ('image', ImageBlock()),
        ('cta', CTABlock()),
    ], min_num=1)

    class Meta:
        template = 'blocks/section.html'
        icon = 'placeholder'
```

### Conditional rendering with `get_template`

```python
class HeroBlock(blocks.StructBlock):
    style = blocks.ChoiceBlock(choices=[('dark','Dark'),('light','Light')])
    title = blocks.CharBlock()

    def get_template(self, value=None, context=None):
        return f'blocks/hero_{value["style"]}.html'
```

## Gotchas

- **`use_json_field=True` is REQUIRED in Wagtail 6+.** Older code without it raises a system check.
- **`null=True` is almost never needed.** `JSONField` stores `[]` for empty. Prefer `blank=True, default=list`.
- **NEVER use a mutable `default` on a `Block.Meta` you mutate.** Use `default=list` (callable) not `default=[]`.
- **`BooleanBlock(required=True)` means the checkbox MUST be ticked.** For optional checkboxes always pass `required=False`.
- **`page.full_clean()` skips StreamField validation.** Validation runs in the form (`BlockField`).
- **`block.value` in iteration is a `BoundBlock` at top level, NATIVE inside StructBlock/ListBlock.** Use `value.bound_blocks.x` to get a BoundBlock for child rendering with templates.
- **`{% include_block value.x %}` strips a FieldBlock's template** because raw value lost its block reference; StructBlock/StreamBlock retain it.
- **Migrations:** Schema migration after changing block list is harmless; data migration is your job.
- **Block-paths target the PARENT block's value**, not the block being renamed/removed.
- **`label_format` only works on StructBlock/StreamBlock**. `'{title}'`, `'Card: {heading} ({count} items)'`.
- **`get_searchable_content` must return a list of strings.**
- **`deconstruct()` is needed for custom blocks with `__init__` args** so Django can serialize them into migrations.
- **`RichTextBlock` features list filters BOTH toolbar and stored content.** Removing a feature later does NOT strip it from existing data.
- **Rich text values from `RichTextField` need `|richtext`** filter; `RichTextBlock` values do NOT.
- **`RawHTMLBlock` is unescaped.** Restrict editor permissions before exposing.
- **`ImageBlock` (6+) vs `ImageChooserBlock`:** `ImageBlock` adds alt-text + decorative flag, JSON-compatible with `ImageChooserBlock` data. Prefer `ImageBlock` for new code.
- **`SnippetChooserBlock` requires the model class or `'app.Model'`** as the first positional arg.
- **Streams render top-level via `{% include_block page.body %}`** — but each child still needs its template for per-block markup; otherwise `render_basic` is used.
- **`StaticBlock` value is `None` by default** — its template/admin_text supplies the content.
- **`block_counts` does NOT validate top-level totals** — use `min_num`/`max_num`.
- **Adding a new child block name to a `StreamBlock` doesn't break data** (unknown types ignored on load), but RENAMING does — write a migration.
- **`StructValue` subclasses must be top-level importable** (migrations + pickling); don't define inside functions.
- **`search_index=False` on a parent block** stops descent into its children for search content extraction.
- **`form_classname` (Meta) ≠ `form_classname` kwarg on FieldBlocks** — both exist; FieldBlock's controls the input widget, StructBlock's controls the surrounding form wrapper.
