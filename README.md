# blood-architecture

A harness-neutral CLI that keeps a project on a layered package graph.
It is written in [Blood](https://blood-lang.org) and stores the graph in `architecture.json` at the project root.

Every agent calls the same `architecture` binary through its shell.
The CLI does not depend on OpenCode, Claude Code, Codex, Cursor, Gemini, or harness hooks.

## Install

You need Blood 0.0.22 or newer and a working Blood native toolchain.

```sh
git clone https://github.com/SphericalKat/blood-architecture.git
cd blood-architecture
blood check
blood lint
blood build -o architecture
install -m 0755 architecture ~/.local/bin/architecture
```

### Install the skill

`skills/layered-architecture/SKILL.md` follows the Agent Skills layout.
Install it with GitHub CLI, `skills`, or a direct symlink:

```sh
# GitHub CLI
gh skill install SphericalKat/blood-architecture --all --scope user

# skills CLI
npx skills add SphericalKat/blood-architecture -g

# Manual symlink from a local clone
ln -sfn "$PWD/skills/layered-architecture" ~/.agents/skills/layered-architecture
```

## Usage

```sh
architecture check [project-path]
architecture init [project-path] [--force]
architecture graph [project-path] [--format text|mermaid|dsm] [--mermaid] [--dsm]
architecture metrics [project-path]
architecture hotspots [project-path] [--limit N] [--since SPEC] [--max-commit-files N]
architecture help
```

- `check` prints `PASS` or `FAIL` with `CCD` and `NCCD` summary counts and exits with code 1 on any violation.
- `init` discovers packages, derives layers from current imports, and writes `architecture.json`.
  Blood packages are discovered from `package.blood` manifests (or `.blood` directories without a manifest).
  `--force` regenerates an existing file.
- `graph` prints packages, layers, dependency edges, import sites, metrics, and violations.
  - `--format mermaid` (or `--mermaid`) emits a Mermaid flowchart grouped by layer.
  - `--format dsm` (or `--dsm`) emits a foundation-first Dependency Structure Matrix (`consumer ↓ / dependency →`), marking upward inversions (`!N`), closed-layer skips (`~N`), and cycles (`*`).
- `metrics` prints a table of per-package direct fan-in, direct fan-out, reverse blast radius, forward dependency cone (`CD`), and cycle membership, plus whole-graph `CCD` and normalized `NCCD`.
- `hotspots` scans Git history for high-churn files and temporal co-change pairs.
  When `architecture.json` is present, it also tags files with their owning package and lists cross-package co-change pairs.

## Rule

- Layers are ordered from lowest to highest.
- Every package belongs to one layer.
- Every source file belongs to one package.
- A package may import packages in its own layer or a lower layer.
- A higher layer must never be imported by a lower layer.
- Closed layers (`closedLayers`) cannot be bypassed by higher layers.
- Package dependency cycles fail the check.
- A connected package graph cannot put every dependency inside one layer.
- Do not ignore source files or widen package paths to hide dependencies.
  Use `ignore` only for generated or vendored files.

## Config

`architecture.json` lives at the project root.

```json
{
  "layers": ["foundation", "domain", "application"],
  "closedLayers": ["domain"],
  "packages": {
    "tokens": { "paths": ["tokens"], "layer": "foundation" },
    "core": { "paths": ["src/core"], "layer": "domain" },
    "app": { "paths": ["src/app"], "layer": "application" }
  }
}
```

- `layers` is ordered from lowest to highest.
- `closedLayers` is an optional array of layers from `layers` that higher layers must traverse instead of bypassing.
  Layers not listed in `closedLayers` are open.
- `packages` maps a package name to its relative `paths` and its `layer`.
- A package path may be a directory or a file.
  The deepest matching path owns a file.
- An optional `ignore` array lists relative globs for generated or vendored source files.
- `init` names derived layers `layer-0`, `layer-1`, and so on, or `app` for a single layer.
  Because `init` derives layers solely from current imports, it can hide existing architectural mistakes (such as `core` depending on `extensions`).
  Always review the graph with `architecture graph` or `architecture graph --dsm`, rename layers, and move misplaced packages to match the intended design.

## Findings

| Rule | Meaning | Fix |
| --- | --- | --- |
| `missing-config` | `architecture.json` is missing. | Run `architecture init`. |
| `invalid-config` | The config is not valid JSON or fails validation. | Fix the reported layer, `closedLayers`, package, path, or ignore entry. |
| `unassigned-file` | A source file is not inside any package path. | Add the file to a package or explicitly ignore it. |
| `layer-inversion` | A lower layer imports a higher layer. | Apply demotion, escalation, factoring, or inversion of control. |
| `layer-skip` | A higher layer bypasses a closed layer to import a lower layer. | Route through the closed layer, or remove it from `closedLayers` if bypasses are intended. |
| `dependency-cycle` | Packages import each other in a cycle. | Break the cycle with demotion, escalation, factoring, or inversion of control. |
| `flat-dependencies` | Every cross-package dependency stays in one layer. | Split layers so dependencies point downward. |

### Four levelization moves

When fixing `layer-inversion` or `dependency-cycle` findings:

1. **Demotion:** move shared types, enums, or pure helpers down into a lower foundational package.
2. **Escalation:** move mutually dependent coordination logic up into a higher package.
3. **Factoring:** split an oversized package so callers depend only on the slice they need.
4. **Inversion of control:** define an interface, callback, or opaque handle in the lower layer so it does not import the upper layer.

## Import analysis

The CLI parses manifests and imports with the following breakdown:

- **Manifest parsing:**
  - `Cargo.toml` (`[package].name`) and `pyproject.toml` (`[project].name` and `[tool.poetry].name`) use Blood's `toml` package.
  - `pubspec.yaml` (`name`) uses Blood's `yaml` package.
  - `architecture.json`, `package.json`, `tsconfig.json`, and `jsconfig.json` use `std.json` (with JSONC comment and trailing-comma stripping for `tsconfig.json` and `jsconfig.json`).
- **Source import parsing:**
  - JavaScript, TypeScript, JSX, TSX, `.vue` (`<script>` blocks only), `.svelte` (`<script>` blocks only), Python, Rust, C/C++, and Blood use Blood's `syntax` lexer (`pkg/syntax`) with token-stream parsers.
  - Go and Dart use comment- and string-aware tokenizing fallback parsers because neither Blood's `tree_sitter` package (which ships no pre-compiled `.bstb` grammar tables) nor Blood's `syntax` package includes Go or Dart grammars.
- **Blood dependency analysis:**
  - `.blood` files are scanned with Blood's `syntax` lexer. `package.blood` and `workspace.blood` are manifests and are not counted as source files.
  - The analyzer indexes each file's `namespace` declarations and top-level `pub fn`, `pub struct`, `pub enum`, `pub const`, `pub trait`, `pub type`, and `pub extern service` declarations.
  - In a shared namespace, references to top-level `pub` symbols in another package create dependency edges. Qualified `namespace.Symbol` references resolve through local namespace declarations and `package.blood` manifest names.
  - Comments, strings, member accesses after `.`, field names, and local declarations or parameters do not create edges.

It resolves relative paths, workspace package names from `package.json`, `tsconfig.json` and `jsconfig.json` path aliases, Python package and `src` layouts, `go.mod` module paths, Cargo crate names, Dart package names, and Blood namespaces and manifests.
Extensions outside that list are not scanned yet.
Do not claim the graph covers them.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/main.blood` | Argument parsing, command dispatch, help text, exit codes. |
| `src/model.blood` | Data structures for config, graph edges, metrics, hotspots, violations, and results. |
| `src/util.blood` | String, glob, path, and file helpers. |
| `src/config.blood` | JSON config loading, validation, and writing. |
| `src/imports.blood` | Token-stream import parsers (`syntax` for JS/TS/Vue/Svelte/Python/Rust/C/C++, tokenizing fallbacks for Go and Dart). |
| `src/blood.blood` | Blood namespace and top-level `pub` symbol index plus cross-package reference scanner. |
| `src/blood_tests.blood` | Blood scanning, namespace resolution, filtering, inversion, and cycle tests. |
| `src/resolve.blood` | Specifier resolution, `toml`/`yaml`/`std.json` manifest parsing, path aliases, and language resolvers. |
| `src/check.blood` | File discovery, package assignment, graph checks, coupling metrics, cycles, and init. |
| `src/hotspots.blood` | Git churn and temporal co-change analyzer. |
| `src/format.blood` | Text, Mermaid, DSM, metrics, and hotspot output formatters. |
| `skills/layered-architecture/SKILL.md` | Shared Agent Skills workflow for every harness. |

## Development checks

```sh
blood check
blood lint
blood build -o /tmp/architecture
```

Blood is early pre-alpha and has no backward compatibility before 1.0.
Pin the Blood version you build with in CI or release notes.
