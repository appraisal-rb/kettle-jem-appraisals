# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 36 project files since the last release:
  - code and tests (1)
  - dependencies (26)
  - documentation (2)
  - other (6)
  - workflows (1)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Deprecated

### Removed

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

### Security

## [0.1.11] - 2026-12-06

- TAG: [v0.1.11][0.1.11t]
- COVERAGE: 95.44% -- 900/943 lines in 14 files
- BRANCH COVERAGE: 83.96% -- 267/318 branches in 14 files
- 91.46% documented

### Changed

- [kc] kettle-jem/template: updated 22 project files since the last release:
  - code and tests (1)
  - dependencies (11)
  - other (3)
  - workflows (7)

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

## [0.1.10] - 2026-12-04

- TAG: [v0.1.10][0.1.10t]
- COVERAGE: 95.44% -- 900/943 lines in 14 files
- BRANCH COVERAGE: 83.96% -- 267/318 branches in 14 files
- 91.46% documented

### Changed

- [kc] kettle-jem/template: updated 13 project files since the last release:
  - dependencies (9)
  - documentation (1)
  - other (3)

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

## [0.1.9] - 2026-12-04

- TAG: [v0.1.9][0.1.9t]
- COVERAGE: 95.44% -- 900/943 lines in 14 files
- BRANCH COVERAGE: 83.96% -- 267/318 branches in 14 files
- 91.46% documented

### Added

- Use kettle-rb's shared Ruby-series bucket range calculation.

### Changed

- Widen `kettle-jem` runtime dependency from `~> 7.1, >= 7.1.28` to `>= 7.1.28, < 9` to support StructuredMerge 8.x alongside 7.1.x.

- [kc] kettle-jem/template: updated 51 project files since the last release:
  - code and tests (2)
  - configuration (2)
  - dependencies (23)
  - documentation (3)
  - other (11)
  - workflows (10)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.
- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false` and `Jitujoshi71/soft-fail`) so macOS runner starvation does not turn the Current MRI badge red.

### Removed

- WorkflowStrategyGenerator and its resolve-mode output: it grouped appraisals into obsolete supported/legacy/unsupported/ancient workflow lifecycles and was never consumed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [0.1.8] - 2026-10-22

- TAG: [v0.1.8][0.1.8t]
- COVERAGE: 95.69% -- 976/1020 lines in 15 files
- BRANCH COVERAGE: 83.93% -- 282/336 branches in 15 files
- 92.13% documented

### Changed

- Drop JRuby support because the runtime dependency graph requires MRI-only native extensions.

- Regenerate local Gemfile wiring after disabling unsupported JRuby coverage and aligning the appraisal2 floor.

- [kc] kettle-jem/prepare: updated 3 project files:
  - dependencies (3)

- [kc] kettle-jem/template: updated 9 project files:
  - code and tests (2)
  - dependencies (2)
  - documentation (1)
  - other (1)
  - workflows (3)

### Fixed

- kettle-jem-template-20260720-004 - MRI-only projects now omit JRuby and
  TruffleRuby workflow jobs.

## [0.1.7] - 2026-10-21

- TAG: [v0.1.7][0.1.7t]
- COVERAGE: 95.69% -- 976/1020 lines in 15 files
- BRANCH COVERAGE: 83.93% -- 282/336 branches in 15 files
- 92.13% documented

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - configuration (1)
  - dependencies (11)

- [kc] kettle-jem/template: updated 16 project files:
  - code and tests (1)
  - dependencies (2)
  - documentation (2)
  - other (1)
  - workflows (10)

### Fixed

- Bound JRuby dep-heads bundle and native-extension installation concurrency to prevent runner memory exhaustion.

## [0.1.6] - 2026-09-29

- TAG: [v0.1.6][0.1.6t]
- COVERAGE: 95.69% -- 976/1020 lines in 15 files
- BRANCH COVERAGE: 83.93% -- 282/336 branches in 15 files
- 92.13% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 14 project files:
  - dependencies (14)

- [kc] kettle-jem/template: updated 17 project files:
  - code and tests (2)
  - dependencies (2)
  - documentation (1)
  - other (2)
  - workflows (10)

### Fixed

- Restore the released kettle-jem dependency floor after local templating raised it to an unreleased version.

- Skip the style-only RuboCop toolchain in the Ruby 3.2 appraisal bundle.

- Launch the generated appraisal binstub through the active Ruby interpreter so matrix resolution works on Windows.

## [0.1.5] - 2026-09-19

- TAG: [v0.1.5][0.1.5t]
- COVERAGE: 95.68% -- 975/1019 lines in 15 files
- BRANCH COVERAGE: 83.93% -- 282/336 branches in 15 files
- 92.13% documented

### Added

- Security floors from kettle-rb `Kettle::Rb::GemFloors` in generated per-version gemfiles for tracked gems and their tracked sub-dependencies (e.g. `gem "activerecord", "~> 7.1.0", ">= 7.1.6"`)
- `--resolve` warns, and generated gemfiles carry a `# kettle-rb:` comment, when a series has advisories no release fixes or an exact patch version is below its security floor
- Runtime dependency on kettle-rb `>= 0.1.14`

