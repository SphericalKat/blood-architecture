# layered-architecture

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

The `skills/layered-architecture/SKILL.md` file is an Agent Skills skill.
Link it into a harness skills directory if the harness supports skills:

```sh
ln -sfn "$PWD/skills/layered-architecture" ~/.agents/skills/layered-architecture
```

## Usage

```sh
architecture check [project-path]
architecture init [project-path] [--force]
architecture graph [project-path] [--format text|mermaid]
architecture help
```

`check` prints `PASS` or `FAIL` and exits with code 1 on any violation.
`init` discovers packages, derives layers from current imports, and writes `architecture.json`.
`--force` regenerates an existing file.
`graph` shows packages, layers, dependency edges, import sites, and violations.
`--mermaid` is shorthand for `--format mermaid`.

## Rule

- Layers are ordered from lowest to highest.
- Every package belongs to one layer.
- Every source file belongs to one package.
- A package may import packages in its own layer or a lower layer.
- A higher layer must never be imported by a lower layer.
- Package dependency cycles fail the check.
- A connected package graph cannot put every dependency inside one layer.
- Do not ignore source files or widen package paths to hide dependencies.
  Use `ignore` only for generated or vendored files.

## Config

`architecture.json` lives at the project root.

```json
{
  "layers": ["foundation", "domain", "application"],
  "packages": {
    "tokens": { "paths": ["tokens"], "layer": "foundation" },
    "core": { "paths": ["src/core"], "layer": "domain" },
    "app": { "paths": ["src/app"], "layer": "application" }
  }
}
```

- `layers` is ordered from lowest to highest.
- `packages` maps a package name to its relative `paths` and its `layer`.
- A package path may be a directory or a file.
  The deepest matching path owns a file.
- An optional `ignore` array lists relative globs for generated or vendored source files.
- `init` names derived layers `layer-0`, `layer-1`, and so on, or `app` for a single layer.
  Rename them to names that describe the intended architecture.

## Findings

| Rule | Meaning | Fix |
| --- | --- | --- |
| `missing-config` | `architecture.json` is missing. | Run `architecture init`. |
| `invalid-config` | The config is not valid JSON or fails validation. | Fix the reported layer, package, path, or ignore entry. |
| `unassigned-file` | A source file is not inside any package path. | Add the file to a package or explicitly ignore it. |
| `layer-inversion` | A lower layer imports a higher layer. | Change the import or move a package to a lower layer. |
| `dependency-cycle` | Packages import each other in a cycle. | Break the cycle or merge the packages. |
| `flat-dependencies` | Every cross-package dependency stays in one layer. | Split layers so dependencies point downward. |

## Import analysis

The CLI parses imports for:

- JavaScript and TypeScript, including `.vue` and `.svelte` script content.
- Python.
- Go.
- Rust.
- C and C++.
- Dart.

It resolves relative paths, workspace package names from `package.json`, `tsconfig.json` and `jsconfig.json` path aliases, Python package and `src` layouts, `go.mod` module paths, Cargo crate names, and Dart package names.
Extensions outside that list are not scanned yet.
Do not claim the graph covers them.

## How init works

`architecture init` discovers packages from `package.json`, `pyproject.toml`, `Cargo.toml`, `pubspec.yaml`, and directories that contain `.go` files.
It builds the current package graph from imports, groups dependency cycles, and assigns each package to the lowest layer that satisfies its outgoing dependencies.
The first run can reveal cycles that need a design fix.
Run `architecture graph` after `init` and review the result before editing source code.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/main.blood` | Argument parsing, command dispatch, help text, exit codes. |
| `src/model.blood` | Data structures for config, graph edges, violations, and results. |
| `src/util.blood` | String, glob, path, and file helpers. |
| `src/config.blood` | JSON config loading, validation, and writing. |
| `src/imports.blood` | Import scanners for each supported language. |
| `src/resolve.blood` | Specifier resolution, manifests, path aliases, and language resolvers. |
| `src/check.blood` | File discovery, package assignment, graph checks, cycles, and init. |
| `src/format.blood` | Text and Mermaid output. |
| `skills/layered-architecture/SKILL.md` | Shared Agent Skills workflow for every harness. |

## Development checks

```sh
blood check
blood lint
blood build -o /tmp/architecture
```

Blood is early pre-alpha and has no backward compatibility before 1.0.
Pin the Blood version you build with in CI or release notes.
