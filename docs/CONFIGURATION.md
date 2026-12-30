# Configuration reference

Root key: `nowo_ckeditor5_editor`

## Contents

- [Top-level](#top-level)
- [Per profile (`profiles.<name>`)](#per-profile-profilesname)
- [Legacy keys and flat YAML](#legacy-keys-and-flat-yaml)
- [Form type `Ckeditor5EditorType` options](#form-type-ckeditor5editortype-options)
- [Token chrome](#token-chrome)
- [Twig overrides](#twig-overrides)
  - [Procedure](#procedure)
  - [Overridable templates](#overridable-templates)
- [Translation overrides](#translation-overrides)
- [Phone toolbar](#phone-toolbar)
- [Parameters exposed to the container](#parameters-exposed-to-the-container)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)

## Top-level

| Option            | Type   | Default   | Description |
| ----------------- | ------ | --------- | ----------- |
| `default_profile` | string | `default` | Profile name when a form field omits the `config` option. **Must** exist under `profiles`. |
| `profiles`        | map    | —         | Named profiles. At least one profile is required (or use [legacy keys and flat YAML](#legacy-keys-and-flat-yaml) input). |
| `lazy_load`       | bool   | `false`   | Default for `nowo_ckeditor5_editor_script()`: `true` renders the small lazy loader that injects the full build only when an editor becomes visible. `false` renders the full build eagerly (BC). See [USAGE.md](USAGE.md#lazy-loading-150). |
| `html_sanitizer`  | string\|null | `null` | Service id implementing `Ckeditor5HtmlSanitizerInterface`, or a built-in: `allowlist` (YouTube/Vimeo `https` iframes kept as `src` only) or `strict` (same sanitizer, every iframe dropped). `null` disables server-side sanitization (BC). See [SECURITY.md](SECURITY.md). |

## Per profile (`profiles.<name>`)

| Option        | Type   | Default                     | Description |
| ------------- | ------ | --------------------------- | ----------- |
| `toolbar`     | bool   | `true`                      | Show the CKEditor toolbar (preset still controls available plugins). |
| `min_height`  | string | `240px`                     | CSS min-height of the editable region. |
| `form_theme`  | string | `form_div_layout.html.twig` | Base Symfony form theme; must align with your app `twig.form_themes`. |
| `debug`       | bool   | `false`                     | Verbose browser console logging from the bundle script. |
| `preset`      | string | `standard`                  | Build preset: `standard`, `simple`, `minimal`, `emoji`, `typography`, `variables`, … (see `EditorPreset`). |
| `theme`       | string | `light`                     | Chrome palette: `light`, `dark`, or `auto` (`EditorTheme` backed enum). |
| `chrome`      | string | `utilities`                 | Editor frame: `utilities` (Bootstrap-style utility classes `border rounded bg-white shadow-sm`, `p-1`: today's markup) or `tokens` (UiKit `--nowo-ui-*` tokens, dark mode and content typography included; `EditorChrome`). See [Token chrome](#token-chrome). |
| `upload_url`  | string | `null`                      | Optional URL for Simple Upload Adapter (demo/apps provide POST endpoints). Requires `framework.csrf_protection` (the upload token is rendered with the field). |

## Legacy keys and flat YAML

- **Renamed keys:** `default_config` / `configs` were renamed to `default_profile` / `profiles`. Legacy keys are still accepted via normalization (mapped when the new keys are absent).
- **Flat layout:** If the root has no `profiles` (nor legacy `configs`) key, the extension maps flat keys into a single profile under `profiles` using `default_profile` (default `default`):

- `toolbar`, `min_height`, `form_theme`, `debug`, `preset`, `theme`, `chrome`, `upload_url`

Global keys `html_sanitizer` and `lazy_load` stay at the root in both layouts.

## Form type `Ckeditor5EditorType` options

| Option          | Type | Description |
| --------------- | ---- | ----------- |
| `config`        | `string\|null` | Profile name under `nowo_ckeditor5_editor.profiles`. `null`/empty uses `default_profile`. (Form option key remains `config` for BC.) |
| `editor_config` | `array` | Keys merged over the YAML profile: `toolbar`, `min_height`, `form_theme`, `debug`, `preset`, `theme`, `chrome`, `upload_url`. |
| `toolbar`       | bool | Field-level override. |
| `min_height`    | string | Field-level override. |
| `height`        | `string\|null` | Alias for min-height when `min_height` is not set. |
| `theme`         | string | Field-level palette (`light` / `dark` / `auto`; `EditorTheme`). |
| `chrome`        | string | Field-level frame (`utilities` / `tokens`; `EditorChrome`). |
| `placeholder`   | `string\|bool\|null` | Translation key in domain `NowoCkeditor5EditorBundle`, or `false` to disable. |

Standard Symfony options (`label`, `required`, `translation_domain`, `attr`, …) work as usual.

## Token chrome

`chrome: tokens` renders `<div class="ckeditor5-editor-chrome ckeditor5-editor-chrome--tokens">` (no utility classes, no
`p-1` on the mount). `ckeditor5-editor.css` then paints, from the UiKit tokens:

- the frame (`--nowo-ui-border`, `--nowo-ui-border-width`, `--nowo-ui-radius`, `--nowo-ui-surface`, `--nowo-ui-text`)
  and its focus ring (`--nowo-ui-primary`, `--nowo-ui-focus-ring-color`), with one border (no ClassicEditor double
  frame) and visible overflow so toolbar dropdowns are not cut;
- the toolbar (`--nowo-ui-surface-muted`), the editable and CKEditor's own `--ck-color-*` variables, also for the panels
  CKEditor renders in `.ck-body-wrapper` at the end of the body (dropdowns, balloons, tooltips);
- the content typography of the editable (headings, paragraphs, lists, quotes, links, `hr`, inline `code`), which a CSS
  reset such as Tailwind's preflight flattens otherwise (`--nowo-ui-font-family`, `--nowo-ui-font-display`,
  `--nowo-ui-heading-weight`, `--nowo-ui-link`).

UiKit switches its tokens in dark mode, so the editor follows the host. Without UiKit the fallbacks are light, or dark
with `theme: dark` (and `auto` under `prefers-color-scheme: dark`). Hooks: `--ckeditor5-surface`,
`--ckeditor5-surface-muted`, `--ckeditor5-text`, `--ckeditor5-muted`, `--ckeditor5-border`, `--ckeditor5-primary`,
`--ckeditor5-link`, `--ckeditor5-radius`, `--ckeditor5-border-width`, `--ckeditor5-focus-ring`, `--ckeditor5-font`,
`--ckeditor5-font-display`, `--ckeditor5-content-font-size` (default `0.9375rem`). The default `utilities` chrome and its
CSS are unchanged.

## Twig overrides

**REQ-TWIG-001.** Application templates under `templates/bundles/NowoCkeditor5EditorBundle/` **always win** over the copies inside the package. The bundle registers paths via `TwigPathsPass` so Symfony resolves app overrides first.

### Procedure

1. Identify the `<subpath>` from the table below (path relative to `src/Resources/views/` inside the bundle).
2. Create in your application: `templates/bundles/NowoCkeditor5EditorBundle/<subpath>` (same relative path and filename).
3. Clear the cache in dev if needed: `php bin/console cache:clear`.

Example — override the default form theme:

```text
templates/bundles/NowoCkeditor5EditorBundle/Form/ckeditor5_editor_theme.html.twig
```

Controllers and Twig use logical names such as `@NowoCkeditor5EditorBundle/Form/ckeditor5_editor_theme.html.twig`, never absolute filesystem paths.

### Overridable templates

| Subpath | Purpose |
| --- | --- |
| `Form/ckeditor5_editor_theme.html.twig` | Default form theme (`form_div_layout`) |
| `Form/ckeditor5_editor_theme_table.html.twig` | Table form layout |
| `Form/ckeditor5_editor_theme_bootstrap3.html.twig` | Bootstrap 3 |
| `Form/ckeditor5_editor_theme_bootstrap3_horizontal.html.twig` | Bootstrap 3 horizontal |
| `Form/ckeditor5_editor_theme_bootstrap4.html.twig` | Bootstrap 4 |
| `Form/ckeditor5_editor_theme_bootstrap4_horizontal.html.twig` | Bootstrap 4 horizontal |
| `Form/ckeditor5_editor_theme_bootstrap5.html.twig` | Bootstrap 5 |
| `Form/ckeditor5_editor_theme_bootstrap5_horizontal.html.twig` | Bootstrap 5 horizontal |
| `Form/ckeditor5_editor_theme_foundation5.html.twig` | Foundation 5 |
| `Form/ckeditor5_editor_theme_foundation6.html.twig` | Foundation 6 |
| `Form/ckeditor5_editor_theme_tailwind2.html.twig` | Tailwind 2 |

Pick the row that matches the profile `form_theme` (or your app `twig.form_themes`). See Symfony’s [How to Override Templates](https://symfony.com/doc/current/bundles/override.html).

## Translation overrides

Translations use the domain **`NowoCkeditor5EditorBundle`** (`src/Resources/translations/`). Override from your app with YAML/XLF under **`translations/`** using the same domain, e.g. `translations/NowoCkeditor5EditorBundle.en.yaml`.

| Key | English | Used for |
|-----|---------|----------|
| `ckeditor5_placeholder` | Start writing… | Default placeholder (`placeholder` option) |
| `ckeditor5_heading_paragraph` | Paragraph | Heading picker option (and its label on a paragraph) |
| `ckeditor5_heading_1` … `ckeditor5_heading_3` | Heading 1 … Heading 3 | Heading picker options |
| `ckeditor5_heading` / `ckeditor5_choose_heading` | Heading / Choose heading | Heading picker name and tooltip |
| `ckeditor5_toolbar_show_more_items` | Show more items | The "⋮" button that holds the grouped toolbar items on phones |

The heading and toolbar labels always come from this domain (not from the field's `translation_domain`), in the request
locale; the form theme passes them to the script as `data-ckeditor5-labels-value` with `data-ckeditor5-language-value`.

## Phone toolbar

On viewports up to **767.98 px** the toolbar of every preset groups the items that do not fit on one row behind
CKEditor's "⋮" *Show more items* dropdown (`toolbar.shouldNotGroupWhenFull: false`); the dropdown is CKEditor's own
(`aria-expanded`, arrow keys, Esc). Wider viewports keep the wrapping toolbar. The media query is evaluated once, when the
editor mounts (CKEditor cannot switch grouping on a live toolbar).

## Parameters exposed to the container

The DI extension sets `nowo_ckeditor5_editor.default_profile` and `nowo_ckeditor5_editor.profiles`, plus legacy aliases `nowo_ckeditor5_editor.default_config` / `nowo_ckeditor5_editor.configs` (same values), backward-compatible scalars for the **default** profile, and `nowo_ckeditor5_editor.lazy_load` (bool). Prefer resolving behaviour through `Ckeditor5EditorType` and YAML profiles.

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only (compile-time or security-sensitive), so the bundle has no settings port,
no Instance Settings section and no `runtime_settings` option.** This is the documentation-only path of
REQ-RUNTIME-004 (rule 6): a setting only moves to the database when it is not wiring, not a security control and not
needed before the database is available.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `default_profile` | string | `default` | no | yes | selects which profile the forms use; names a key of the configuration (wiring, checked when the container is built) |
| `html_sanitizer` | string\|null | `null` (no server-side sanitization) | no | yes | **security control** and compile-time wiring: decides whether the submitted HTML is sanitized and by which service (`allowlist`, `strict` or a service id); the alias and the form type argument are set when the container is built |
| `lazy_load` | bool | `false` | no | yes | selects which script the Twig function renders; a build-time switch of the front-end wiring |
| `profiles.<name>.preset` | enum | `standard` | no | yes | selects one of the fixed sets of plugins and toolbar items (`EditorPreset`) that are compiled into the shipped script |
| `profiles.<name>.toolbar`, `.min_height`, `.form_theme`, `.debug`, `.theme`, `.chrome` | bool / string / string / bool / enum / enum | `true` / `240px` / `form_div_layout.html.twig` / `false` / `light` / `utilities` | no | yes | presentation of the editor, applied when the profile is built into the form view; the Twig and asset wiring they select are compile-time |
| `profiles.<name>.upload_url` | string\|null | `null` | no | yes | **security control**: the browser posts the uploaded images and the upload CSRF token (rendered with the field) to this URL. A value that a settings editor could change from the database would let it send files and a token to any host, so the endpoint stays in configuration (or is set by the host's own code per field, see below). The bundle itself makes no outbound request. |

The [legacy and flat keys](#legacy-keys-and-flat-yaml) map to these same settings. The bundle owns no secret (the upload CSRF token is derived by Symfony's token manager and is never stored).

A host that needs a per-tenant or runtime value passes it where it renders the field, from its own store:
`'editor_config' => ['upload_url' => $this->uploads->urlFor($tenant), ...]` (see
[Form type options](#form-type-ckeditor5editortype-options)); the bundle does not read the database for it.
