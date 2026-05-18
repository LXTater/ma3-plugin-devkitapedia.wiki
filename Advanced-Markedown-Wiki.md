# Page Title

<!-- Infobox: GitHub Markdown doesn't support floating tables.
     Use an HTML table for the closest approximation. -->
<table align="right" width="260" style="font-size:0.9em; margin:0 0 1em 1em;">
  <tr>
    <th colspan="2" align="center">Page Title</th>
  </tr>
  <tr><th>Version</th><td>1.0.0</td></tr>
  <tr><th>Author</th><td><a href="Author-Page">LXTater</a></td></tr>
  <tr><th>Platform</th><td>GrandMA3</td></tr>
  <tr><th>Language</th><td>Lua</td></tr>
  <tr><th>License</th><td>MIT</td></tr>
  <tr><th>Status</th><td><span style="color:green;">Active</span></td></tr>
  <tr><th>Source</th><td><a href="https://github.com/example/repo">GitHub</a></td></tr>
</table>

**Page Title** is a short, bold lead sentence that summarizes what this page is about.
This paragraph appears before any section headings and should stand alone as a quick summary.
A second sentence can provide extra context.

---

## Text Formatting

### Emphasis

*Italic text* is wrapped in single asterisks or single underscores.

**Bold text** is wrapped in double asterisks or double underscores.

***Bold and italic*** uses triple asterisks.

<u>Underlined text</u> uses the HTML `<u>` tag (GitHub Markdown renders it).

~~Strikethrough text~~ uses double tildes.

Text<sup>superscript</sup> uses the HTML `<sup>` tag. Text<sub>subscript</sub> uses `<sub>`.

`Inline code` uses backticks.

<span style="color:#58a6ff;">**Colored text**</span> uses an HTML `<span style="color:...">` tag.

<span style="background:#2d333b; color:#e6edf3; padding:2px 6px; border-radius:3px;">Highlighted block</span>

---

### Block Quotes & Pre-formatted Text

A fenced code block with no language tag renders as plain monospace:

```
This is plain monospace — no syntax highlighting.
Useful for short snippets or ASCII art.
```

A fenced code block with a language tag gets full syntax highlighting:

```lua
function example()
    -- Multi-line pre-formatted block
    local x = 42
    return x
end
```

Blockquote using `>`:

> This is a blockquote. Use it for callouts, notable quotes, or warnings.
> A second line in the same blockquote.

Nested blockquote:

> Outer quote.
>> Nested quote inside.

---

## Headings

GitHub Markdown renders H1 through H6 with `#` symbols.
Use H2 (`##`) as your top-level section heading inside a page,
since H1 is reserved for the page title.

### H3 Sub-section

#### H4 Sub-sub-section

##### H5 — Rarely needed

###### H6 — Deepest level

---

## Lists

### Unordered List

- First item
- Second item
  - Nested item (two spaces + dash)
  - Another nested item
    - Deeply nested (four spaces + dash)
- Third item

### Ordered List

1. Step one
2. Step two
   1. Sub-step A
   2. Sub-step B
3. Step three

### Mixed List

1. Ordered parent
   - Unordered child
   - Another unordered child
2. Back to ordered

### Task List

- [x] Completed task
- [ ] Incomplete task
- [ ] Another pending task

### Horizontal Rule

Use three dashes, asterisks, or underscores:

---

## Links

### Internal Wiki Links

GitHub Markdown wiki links use the full page name as the path:

[Home](Home)

[Back to Home](Home)

[API Methods](API/Methods)

### External Links

Bare URL (auto-linked): https://github.com

