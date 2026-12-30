---
name: layered-architecture
description: Keep code changes on a layered package graph. Use before changing source files, when creating packages or modules, when reviewing architecture, or when architecture check fails. Works in every harness through the architecture CLI.
---

# Layered architecture

Keep every project on a layered package graph in `architecture.json` at the project root.
The `architecture` CLI is on `PATH` in every harness.
It is written in Blood and built from the `blood-architecture` repository.

## Rule

- Layers are ordered from lowest to highest.
- Every package belongs to one layer.
- Every source file belongs to one package.
- A package may import packages in its own layer or a lower layer.
- A higher layer must never be imported by a lower layer.
- Closed layers listed in `closedLayers` cannot be bypassed by higher layers.
- Package dependency cycles fail the check.
- A connected package graph cannot put every dependency inside one layer.
- Do not ignore source files or widen package paths to hide dependencies.
  Use `ignore` only for generated or vendored files.

## Workflow

1. Before changing source code, run:

   ```sh
   architecture check
   ```

2. If `architecture.json` is missing, generate a starting graph:

   ```sh
   architecture init
   ```

3. Inspect the generated graph before trusting it:

   ```sh
   architecture graph
   architecture graph --format dsm
   architecture graph --format mermaid
   architecture metrics
   ```

   `architecture init` derives layers solely from current static imports, which can hide existing architectural mistakes (for example, `core` depending on `extensions`).
   Question the generated layers, rename them to match the intended design, move misplaced packages, and mark closed layers in `closedLayers` when higher layers must not skip them.

4. When auditing coupling or planning a refactor, inspect empirical history alongside static metrics:

   ```sh
   architecture metrics
   architecture hotspots --limit 15
   ```

   Cross-package temporal co-change pairs reveal hidden coupling where files in different packages always change together even without a direct import.

5. Fix every finding without flattening layers.
   Use one of the four levelization moves below.

6. After your last source change, run `architecture check` again.
   Do not report completion while it fails.

## Breaking inversions and cycles

Fix `layer-inversion` and `dependency-cycle` findings with one of four standard moves:

1. **Demotion:** move shared types, enums, or pure helpers down into a lower foundational package.
2. **Escalation:** move mutually dependent coordination logic up into a higher package.
3. **Factoring:** split an oversized package so callers import only the slice they need.
4. **Inversion of control:** define an interface, callback, or opaque handle in the lower layer so it never imports the concrete upper layer.

For `layer-skip` findings, route the call through the closed layer, or remove the layer from `closedLayers` if bypasses are intended.

## Config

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
- `closedLayers` is an optional list of layers from `layers` that higher layers cannot bypass.
  Omitted layers are open.
- `packages` maps a package name to its relative `paths` and its `layer`.
- A package path may be a directory or a file.
  The deepest matching path owns a file.
- An optional `ignore` array lists relative globs for generated or vendored source files.

## Findings

- `missing-config`: run `architecture init`.
- `invalid-config`: fix `architecture.json`; every package needs an existing path and a layer from `layers`, and `closedLayers` entries must exist in `layers`.
- `unassigned-file`: add the source file to a package path or explicitly ignore it.
- `layer-inversion`: a lower layer imports a higher layer. Fix with demotion, escalation, factoring, or inversion of control.
- `layer-skip`: a higher layer bypasses a closed layer to import a lower layer. Route through the closed layer or open it if bypasses are intended.
- `dependency-cycle`: packages import each other in a cycle. Break the cycle with demotion, escalation, factoring, or inversion of control.
- `flat-dependencies`: every cross-package dependency stays in one layer. Split layers so dependencies point downward.

## Languages

Import analysis covers JavaScript, TypeScript, JSX, TSX, `.vue` (`<script>` blocks only), `.svelte` (`<script>` blocks only), Python, Rust, C, C++, Go, Dart, and Blood.
JavaScript, TypeScript, JSX, TSX, `.vue`, `.svelte`, Python, Rust, C/C++, and Blood use Blood's `syntax` lexer (`pkg/syntax`) with token-stream parsers.
Go and Dart use comment- and string-aware fallback tokenizers because Blood does not ship grammars for them.
For Blood, the analyzer indexes `namespace` declarations and top-level `pub` declarations (`fn`, `struct`, `enum`, `const`, `trait`, `type`, `extern service`).
It resolves qualified `namespace.Symbol` references and shared-namespace references to another package's top-level `pub` symbols.
It ignores comments, strings, member accesses after `.`, field names, and local declarations or parameters.
`package.blood` and `workspace.blood` are manifests and are not scanned as source files.
Manifest parsing uses Blood's `toml`, `yaml`, and `std.json` packages (with JSONC support for `tsconfig.json` and `jsconfig.json`).
It reads workspace package names, `tsconfig` path aliases, `go.mod` module paths, Cargo crate names, Dart package names, and Blood namespaces and manifests.
Other extensions are not scanned yet; do not claim the graph covers them.
