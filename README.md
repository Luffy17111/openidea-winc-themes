# Winc Themes for OpenIDEA

> **非官方移植声明**：本插件为社区移植作品，与 [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc) 官方无关联。配色方案的著作权归原作者所有，本项目仅将其移植为 OpenIDEA 主题格式，不主张任何原始权利。

Winc 编辑器的四套内置配色移植到 OpenIDEA。配色取自 [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc) 官方源码 `crates/winc-app/src/theme/winc.rs`，并依照其 `Palette::build()` 规则派生出完整的界面与语法颜色。

## 主题

| ID | 名称 | 明暗 | 窗框 | 卡片底色 | 强调色 |
| --- | --- | --- | --- | --- | --- |
| `winc-night` | Winc 夜航 (Night) | 深色 | `#15171c` | `#1b1e24` | `#78aef2` |
| `winc-slate` | Winc 远山 (Slate) | 深色 | `#1e2127` | `#252930` | `#7db2f2` |
| `winc-day` | Winc 晴昼 (Day) | 浅色 | `#e9ebef` | `#fbfbfc` | `#2b66d2` |
| `winc-paper` | Winc 宣纸 (Paper) | 浅色 | `#eae6de` | `#f7f4ee` | `#2a62c8` |

- **夜航**：默认深色，蓝灰炭底。
- **远山**：夜航的柔和版，岩灰底，明暗反差更小。
- **晴昼**：默认浅色，略带灰的白底。
- **宣纸**：晴昼的暖色版，米白纸底、暖灰文字。

四套配色的正文对比度不低于 7:1，语法色按 OKLCH 保持明度一致、色相分明；Git 新增用偏青绿、删除用偏橙红、冲突用品红。

## 文件结构

```
openidea-winc-themes/
├── plugin.toml
├── README.md
├── LICENSE
├── .gitignore
└── themes/
    ├── winc-night.theme.json     # 夜航 · 界面配色
    ├── winc-night.scheme.json    # 夜航 · 编辑器配色方案
    ├── winc-slate.theme.json
    ├── winc-slate.scheme.json
    ├── winc-day.theme.json
    ├── winc-day.scheme.json
    ├── winc-paper.theme.json
    └── winc-paper.scheme.json
```

每套主题由两个文件组成：`.theme.json` 定义界面 token（表面、边框、文字、强调色、VCS、标签页等），`.scheme.json` 定义编辑器 token（语法高亮、光标、选区、缩进线、ANSI 终端色等）。

## 配色映射

Winc 的基础 token 与 OpenIDEA token 的对应关系：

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
| `syntax[0..9]` | `--syn-*` 语法 token |
| `ansi[0..15]` | `--ansi-*` 与 `--terminal-ansi-*` |

透明度、悬停态、选中态、标签页、差异底色等派生色均按 Winc `Palette::build()` 的叠色比例计算，不使用近似值。

## Credits

- 原始配色与派生规则：[DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc)
- 插件结构参考：[haohaaaa/openidea-bluloco-light](https://github.com/haohaaaa/openidea-bluloco-light)
- 移植：OpenIDEA Winc port

## License

GPL-3.0-or-later，与上游 Winc 一致。详见 [LICENSE](LICENSE)。
