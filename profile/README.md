<h1 align="center"><img src="https://raw.githubusercontent.com/emacs-gfx/emacs-gfx/main/design/egfx-logo.svg" alt="EGFX — Emacs Native Graphics Engine" width="420"></h1>

<p align="center">
  <a href="https://github.com/emacs-gfx/emacs-gfx"><img src="https://img.shields.io/badge/monorepo-emacs--gfx-2ea44f" alt="Monorepo"></a>
  <a href="https://github.com/emacs-gfx/egfx"><img src="https://img.shields.io/badge/engine-egfx-0284c7" alt="Core Engine"></a>
  <a href="https://github.com/emacs-gfx/egfx-browser"><img src="https://img.shields.io/badge/browser-egfx--browser-0284c7" alt="Native Browser"></a>
  <a href="https://emacs-gfx.github.io"><img src="https://img.shields.io/badge/docs-emacs--gfx.github.io-0284c7" alt="Documentation"></a>
  <img src="https://img.shields.io/badge/Emacs-29.1%2B-0284c7" alt="Emacs 29.1+">
  <img src="https://img.shields.io/badge/GPU-Metal%20%7C%20D3D11%20%7C%20Vulkan-0ea5e9" alt="Metal D3D11 Vulkan">
  <a href="https://t.me/vhkdzszh"><img src="https://img.shields.io/badge/Telegram-@vhkdzszh-26A5E4?logo=telegram&logoColor=white" alt="Telegram channel"></a>
  <a href="https://t.me/+4X48uOJC0KBkOWY1"><img src="https://img.shields.io/badge/Group-Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram group"></a>
</p>

**EGFX** (Emacs Native Graphics Engine) brings hardware-accelerated 2D GPU rendering, OS child-view containers, real-time occlusion hole-punching, and a zero-link C/Rust provider ABI to stock **GNU Emacs 29.1+** — without patching the Emacs C binary or bundling Chromium.

- **Development & PRs**: **[emacs-gfx/emacs-gfx](https://github.com/emacs-gfx/emacs-gfx)** — the official monorepo (`packages/`, `apps/`, `design/`, `site/`).
- **Core Engine (`egfx`)**: **[emacs-gfx/egfx](https://github.com/emacs-gfx/egfx)** — Metal / Direct3D 11 / Vulkan GPU canvas, retained scene graph, native OS view container host, and the stable `egfx_abi.h` ABI v3 for external C / Rust / Zig providers.
- **Native Browser (`egfx-browser`)**: **[emacs-gfx/egfx-browser](https://github.com/emacs-gfx/egfx-browser)** — full native OS WebView browser (`WKWebView` / `WebView2` / `WebKitGTK`) embedded directly inside Emacs buffers with Link Hints, Edit-with-Emacs, SQLite history, adblock, and multi-profile isolation.
- **Sibling Ecosystem**: **[Emacs TAF (ETAF)](https://github.com/emacs-taf)** builds declarative text applications and CSS layouts in Emacs buffers; **EGFX** supplies the independent GPU and native OS surface foundation that ETAF and standalone Emacs packages consume.

```elisp
;; Quick start from the monorepo (GNU Emacs 29.1+ with dynamic modules):
(add-to-list 'load-path "~/src/emacs-gfx/packages/egfx")
(add-to-list 'load-path "~/src/emacs-gfx/apps/egfx-browser")
(require 'egfx)
(require 'egfx-browser)

(egfx-browser-open "https://emacs-gfx.github.io")
```

Explore the bilingual reference manual at [emacs-gfx.github.io](https://emacs-gfx.github.io) ([中文](https://emacs-gfx.github.io/zh-cn/)) · Read [CONTRIBUTING.md](https://github.com/emacs-gfx/.github/blob/main/CONTRIBUTING.md) · Licensed under [GPL-3.0-or-later](https://github.com/emacs-gfx/emacs-gfx/blob/main/LICENSE).
