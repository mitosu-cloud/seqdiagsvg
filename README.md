# seqdiagsvg

A pure-Rust sequence diagram renderer. Takes WebSequenceDiagrams-style text and produces SVG or PNG — no headless browser, no JavaScript runtime, no external font server.

```
Alice->Bob: Authentication Request
alt successful
    Bob->Alice: Authentication Accepted
else failure
    Bob->Alice: Authentication Rejected
end
note right of Bob: Bob checks\nhis credentials database.
```

Ships as a CLI binary (`seqdiagsvg`) and a library crate (`seqdiagsvg`). Fonts are embedded — output is pixel-stable across machines.

## Features

- WebSequenceDiagrams / `bramp/js-sequence-diagrams` grammar: messages, notes, participants, activations, destroy, frames (`alt`/`opt`/`loop`/`par`/`critical`/`break`), slanted/delayed arrows, comments.
- Direct SVG generation; PNG via `resvg` rasterization of the same SVG (so SVG and PNG are pixel-identical).
- Embedded Inter font (Latin) plus a Unicode fallback (GoNotoKurrent) — diagrams render the same on any machine without system fonts.
- Optional user-supplied font for additional glyph coverage (CJK, emoji, etc.).
- Themable: foreground, background, note color, actor fill, frame fills per nesting depth, drop shadows, stroke widths, corner radii, dash patterns.

## Installation

```sh
cargo install --path .
# or, from a clone:
cargo build --release
# binary lands at target/release/seqdiagsvg
```

## CLI usage

```
seqdiagsvg [OPTIONS] <INPUT> <OUTPUT>
```

`<INPUT>` is a path or `-` for stdin. `<OUTPUT>` is a path; format is inferred from the extension (`.svg` or `.png`) unless `--format` is given.

```sh
# File in, file out — format inferred from extension
seqdiagsvg diagram.txt diagram.svg
seqdiagsvg diagram.txt diagram.png

# Stdin
echo "Alice->Bob: Hello" | seqdiagsvg - out.png

# Tweak appearance
seqdiagsvg --fg 0066cc --font-size 16 input.txt out.svg

# Add a font for non-Latin coverage
seqdiagsvg --font /path/to/NotoSansCJK.ttf input.txt out.png
```

### Options

| Flag | Description | Default |
| --- | --- | --- |
| `--format <png\|svg>` | Override format detection | from extension |
| `--font-size <PT>` | Font size in points | `14` |
| `--scale <FACTOR>` | Pixels per point (retina = 2.0) | `2.0` |
| `--fg <RRGGBB[AA]>` | Foreground color (hex) | `333333ff` |
| `--bg <RRGGBB[AA]>` | Background color (hex) | `ffffffff` |
| `--note-color <HEX>` | Note background | `ffffcc` |
| `--padding <PX>` | Padding around the diagram | `16` |
| `--font <PATH>` | Additional OTF/TTF font for extra glyph coverage | — |
| `--max-width <PX>` | Cap width; scales down uniformly if exceeded | — |
| `--max-height <PX>` | Cap height; scales down uniformly if exceeded | — |
| `--arrow-stroke <W>` | Message arrow stroke width | `1.5` |
| `--note-stroke <W>` | Note outline stroke width | `1.0` |
| `--note-radius <R>` | Note corner radius | `2.0` |
| `--actor-stroke <W>` | Actor box stroke width | `1.5` |
| `--actor-radius <R>` | Actor box corner radius | `3.0` |

## Diagram syntax

```
title My Title

# Comments start with '#'
participant User as U
participant Server as S

User->S: GET /resource           # solid arrow, open head
S-->U: 200 OK                    # dashed line
User->>S: POST /thing            # filled (closed) head
S-->>U: 201 Created              # dashed + filled head

# Activation modifiers on arrows
User->+S: long-running call      # activate S on receive
S-->-User: result                # deactivate S on send
activate S
deactivate S
destroy S                        # X marker, ends lifeline

# Slanted / delayed arrows
User->(3)S: delayed message      # arrow descends 3 units while in flight

# Notes
note left of User: client-side
note right of S: server-side
note over User: spanning one actor
note over User, S: spanning two actors
# Multi-line text uses literal "\n"

# Frames (alt / opt / loop / par / critical / break)
alt success
    S->User: 200 OK
else failure
    S->User: 500 Error
end

loop until done
    User->S: poll
end
```

