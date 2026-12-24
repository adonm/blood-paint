> **Moved to [`adonm/blood-web`](https://github.com/adonm/blood-web):** This package is now maintained inside the unified 10-package `blood-web` workspace at `pkg/paint`.
>
> ```sh
> blood pkg add github:adonm/blood-web@v0.7.3 --path pkg/paint
> ```

# blood-paint (`paint`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero `unsafe`, zero FFI) CSS **display-list builder**, box/border/gradient/shadow/outline/clip/scroll/opacity/transform painter, **Canvas2D** command emitter, single-pass clip- & transform-aware hit-tester, and **SVG rasterizer** (`namespace paint`) built on [`adonm/blood-html`](https://github.com/adonm/blood-html), [`adonm/blood-css`](https://github.com/adonm/blood-css), [`adonm/blood-layout`](https://github.com/adonm/blood-layout), and Blood's built-in `svg` package.

## Features

- **Zero capabilities & zero `unsafe`** — `caps: []`, pure Blood, using `html`, `css`, `layout`, and `svg` with zero FFI.
- **Flat WebRender-Style `DisplayList`** — walks `layout.DisplayDoc` in CSS stacking-context and `z-index` order to emit balanced flat `Op` primitives (`FillRect`, `BorderRect`, `StyledBorderRect`, `OutlineRect`, `LinearGradientRect`, `RadialGradientRect`, `BoxShadow`, `Text`, `Rule`, `Image`, `Svg`, `LinkOverlay`, `FormControl`, `CanvasDraw`, `HitRegion`, `PushClip`/`PopClip`, `PushScroll`/`PopScroll`, `PushOpacity`/`PopOpacity`, `PushTransform`/`PopTransform`).
- **Full CSS Color 4/5 & Rich Paint Fidelity** — delegates directly to `blood-css` for `oklch`, `oklab`, `lab`, `lch`, `hsl`, `hwb`, `color-mix()`, `light-dark()`, `currentColor`, alpha hex, and named colors (`parse_paint_color`, `parse_paint_color_for_scheme`, `resolve_paint_color`); parses and emits `linear-gradient(...)`, `radial-gradient(...)`, multi-layer & `inset` `box-shadow` with spread/blur, per-corner `border-radius` (`CornerRadii`), `border-style` (`solid`/`dashed`/`dotted`/`double`/`hidden`/bevel), `outline` + `outline-offset`, `transform` (`translate`/`scale`), inline background pills, mixed font/bold/monospace runs, `::first-line` color overrides, underlines, strikethroughs, and crisp `<table>` cell painting.
- **High-Throughput Display-List Builder (`v0.2.0`)** — fast-skips invisible (`opacity: 0`, `clip: rect(0,0,0,0)`, `visibility: hidden`, zero-area) subtrees, reuses layout-precomputed link and inline-background geometry, avoids quadratic stacking-context walks, and offers `build_display_list_into` for zero-reallocation frame-to-frame buffer reuse.
- **Complete Canvas2D Command Integration** — attaches recorded `CanvasDrawCmd` operations (`FillRect`, `StrokeRect`, `ClearRect`, `Line`, `Arc`, `FillText`, `Save`, `Restore`, `Transform`, `GlobalAlpha`) per DOM `NodeId.raw` via `build_display_list_with_canvas`.
- **Pure-Blood SVG Extraction & Rasterization** — extracts inline `<svg>` subtrees from `html.Arena` (`extract_inline_svgs`), restores HTML5-lowercased camelCase SVG attributes/elements, resolves root `em`/`rem` dimensions, `viewBox`, percentage sizing, and inherited CSS `currentColor` (`rasterize_svg`, `rasterize_svg_with_color`) with bounded memory into straight RGBA8 `RasterBuffer`.
- **Single-Pass Hit Testing & Deterministic JSON Reftesting** — validates balanced clip/scroll/opacity/transform scopes (`DisplayList.is_balanced`), performs zero-allocation single-pass clip- & transform-aware hit-testing (`DisplayList.hit_test_dom_id`), and serializes deterministic JSON (`DisplayList.to_json`) for visual regression testing.

## Installation

Add `paint` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name paint github:adonm/blood-paint@v0.2.0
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
                tag: "v0.2.0"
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
        <div style="background-image: linear-gradient(135deg, #2563eb, #9333ea); border: 2px dashed #94a3b8; border-radius: 12px 4px 12px 4px; padding: 12px;">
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

// Standard fast display list from DisplayDoc
let dl = paint.build_display_list(doc, palette)
// Or rich display list with gradients, multi/inset box-shadow, per-corner radii, outline, scale
let dl_rich = paint.build_display_list_rich(dom, styles, doc, palette, Map.new(), true)

assert dl_rich.is_balanced()
let json = dl_rich.to_json()
```

### Rasterize inline SVG markup to RGBA8 (with optional `currentColor` inheritance)

```blood
let svg_markup = "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"2em\" height=\"2em\" viewBox=\"0 0 64 64\"><rect width=\"64\" height=\"64\" fill=\"currentColor\"/></svg>"
if paint.rasterize_svg_with_color(svg_markup, 64, 64, css.Rgba.rgb(59, 130, 246), 16.0) is .Some(buf) {
    // buf.width == 64, buf.height == 64, buf.rgba.len() == 64 * 64 * 4
}
```

## Public API (`namespace paint`)

| Category | Symbols |
|---|---|
| **Display List Construction** | `build_display_list`, `build_display_list_with_canvas`, `build_display_list_with_decorations`, `build_display_list_rich`, `build_display_list_into`, `extract_paint_decorations`, `DisplayList`, `Op`, `BoxDecorations` |
| **Display List Queries & Serialization** | `DisplayList.is_balanced`, `DisplayList.hit_test_dom_id`, `DisplayList.to_json` |
| **CSS Paint Value Parsers & Types** | `parse_paint_color`, `parse_paint_color_for_scheme`, `resolve_paint_color`, `parse_linear_gradient`, `parse_radial_gradient`, `sample_gradient_stops`, `gradient_fallback_color`, `parse_box_shadows`, `parse_border_radius`, `parse_outline`, `parse_transform_2d`, `GradientStop`, `LinearGradient`, `RadialGradient`, `BoxShadow`, `CornerRadii`, `OutlineSpec`, `Transform2D` |
| **Canvas2D** | `CanvasDrawCmd` (`FillRect`, `StrokeRect`, `ClearRect`, `Line`, `Arc`, `FillText`, `Save`, `Restore`, `Transform`, `GlobalAlpha`) |
| **SVG Extraction & Rasterization** | `extract_inline_svgs`, `rasterize_svg`, `rasterize_svg_with_color`, `RasterBuffer` |

## Benchmarks (`blood bench`, -O3, 1,500-box DOM)

| Benchmark | `v0.1.0` | `v0.2.0` | Speedup |
|---|---:|---:|---:|
| `build_display_list` (1,502 blocks) | 180.9 µs | 75.1 µs | **2.41×** |
| `build_display_list_into` (reused buffer) | — | 70.5 µs | **2.57×** vs v0.1.0 |
| `hit_test_dom_id` (3,200+ ops) | 6.82 µs | 3.19 µs | **2.14×** |

## Development

```sh
blood pkg lock
blood pkg fetch
blood check --all-errors
blood lint paint
blood test
blood bench
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
