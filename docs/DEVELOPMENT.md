# Development Guide — The First Expanse

## Branch and repository policy

- Repository: `Xyooll/Games`.
- Active development branch: `development/full-game`.
- Keep unfinished development isolated from `main`.
- Run GitHub Actions validation whenever needed to verify current development commits. Additional compiler, test, lint, WASM and browser-build runs are authorized without separate approval. Keep deployment disabled; release still requires explicit authorization.
- The workflow in `.github/workflows/blood-build.yml` runs automatically on pushes to `development/full-game` and on pull requests into that branch. It checks out the commit under test, validates, and uploads a build artifact. Deployment runs only when a manual `workflow_dispatch` sets `deploy` to `true`.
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

Local verification for the current MVP work used Blood 0.0.30: `blood check`, `blood test` (129 tests), `blood lint`, the WebAssembly build, static-site generation, and a headless desktop/mobile browser smoke test. Advice-only lint findings for large `Copy` structs remain. Release is still unauthorized.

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
- Later local verification with Blood 0.0.30 compiled the package after cloning the harvested-edit key before `IdbOp.Put`. See the current verification section above. Deployment remains disabled unless explicitly requested.


## Follow-up static correctness pass — 2027-01-01

- Reviewed the latest failed compiler diagnostics from run [53219900503](https://github.com/Xyooll/Games/actions/runs/53219900503) and refetched the three corrective files. All four reported mutable-argument call sites now explicitly pass `mut`; a repository-wide source sweep found no additional call sites for the currently identified mutable-argument functions that omit `mut`.
- Static edge-case review found a separate NPC route boundary defect: travelers generated at the minimum playable X or Y coordinate (6) could step to coordinate 5 during one route phase. Wildlife already guarded this boundary; NPC movement did not.
- Corrected both NPC route axes to remain at coordinate 6 rather than moving outside the playable minimum. Added a regression test that exercises the affected route phases for a deterministic seed and asserts the resulting coordinates remain at least 6.
- Commits: `dcb8263f34d8a2c2228319aa3ebe16777254d091` (NPC route fix), `39098ec33dc6012ad622dbca8b756b46b4160291` (regression test), `abebad10486fbef4ba584089249e425fa14ab67b` (system inventory).
- Each changed file was refetched from `development/full-game` and matched the submitted content. The regression test is authored but has not been executed. No additional GitHub Actions run was started in that session; compiler verification remained pending.


## Continuous validation authorization — 2027-01-01

- The user authorized additional GitHub Actions validation runs as needed; the former cap on Actions executions is removed.
- This authorization covers development validation only. It does not authorize deployment or release, and it does not expand game scope.
- Follow-up static review found a second NPC route boundary defect: phase 2 could move east from X=4095 to 4096, and phase 3 could move south from Y=4095 to 4096.
- Corrected both candidate coordinates to remain at 4095 and added a regression test covering the eastern and southern edges. Existing northern and western edge coverage remains.
- Commits: `95265036c0bc9459bf6694df6257ad87da38d55a` (NPC boundary guards), `57565700eaeea9961e58496330c12c1583187baf` (regression test), `959e576ae08d71aeaff758f499eeea02e5122f7d` (system inventory).
- Refetched all three changed files from `development/full-game`; both route guards and the new regression test are present.
- Static cadence analysis confirms the regression test's selected seeds and ticks exercise both guarded route phases. The Blood test runner has not yet executed these tests.
- The available GitHub connection supports reading workflow runs and rerunning failed jobs, but exposes no workflow-dispatch action. No new Actions run has therefore been initiated from this session; the current manual-only workflow remains unchanged. Use the repository's Actions UI to dispatch validation if no dispatch-capable connection is available.
