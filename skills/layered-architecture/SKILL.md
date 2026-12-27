---
name: layered-architecture
description: Keep code changes on a layered package graph. Use before changing source files, when creating packages or modules, when reviewing architecture, or when architecture check fails. Works in every harness through the architecture CLI.
---

# Layered architecture

Keep every project on a layered package graph in `architecture.json` at the project root. The `architecture` CLI is on `PATH` in every harness. It is written in Blood and built from the `layered-architecture` repository.

## Rule

- Layers are ordered from lowest to highest.
- Every package belongs to one layer.
- Every source file belongs to one package.
- A package may import packages in its own layer or a lower layer.
- A higher layer must never be imported by a lower layer.
- Package dependency cycles fail the check.
- A connected package graph cannot put every dependency inside one layer.
- Do not ignore source files or widen package paths to hide dependencies. Use `ignore` only for generated or vendored files.

## Workflow

1. Before changing source code, run:

   ```sh
   architecture check
   ```

2. If `architecture.json` is missing, generate a starting graph:

   ```sh
   architecture init
   ```

3. Inspect the result and make the layering meaningful:

   ```sh
   architecture graph
   architecture graph --format mermaid
   ```

   Rename layers to match the intended architecture. Move packages between layers when the generated graph does not reflect the design.

4. Fix every finding. Change an import or move a package to a lower layer. Do not silence the check by flattening the graph.

5. After your last source change, run `architecture check` again. Do not report completion while it fails.

## Config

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
- A package path may be a directory or a file. The deepest matching path owns a file.
- An optional `ignore` array lists relative globs for generated or vendored source files.

## Findings

- `missing-config`: run `architecture init`.
- `invalid-config`: fix `architecture.json`; every package needs an existing path and a layer from `layers`.
- `unassigned-file`: add the source file to a package path or explicitly ignore it.
- `layer-inversion`: a lower layer imports a higher layer. Change the import or move a package to a lower layer.
- `dependency-cycle`: packages import each other in a cycle. Break the cycle or merge the packages.
- `flat-dependencies`: every cross-package dependency stays in one layer. Split layers so dependencies point downward.

## Languages

Import analysis covers JavaScript, TypeScript, `.vue`, `.svelte`, Python, Go, Rust, C, C++, and Dart. It reads workspace package names, `tsconfig` path aliases, `go.mod` module paths, Cargo crate names, and Dart package names. Other extensions are not scanned yet; do not claim the graph covers them.
