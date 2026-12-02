# SVG → SVGHMI

A single-file web tool that turns a plain SVG into a **dynamic SVG (`.svghmi`) for Siemens WinCC Unified / TIA Portal**, exposing the color (and, if needed, the visibility) of its shapes as parameters.

- No installation, no dependencies, no network connection: just open `index.html` in a browser.
- The loaded file is never uploaded anywhere; everything runs in the browser.

> **Verification status.** The generated format follows the structure of `.svghmi` files already used in Unified (DOCTYPE, namespaces, `hmi:self`, `hmi:paramDef`, `hmi-bind:*`). The tool runs a structural check, but exported files **must be imported and tested in TIA Portal by whoever uses them**.

---

## Quick start

1. Download or clone the repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox).
3. Load an SVG, choose what to expose, click **Export .svghmi**.

---

## Usage guide

### 1. Load the SVG

Use the file picker at the top to choose an `.svg`. The drawing appears in the center and the list of elements on the left.

- The **Widget name** is proposed from the file name. It becomes `displayName` and `name="extended.<Name>"` in the output. Only letters, digits and `_` are allowed, and it cannot start with a digit.
- Elements without an `id`, or with a duplicate `id`, get an automatic one (`path_1`, `rect_2`, ...), because every shape in a `.svghmi` needs a unique id.
- If the `viewBox` is missing, it is derived from `width` and `height`.

### 2. Define the exposed parameters

In the **Exposed parameters** panel (left):

| Type | Use | Default |
|---|---|---|
| `HmiColor` | Color exposed to the screen | picked with the color selector, written as `0xFFRRGGBB` |
| `boolean` | Show/hide a shape | `true` / `false` |

A parameter `IconColor` exists by default. Use **+ Color** and **+ Boolean** to add more; rename a parameter directly in its field (existing bindings are updated); `×` deletes it.

### 3. Bind shapes to parameters

**Typical case (one color for the whole icon):** click **Bind color to all shapes**. The first `HmiColor` parameter is bound to:

- `fill` of every shape that has a fill (including an inherited one),
- `stroke` of every shape that has a stroke.

**Single shapes:** click a shape in the drawing or in the list. In the right panel, *Dynamization* section:

- **fill ←** / **stroke ←**: choose the color parameter.
- **visible when**: choose a `boolean` parameter; the **negated** checkbox inverts the condition. Useful to show one shape or the other with the same parameter.

In the left list, bound shapes carry a `🔗` tag with `F` (fill), `S` (stroke), `V` (visibility).

### 4. Edit attributes (optional)

The right panel lists every attribute of the selected element. Edits apply live; **+ attribute** adds one, `×` removes one.

### 5. Check and export

- **Code preview** shows the generated `.svghmi` and the result of the check.
- **Export .svghmi** downloads `<Name>.svghmi`. Export is blocked only if the widget name is invalid.

The check reports, among other things: shapes without a bound color, no color parameter, use of `stroke` binding, presence of `<style>`, `class` or `style`.

---

## Example output

```xml
<!DOCTYPE svg PUBLIC "-//SIEMENS//DTD SVG 1.0 TIA-HMI//EN" "http://tia.siemens.com/graphics/svg/1.8/dtd/svg18-hmi.dtd">
<!-- SIMATIC WINCC Copyright (C) Siemens AG 2017. All Rights Reserved. -->
<svg xmlns="http://www.w3.org/2000/svg"
     ... (other hmi namespaces) ...
     viewBox="0 0 24 24"
     preserveAspectRatio="none">
  <hmi:self type="widget" displayName="MyIcon" name="extended.MyIcon" version="1.0.0">
    <hmi:paramDef name="IconColor" type="HmiColor" default="0xFF000000" />
  </hmi:self>
  <path id="path_1"
        d="M5 12l5 5L20 7"
        hmi-bind:fill="{{Converter.RGBA(ParamProps.IconColor)}}" />
</svg>
```

Visibility driven by a boolean:

```xml
hmi-bind:display="{{ ParamProps.Active ? 'inline' : 'none' }}"
```

---

## What the export does

- Writes header, namespaces, `hmi:self` and `hmi:paramDef` in the Siemens format, with `preserveAspectRatio="none"` (the graphic stretches to the size of the object on the screen).
- **Flattens inherited presentation attributes** (`fill`, `stroke`, `stroke-width`, `stroke-linecap`, ...) onto each shape. This is needed for outline icons (e.g. Tabler style), where `fill="none" stroke="currentColor"` sits on the root and would otherwise be lost. An unbound `currentColor` becomes `#000000`.
- Removes the root `width`/`height`, `<title>`, `<desc>`, `<metadata>` and `<style>`.
- A static attribute replaced by a binding (`fill`, `stroke`, `display`) is not written.

---

## Known limitations

- **Bindings verified in Unified:** `fill`, `display`, `stop-color`. `stroke` should work with the same `hmi-bind:` prefix, but test it in TIA Portal before converting a whole library.
- **Parameter types:** only `HmiColor` and `boolean`. For selectors with more states, use several booleans.
- **Gradients with a bound `stop-color`:** not handled by the interface (static gradients pass through unchanged).
- **CSS:** `<style>`, `class` and `style=""` are not converted to presentation attributes; the tool warns and they must be fixed by hand.
- **Bindings on `<g>` groups:** only visibility is available for groups; bind fill and stroke on the individual shapes.
- The tool targets simple SVGs (path, rect, circle, ellipse, line, polyline, polygon, text, use, g). Filters, masks and animations are not handled.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| "Invalid SVG file." | Malformed XML, or the file is not an SVG |
| The color does not change in Unified | Shape not bound (check the `🔗 F/S` tags) or attribute set via CSS/`style` |
| Outline icon has no stroke after import | `stroke` not bound and not present on the shape: use **Bind color to all shapes** and verify the `stroke` binding |
| Export button does not download | Invalid widget name (letters, digits and `_` only, cannot start with a digit) |

---

## Repository structure

```
.
├── index.html   # the tool (HTML + CSS + JS in a single file)
└── README.md
```

## Contributing

Issues and pull requests are welcome, in particular for:

- `.svghmi` samples with other parameter types or other bindable attributes,
- support for gradients with a bound `stop-color`,
- converting `class` / `style` into presentation attributes.

## License

Choose a license and add a `LICENSE` file (for example MIT).

## Disclaimer

Independent project, not affiliated with Siemens. *SIMATIC*, *WinCC* and *TIA Portal* are trademarks of Siemens AG.
