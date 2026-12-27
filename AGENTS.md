# layered-architecture

This is a Blood package (`package.blood` + `src/*.blood`).
The CLI binary is named `architecture` and checks a project's layered package graph from `architecture.json`.

Run `blood guide` for syntax and laws, `blood guide std` for stdlib signatures, and `blood guide list` for all topics.

After edits, run `blood check`, `blood lint`, and `blood build -o /tmp/architecture`.
Use the Blood skill at `skills/blood/SKILL.md` in the Blood checkout when working on language details.

Read `README.md` before changing CLI behavior or config semantics.
Keep `skills/layered-architecture/SKILL.md` in step with CLI commands and findings.
