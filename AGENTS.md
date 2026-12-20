# ideasonpurpose/wp-data-model

Public Composer library for building WordPress data-model plugins: base classes for custom post types and taxonomies, label generation, renaming built-in types, and the private-plugin update checker. Latest tag `v1.0.0`; default branch `master`. Check `composer.json`/`package.json` and `git tag` rather than trusting versions written here.

Plugin code refers to library classes with the alias `WP`, as in `WP\DataModel` (`use IdeasOnPurpose\WP;`). Inside this repo, `src/` files are already in the `IdeasOnPurpose\WP` namespace.

## Layout

- `src/DataModel.php` — abstract `DataModel`. Plugins extend it and implement `register()`. The constructor finds the child class file via reflection and treats it as the plugin file, so the subclass must be defined in the plugin's main file. It starts `Plugin\Api`, runs `register()` on `init` priority 5, `parseTaxonomyMap()` on `init` priority 100, `parseTaxonomyFilterMap()` on `restrict_manage_posts`, and shows new types in nav menus for users with no saved metabox state.
- `$taxonomyMap` and `$taxonomyFilterMap` are instance properties, set as `$this->...` in the plugin's `register()`. `taxonomyMap` is additive and keyed by taxonomy slug.
- `src/CPT.php`, `src/Taxonomy.php` — abstract bases; subclasses implement `props()`. Register on `init` priority 10; `$css` is inlined on `wp-admin` by `adminStyles()` on `admin_enqueue_scripts`, so plugin subclasses must not override `adminStyles()`. The CPT constructor stores its argument in `$menu_index` before `props()`; it does not set `menu_position`. The Taxonomy constructor calls `props()` before storing its `$post_types` argument. `CPT::filterByTaxonomy()` only logs a moved-method error; plugins use `$this->taxonomyFilterMap`.
- `src/DataModel/Labels.php` — `Labels::post_type($singular, $plural, $hierarchical = true)` and `Labels::taxonomy(...)` return `stdClass` label objects built from WordPress defaults. There is no overrides argument; set properties on the returned object. `README.md` still shows array access (`$labels['all_items']`), which is stale.
- `src/Rename.php` — `Rename::<type>($singular, $plural = null, $overrides = [])` via `__callStatic`; `tag` aliases `post_tag`. Changes labels only, and only for types already registered. The docblock still describes the 0.7 boolean inflection argument; trust the code.
- `src/DataModel.php` deprecated wrappers — `postTypeLabels`, `taxonomyLabels`, `labels`, `updateLabels`, `updateLabelsDirect`, `inflectorBridge` (`#[\Deprecated]` since 1.0.0).
- `src/Error.php` — `new Error($msg)` logs to `error_log` and prints an HTML comment in `wp_head` when `WP_DEBUG`. It does not throw; it is not `\WP_Error`.
- `src/Plugin/Api.php` — activation/deactivation rewrite flush and update checks against the AWS Lambda update endpoint. It logs `---- updateCheck` on every check, and `WP_DEBUG` bypasses the update transient so every check calls the endpoint.
- `tests/` — PHPUnit 12 tests using `ideasonpurpose/wp-test-stubs` (`Test\Stubs::init()`).
- `example/` — starter data-model plugin. It is inconsistent: `composer.json` requires `^0.7.6`, `main.php` uses 1.0-style `Rename` calls, and `lib/CPT/News.php` and `lib/Taxonomy/Topic.php` call `Labels::*` with one argument. Don't treat it as a working reference until fixed.
- `aws/` — Lambda update handler. Don't deploy (`npm run lambda:deploy`) unless asked.

## Consumers

Four private data-model plugins depend on this library: one requires `^1.0`, three are locked at `v0.7.6`. (Don't name client repos here; this repo is public.)

- 1.0 changed the label API (`DataModel::postTypeLabels`/`taxonomyLabels` → `DataModel\Labels::post_type`/`taxonomy`) and `Rename`'s second argument (0.7: boolean inflection flag; 1.0: plural string). The old label methods remain as deprecated wrappers, but `Rename` has no shim: a 0.7-style `Rename::post('News', true)` on 1.0 silently produces `1` as the plural.
- Any change to public method signatures, return types, hook timing, or deprecations affects those plugins. Keep backward compatibility unless a breaking change is requested, and say which consumer versions a change affects.

## Commands

- Composer in Docker: `npm run composer:install`, `npm run composer:update`. There is no `composer:require` script here.
- Tests in Docker: `npm test` (`docker compose run --rm test`), `npm run test:watch`. On the host: `npm run phpunit`, which writes coverage and needs Xdebug or PCOV.
- `npm run test:aws` (Jest) uses AWS credentials and talks to live S3. Don't run it unless asked.
- Coverage requires `#[CoversClass]` attributes (`requireCoverageMetadata` is on); add them to new test classes. Tests of the deprecated wrappers use `#[IgnoreDeprecations]`.
- CI (`.github/workflows/phpunit-coverage.yml`) installs PHPUnit globally on `ubuntu-24.04` and sets no `php-version`.
- Releases: `npm version patch|minor|major` runs `version-everything` (updates `README.md`) and `auto-changelog`. A pushed `v*` tag creates the GitHub release with a `composer archive` zip. Don't version, tag, or push unless asked.
- npm (`package-lock.json`), not pnpm.

## Rules

- This repo is public. Don't add client names, domains, install names, credentials, or `.env` values to code, docs, tests, fixtures, issues or commits. A few existing comments and AWS tests already contain client plugin names; don't spread them, and mention them rather than cleaning them up unless asked. Use generic names in new examples.
- PHP: 8.4, the highest version WP Engine offers as of December 2026, is the ceiling. The library declares no PHP requirement and CI doesn't pin PHP, so check what CI actually runs before using newer syntax.
- Use US English spelling in code, comments, docs and commit messages.
- Keep changes minimal and consistent with surrounding code. Mention dead code or stale docs (e.g. the `README.md` label example, the `Rename` docblock); don't fix them unless asked.
- Don't edit `vendor/`, `node_modules/`, or coverage output.
- Don't commit, push, tag, or open a PR unless asked.

## Choosing coding tools and models

When handing work or reviews to another coding tool or model, prefer the coding tools installed on this machine over OpenRouter:

- If Claude Code (`claude`) is installed, use it before OpenRouter Claude models.
- If the Grok CLI (`grok`) is installed, use it before OpenRouter Grok models.
- If OpenCode (`opencode`) offers a free variant of the requested model, use that free variant before OpenRouter.

Use OpenRouter only when none of these is available for the requested model.
