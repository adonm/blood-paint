# blood-paint (`paint`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero `unsafe`, zero FFI) CSS **display-list builder**, box/border/shadow/clip/scroll/opacity painter, **Canvas2D** command emitter, hit-tester, and **SVG rasterizer** (`namespace paint`) built on [`adonm/blood-html`](https://github.com/adonm/blood-html), [`adonm/blood-css`](https://github.com/adonm/blood-css), [`adonm/blood-layout`](https://github.com/adonm/blood-layout), and Blood's built-in `svg` package.

## Features

- **Zero capabilities & zero `unsafe`** — `caps: []`, pure Blood, using `html`, `css`, `layout`, and `svg` with zero FFI.
- **Flat WebRender-Style `DisplayList`** — walks `layout.DisplayDoc` in CSS stacking-context and `z-index` order to emit balanced flat `Op` primitives (`FillRect`, `BorderRect`, `Text`, `Rule`, `Image`, `Svg`, `LinkOverlay`, `FormControl`, `CanvasDraw`, `HitRegion`, `PushClip`/`PopClip`, `PushScroll`/`PopScroll`, `PushOpacity`/`PopOpacity`).
- **Box, Border, Shadow & Text Decoration Painting** — handles uniform and per-side borders, border-radius clipping, box shadows, inline background pills, mixed font/bold/monospace runs, list markers, `::first-line` color overrides, underlines, strikethroughs, and viewport/clip culling.
- **Canvas2D Command Integration** — attaches recorded `CanvasDrawCmd` operations (`FillRect`, `StrokeRect`, `Line`, `Arc`, `FillText`) per DOM `NodeId.raw` via `build_display_list_with_canvas` and parses CSS paint colors via `parse_paint_color`.
- **Pure-Blood SVG Extraction & Rasterization** — extracts inline `<svg>` subtrees from `html.Arena` (`extract_inline_svgs`), validates XML structure and restores camelCase SVG attributes/elements, and rasterizes into tightly packed straight RGBA8 `RasterBuffer` via `rasterize_svg`.
- **Clip-Aware Hit Testing & Deterministic JSON Reftesting** — validates balanced clip/scroll/opacity scopes (`DisplayList.is_balanced`), performs topmost clip-respecting hit-testing (`DisplayList.hit_test_dom_id`), and serializes deterministic JSON (`DisplayList.to_json`) for visual regression testing.

## Installation

Add `paint` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name paint github:adonm/blood-paint@v0.1.0
```

Or add the dependencies directly in `package.blood` and run `blood pkg lock`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "html"
            source: .Git {
                url: "https://github.com/adonm/blood-html.git"
                tag: "v0.3.0"
            }
        }
        Dep {
            name: "css"
            source: .Git {
                url: "https://github.com/adonm/blood-css.git"
                tag: "v0.4.0"
            }
        }
        Dep {
            name: "layout"
            source: .Git {
                url: "https://github.com/adonm/blood-layout.git"
                tag: "v0.6.1"
            }
        }
        Dep {
            name: "paint"
            source: .Git {
                url: "https://github.com/adonm/blood-paint.git"
                tag: "v0.1.0"
            }
        }
    ]
}
```

## Quickstart

### Build a `DisplayList` from HTML, CSS, and Layout

```blood
let markup = """
    <html><body>
        <div style="background: #1e2430; border: 1px solid #3c475d; border-radius: 8px; padding: 12px;">
            <h1>Display List Demo</h1>
            <p>Read <a href="/docs">the docs</a>.</p>
        </div>
    </body></html>
"""

let url = std.url.parse("https://example.org/index.html")?
let palette = css.Palette.dark()
let dom = html.parse_html(markup)
let styles = css.resolve_styles(dom, palette)
let doc = layout.build_display_doc(dom, styles, url, 800.0)
let dl = paint.build_display_list(doc, palette)

assert dl.is_balanced()
let json = dl.to_json()
```

### Rasterize inline SVG markup to RGBA8

```blood
let svg_markup = """<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" fill="#3b82f6"/></svg>"""
if paint.rasterize_svg(svg_markup, 64, 64) is .Some(buf) {
    // buf.width == 64, buf.height == 64, buf.rgba.len() == 64 * 64 * 4
}
```

## Public API (`namespace paint`)

| Category | Symbols |
|---|---|
| **Display List Construction** | `build_display_list`, `build_display_list_with_canvas`, `DisplayList`, `Op` |
| **Display List Queries & Serialization** | `DisplayList.is_balanced`, `DisplayList.hit_test_dom_id`, `DisplayList.to_json` |
| **Canvas2D & Paint Helpers** | `CanvasDrawCmd`, `parse_paint_color` |
| **SVG Extraction & Rasterization** | `extract_inline_svgs`, `rasterize_svg`, `RasterBuffer` |

## Development

```sh
blood pkg lock
blood pkg fetch
blood check --all-errors
blood lint paint
blood test
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
