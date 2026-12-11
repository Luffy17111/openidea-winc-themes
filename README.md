# Winc Themes for OpenIDEA

> **Unofficial port notice**: This plugin is a community port and is not affiliated with the official [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc) project. The color schemes are copyrighted by their original authors; this project only ports them to the OpenIDEA theme format and claims no original rights.

The four built-in color schemes of the Winc editor, ported to OpenIDEA. The palettes are taken from the official [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc) source (`crates/winc-app/src/theme/winc.rs`), with the full set of UI and syntax colors derived according to its `Palette::build()` rules.

## Themes

| ID | Name | Mode | Window frame | Card background | Accent |
| --- | --- | --- | --- | --- | --- |
| `winc-night` | Winc Night | Dark | `#15171c` | `#1b1e24` | `#78aef2` |
| `winc-slate` | Winc Slate | Dark | `#1e2127` | `#252930` | `#7db2f2` |
| `winc-day` | Winc Day | Light | `#e9ebef` | `#fbfbfc` | `#2b66d2` |
| `winc-paper` | Winc Paper | Light | `#eae6de` | `#f7f4ee` | `#2a62c8` |

- **Night**: the default dark theme, on a blue-gray charcoal background.
- **Slate**: a softer Night, on a rocky gray background with lower contrast.
- **Day**: the default light theme, on a slightly gray-tinted white background.
- **Paper**: a warm variant of Day, on a beige paper background with warm gray text.

All four palettes keep body-text contrast at 7:1 or above; syntax colors hold consistent lightness in OKLCH with clearly separated hues. In Git, additions lean teal-green, deletions lean orange-red, and conflicts use magenta.

## Code Color Samples

The actual rendering after the theme is configured (pick the Winc theme under **Settings › Appearance & Behavior › Appearance**, and the matching scheme under **Settings › Editor › Color Scheme**):

| Night | Slate |
| --- | --- |
| ![Winc Night code colors](https://cdn.jsdelivr.net/gh/Luffy17111/openidea-winc-themes@main/preview/winc-night.svg) | ![Winc Slate code colors](https://cdn.jsdelivr.net/gh/Luffy17111/openidea-winc-themes@main/preview/winc-slate.svg) |
| **Day** | **Paper** |
| ![Winc Day code colors](https://cdn.jsdelivr.net/gh/Luffy17111/openidea-winc-themes@main/preview/winc-day.svg) | ![Winc Paper code colors](https://cdn.jsdelivr.net/gh/Luffy17111/openidea-winc-themes@main/preview/winc-paper.svg) |

The sample is synthetic Rust code in the style of the official [winc.si](https://winc.si) demo (no real project code), and one snippet covers every semantic color: keywords and `self` orange, types/builtins/namespaces/constants teal, functions blue, strings green, escapes and numbers purple, attributes and doc tags warm yellow, TODO amber, comments gray, and rainbow brackets. Local variables and parameters use the editor foreground (since 0.2.720), while struct fields and annotation attribute names keep the palette's pink. Every color in the images is taken directly from `themes/*.scheme.json` and `*.theme.json`.

## File Layout

```
openidea-winc-themes/
├── plugin.toml
├── README.md
├── LICENSE
├── .gitignore
├── icons/
│   ├── icon.svg                # plugin icon for the light UI
│   └── icon_dark.svg           # plugin icon for the dark UI
├── preview/
│   ├── winc-night.svg          # Night · code color sample
│   ├── winc-slate.svg          # Slate · code color sample
│   ├── winc-day.svg            # Day · code color sample
│   └── winc-paper.svg          # Paper · code color sample
└── themes/
    ├── winc-night.theme.json     # Night · UI palette
    ├── winc-night.scheme.json    # Night · editor color scheme
    ├── winc-slate.theme.json
    ├── winc-slate.scheme.json
    ├── winc-day.theme.json
    ├── winc-day.scheme.json
    ├── winc-paper.theme.json
    └── winc-paper.scheme.json
```

Each theme consists of two files: `.theme.json` defines the UI tokens (surfaces, borders, text, accents, VCS, tabs, etc.), and `.scheme.json` defines the editor tokens (syntax highlighting, caret, selection, indent guides, ANSI terminal colors, etc.).

## Color Mapping

Correspondence between Winc base tokens and OpenIDEA tokens:

| Winc token | OpenIDEA token |
| --- | --- |
| `frame` | `--bg-app`, `--bg-frame` |
| `card` | `--bg-island`, `--bg-input`, `--bg-field` |
| `popup` | `--bg-popup`, `--bg-dialog` |
| `text` / `text_muted` / `text_dim` | `--fg` / `--fg-secondary` / `--fg-subtle` |
| `accent` / `accent_fill` | `--accent` / `--bg-button-primary-hover` |
| `selection` | `--bg-editor-selection` |
| `gutter[0..1]` | `--fg-line-number`, `--fg-line-number-current` |
| `error` / `warning` | `--danger` / `--warning` |
| `git[0..3]` | `--vcs-modified`, `--vcs-added`, `--vcs-deleted`, `--vcs-conflict` |
| `syntax[0..9]` | `--syn-*` syntax tokens |
| `ansi[0..15]` | `--ansi-*` and `--terminal-ansi-*` |

Derived colors such as opacity, hover and selected states, tabs, and diff backgrounds are all computed with the same blend ratios as Winc's `Palette::build()` — no approximations.

## License

GPL-3.0-or-later, matching upstream Winc. See [LICENSE](LICENSE) for details.