Named external link: [GitHub](https://github.com)

Link with title tooltip: [GitHub](https://github.com "Visit GitHub")

---

## Images

GitHub Markdown fully supports external image URLs — no upload required.

### Basic Image

![LXTater Logo](https://lxtater.com/wp-content/uploads/2026/03/TaterCircle.webp)

### Sized Image (HTML required for dimensions)

<img src="https://lxtater.com/wp-content/uploads/2026/03/TaterCircle.webp" width="200" height="200" alt="LXTater Logo">

### Image as a Link

[![LXTater Logo](https://lxtater.com/wp-content/uploads/2026/03/TaterCircle.webp)](https://lxtater.com)

### Floated Image with Caption (HTML)

<img src="https://lxtater.com/wp-content/uploads/2026/03/TaterCircle.webp" width="150" align="right" alt="LXTater Logo">

*Figure 1: Logo* — This paragraph wraps alongside the floated image.
Use `align="right"` on the img tag for a right float.
Add a `<br clear="all">` after to stop the wrap.

<br clear="all">

---

## Tables

### Basic Table

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Row 1, Col 1 | Row 1, Col 2 | Row 1, Col 3 |
| Row 2, Col 1 | Row 2, Col 2 | Row 2, Col 3 |

### Table with Alignment

| Name | Type | Version | Description |
|:-----|:----:|:-------:|-------------|
| Object API | Core | 3.9 | Access and manipulate MA3 objects directly. |
| Object Free API | Core | 3.9 | Interact with objects without direct handles. |
| Data Tree | Core | 1.8 | Navigate the MA3 data tree hierarchy. |
| Custom UI | UI | 2.0 | Build custom Lua-driven user interfaces. |

> Note: Markdown tables do not support colspan, rowspan, or per-cell background colors.
> Use an HTML `<table>` block for those features.

### HTML Table with Colspan / Rowspan

<table>
  <tr>
    <th colspan="3" align="center">Spanning Header (3 columns)</th>
  </tr>
  <tr>
    <th>A</th><th>B</th><th>C</th>
  </tr>
  <tr>
    <td rowspan="2">Tall Cell</td><td>Cell 1</td><td>Cell 2</td>
  </tr>
  <tr>
    <td>Cell 3</td><td>Cell 4</td>
  </tr>
</table>

### HTML Table with Color

<table width="100%">
  <tr>
    <th style="background:#1f6feb; color:#fff;">Status</th>
    <th style="background:#1f6feb; color:#fff;">Meaning</th>
  </tr>
  <tr>
    <td style="background:#2ea043; color:#fff; text-align:center;"><strong>Active</strong></td>
    <td>Feature is live and supported.</td>
  </tr>
  <tr>
    <td style="background:#d29922; color:#fff; text-align:center;"><strong>Beta</strong></td>
    <td>Feature is available but may change.</td>
  </tr>
  <tr>
    <td style="background:#f85149; color:#fff; text-align:center;"><strong>Deprecated</strong></td>
    <td>Feature will be removed in a future version.</td>
  </tr>
  <tr>
    <td style="background:#6e7681; color:#fff; text-align:center;"><strong>Planned</strong></td>
    <td>Feature is on the roadmap.</td>
  </tr>
</table>

---

## Code

### Inline Code

Use backticks for inline references like `gma.gui.confirm()`.

### Fenced Code Block (Plain)

```
-- No syntax highlighting
local x = 42
```

### Fenced Code Block (Syntax Highlighted)

GitHub Markdown supports fenced code blocks with language tags — no workaround needed:

```lua
-- GrandMA3 Lua Example
local function sayHello(name)
    gma.gui.confirm("Hello", name)
end

sayHello("World")
```

```lua
local function onExecute(display, btn)
    local pool = gma.show.getobj.handle("Sequence 1")
    if pool then
        gma.cmd("Go+ Sequence 1")
    end
end
```

Other supported language tags: `python`, `javascript`, `bash`, `json`, `xml`, `css`, `html`, `c`, `cpp`.

---

## Supported HTML Elements

GitHub Markdown allows a subset of HTML inline with Markdown content.

### Keyboard Keys

Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save. The `<kbd>` tag renders correctly in GitHub Markdown.

### Superscript / Subscript

E = mc<sup>2</sup> uses `<sup>`. H<sub>2</sub>O uses `<sub>`.

### Details / Summary (Collapsible)

GitHub Markdown supports `<details>` and `<summary>` natively:

<details>
<summary><strong>Click to expand this section</strong></summary>

This content is hidden until the user clicks the summary.
You can put any content here — text, code, even tables.

```lua
-- Hidden code example
local x = 1 + 1
```

</details>

### Definition List (HTML)

<dl>
  <dt><strong>Term One</strong></dt>
  <dd>First definition — describe the term here.</dd>
  <dt><strong>Term Two</strong></dt>
  <dd>Second definition — another explanation.</dd>
</dl>

### Callout Boxes (Blockquote method)

GitHub Markdown supports callout syntax natively with `[!NOTE]` style alerts:

> [!NOTE]
> This is a note callout. Renders with a blue info icon on GitHub.

> [!TIP]
> This is a tip callout. Renders with a green checkmark on GitHub.

> [!WARNING]
> This is a warning callout. Renders with an amber warning icon on GitHub.

> [!CAUTION]
> This is a caution/danger callout. Renders with a red icon on GitHub.

> [!IMPORTANT]
> This is an important callout. Renders with a purple icon on GitHub.

---

## Special Characters & Entities

Standard HTML entities work in GitHub Markdown:

| Entity | Renders As | Entity | Renders As |
|--------|-----------|--------|-----------|
| `&delta;` | &delta; | `&Delta;` | &Delta; |
| `&euro;` | &euro; | `&pound;` | &pound; |
| `&copy;` | &copy; | `&reg;` | &reg; |
| `&trade;` | &trade; | `&mdash;` | &mdash; |
| `&ndash;` | &ndash; | `&hellip;` | &hellip; |
| `&alpha;` | &alpha; | `&omega;` | &omega; |
| `&larr;` | &larr; | `&rarr;` | &rarr; |
| `&nbsp;` | (non-breaking space) | `&lt;` | &lt; |

---

## Features Gained vs MediaWiki

| Feature | MediaWiki | Markdown |
|---------|-----------|----------|
| Syntax highlighting | Not supported | Native with fenced blocks |
| Collapsible sections | Not supported | `<details>`/`<summary>` works |
| Keyboard tag `<kbd>` | Broken | Works natively |
| External images | Blocked | Works with `![]()` syntax |
| Callout boxes | Wikitable workaround | Native `[!NOTE]` alerts |
| Task lists | Not supported | `- [x]` syntax |
| Colspan / Rowspan | Wikitable syntax | HTML `<table>` block |
| Strikethrough | Not supported | `~~text~~` |

---

*Part of the [LXTater Wiki](Home) &mdash; Last updated 2026 &mdash; [Source on GitHub](https://github.com/example/repo)*
