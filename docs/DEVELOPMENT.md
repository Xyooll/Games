# Development Guide — The First Expanse

## Branch and repository policy

- Repository: `Xyooll/Games`.
- Active development branch: `development/full-game`.
- Keep unfinished development isolated from `main`.
- Do not trigger GitHub Actions during ordinary development.
- The workflow in `.github/workflows/blood-build.yml` is manual-only. It runs validation and creates a build artifact by default; deployment runs only when the manual `deploy` input is explicitly set to `true`.
- Do not enable deployment until the game is complete and the user explicitly authorizes release. A validation-only run does not deploy.

## Toolchain

The project pins:

- Blood compiler: `0.0.30`.
- Browser framework: `anomalyco/blood-web` at commit `6584f92cfdea503d8c436a8d6c6c21040738aab4`.
- WebAssembly target: `wasm32-unknown-unknown`.

Do not update these pins as incidental cleanup. Toolchain changes require a deliberate compatibility check.

## Local build and checks

From the repository root, after installing the pinned compiler and dependencies:

```sh
blood pkg lock
blood check
blood test
blood lint
mkdir -p target
blood build game.bw_call -o target/game.wasm --emit cdylib --target wasm32-unknown-unknown --opt z
blood run site.main -- target/site
test -s target/site/index.html
```

Serve the generated site for a browser smoke test:

```sh
python -m http.server 8000 --directory target/site
```

The compiler was not available in the development environment during the latest source work. Consequently, authored regression tests and static source checks must not be reported as executed Blood tests or a successful compile.

## Verification reporting

Every development update must distinguish:

- **Implemented:** source changes committed to the development branch.
- **Static checks:** source inspection or deterministic structural checks actually performed.
- **Tests authored:** test cases present in `game_tests.blood`.
- **Tests executed:** only report when the pinned Blood test runner actually ran and its result was observed.
- **Build verified:** only report when the Blood build completed successfully.
- **Browser verified:** only report after serving and exercising the generated browser build.
- **Released:** only report after the authorized manual workflow completed and the deployment URL was confirmed.

Do not conflate these statuses.

## Change discipline

1. Fetch the latest branch version of every file being changed.
2. Keep one authoritative source for each decision or contract.
3. Update implementation documentation in the same change as behavior changes.
4. Preserve existing save compatibility and stable persistence identities.
5. Avoid parallel writes to the same branch ref or same file.
6. Prefer independent analysis and preparation in parallel; serialize branch writes where required.
7. Do not expand approved game scope through documentation cleanup.
8. Record unresolved design decisions as open questions, not assumed mechanics.

## Release gate

Release is not authorized merely because a build workflow exists. Before release:

- The full game scope must be implemented.
- Blood check, test, lint, WebAssembly build and static-site generation must pass.
- Browser runtime and mobile/desktop controls must be smoke-tested.
- Save/load and legacy migration must be verified.
- Known defects and incomplete systems must be documented.
- The user must explicitly authorize the manual workflow, which also deploys GitHub Pages.
## Latest validation attempts — 2027-01-01 to 2027-01-02

- First run: [53216739210](https://github.com/Xyooll/Games/actions/runs/53216739210). Blood 0.0.30 installation and dependency resolution succeeded; parsing failed on outdated local-mutability syntax and unattached documentation comments.
- Second run: [53218926413](https://github.com/Xyooll/Games/actions/runs/53218926413). Parsing passed and semantic checking found mutable-argument convention errors, an invalid `Copy` derive on `State`, and a missing argument in a traveler-energy regression test. Corrections were committed.
- Third run: [53219900503](https://github.com/Xyooll/Games/actions/runs/53219900503). Blood 0.0.30 installation and pinned dependency resolution succeeded. `blood check` reported four remaining mutable-argument call-site diagnostics:
  - `chunks.blood:240`: `entry.edits` passed to `chunk_mask_add_slot`.
  - `game_tests.blood:764`: temporary `ChunkEditMask` passed to `chunk_mask_add_slot`.
  - `gameplay.blood:792`: campfire mask passed to `chunk_mask_add_slot`.
  - `gameplay.blood:820`: loaded `raw_data` passed to `sanitize_save`.
- Corrective commits: `b376bd1` (`chunks.blood`), `be76ea6` (`game_tests.blood`), and `bca95f7` (`gameplay.blood`). Each now explicitly passes mutable arguments; the test creates a local mask before passing it mutably.
- These latest corrections have not yet been compiler-verified. The run stopped at `blood check`; `blood test`, `blood lint`, WebAssembly generation and browser-site generation were skipped.
- The temporary validation trigger and marker were removed after the run. The workflow is restored to manual-only, with deployment disabled unless explicitly requested.
