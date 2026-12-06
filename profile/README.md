<h1 align="center"><img src="https://raw.githubusercontent.com/emacs-gfx/emacs-gfx/main/design/egfx-logo.svg" alt="EGFX — Emacs Native Graphics Engine" width="420"></h1>

<p align="center">
  <a href="https://github.com/emacs-gfx/emacs-gfx"><img src="https://img.shields.io/badge/monorepo-emacs--gfx-0284c7" alt="Monorepo"></a>
  <a href="https://github.com/emacs-gfx/egfx"><img src="https://img.shields.io/badge/engine-egfx-0ea5e9" alt="Core Engine"></a>
  <a href="https://github.com/emacs-gfx/egfx-wgpu"><img src="https://img.shields.io/badge/gpu-egfx--wgpu-0ea5e9" alt="wgpu Provider"></a>
  <a href="https://github.com/emacs-gfx/egfx-audio"><img src="https://img.shields.io/badge/audio-egfx--audio-0ea5e9" alt="Audio Mixer"></a>
  <a href="https://github.com/emacs-gfx/egfx-browser"><img src="https://img.shields.io/badge/app-egfx--browser-0ea5e9" alt="Native Browser"></a>
  <a href="https://github.com/emacs-gfx/egfx-games"><img src="https://img.shields.io/badge/games-egfx--games-0ea5e9" alt="Games Ecosystem"></a>
</p>

<p align="center">
  <a href="https://emacs-gfx.github.io"><img src="https://img.shields.io/badge/docs-emacs--gfx.github.io-0284c7" alt="Documentation"></a>
  <a href="https://emacs-gfx.github.io/packages/"><img src="https://img.shields.io/badge/ELPA-emacs--gfx.github.io%2Fpackages-0284c7" alt="ELPA Archive"></a>
  <img src="https://img.shields.io/badge/Emacs-29.1%2B-0284c7" alt="Emacs 29.1+">
  <a href="https://t.me/vhkdzszh"><img src="https://img.shields.io/badge/Telegram-@vhkdzszh-26A5E4?logo=telegram&logoColor=white" alt="Telegram channel"></a>
  <a href="https://t.me/+4X48uOJC0KBkOWY1"><img src="https://img.shields.io/badge/Group-Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram group"></a>
</p>

**EGFX** (Emacs Native Graphics Engine) brings hardware-accelerated GPU rendering, OS child-view containers, native audio, real-time occlusion hole-punching, and a zero-link C/Rust provider ABI to stock **GNU Emacs 29.1+** — without patching the Emacs C binary or bundling Chromium.

- **Development & PRs**: **[emacs-gfx/emacs-gfx](https://github.com/emacs-gfx/emacs-gfx)** — the official monorepo (`packages/`, `apps/`, `games/`, `design/`, `site/`).
- **Official ELPA Archive**: **[emacs-gfx.github.io/packages/](https://emacs-gfx.github.io/packages/)** — install any package with Emacs's built-in `package.el`, plus `M-x egfx-install-native` for prebuilt binaries.
- **Core Engine (`egfx`)**: **[emacs-gfx/egfx](https://github.com/emacs-gfx/egfx)** — Metal / Direct3D 11 / Vulkan GPU canvas, retained scene graph, native OS view container host, relative Pointer Lock, Gamepad, prebuilt binary installer, and `egfx_abi.h` ABI v3.
- **Direct GPU & Audio Libraries**: **[emacs-gfx/egfx-wgpu](https://github.com/emacs-gfx/egfx-wgpu)** (zero-copy Rust `wgpu` shaders, 16K 2D sprite batching, 3D meshes, Post-FX) and **[emacs-gfx/egfx-audio](https://github.com/emacs-gfx/egfx-audio)** (zero-dependency CoreAudio / WinMM / PulseAudio PCM & 32-voice stereo mixer).
- **Native Browser (`egfx-browser`)**: **[emacs-gfx/egfx-browser](https://github.com/emacs-gfx/egfx-browser)** — native OS WebView browser (`WKWebView` / `WebView2` / `WebKitGTK`) embedded directly inside Emacs windows with Link Hints, Reader mode, Edit with Emacs, SQLite history, adblock, and multi-profile isolation.
- **Game Ecosystem (`egfx-games`)**: **[emacs-gfx/egfx-games](https://github.com/emacs-gfx/egfx-games)** — complete layered 60 FPS game suite (`egfx-game` + *Starlight Meadow*, `egfx-retro` Libretro host, `egfx-doom` 3D FPS, `egfx-bevy` Rust ECS 3D host, and the **EGFX ARCADE** cover-wall launcher with WebGL2/WASM runner).
- **Sibling Ecosystem**: **[Emacs TAF (ETAF)](https://github.com/emacs-taf)** builds declarative text applications and CSS layouts in Emacs buffers; **EGFX** supplies the independent GPU and native OS surface foundation that ETAF and standalone Emacs packages consume.

```elisp
;; One-click install via the official ELPA package archive (GNU Emacs 29.1+):
(require 'package)
(add-to-list 'package-archives
             '("egfx" . "https://emacs-gfx.github.io/packages/") t)
(package-initialize)
;; M-x package-refresh-contents RET
;; M-x package-install RET egfx-browser RET
;; M-x package-install RET egfx-arcade RET
;; M-x egfx-install-native RET
```

Explore the bilingual reference manual at [emacs-gfx.github.io](https://emacs-gfx.github.io) ([中文](https://emacs-gfx.github.io/zh-cn/)) · Browse [ELPA Packages](https://emacs-gfx.github.io/packages/) · Read [CONTRIBUTING.md](https://github.com/emacs-gfx/.github/blob/main/CONTRIBUTING.md) · Licensed under [GPL-3.0-or-later](https://github.com/emacs-gfx/emacs-gfx/blob/main/LICENSE).
