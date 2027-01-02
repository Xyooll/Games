# Documentation

Project documentation for **The First Expanse**.

## Canon and design

- [World Codex](../WORLD.md) — authoritative setting canon, discovery principles, and current world-system implementation mapping.

## Engineering

- [Architecture](ARCHITECTURE.md) — current multi-file Blood architecture, namespace rules, subsystem ownership, data flow, and persistence boundaries.
- [Development guide](DEVELOPMENT.md) — branch policy, build commands, verification requirements, and release gates.
- [System status](SYSTEMS.md) — concise implementation inventory distinguishing implemented foundations from incomplete systems.
- [MVP acceptance evidence](ACCEPTANCE.md) — mapping of MVP acceptance tests to automated tests and browser playthroughs.

## Source of truth

- Executable implementation: repository-root Blood files.
- Setting canon and open world-design questions: `WORLD.md`.
- Engineering architecture and development process: this `docs/` directory.
- User-facing project overview and current limitations: `README.md`.

When documentation conflicts, do not silently infer intended behavior. Verify the source implementation, then update the authoritative document in the same change that corrects the inconsistency.
