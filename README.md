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

## 代码颜色示例

主题设置完成后（**Settings › Appearance & Behavior › Appearance** 里选 Winc 主题，**Settings › Editor › Color Scheme** 里选对应方案）的实际显示效果，四套如下：

| 夜航 Night | 远山 Slate |
| --- | --- |
| ![Winc 夜航代码颜色](preview/winc-night.svg) | ![Winc 远山代码颜色](preview/winc-slate.svg) |
| **晴昼 Day** | **宣纸 Paper** |
| ![Winc 晴昼代码颜色](preview/winc-day.svg) | ![Winc 宣纸代码颜色](preview/winc-paper.svg) |

示例为参考 [winc.si](https://winc.si) 官网风格的 Rust 示例代码（非真实项目代码），一段代码覆盖全部语义色：关键字与 `self` 橙、类型/内建/命名空间/常量青、函数蓝、字符串绿、转义与数字紫、注解与 doc 标签暖黄、TODO 琥珀、注释灰、括号彩虹色；局部变量与参数用正文色（0.2.720 起），结构体字段与注解属性名（`rename_all`）保留调色板的粉色。图中色值均直接取自 `themes/*.scheme.json` 与 `*.theme.json`。

## 文件结构

```
openidea-winc-themes/
├── plugin.toml
├── README.md
├── LICENSE
├── .gitignore
├── icons/
│   ├── icon.svg                # 浅色 UI 插件图标
│   └── icon_dark.svg           # 深色 UI 插件图标
├── preview/
│   ├── winc-night.svg          # 夜航 · 代码颜色示例
│   ├── winc-slate.svg          # 远山 · 代码颜色示例
│   ├── winc-day.svg            # 晴昼 · 代码颜色示例
│   └── winc-paper.svg          # 宣纸 · 代码颜色示例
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

## License

GPL-3.0-or-later，与上游 Winc 一致。详见 [LICENSE](LICENSE)。