### Changed

- ActiveRecord support gemfiles take their sqlite3 requirements from kettle-rb `Kettle::Rb::GemDependencies` instead of hardcoded ranges, are written per requirement under `gemfiles/modular/activerecord_support/` (e.g. `v6.0.gemfile` for ActiveRecord 6.0–7.0), and only for the ActiveRecord versions in the matrix
- `activerecord_support.gemfile` / `activerecord_support_modern.gemfile` generated by 0.1.4 and earlier are removed (hand-maintained ones are kept)

### Fixed

- `--resolve` now exits non-zero when `bin/appraisal generate` fails, instead of reporting "Resolve complete"
- `-h`/`--help` prints usage instead of running scaffold mode, and unknown options are rejected before any file is written
- A selected version whose optimal Ruby bucket falls below the project's Ruby floor (e.g. activerecord 5.2 for a gem requiring Ruby >= 2.5) is assigned to the lowest bucket that can run it instead of being silently dropped; selected versions that still cannot be assigned are reported
- `semver` mode includes the lowest minor allowed by a gem's `requirements` (e.g. activerecord 7.0 for `>= 7.0`)

## [0.1.4] - 2026-09-14

- TAG: [v0.1.4][0.1.4t]
- COVERAGE: 94.54% -- 848/897 lines in 15 files
- BRANCH COVERAGE: 78.67% -- 225/286 branches in 15 files
- 91.86% documented

### Added

- Generate `gemfiles/modular/activerecord_support.gemfile` (sqlite3 1.4.x) and `activerecord_support_modern.gemfile` (sqlite3 >= 2.1) with JRuby JDBC adapter blocks when `activerecord` is a tier1 gem, and wire the matching one into each generated appraisal by ActiveRecord version; opt out with `appraisal_matrix.activerecord_support: false`.
- Document collapsing onto standard `ruby-X-Y` appraisals (intentional duplicate avoidance), collapse policies, and shared `appraisal_gemfiles`.

### Fixed

- Read and write `appraisal_matrix` in `.structuredmerge/kettle-jem.yml` (the file kettle-jem uses), falling back to a legacy root `.kettle-jem.yml`.
- Preserve comments and all other settings when writing the config; only changed top-level sections are rewritten.

## [0.1.3] - 2026-09-11

- TAG: [v0.1.3][0.1.3t]
- COVERAGE: 93.38% -- 734/786 lines in 13 files
- BRANCH COVERAGE: 77.14% -- 189/245 branches in 13 files
- 89.55% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - code and tests (1)
  - dependencies (9)

- [kc] kettle-jem/template: updated 4 project files:
  - code and tests (1)
  - dependencies (2)
  - other (1)

