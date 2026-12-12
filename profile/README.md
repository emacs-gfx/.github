<h1 align="center"><img src="https://raw.githubusercontent.com/emacs-gfx/emacs-gfx/main/design/egfx-logo.svg" alt="EGFX — Emacs Native Graphics Engine" width="420"></h1>

<p align="center">
  <a href="https://github.com/emacs-gfx/emacs-gfx"><img src="https://img.shields.io/badge/monorepo-emacs--gfx-0284c7" alt="Monorepo"></a>
  <a href="https://github.com/emacs-gfx/egfx"><img src="https://img.shields.io/badge/engine-egfx-0ea5e9" alt="Core Engine"></a>
  <a href="https://github.com/emacs-gfx/egaf"><img src="https://img.shields.io/badge/ui-egaf-0ea5e9" alt="EGAF Framework"></a>
  <a href="https://github.com/emacs-gfx/egfx-mesh"><img src="https://img.shields.io/badge/mesh-egfx--mesh-0ea5e9" alt="Mesh Kernel"></a>
  <a href="https://github.com/emacs-gfx/egfx-browser"><img src="https://img.shields.io/badge/app-egfx--browser-0ea5e9" alt="Native Browser"></a>
  <a href="https://github.com/emacs-gfx/egaf-mesh"><img src="https://img.shields.io/badge/app-egaf--mesh-0ea5e9" alt="Mesh Workbench"></a>
  <a href="https://github.com/emacs-gfx/egaf-monitor"><img src="https://img.shields.io/badge/app-egaf--monitor-0ea5e9" alt="Activity Monitor"></a>
  <a href="https://github.com/emacs-gfx/egaf-ncm"><img src="https://img.shields.io/badge/app-egaf--ncm-0ea5e9" alt="NetEase Cloud Music"></a>
  <a href="https://github.com/emacs-gfx/egfx-games"><img src="https://img.shields.io/badge/games-egfx--games-0ea5e9" alt="Games Ecosystem"></a>
</p>

<p align="center">
  <a href="https://emacs-gfx.github.io"><img src="https://img.shields.io/badge/docs-emacs--gfx.github.io-0284c7" alt="Documentation"></a>
  <a href="https://emacs-gfx.github.io/packages/"><img src="https://img.shields.io/badge/egfx_archive-emacs--gfx.github.io%2Fpackages-0284c7" alt="egfx Archive"></a>
  <img src="https://img.shields.io/badge/Emacs-29.1%2B-0284c7" alt="Emacs 29.1+">
  <a href="https://t.me/vhkdzszh"><img src="https://img.shields.io/badge/Telegram-@vhkdzszh-26A5E4?logo=telegram&logoColor=white" alt="Telegram channel"></a>
  <a href="https://t.me/+4X48uOJC0KBkOWY1"><img src="https://img.shields.io/badge/Group-Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram group"></a>
</p>

**EGFX** (Emacs Native Graphics Engine) brings hardware-accelerated GPU rendering, declarative desktop GUI frameworks, multi-host persistent workspaces, OS child-view containers, native audio, and a zero-link C/Rust provider ABI to stock **GNU Emacs 29.1+** — without patching the Emacs C binary or bundling Chromium.