## Library usage

Add the crate to your `Cargo.toml`:

```toml
[dependencies]
seqdiagsvg = { path = "../seqdiagsvg" }   # or a published version
```

The two top-level entry points return SVG text or PNG bytes:

```rust
use seqdiagsvg::{render_to_svg, render_to_png, RenderOptions};

let input = "Alice->Bob: Hello\nBob-->Alice: Hi";

// SVG — uses default options
let svg: String = render_to_svg(input, None)?;

// PNG — same diagram, rasterized via resvg
let png: Vec<u8> = render_to_png(input, None)?;
```

Both functions take `Option<RenderOptions>`; pass `None` for defaults or `Some(opts)` to customize.

### Customizing output

```rust
use seqdiagsvg::{render_to_svg, RenderOptions, DropShadow};

let mut opts = RenderOptions::default();
opts.font_size_pt = 16.0;
opts.scale = 2.0;                                  // pixels per point
opts.fg_color = [0x00, 0x66, 0xCC, 0xFF];          // RGBA
opts.bg_color = [0xFF, 0xFF, 0xFF, 0xFF];
opts.note_color = [0xFF, 0xF4, 0xCC, 0xFF];
opts.padding = 24;
opts.system_font = Some("/path/to/NotoSansCJK.ttf".into());
opts.max_width = Some(1600.0);                     // scales down if exceeded

// Tweak strokes / corners / dashes
opts.style.arrow_stroke_width = 2.0;
opts.style.actor_box_corner_radius = 6.0;
opts.style.lifeline_dash = [4.0, 4.0];

// Add drop shadows
opts.actor_shadow = Some(DropShadow::default());
opts.note_shadow = Some(DropShadow {
    dx: 1.5, dy: 1.5, std_deviation: 2.0,
    color: [0, 0, 0, 0x60],
});

let svg = render_to_svg(input, Some(opts))?;
```

### Errors

Both render functions return `Result<_, SeqDiagramError>`. The error enum distinguishes parse, layout, font, and render failures:

```rust
match render_to_svg(input, None) {
    Ok(svg) => /* ... */,
    Err(seqdiagsvg::SeqDiagramError::Parse(msg))  => eprintln!("bad syntax: {msg}"),
    Err(seqdiagsvg::SeqDiagramError::Font(msg))   => eprintln!("font:  {msg}"),
    Err(seqdiagsvg::SeqDiagramError::Layout(msg)) => eprintln!("layout: {msg}"),
    Err(seqdiagsvg::SeqDiagramError::Render(msg)) => eprintln!("render: {msg}"),
}
```

### Working with the AST directly

If you want to inspect or transform the parsed document before rendering, the parser is exposed:

```rust
use seqdiagsvg::{parse_document, resolve_actors, Statement};

let doc = parse_document(input)?;
for stmt in &doc.statements {
    if let Statement::Message { from, to, text, .. } = stmt {
        println!("{from} -> {to}: {text}");
    }
}

let actors = resolve_actors(&doc); // ordered, deduplicated actor list
```

The full AST (`Statement`, `Arrow`, `LineStyle`, `HeadStyle`, `NotePosition`, `FrameKind`, `ActivationModifier`) is re-exported at the crate root.

## Theming

Theming covers four layers. All of them are reachable through `RenderOptions` (and a subset is exposed on the CLI).

### 1. Colors

Every color is `[u8; 4]` RGBA. The CLI accepts hex (`RRGGBB` or `RRGGBBAA`).

| Field | What it paints | Default |
| --- | --- | --- |
| `fg_color` | Arrows, lifelines, default text, frame outlines | `#333333ff` |
| `bg_color` | Page background | `#ffffffff` |
| `actor_fill` | Inside of actor boxes | `#ffffffff` |
| `actor_text_color` | Labels inside actor boxes | `#333333ff` |
| `note_color` | Note background | `#ffffccff` |
| `note_text_color` | Text inside notes | `#333333ff` |
| `activation_fill` | Activation rectangles on lifelines | `#ffffffff` |

Splitting `actor_text_color` / `note_text_color` from `fg_color` lets you keep arrows dark while putting light text on a dark actor fill (or vice versa).

### 2. Frame fills (per nesting depth)