## [0.1.2] - 2026-08-30

- TAG: [v0.1.2][0.1.2t]
- COVERAGE: 93.38% -- 734/786 lines in 13 files
- BRANCH COVERAGE: 77.14% -- 189/245 branches in 13 files
- 89.55% documented

### Changed

- [kc] kettle-jem/template: updated 24 project files:
  - code and tests (3)
  - configuration (1)
  - dependencies (10)
  - documentation (3)
  - other (6)
  - workflows (1)

- [kc] kettle-jem/prepare: updated 44 project files:
  - code and tests (1)
  - configuration (1)
  - dependencies (39)
  - other (3)

## [0.1.1] - 2026-08-08

- TAG: [v0.1.1][0.1.1t]
- COVERAGE: 93.38% -- 734/786 lines in 13 files
- BRANCH COVERAGE: 77.14% -- 189/245 branches in 13 files
- 89.55% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- The `kettle-jem-appraisals` executable now supports `-v` / `--version` and
  prints a standard startup header on normal runs.
- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.
- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

- Align the supported Ruby and CI matrix with kettle-jem's Ruby 4.0 runtime requirement

- Align generated compatibility workflows with kettle-jem's Ruby 4.0 MRI and JRuby support

### Fixed

- Corrected OpenCollective funding metadata to use the `kettle-dev` collective.
- Updated generated project metadata links to use the `appraisal-rb` GitHub
  organization.
- Restored `docs/CNAME` so the generated documentation site keeps its custom domain.
- Unique generated appraisal entries now collapse onto standard `ruby-X-Y`
  appraisals, allowing kettle-jem templates to reuse badge-linked standard jobs
  instead of adding redundant framework-only appraisals.
- Ruby bucket detection now honors `.kettle-jem.yml` `ruby.test_minimum`, so
  collapsed appraisals do not target standard Ruby appraisals below the
  templated CI floor.
- Added a configurable standard appraisal collapse policy for projects whose
  matrixed dependency is required by the normal test suite; duplicate Ruby
  buckets can now collapse the newest compatible entry onto the standard
  `ruby-X-Y` appraisal while keeping older compatibility entries separate.
- Generated Appraisals can now include shared support gemfiles, so framework
  matrices that need adapter/setup dependencies do not have to use a separate
  kettle-jem framework matrix just to compose those dependencies.
- Replaced ad hoc gemspec parsing in the CLI with real gemspec loading and
  `Kettle::Jem::GemSpecReader` metadata from the active local `kettle-jem`.
- Generated Appraisals now strip the leading `gemfiles/` path segment so
  Appraisal2 resolves modular gemfiles from the correct root.
- Generated Appraisals no longer end with an extra blank line.
- Kept Ruby series detection compatible with released `kettle-jem` versions
  that do not yet export the appraisal minimum Ruby floor constant.

- Package configured license files in gem release file lists.

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

[Unreleased]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.11...HEAD
[0.1.11]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.10...v0.1.11
[0.1.11t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.11
[0.1.10]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.9...v0.1.10
[0.1.10t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.10
[0.1.9]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.8...v0.1.9
[0.1.9t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.9
[0.1.8]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.7...v0.1.8
[0.1.8t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.8
[0.1.7]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.6...v0.1.7
[0.1.7t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.7
[0.1.6]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.5...v0.1.6
[0.1.6t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.6
[0.1.5]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.4...v0.1.5
[0.1.5t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.5
[0.1.4]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.3...v0.1.4
[0.1.4t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.4
[0.1.3]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.2...v0.1.3
[0.1.3t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.3
[0.1.2]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/v0.1.1...v0.1.2
[0.1.2t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.2
[0.1.1]: https://github.com/appraisal-rb/kettle-jem-appraisals/compare/43293712bb815238bc780aeacf3b284d95ab6633...v0.1.1
[0.1.1t]: https://github.com/appraisal-rb/kettle-jem-appraisals/releases/tag/v0.1.1
