# Contributing to Emacs GFX (EGFX)

Thank you for your interest in contributing to the Emacs GFX ecosystem!

## Monorepo First

All first-party EGFX packages, native C/Objective-C/Win32/Linux backends, native GUI apps, brand assets, and the bilingual documentation site are developed together in the **[Emacs GFX Monorepo](https://github.com/emacs-gfx/emacs-gfx)**:

- `packages/egfx/` — core GPU 2D engine, retained scene protocol, OS child-view container host, and `native/egfx_abi.h` (projected to **[emacs-gfx/egfx](https://github.com/emacs-gfx/egfx)**).
- `apps/egfx-browser/` — native OS WebView browser built on `egfx` containers (projected to **[emacs-gfx/egfx-browser](https://github.com/emacs-gfx/egfx-browser)**).
- `site/` — bilingual Astro + Starlight website published to **[emacs-gfx.github.io](https://emacs-gfx.github.io)**.

### Pull Requests

- **Open all pull requests against [emacs-gfx/emacs-gfx](https://github.com/emacs-gfx/emacs-gfx/pulls).**
- Standalone package repositories (`emacs-gfx/egfx`, `emacs-gfx/egfx-browser`) mirror the monorepo packages to prevent history divergence.
- Opening a PR in `emacs-gfx/emacs-gfx` automatically runs Elisp byte-compilation (`byte-compile-error-on-warn`), ERT acceptance suites, public API verification, and site build checks.

### Issues

- **Core engine, GPU backends, container ABI, docs, and tooling**: open issues in **[emacs-gfx/emacs-gfx/issues](https://github.com/emacs-gfx/emacs-gfx/issues)**.
- **Native applications**: open issues either in the app repository (e.g. `emacs-gfx/egfx-browser`) or in `emacs-gfx/emacs-gfx`.

## Local Checks

Contributors need **GNU Emacs 29.1+** (with dynamic module support), **Git**, and a native C compiler (`clang` / `gcc` / MSVC) for native backend changes:

```sh
git clone https://github.com/emacs-gfx/emacs-gfx.git
cd emacs-gfx
make native   # compile egfx and egfx-browser native dynamic modules
make check    # byte-compile, run ERT suites, and verify public APIs
make site-build  # optional: build the Astro documentation site
```

## Guidelines

- **Public API boundaries**: Declare every supported public function, variable, and macro in the package's root `<pkg>.el` Commentary. Consumers and tests must only `require` the root package, never internal `lisp/` libraries or `--` helpers.
- **Zero-link C ABI (`egfx_abi.h`)**: Native providers discover `egfx` at runtime through `egfx_host_api_v3` via `egfx-register-native-module` and must never link directly against `egfx-native.so/.dylib/.dll`.
- **Main-thread UI & non-blocking input**: OS view creation, geometry sync, and occlusion updates must run on the UI main thread; heavy rendering or decoding belongs on worker threads; never steal Emacs frame keyboard focus on creation or resize.
- **Commit messages**: Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
