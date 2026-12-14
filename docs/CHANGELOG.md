# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.14.2] - 2026-12-13](#1142---2026-12-13)
- [[1.14.1] - 2026-11-26](#1141---2026-11-26)
- [[1.14.0] - 2026-11-23](#1140---2026-11-23)
- [[1.13.0] - 2026-11-19](#1130---2026-11-19)
- [[1.12.1] - 2026-11-09](#1121---2026-11-09)
- [[1.12.0] - 2026-11-09](#1120---2026-11-09)
- [[1.11.0] - 2026-11-08](#1110---2026-11-08)
- [[1.10.2] - 2026-10-30](#1102---2026-10-30)
- [[1.10.1] - 2026-10-25](#1101---2026-10-25)
- [[1.10.0] - 2026-10-20](#1100---2026-10-20)
- [[1.9.1] - 2026-10-20](#191---2026-10-20)
- [[1.9.0] - 2026-10-15](#190---2026-10-15)
- [[1.8.0] - 2026-10-13](#180---2026-10-13)
- [[1.7.0] - 2026-10-13](#170---2026-10-13)
- [[1.6.0] - 2026-10-13](#160---2026-10-13)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.12] - 2026-10-09](#1412---2026-10-09)
- [[1.4.11] - 2026-10-02](#1411---2026-10-02)
- [[1.4.10] - 2026-09-28](#1410---2026-09-28)
- [[1.4.9] - 2026-09-27](#149---2026-09-27)
- [[1.4.8] - 2026-09-24](#148---2026-09-24)
- [[1.4.7] - 2026-09-18](#147---2026-09-18)
- [[1.4.6] - 2026-08-24](#146---2026-08-24)
- [[1.4.5] - 2026-08-20](#145---2026-08-20)
- [[1.4.4] - 2026-08-20](#144---2026-08-20)
- [[1.4.3] - 2026-08-19](#143---2026-08-19)
- [[1.4.2] - 2026-08-19](#142---2026-08-19)
- [[1.4.1] - 2026-08-18](#141---2026-08-18)
- [[1.4.0] - 2026-08-04](#140---2026-08-04)
- [[1.3.1] - 2026-07-29](#131---2026-07-29)
- [[1.3.0] - 2026-07-28](#130---2026-07-28)
- [[1.2.3] - 2026-07-27](#123---2026-07-27)
- [[1.2.2] - 2026-07-23](#122---2026-07-23)
- [[1.2.1] - 2026-07-22](#121---2026-07-22)
- [[1.2.0] - 2026-07-18](#120---2026-07-18)
- [[1.1.4] - 2026-07-16](#114---2026-07-16)
- [[1.1.3] - 2026-07-16](#113---2026-07-16)
- [[1.1.2] - 2026-07-16](#112---2026-07-16)
- [[1.1.1] - 2026-07-16](#111---2026-07-16)
- [[1.1.0] - 2026-07-13](#110---2026-07-13)
- [[1.0.3] - 2026-06-11](#103---2026-06-11)
- [[1.0.2] - 2026-05-06](#102---2026-05-06)
- [[1.0.1] - 2026-05-06](#101---2026-05-06)
- [[1.0.0] - 2026-05-06](#100---2026-05-06)

## [Unreleased]

### Documentation

- REQ-RUNTIME-004: new "Runtime settings" section in docs/CONFIGURATION.md. None of the settings is DB-capable (preset and
  `lazy_load` are build-time wiring; `upload_url` is a security control that receives files and the upload CSRF token), so the bundle has no settings port
  and no `runtime_settings` option. No code change.

## [1.14.2] - 2026-12-13

### Changed

- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

[1.14.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.14.2

## [1.14.1] - 2026-11-26

### Fixed

- The `📦 [name] script loaded` console banner now prints once per page, even when the script is loaded twice: per-name once-guard (a `Set` on `globalThis`) in `logger.ts`, with a Vitest test and rebuilt assets (REQ-ASSETS-005).

[1.14.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.14.1

## [1.14.0] - 2026-11-23

### Changed

- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The editors sit in form cards with the submit in the card footer; the lazy-loading dialog is UiKit's dialog (its inline script and load status line are gone); README screenshots are captured without the toolbar. Demo only, no bundle change.
- **Console**: the script-loaded line of `ckeditor5-editor.js` now reads `📦 [ckeditor5-editor] script loaded, build: 2026-11-23 14:05 UTC`: a readable UTC build time instead of the opaque source hash. The time comes from the committed `build-info.json` (`{sourceHash, builtAt}`): the source hash stays the change detector, `builtAt` is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no git date).

### Added

- **Console**: quiet switch for the script-loaded line: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing. The default is unchanged.

[1.14.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.14.0

## [1.13.0] - 2026-11-19

### Changed

- Scrollbars: every scrollable CKEditor surface (`.ck`: dropdown panels, lists, the editable area) now use the UiKit thin scrollbar (6px, `::-webkit-scrollbar` rules with the `--nowo-ui-scrollbar-size`, `-thumb`, `-thumb-hover` and `-track` tokens and fallbacks, standard `scrollbar-width`/`scrollbar-color` only where `::-webkit-scrollbar` is unsupported). Behaviour of the content is unchanged; see the "Scrollbars" section of the docs.
- docs: demo screenshots regenerated on the UiKit base style
- demo: opt into UiKit 2.51 `nowo_ui_kit.base_stylesheet`, use `nowo-ui-header__nav` for the masthead nav, screenshots regenerated with the themed shell
- Canonical `.scrutinizer.yml` (PHP coverage + Vitest) (REQ-CI-002)
- Spec Kit: the two `src/` files missing from `code-inventory.md` are mapped (REQ-SPECKIT-001)

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015)

### Tests

- Tests: kept-alive worker test `WorkerKeptAliveKernelTest` (one kernel or one kept set of services, never reset, 1,200 alternating iterations, memory bound) and `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed for v1.12.1; no runtime change.

### Documentation

- USAGE: new section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host, the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).

[1.13.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.13.0

## [1.12.1] - 2026-11-09

Patch: bundled CKEditor 5 49.1.0, assets rebuilt.

### Changed

- **Dependencies:** the bundled `ckeditor5` goes from 49.0.1 to 49.1.0 (built with vite 8.3.6); `src/Resources/public/ckeditor5-editor.js` and `.css` are rebuilt. No API or configuration change.

[1.12.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.12.1

## [1.12.0] - 2026-11-09

Next minor: **1.12.0**. Phone toolbar groups its overflow behind "⋮"; the heading picker is translated (Beacon MUX-41). See [UPGRADING](UPGRADING.md#to-1121).

### Added

- **Phone toolbar (MUX-41):** on viewports up to 767.98 px (`TOOLBAR_GROUP_MEDIA_QUERY`, checked when the editor mounts) every preset sets `toolbar.shouldNotGroupWhenFull: false`, so the items that do not fit on one row go behind CKEditor's built-in "⋮" *Show more items* dropdown (button with `aria-expanded`, keyboard and Esc handled by CKEditor) instead of wrapping to three rows at 390 px. Wider viewports keep today's wrapping toolbar.
- **Translated heading picker (MUX-41):** the form theme renders `data-ckeditor5-language-value` (the request locale, `en` without a request) and `data-ckeditor5-labels-value` (JSON). The heading options (*Paragraph*, *Heading 1–3*), the picker's *Heading* / *Choose heading* names and the *Show more items* button now come from the `NowoCkeditor5EditorBundle` catalogue: new keys `ckeditor5_heading_paragraph`, `ckeditor5_heading_1`, `ckeditor5_heading_2`, `ckeditor5_heading_3`, `ckeditor5_heading`, `ckeditor5_choose_heading`, `ckeditor5_toolbar_show_more_items` in de, en, es, fr, it, nl, pt. Missing or invalid labels fall back to English. Assets rebuilt.

[1.12.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.12.0

## [1.11.0] - 2026-11-08

`chrome: tokens` paints the editor frame, toolbar, panels and content typography from `--nowo-ui-*` tokens (Beacon CKE-1). Audit: Appendix IN, Pass.

### Added

- **Token chrome (CKE-1):** profile key / `editor_config` key / form option `chrome: utilities|tokens` (`EditorChrome`, default `utilities`: today's `border rounded bg-white shadow-sm` markup). `tokens` renders `ckeditor5-editor-chrome--tokens` and `ckeditor5-editor.css` paints the frame, toolbar, editable, CKEditor panels (`.ck-body-wrapper` included) and the content typography (headings, lists, quotes, links) from the UiKit `--nowo-ui-*` tokens, with light / dark fallbacks for hosts without UiKit. See [CONFIGURATION](CONFIGURATION.md#token-chrome). Assets rebuilt.

[1.11.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.11.0

## [1.10.2] - 2026-10-30

Full Vitest coverage gate over all TS sources; rebuilt editor asset See [UPGRADING](UPGRADING.md#to-1102).

### Changed

- **Tests (REQ-TEST-003):** the Vitest 100% coverage gate (lines, branches, functions, statements) now covers every TypeScript source, including the CKEditor build entry `ckeditor5-editor.ts` (presets, toolbar/plugin lists, upload + CSRF header, emoji dataset URL, theme, min height, textarea sync, mount lock, auto-init and the debounced `MutationObserver`). `ckeditor5` is replaced by a test double, so the gate measures the bundle's own glue code.
- **Assets:** `ckeditor5-editor.ts` boots without the dead `typeof document` guard (the module already reads `document` at load time); rebuilt `ckeditor5-editor.js`. No behaviour change.

[1.10.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.10.2

## [1.10.1] - 2026-10-25

Reproducible JS bundle: the build stamp is a hash of the sources instead of the build time. See [UPGRADING](UPGRADING.md#to-1101).

### Changed

- **Assets:** reproducible bundle build. `__CKEDITOR5_EDITOR_BUILD_TIME__` now holds a build id (a hash of the TypeScript/CSS sources and `pnpm-lock.yaml`) instead of the build time, so rebuilding unchanged sources (`make assets`, `make release-check`) no longer rewrites the committed JS; the console line reads `script loaded, build: <id>`.
- **Demo (REQ-TWIG-003):** the `ckeditor_demo/*` templates (show, emoji, inline_config, lazy, typography, upload_images, variables, configs, variants) render their forms through the child loop (`{% for child in form %}` + `form_row(child)`) instead of `form_row(form.content*)`; the configs/variants section headings are emitted before the first field of each section.

[1.10.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.10.1

## [1.10.0] - 2026-10-20

Asset URLs always through the asset package, translation key-parity and raw-form gates, demo smoke workflow, security docs. See [UPGRADING](UPGRADING.md#to-1100).

### Changed

- Asset URLs always go through the `nowo_ckeditor5_editor` asset package: without `framework.assets` the Twig extension registers the same named package itself (base path from `NowoCkeditor5EditorExtension::ASSET_BASE_PATH`), and the JS build resolves its own URL from the executing `<script>` instead of a hard-coded `/bundles/…` path (REQ-ASSETS-004). `NowoCkeditor5EditorTwigExtension::PUBLIC_BASE_PATH` is deprecated.
- `make validate-translations` checks key parity of every catalogue against `en`; `release-check` starts with `ensure-up` and runs `check-no-raw-html-form` and `validate-translations` (REQ-MAKE-002, REQ-MAKE-004).
- Demo: `make up` reads `PORT` from `.env` then `.env.example` and waits for a real HTTP 200; `release-verify` / `demo-smoke` follow redirects and require a final 200; the demo `release-check` runs `update-bundle` first; new `Demo smoke` workflow (tags, weekly, manual) (REQ-DEMO-005, REQ-DEMO-007, REQ-TEST-011).
- `docs/SECURITY.md` gains attack surface, threat model, logging and dependency policy sections; `.github/SECURITY.md` follows the canonical template (REQ-SEC-001, REQ-SEC-003).
- PHPDoc on every public method (REQ-CS-001); `make help` in the standard block order (REQ-MAKE-001); composer.json homepage/support URLs use the `CKEditor5EditorBundle` repository name; the co-author check accepts git worktrees.

[1.10.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.10.0

## [1.9.1] - 2026-10-20

Dependency refresh (bundle and demos), php-cs-fixer ParallelConfig(2). See [UPGRADING](UPGRADING.md#to-191).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).

### Documentation

- Documentation: wave-1 REQ compliance — canonical issue templates, GitHub links use the `CKEditor5EditorBundle` repository slug, README documentation list order (PSR moved to Additional documentation), CONTRIBUTING Cursor Agent queue settings (REQ-IDE-006), TOCs on long docs, demo compose project name `ckeditor5-editor-bundle-demo-symfony-8` and commented `.env.example`, Spec Kit inventory refresh (42/42) with non-goals and validation commands.

[1.9.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.9.1

## [1.9.0] - 2026-10-15

### Changed

- **Editor CSS is a file, not an injected `<style>` (strict CSP).** The Vite build now emits `src/Resources/public/ckeditor5-editor.css` (CKEditor 5 styles + widget CSS, ~277 kB) and `ckeditor5-editor.js` no longer creates a `<style>` element at runtime (1.29 MB → 1.01 MB). `nowo_ckeditor5_editor_script()` renders `<link rel="stylesheet">` (content-hash `?v=`, same nonce as the script) before the eager build; in lazy mode the loader reads `data-ckeditor5-css` and links the stylesheet once, right before it injects the build. Pages with a CKEditor no longer need `style-src-elem 'unsafe-inline'` without a nonce.
- **Emoji preset is self-hosted.** The `emoji` preset loads its dataset from the bundle (`Resources/public/emoji/16/en.json`, resolved next to the build URL) through `emoji.definitionsUrl` instead of `https://cdn.ckeditor.com/ckeditor5/data/emoji/16/en.json`, which `connect-src 'self'` blocked (empty picker) and which leaked a request to a third party.

[1.9.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.9.0

## [1.8.0] - 2026-10-13

### Changed

- **Requirements:** Symfony floor raised to **7.4** (`^7.4 || ^8.0`, was `^6.4 || ^7.0 || ^8.0`) so the lowest allowed version matches the CI matrix (7.0 cell dropped; coverage runs on PHP 8.2 + Symfony 7.4).
- **Composer:** dropped the unused direct `symfony/routing` requirement (nothing in `src/` uses it; it still comes with `symfony/framework-bundle`). `twig/extra-bundle` and `twig/string-extra` stay required per the Nowo Twig Extra baseline (REQ-TWIG-004).
- **Form theme:** the widget CSS (min-height, dark theme tokens) moved from an inline `<style>` printed for every widget instance to `src/Resources/assets/src/ckeditor5-editor-widget.css`, bundled into `ckeditor5-editor.js` and injected once per page together with the CKEditor 5 styles (same CSP requirement as before). Assets rebuilt.
- **Dev:** Vitest 4 (`vitest` / `@vitest/coverage-v8` `^4.1.11`).

[1.8.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.8.0

## [1.7.0] - 2026-10-13

### Security

- **HTML sanitizer (`html_sanitizer: allowlist` / `strict`):** `AllowlistCkeditor5HtmlSanitizer` is rebuilt on `symfony/html-sanitizer` (new dependency). The old regex filter let `<img/onerror=alert(1) src=x>` and entity-encoded schemes such as `href="&#106;avascript:…"` through. Now only allowlisted elements/attributes are kept (every `on*` handler is dropped), links must be `http`, `https`, `mailto` or relative, images `http`, `https` or relative, and an embed iframe needs an absolute `https://` URL on the YouTube/Vimeo list. Same class, constructor and allowlist vs strict behaviour.

### Fixed

- The container now compiles when the host app disables `framework.csrf_protection` (`security.csrf.token_manager` is an optional dependency of `Ckeditor5EditorType`). A profile with `upload_url` then throws a clear `LogicException` when rendered.

[1.7.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.7.0

## [1.6.0] - 2026-10-13

### Changed

- Repository: `.twig-cs-fixer.cache` is now git-ignored.
- **Bundled editor:** `src/Resources/public/ckeditor5-editor.js` rebuilt with CKEditor 5 **v49.0.0** (was v48.5.2). All imported OSS plugins (Essentials, Heading, Link, Image*, Table*, List, Emoji, Mention, etc.) and the `licenseKey: 'GPL'` setup are unchanged; TypeScript tests pass at 100% coverage.

### Dependencies

- `happy-dom` 20.14.5 → 20.14.6 (frontend tooling; #72).
- `ckeditor5` 48.5.2 → 49.0.0 (frontend tooling; #73).
- `vite` 8.3.2 → 8.3.4 (frontend tooling; #74).

[1.6.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.6.0

## [1.5.0] - 2026-10-13

### Added

- **Lazy loader** `ckeditor5-editor-loader.js` (~2.6 kB, separate Vite entry): watches `[data-ckeditor5-root="1"]` widgets and injects the full build (`ckeditor5-editor.js`, ~1.2 MB) **once**, when a widget is visible — at load, or later revealed (`<dialog>` opened, `<details>` expanded, hidden ancestor shown, scrolled into view via `IntersectionObserver`, root inserted later). The full build then boots as usual (`runInit()` + `MutationObserver`). Escape hatch: `window.NowoCkeditor5EditorLoader.load()` (also `refresh()`, `isLoaded()`, `disconnect()`). The build URL comes from `data-ckeditor5-src` on the loader tag; its `nonce` is copied onto the injected script.
- **Twig `nowo_ckeditor5_editor_script(options = null, nonce = null)`**: renders the eager `<script defer>` (default) or the lazy loader (`true` / `{lazy: true}`), with optional CSP nonce (`{nonce: csp_nonce('script')}`).
- **Twig `nowo_ckeditor5_editor_asset_url(filename = 'ckeditor5-editor.js')`**: asset-package URL plus `?v=<xxh3 content hash>`, so hosts can cache `/bundles/*` long-term.
- **Config `lazy_load`** (bool, default `false`): default for the `lazy` option of `nowo_ckeditor5_editor_script()`; container parameter `nowo_ckeditor5_editor.lazy_load`.
- Demo (Symfony 8): *Lazy loading* page with the editor inside a closed `<dialog>`; layout uses `nowo_ckeditor5_editor_script()`.

### Changed

- `pnpm run build` now runs two Vite builds (`vite.config.ts` for the editor, `vite.loader.config.ts` for the loader). Vitest coverage gate (100%) includes the loader.

### Notes

- Backwards compatible: existing `asset(nowo_ckeditor5_editor_asset_path('ckeditor5-editor.js'), nowo_ckeditor5_editor_asset_package())` tags keep working; eager loading stays the default.

[1.5.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.5.0

## [1.4.12] - 2026-10-09

### Changed

- Dev dependencies (Dependabot): Vite 8.3.2, `@types/node` 26.6.4, `igor-php/igor-php` 0.10, `nowo-tech/phpstan-frankenphp` 1.2.1, `phpstan/phpstan-phpunit`; `pnpm-lock.yaml` in sync.
- Composer lock refresh: PHPStan 2.3.1 (+ phpunit/symfony extensions 2.1), PHPUnit 11.5.57, Rector 2.7.0, Symfony 7.4.20, Twig 3.30.0.
- Demo (Symfony 8): Symfony 8.1.8, Twig 3.30.0, `twig/extra-bundle` 3.29.0, HotReloadBundle 1.5.4, TwigInspectorBundle 1.1.7; regenerated `config/reference.php`.

[1.4.12]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.12

## [1.4.11] - 2026-10-02

### Fixed

- **Duplicate editors:** `initCkeditor5Root()` now sets a synchronous `data-ckeditor5-mounting` lock before `ClassicEditor.create`. Concurrent calls (MutationObserver auto-observe + explicit `initCkeditor5Root`) no longer race and mount multiple toolbars on the same widget.

### Added

- **`data-ckeditor5-auto-observe="0"`** on `<html>` or `<body>`: boot still runs `runInit()` once for existing `[data-ckeditor5-root]` widgets, but does **not** attach the MutationObserver. Use this when the host mounts editors only via `NowoCkeditor5Editor.initCkeditor5Root()`.
- `NowoCkeditor5Editor.isAutoObserveEnabled()` helper.

### Changed

- MutationObserver callbacks are debounced to the next macrotask (`setTimeout(0)`).

[1.4.11]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.11

## [1.4.10] - 2026-09-28

### Changed

- Dev dependencies: bump `@types/node`, Vite, CKEditor5, phpstan-frankenphp, php-cs-fixer; sync `pnpm-lock.yaml` for frozen lockfile CI.

[1.4.10]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.10

## [1.4.9] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

[1.4.9]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.9

## [1.4.8] - 2026-09-24

### Changed

- **FrankenPHP:** PHPStan uses `ruleset-classic.neon` + `ruleset-worker-strict.neon` (worker rules plus request-superglobal flags).
- **Tests:** regression covering consecutive `buildView()` on the same `Ckeditor5EditorType` instance without kernel reset (CSRF must not leak across requests).

### Documentation

- **FRANKENPHP-WORKER-AUDIT.md:** full audit for worker mode with `reset_kernel: false` (scenario B) — verdict Viable.
- Specs: US-05 / FR-WORKER-001; DEMO-FRANKENPHP and README link the audit.

### Notes

- **No API or configuration changes** for integrators.

## [1.4.7] - 2026-09-18

### Added

- **`html_sanitizer: strict`:** same allowlist sanitizer as `allowlist`, but every `iframe` is dropped. Use it for public HTML that must not embed third-party players (legal pages).

### Fixed

- **Allowlist sanitizer:** unquoted and glued event handlers, unquoted `javascript:` / `data:` / `vbscript:` URLs, and `srcdoc` no longer survive. A kept YouTube/Vimeo iframe is rewritten to `src` only.

### Documentation

- **CONFIGURATION.md** and baseline spec inventory include `html_sanitizer` (`null` / `allowlist` / `strict`).

## [1.4.6] - 2026-08-24

### Changed

- **QA:** add `phpstan-frankenphp` extension (REQ-CS-005).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.4.8]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.8
[1.4.7]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.7
[1.4.6]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.6

## [1.4.5] - 2026-08-20

### Changed

- **Allowlist sanitizer:** keep `figure` / `figcaption` / `h5` / `h6` / `sub` / `sup` / `mark` / `caption` in addition to the previous heading/table/iframe set so production `html_sanitizer: allowlist` is less lossy for typical CKEditor 5 markup.

### Documentation

- **UPGRADING.md:** production Flex recipe enables the sanitizer; list kept tags and how to supply a custom sanitizer if the allowlist is still too strict.

[1.4.5]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.5

## [1.4.4] - 2026-08-20

### Documentation

- **SECURITY.md / REQ-SEC-004:** re-audit **Pass (good)** — Flex `when@prod` `html_sanitizer: allowlist` confirmed as production default.

## [1.4.3] - 2026-08-19

### Changed

- **Tests:** 100% PHP coverage for `html_sanitizer` wiring in `Ckeditor5EditorType`.

[1.4.3]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.3

## [1.4.2] - 2026-08-19

### Added

- **`html_sanitizer` config** (opt-in, BC-safe): set to `allowlist` or a custom service id to sanitize HTML on form submit via `Ckeditor5HtmlSanitizeTransformer` (mirrors TiptapEditorBundle).
- **Flex recipe `when@prod`**: enables `html_sanitizer: allowlist` by default in production profiles.

[1.4.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.2

## [1.4.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.4.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.4.1

## [1.4.0] - 2026-08-04

### Added

- **REQ-TWIG-004:** require `twig/extra-bundle` + `twig/string-extra`; `make check-twig-extra` in `release-check`; demos register `TwigExtraBundle`.
- **Twig-CS-Fixer:** `vincentlanglet/twig-cs-fixer`, `.twig-cs-fixer.php`, `composer twig:lint` / `twig:fix`.

### Changed

- Rector skips generated fixture cache (`tests/Fixtures/app/var`) and `reference.php`.
- `check-open-prs` resolves `owner/repo` from the `origin` remote (`-R`) when `gh` default detection fails.
- Demo `test-coverage` aliases the smoke `composer test` script (no demo PHPUnit suite).
- Demo healthchecks accept HTTP **2xx/3xx** (redirects), matching the `make up` readiness probe.

## [1.3.1] - 2026-07-29

### Changed

- **REQ-MAKE-010:** Makefiles prefer `docker compose` (V2) with fallback to `docker-compose` (V1).
- **REQ-MAKE-009:** monorepo `update-deps` includes are optional (`-include`) so standalone CI checkouts do not fail.

## [1.3.0] - 2026-07-28

### Added

- **REQ-PHP-001:** backed enum `EditorTheme` (`light` / `dark` / `auto`) for dashboard chrome palette.
- **REQ-SF-005:** `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` in `phpunit.xml.dist`.
- **REQ-CS-006:** explicit `phpstan-baseline.neon` with `ignoreErrors: []`.
- TOC (`## Table of contents`) on long docs (REQ-DOCS-005).

### Changed

- **REQ-DEMO-010:** demo FrankenPHP image `dunglas/frankenphp:1-php8.5-alpine`; demo PORT fallback **8021**.
- **REQ-DOCS-002/004:** README Documentation order; GitHub stars badge; Coverage badge **100%**.
- **REQ-ASSETS-001:** `packageManager: pnpm@10.34.5`; CI Vitest via **pnpm**; removed `package-lock.json` (ignore + delete).

## [1.2.3] - 2026-07-27

### Added

- `make check-open-prs` (REQ-REL-003) wired into `release-check` via `.scripts/check-open-prs.sh`.
- `make demo-smoke` / `make -C demo demo-smoke` (REQ-TEST-011) — alias of demo `release-verify` (boot + HTTP 200).
- [`USAGE.md`](USAGE.md): Twig template override procedure and link to the overridable templates table (REQ-TWIG-001).
- [`SECURITY.md`](SECURITY.md): AI security audit record (REQ-SEC-004) — **Pass (conditional)**, 2026-07-27.

### Changed

- Dependabot: dependency/CI bumps (php-cs-fixer, rector, phpstan, actions/cache, action-gh-release, ckeditor5 **48.3.1**, vite **8.x**, TypeScript/tooling).
- Security docs: CSP / MutationObserver notes; explicit HTML sanitization reminder from [`USAGE.md`](USAGE.md).
- Maintainer docs: [`RELEASE.md`](RELEASE.md) prerequisites include `check-open-prs` and demo smoke.

## [1.2.2] - 2026-07-23

### Added

- Dev QA: `nowo-tech/phpstan-frankenphp` (`require-dev`) with classic + worker rulesets in `phpstan.neon.dist` (REQ-CS-005).
- GitHub automation: [`.github/copilot-instructions.md`](../.github/copilot-instructions.md), [`.github/dependabot.yml`](../.github/dependabot.yml), [`.github/workflows/pr-lint.yml`](../.github/workflows/pr-lint.yml), [`.github/workflows/stale.yml`](../.github/workflows/stale.yml) (REQ-GH-001/002/004/005).
- README: FrankenPHP Friendly Worker Mode banner ([`docs/images/frankenphp-friendly.png`](images/frankenphp-friendly.png)) after PHPStan FrankenPHP rules (REQ-DOCS-017).

### Changed

- [`CONFIGURATION.md`](CONFIGURATION.md): Twig override procedure + overridable templates table (REQ-TWIG-001); table of contents.
- README: explicit numeric coverage for PHP / TS/JS / Python (REQ-TEST-007).
- TypeScript: English JSDoc on `logger.ts` and exported entry helpers (REQ-ASSETS-002).
- Demo `.gitignore`: ignore `/.pnpm-store` (REQ-GITIGNORE-003).
- PHP-CS-Fixer: enable `fully_qualified_strict_types.import_symbols` (aligns with Nowo CS baseline).

## [1.2.1] - 2026-07-22

### Changed

- Demo FrankenPHP: select runtime with **`FRANKENPHP_MODE`** (`worker` default / `classic`) via `.env` + Compose; extract `docker/entrypoint.sh` (no longer inline in the Dockerfile).
- Documentation: [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md), demo README, and root README aligned with `FRANKENPHP_MODE` (no longer implies `APP_ENV=dev` alone disables workers).

## [1.2.0] - 2026-07-18

### Changed

- Configuration: renamed YAML keys **`default_config`** / **`configs`** to **`default_profile`** / **`profiles`** (AuditKit-style). Legacy keys still accepted via normalization; container parameters keep legacy aliases. Form option `config` unchanged. See [`UPGRADING.md`](UPGRADING.md) and [`CONFIGURATION.md`](CONFIGURATION.md).
- Documentation, Flex recipe, demo, and fixtures updated to the new key names.

## [1.1.4] - 2026-07-16

### Added

- CI: **`git-hygiene`** job enforcing **REQ-GIT-001** (no Cursor co-author trailers) with full-history checkout.
- CodeRabbit: [`.coderabbit.yaml`](../.coderabbit.yaml) and [`.github/workflows/coderabbit.yml`](../.github/workflows/coderabbit.yml).
- Maintainer tooling: Spec Kit (`.specify/`), Cursor skills/rules, `.githooks/commit-msg`, and `.scripts/check-no-cursor-coauthor.sh` / `strip-cursor-coauthor-from-history.sh`.
- Makefile targets: **`check-no-cursor-coauthor`**, **`strip-cursor-coauthor-from-history`**, **`setup-hooks`** (wired into **`release-check`**).

### Changed

- [`RELEASE.md`](RELEASE.md): re-run the co-author check after the release commit and before `git push`.
- `.gitignore`: ignore Cursor local sandbox (`.cursor/sandbox.json`).

### Fixed

- PHP-CS-Fixer: exclude auto-generated `demo/symfony8/config/reference.php` (same approach as the integration fixture).

## [1.1.3] - 2026-07-16

### Fixed

- Composer: require **`symfony/asset`** so registering the `nowo_ckeditor5_editor` asset package (since **1.1.0**) does not fail when FrameworkBundle enables assets during kernel boot / integration tests.

## [1.1.2] - 2026-07-16

### Added

- Translations: placeholder string for **de**, **fr**, **it**, **nl**, and **pt** (`NowoCkeditor5EditorBundle.*.yaml`).
- Documentation: [`GITHUB_CI.md`](GITHUB_CI.md), [`SPEC-KIT.md`](SPEC-KIT.md), and root [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (linked from the README).

### Changed

- Demo Symfony 8 Docker image: enable PHP **`intl`** extension (alongside `zip`).

## [1.1.1] - 2026-07-16

### Removed

- Demo: **`demo/symfony7`** (Symfony **7.4** FrankenPHP app). Use **`demo/symfony8`** for local demos; Symfony **7.x** remains covered by the CI PHPUnit matrix.

## [1.1.0] - 2026-07-13

### Added

- Symfony asset package **`nowo_ckeditor5_editor`** (auto-registered via `framework.assets.packages`) for correct URLs with [AssetMapper](https://symfony.com/doc/current/frontend/asset_mapper.html) and multi-package apps.
- Twig helper **`nowo_ckeditor5_editor_asset_package()`**.

### Changed

- **`nowo_ckeditor5_editor_asset_path()`** returns a relative filename (e.g. `ckeditor5-editor.js`) for use with `asset(..., nowo_ckeditor5_editor_asset_package())` instead of a hard-coded `bundles/nowockeditor5editor/...` path.
- Documentation, README, and demos: bootstrap `<script>` tag updated to the two-argument `asset()` form.
- [`INSTALLATION.md`](INSTALLATION.md): new **AssetMapper** subsection.

## [1.0.3] - 2026-06-11

### Changed

- Documentation: explicit Symfony compatibility (**6.4**, **7.4+**, **8.0**, **8.1+**) and PHP minimums in README, [`INSTALLATION.md`](INSTALLATION.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`UPGRADING.md`](UPGRADING.md), [`DEMO-FRANKENPHP.md`](DEMO-FRANKENPHP.md), and demo READMEs; fixed demo `symfony7` / `symfony8` READMEs (were copied from another bundle).
- CI: PHPUnit matrix adds **Symfony 7.4** and **8.1**; Composer `platform.php` override applies to all **Symfony 8.x** jobs (`8.*` pattern).
- Demos: **`demo/symfony7`** pins **Symfony 7.4.***; **`demo/symfony8`** pins **Symfony 8.1.*** (incl. `symfony/translation`); lock files and Symfony Flex scaffolding refreshed.
- Makefiles: **`REQ-MAKE-008`** `update-deps` targets (bundle root + demo aggregate + per-demo).
- Added [`SPEC-DRIVEN-DEVELOPMENT.md`](SPEC-DRIVEN-DEVELOPMENT.md); cross-link from [`ENGRAM.md`](ENGRAM.md) and README.

### Fixed

- `demo/symfony8/Makefile`: missing closing parenthesis in `update-deps` include.

## [1.0.2] - 2026-05-06

### Fixed

- CI: PHPUnit matrix for **Symfony 8.0** overrides Composer `platform.php` to match the job PHP version so dependency resolution satisfies Symfony 8’s **PHP ≥8.4** requirement while the repository keeps a **8.2.x** platform pin for `composer install` / PHP **8.2** jobs.
- PHPStan: `tests/Fixtures/app/var (?)` optional exclude so `composer phpstan` succeeds when the integration fixture cache directory does not exist yet (e.g. fresh CI checkout).

## [1.0.1] - 2026-05-06

### Fixed

- Composer: set `config.platform.php` to `8.2.30` and regenerate `composer.lock` (Symfony **7.4.x**) so `composer install` works on PHP **8.2** CI jobs; Symfony **8** needs PHP **≥8.4** (matrix jobs still upgrade to Symfony 8 on 8.4+).

## [1.0.0] - 2026-05-06

First semver release (documented stable line, CI and Packagist aligned with tag `v1.0.0`).

### Added

- Full Nowo bundle documentation (`docs/`), GitHub issue/PR templates, `CODEOWNERS`, `.github/SECURITY.md`, release workflows (`release.yml`, `sync-releases.yml`).
- Cursor baseline (`.cursor/mcp.json`, `.cursorignore`, `.cursor/rules`) and [ENGRAM.md](ENGRAM.md).
- Integration tests booting a minimal Symfony kernel (`tests/Integration/`, `tests/Fixtures/app/`).
- [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md) for FrankenPHP demos and worker vs development behaviour.
- Canonical README (badges, **Found this useful?**, **Tests and coverage**, FrankenPHP worker note).
- PHPUnit: integration suite + unit test for `upload_url` CSRF branch (**100%** PHP Clover on `src/`).
- PHP-CS-Fixer finder excludes generated integration fixture cache and `tests/Fixtures/app/config/reference.php`.

[Unreleased]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.14.2...HEAD
[1.4.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.1.4...v1.2.0
[1.1.4]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/nowo-tech/CKEditor5EditorBundle/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nowo-tech/CKEditor5EditorBundle/releases/tag/v1.0.0