`alt`/`opt`/`loop`/etc. frames stack. `RenderOptions::frame_fills` is a `[Option<[u8;4]>; 5]` indexed by nesting depth (0 = outermost). `None` at a level falls back to the previous level, then to the built-in defaults (transparent at depth 0, increasingly saturated light blue at deeper levels — the look from websequencediagrams.com).

```rust
opts.frame_fills[0] = Some([0xF7, 0xF7, 0xF7, 0xFF]); // gray for top-level frames
opts.frame_fills[1] = Some([0xE0, 0xEC, 0xF8, 0xFF]); // blue for the next level in
// depths 2-4 inherit from depth 1 because they're still None
```

`opts.frame_fill_for_depth(depth)` is the public resolver if you want to mirror the same logic elsewhere.

### 3. Drop shadows

`actor_shadow` and `note_shadow` are `Option<DropShadow>`. Default is `None` (flat). A shadow has four knobs:

```rust
DropShadow {
    dx: 2.0,                               // horizontal offset
    dy: 2.0,                               // vertical offset
    std_deviation: 3.0,                    // blur radius
    color: [0x00, 0x00, 0x00, 0x80],       // RGBA
}
```

Shadows compile to a portable SVG `<filter>` (`feGaussianBlur` + `feOffset` + `feMerge`) so they survive being opened in browsers, Inkscape, and Figma.

### 4. Strokes, radii, dashes (`StyleConfig`)

Every line weight, corner radius, and dash pattern lives on `RenderOptions::style`:

```rust
StyleConfig {
    arrow_stroke_width: 1.5,
    actor_box_stroke_width: 1.5,
    lifeline_stroke_width: 1.0,
    note_stroke_width: 1.0,
    activation_stroke_width: 1.0,
    frame_stroke_width: 1.0,
    destroy_stroke_width: 2.0,             // weight of the X for `destroy`
    actor_box_corner_radius: 3.0,
    note_corner_radius: 2.0,
    frame_corner_radius: 3.0,
    lifeline_dash:    [6.0, 4.0],          // [dash, gap]
    message_dash:     [8.0, 4.0],          // applied to dashed (`-->`/`-->>`) arrows
    frame_else_dash:  [6.0, 4.0],          // divider drawn for `else` inside `alt`
    marker_size: 12.0,                     // arrowhead size
}
```

CLI shortcuts cover the most-tweaked subset: `--arrow-stroke`, `--note-stroke`, `--note-radius`, `--actor-stroke`, `--actor-radius`. For the rest, drive the library directly.

### Putting it together — a dark theme

```rust
let mut opts = RenderOptions::default();
opts.bg_color           = [0x1E, 0x1E, 0x2E, 0xFF];
opts.fg_color           = [0xCD, 0xD6, 0xF4, 0xFF];
opts.actor_fill         = [0x31, 0x32, 0x44, 0xFF];
opts.actor_text_color   = [0xCD, 0xD6, 0xF4, 0xFF];
opts.note_color         = [0x45, 0x47, 0x5A, 0xFF];
opts.note_text_color    = [0xF5, 0xE0, 0xDC, 0xFF];
opts.activation_fill    = [0x45, 0x47, 0x5A, 0xFF];
opts.frame_fills[0]     = Some([0xFF, 0xFF, 0xFF, 0x08]);
opts.actor_shadow       = Some(DropShadow::default());
```

## Fonts

Two fonts are embedded:

- **Inter Regular** — primary face, used whenever it has the glyph.
- **GoNotoKurrent Regular** — built-in Unicode fallback (gated by the default `unicode-fonts` feature).

Pass `--font <path>` (CLI) or set `RenderOptions::system_font` (library) to slot a third font in between the two — useful for CJK, emoji, or other extended scripts. The renderer picks per glyph, so mixed text composes cleanly.

To slim the binary, build without the fallback:

```toml
seqdiagsvg = { version = "*", default-features = false }
```

## Repository layout

```
src/
  grammar.pest      PEG grammar
  parse.rs          parser → AST
  ast.rs            AST types
  layout.rs         positioning + sizing
  font.rs           font loading + glyph fallback chain
  svg_render.rs     AST + layout → SVG
  lib.rs            public API (RenderOptions, render_to_svg, render_to_png)
  main.rs           CLI
seqdiagsvg-ffi/     UniFFI bindings (Swift / iOS / macOS via xcframework)
tests/visual/       *.seqdiag fixtures + a render_all.sh harness
fonts/              embedded TTF/OTF
```

## License

Apache-2.0. See `LICENSE`.
