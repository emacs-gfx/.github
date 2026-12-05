# Contributing to Emacs GFX (EGFX)

Thank you for your interest in contributing to the Emacs GFX ecosystem!

## Monorepo First

All first-party EGFX packages, native C/Objective-C/Win32/Linux/Rust backends, native GUI apps, the game ecosystem, brand assets, and the bilingual documentation site are developed together in the **[Emacs GFX Monorepo](https://github.com/emacs-gfx/emacs-gfx)**:

- `packages/egfx/` — core GPU 2D engine, retained scene protocol, OS child-view container host, and `native/include/egfx_abi.h` (projected to **[emacs-gfx/egfx](https://github.com/emacs-gfx/egfx)**).
- `packages/egfx-audio/` — zero-dependency OS-native PCM stream & 32-voice stereo mixer (projected to **[emacs-gfx/egfx-audio](https://github.com/emacs-gfx/egfx-audio)**).
- `packages/egfx-wgpu/` — zero-copy Rust `wgpu` direct-GPU provider & WGSL shader bridge (projected to **[emacs-gfx/egfx-wgpu](https://github.com/emacs-gfx/egfx-wgpu)**).
- `apps/egfx-browser/` — native OS WebView browser built on `egfx` containers (projected to **[emacs-gfx/egfx-browser](https://github.com/emacs-gfx/egfx-browser)**).
- `games/` — layered 60 FPS game ecosystem (`egfx-game`, `egfx-retro`, `egfx-doom`, `egfx-bevy`, `egfx-arcade`, projected together to **[emacs-gfx/egfx-games](https://github.com/emacs-gfx/egfx-games)**).
- `site/` — bilingual Astro + Starlight website published to **[emacs-gfx.github.io](https://emacs-gfx.github.io)**.

### Pull Requests

- **Open all pull requests against [emacs-gfx/emacs-gfx](https://github.com/emacs-gfx/emacs-gfx/pulls).**
- All five standalone repositories (`egfx`, `egfx-audio`, `egfx-wgpu`, `egfx-browser`, `egfx-games`) are automated read-only projections of the monorepo to prevent history divergence.
- Opening a PR in `emacs-gfx/emacs-gfx` automatically runs Elisp byte-compilation (`byte-compile-error-on-warn`), ERT acceptance suites, public API verification, native module builds, and site build checks.

### Issues

- **Open all issues in [emacs-gfx/emacs-gfx/issues](https://github.com/emacs-gfx/emacs-gfx/issues)** (issues are disabled on read-only projection repositories).

## Local Checks

Contributors need **GNU Emacs 29.1+** (with dynamic module support), **Git**, a native C compiler (`clang` / `gcc` / MinGW-w64), and **Rust** (`cargo`) for `egfx-wgpu` / `egfx-bevy`:

```sh
git clone https://github.com/emacs-gfx/emacs-gfx.git
cd emacs-gfx
make native      # compile native dynamic modules
make check       # byte-compile, run ERT suites, and verify public APIs across all 9 packages
make site-build  # optional: build the Astro documentation site
```

## Guidelines

- **Public API boundaries**: Declare every supported public function, variable, and macro in the package's root `<pkg>.el` Commentary. Consumers and tests must only `require` the root package, never internal `lisp/` libraries or `--` helpers.
- **Zero-link C ABI (`egfx_abi.h`)**: Native providers discover `egfx` at runtime through `egfx_host_api_v3` via `egfx-register-native-module` and must never link directly against `egfx-core.so/.dylib/.dll`.
- **Main-thread UI & non-blocking input**: OS view creation, geometry sync, and occlusion updates must run on the UI main thread; heavy rendering or decoding belongs on worker threads; never steal Emacs frame keyboard focus on creation or resize.
- **Commit messages**: Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