- **Development & PRs**: **[emacs-gfx/emacs-gfx](https://github.com/emacs-gfx/emacs-gfx)** — the monorepo (`packages/`, `apps/`, `games/`, `design/`, `site/`).
- **egfx Archive**: **[emacs-gfx.github.io/packages/](https://emacs-gfx.github.io/packages/)** — install any package with Emacs's built-in `package.el`, plus `M-x egfx-install-all-native` for SHA-256 verified prebuilt binaries across macOS, Linux, and Windows.
- **Core Engine (`egfx`)**: **[emacs-gfx/egfx](https://github.com/emacs-gfx/egfx)** — Metal / Direct3D 11 / Vulkan GPU canvas, retained SDF scene engine, built-in 120 FPS GPU terminal (`egfx-term`), native OS IME anchoring, child-frame occlusion hole-punching, and `egfx_abi.h` ABI v3.
- **Declarative GUI Framework (`egaf`)**: **[emacs-gfx/egaf](https://github.com/emacs-gfx/egaf)** — five-layer pure-Elisp GPU GUI framework with fine-grained reactivity, OKLCH host-theme sync, and **Spatial Text-Canvas Isomorphism (`egaf-dom`)** so native Emacs `isearch`, `swiper`, `avy`, `ace-window`, `M-w`/`C-y`, and `C-x C-q` live editing work directly on 120 FPS GPU interfaces with zero adapters.
- **Multi-Host Workspace Kernel (`egfx-mesh`)**: **[emacs-gfx/egfx-mesh](https://github.com/emacs-gfx/egfx-mesh)** — Rust `egfx-meshd` runtime providing persistent 120 FPS GPU terminals that survive Emacs restarts, zero-freeze `/mesh:` native Dired, SSH/P2P auto-bootstrap, and cross-host service forwarding.
- **Direct GPU & Audio Libraries**: **[emacs-gfx/egfx-wgpu](https://github.com/emacs-gfx/egfx-wgpu)** (zero-copy Rust `wgpu` shaders, 16K 2D sprite batching, 3D meshes, Post-FX) and **[emacs-gfx/egfx-audio](https://github.com/emacs-gfx/egfx-audio)** (zero-dependency CoreAudio / WinMM / PulseAudio PCM & 32-voice stereo mixer).
- **Native Applications**:
  - **[emacs-gfx/egaf-mesh](https://github.com/emacs-gfx/egaf-mesh)** — dockable multi-host workspace sidebar & workbench for persistent terminals, `/mesh:` Dired, and remote Web services.
  - **[emacs-gfx/egaf-monitor](https://github.com/emacs-gfx/egaf-monitor)** — cross-host native GPU Activity Monitor & sidebar for OS processes, memory, disks, network, and Emacs internals.
  - **[emacs-gfx/egaf-ncm](https://github.com/emacs-gfx/egaf-ncm)** — NetEase Cloud Music 3.x native GPU desktop client, mini-player sidebar, headless Elisp API, and synced lyrics powered by `egaf` and `mpv`.
  - **[emacs-gfx/egfx-browser](https://github.com/emacs-gfx/egfx-browser)** — native OS WebView browser (`WKWebView` / `WebView2` / `WebKitGTK`) embedded directly inside Emacs windows with compact single-row tabs, Link Hints, Reader mode, Edit with Emacs, SQLite history, and adblock.
- **Game Ecosystem (`egfx-games`)**: **[emacs-gfx/egfx-games](https://github.com/emacs-gfx/egfx-games)** — complete layered 60 FPS game suite (`egfx-game`, `egfx-retro` Libretro host, `egfx-doom` 3D FPS, `egfx-tyrian` OpenTyrian, `egfx-bevy` Rust ECS 3D host, and **EGFX ARCADE** cover-wall launcher).
- **Sibling Ecosystem**: **[Emacs TAF (ETAF)](https://github.com/emacs-taf)** builds declarative text applications and CSS layouts in Emacs buffers; **EGFX** supplies the independent GPU and native OS surface foundation that ETAF and standalone Emacs packages consume.

```elisp
;; One-click install via the egfx package archive (GNU Emacs 29.1+):
(require 'package)
(add-to-list 'package-archives
             '("egfx" . "https://emacs-gfx.github.io/packages/") t)
(package-initialize)
;; M-x package-refresh-contents RET
;; M-x package-install RET egaf-mesh RET      ;; multi-host workspace (+ egfx, egaf, egfx-mesh)
;; M-x package-install RET egaf-monitor RET   ;; native GPU Activity Monitor
;; M-x package-install RET egaf-ncm RET       ;; NetEase Cloud Music GPU client
;; M-x package-install RET egfx-browser RET   ;; native OS WebView browser
;; M-x package-install RET egfx-arcade RET    ;; full 60 FPS game suite
;; M-x egfx-install-all-native RET            ;; download all SHA-256 verified prebuilt binaries
```

Explore the bilingual reference manual at [emacs-gfx.github.io](https://emacs-gfx.github.io) ([中文](https://emacs-gfx.github.io/zh-cn/)) · Browse [egfx Archive](https://emacs-gfx.github.io/packages/) · Read [CONTRIBUTING.md](https://github.com/emacs-gfx/.github/blob/main/CONTRIBUTING.md) · Licensed under [GPL-3.0-or-later](https://github.com/emacs-gfx/emacs-gfx/blob/main/LICENSE).
