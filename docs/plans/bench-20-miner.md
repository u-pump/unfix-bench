# BENCH-20: bug miner for unfix-bench (plan, nothing implemented)

Status: **plan, revision 3** (owner's answers 1–4 to PR #28 are incorporated; implementation goes by the PR breakdown in section 8, one small PR at a time, each with tests and green CI, merged by the owner). Nothing here has been built or run yet. Numbers are marked: **measured** (read from GitHub/OSV on 2026-11-14, by reading), **estimate**, **not verified**, **not established** (the code does not answer it).

## 0. What the verifier can do today (from the code in `D:\c-plus`, read only)

| Capability | Answer | Where in the code |
|---|---|---|
| CMake build system | yes | `src/cplus/project_manifest.py:50` (`Literal["cmake","make"]`), auto-detection `project_setup.py:236-246` |
| Make build system | yes, but only as a `make` command; auto-detection provides a test command only for CTest (`test_command = ""` without CTest) | `project_manifest.py:50`, `project_setup.py:248`, `:254` |
| Other systems (west, ninja as a separate system, Bazel…) | no: the manifest field accepts only `cmake`/`make`, extra values are forbidden (`extra="forbid"`) | `project_manifest.py:47-50` |
| CTest runner | yes (main path: `ctest --test-dir build -R <test>`) | `bug_check/engine.py:170`, `:297`; `gates/regression.py:50-51` (JUnit from ctest) |
| Google Test | yes: recognizes `TEST/TEST_F/TEST_P`, name `Suite.Name`, isolation via `GTEST_FILTER` | `bug_check/fix_tests.py:89-90`, `:179-186`; `verify.py:665-673`; `reference_overlay.py:29-32` |
| Catch2 | yes: `TEST_CASE("…")` | `fix_tests.py:88`; `reference_overlay.py:30` |
| Unity | **partial**: the name `void test_*(void)` is recognized (including `( void )` with spaces) and Unity output is parsed in the regression check; **extraction of the reference block (reference overlay) for Unity is not implemented** (gtest/Catch2 only) | `fix_tests.py:91`, `:96-97`; `gates/regression.py:95-96`; `reference_overlay.py:28-33`; test for recognition — `tests/test_bug_check.py:337`; test for the reference mode with Unity **not found** |
| Unity function filter (`unity_fixture -n/-g`) | no: no mentions in the code; for a project with such a filter, rule 2a requires using it, so this is follow-up work | search over `src/`, 0 matches |
| CMock | no separate support; CMock tests are Unity executables run through CTest | no mentions of `cmock` in `src/` (code search) |
| ztest / twister / west / native_sim | **no**: no mentions in `src/` and `docs/` | code search, 0 matches |
| check (libcheck) | no, no mentions | code search |
| Setting the reference test name | `--reference-test-name` together with `--reference-test-from-fix`; the name must be among the tests added by the fix (`added_test_names`) | `cli.py:215-223`; `verify.py:616-624` |
| Selecting one test inside a CTest target | **only for Google Test** (`GTEST_FILTER=<Suite.Name> ctest …`, name matched by the regex `[A-Za-z_]\w*\.[A-Za-z_]\w*`). For Unity/Catch2 the code has no filter inside a single executable; only CTest-test granularity (`-R`) is available. How `cplus` behaves with a Unity-function reference is **not established** | `verify.py:665-673`; `engine.py:297`; `cli.py:274` |
| A test added as a row in a data file (mbedTLS `tests/suites/*.data`) | **no**: without `TEST`/`TEST_CASE`/`void test_*(void)`/`add_test` the fix gets the error "the fix adds no recognizable test to run on the base" | `bug_check/engine.py:290-291`; `fix_tests.py:81-125` |

**What limits `verify_cases.py` to cmake + `Suite.Name`: partly the harness, partly `cplus` itself.**
- Harness: `verify_cases.py:399` hard-codes `build_system: cmake` (`cplus` itself would accept `make` too), `:402` — protected paths `test/** tests/**…` (`cplus` has different defaults, `project_manifest.py:61`), `:408` — the `Suite.Name` regex for `reference_test_name`, `:414` — the `GTEST_FILTER=…` command. For Unity/Catch2 cases this bench layer has to be extended in a separate PR.
- `cplus` itself: isolation of a single test inside a target exists only for gtest names (`verify.py:665-667`), and the reference block is extracted only for gtest/Catch2 (`reference_overlay.py:28-33`). These are product limitations.

## 1. Source order = what the verifier can do today

Owner's decision: the order is determined by the verifier's capabilities. Result of reading the code:

| Priority | Source | Fit with `cplus` today |
|---|---|---|
| 1 | **FreeRTOS-Plus-TCP** (MIT, CMake + ctest, Unity/CMock) | the Unity function name and output are recognized; the Unity reference block is not extracted (needed only when the agent's patch overlaps the test, `verify.py:1082`); the granularity is one ctest per module, not per function |
| 2 | **FreeRTOS core libraries: coreMQTT, coreHTTP, coreJSON, corePKCS11** (MIT, same Unity/CMock/CMake stack) | same as above; the example read, coreMQTT#383, adds `void test_…( void )` |
| 3 | **mbedTLS** | "needs an adapter" list (not removed): the test is usually a `.data` row (example #10985), there is no "recognizable test" |
| 4 | Zephyr, NuttX, littlefs, lwIP | need product work, section 3 |

**Why not mbedTLS in the pilot (one line):** an mbedTLS test is a `.data` row, and `cplus` without `TEST`/`TEST_CASE`/`void test_*(void)`/`add_test` answers "the fix adds no recognizable test" (`src/cplus/bug_check/engine.py:290-291`, `src/cplus/bug_check/fix_tests.py:81-125`). For mbedTLS the adapter task remains (section 3).

**One family for the cap.** All repositories of the FreeRTOS organization (Kernel, Plus-TCP, coreMQTT, coreJSON, coreHTTP, corePKCS11, etc.) count as **one family**: together at most 30 of 100.

Common discovery mechanism: GitHub REST `search/issues` + `pulls/N/files` (filtering by the file list without cloning), then a clone at `base` and `fix`.

Examples read (no builds):
- FreeRTOS-Plus-TCP [#1357](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/pull/1357): IPv6 bounds, 2026-08-06, merge `4e95d077203b86b103315fa90ad7889077467697`; adds `void test_FreeRTOS_inet_ntop6_MaxAddressExactSize( void )` (the name matches the Unity regex). The unit-test build uses a git submodule (`test/unit-test/CMakeLists.txt:79`, **measured** at the fix commit): the build needs network (**not verified** whether that is acceptable in the sandbox).
- coreMQTT [#383](https://github.com/FreeRTOS/coreMQTT/pull/383): bounds in subscribe, 2026-08-06, merge `a664bbb07938a8dea6d25cc7d20f581d5fba64c6`; test `test_MQTTV5_Subscribe_WildcardCheck_HonorsTopicFilterLength`; a CBMC proof sits next to it (not needed in the fix package: `test/cbmc/**` files, not run). Also [#382](https://github.com/FreeRTOS/coreMQTT/pull/382) (2026-08-13), coreHTTP [#194](https://github.com/FreeRTOS/coreHTTP/pull/194) (2026-01-15), coreJSON [#179](https://github.com/FreeRTOS/coreJSON/pull/179) (2025-12-05). All of them have both a test and a source file in the diff (**measured** from the file list); that the test is specifically a `void test_*(void)` and that it fails on the base 3/3 is **not verified**.
- Licenses (**measured**, GitHub): FreeRTOS-Plus-TCP, coreMQTT, coreHTTP, coreJSON, corePKCS11 — MIT.

**Fuzz-origin** rule: the label is set only if the commit or issue directly references a fuzzer/OSS-Fuzz. Otherwise the field is empty. We do not call lwIP and littlefs OSS-Fuzz projects.

## 2. Composition of the 100 cases and yield estimate

100 = 10 existing + 90 new. **The 30% per-project cap is computed against 100** (that is, ≤ 30 cases per project, including those already present: fmt already gives 7 of 100).

Distribution of the 90 new cases (**proposal**; the pilot does not change it, a recount only by the owner's decision):

| Group | New cases | Condition |
|---|---:|---|
| FreeRTOS family (Plus-TCP, Kernel, core* libraries) | 30 (family cap) | today, with the limitations of section 0 |
| mbedTLS | 15 | after the ".data/.function" adapter (section 3) |
| Zephyr | 25 | after ztest/native_sim work |
| NuttX | 8 | after product work |
| littlefs | 6 | after product work |
| lwIP | 6 | after product work |

If the product work is not done, only the "today" rows remain, that is, at most 30 new cases from the FreeRTOS family; the rest is honestly not collected (the cap is not bypassed with another project). The number actually collected is an **estimate**, to be replaced after the pilot.

Yield (**estimate**, except for two measured numbers): for Zephyr, of 30 "fix" PRs, 5 passed the cheap "test + source" filter (**measured**, ≈17%); for the FreeRTOS libraries only the presence of test + source in the diff was measured. The further attrition (3/3 on the base, 3/3 on the fix, build ≤ 30 min, license, issue) is 60–80% (**estimate**), giving 15–30 PRs reviewed per case (**estimate**). After the pilot we replace this with a measurement.

**Dates.** For every case we record `fix_date` and `post_cutoff` (fix after **2026-06-30**, the boundary lives in the config). Requirement: **at least 50% of the new cases with a fix after 2026-06-30**. In the README the results of such cases are shown in a **separate table/row**. We make no claims about model training dates.

## 2a. Owner's decisions (PR #28)

**Reference for Unity.** A whole-module ctest test is allowed if **all** of the following hold:
1. On the base, only tests added or changed by the upstream diff fail in this module; all other tests of the module pass 3/3. Otherwise — to the reject log, with reason code `noisy_module`.
2. If the project has a function-level filter (`unity_fixture -n/-g` or similar), we use it; the whole module only when there is no filter.
3. `case.yaml` gets the field `bug_test_granularity: function | ctest_module`; it is visible in the report and the README.

This is a **protocol change**: it is described in `docs/protocol.md` and `docs/DECISIONS.md` in one of the implementation PRs (PR 1 and PR 6 of section 8), not retroactively. The ten existing cases do not change and do not get the field.

**Network during the build — none.** Neither in the verifier's sandbox nor for the agent. Submodules (Unity, CMock, etc.) are put into the frozen snapshot in advance at pinned commits; the commits are recorded in `case.yaml` (field `submodules`: path + commit). Every pilot candidate must build and pass its test with `--network none`; otherwise it is rejected with the reason `needs_network_dependency`. Cloning and preparing the snapshot is a separate earlier step of the miner; the build and tests then run without network.

**The pilot** checks only the pipeline; the final distribution across sources does not change because of the pilot. Candidate builds and tests in Actions are allowed after the owner merges the PR with the workflow. Running AI agents is forbidden. Moving to `cases/` and creating `bench-in-*` is done only by the owner.

## 3. Product work needed (a separate task in D:\c-plus after the pilot; not done in this PR)

All effort estimates are **estimates**, not commitments.

| What is needed in `cplus` | For whom | Estimate |
|---|---|---|
| Reference block for a Unity function (`void test_*(void)`) in `reference_overlay` + a test for the reference mode | FreeRTOS libraries, mbedTLS | small: 2–4 days |
| Filter for a single Unity function inside an executable (or the rule "reference = whole ctest test") | FreeRTOS libraries | small: 2–4 days; the semantics need a decision from the owner |
| Test recognition in mbedTLS (`.data` rows and `.function` macros), name = pair "suite + row" | mbedTLS | medium: 1–2 weeks |
| Test command for Make projects without CTest (`make test`/own runner), name parsing | littlefs, part of NuttX | medium: 1–2 weeks |
| `west build -b native_sim` + running `zephyr.exe`, ztest (`ZTEST(suite, name)`), test filter, an image with the toolchain and modules | Zephyr | large: 3–5 weeks; feasibility check first |
| NuttX `sim:ostest`, two repositories (nuttx + nuttx-apps) with pinned commits | NuttX | large: ≥ 4 weeks; feasibility **not verified** |
| Network during the build: owner's decision — no network. We need to confirm that `cplus` builds and tests a case with the network off (`network: "off"` exists in the manifest, `project_manifest.py:55`; whether it works for the build is **not established**) | all sources | small: a check in the pilot |
| Fields `bug_test_granularity` and `submodules` in the bench schema, the "whole ctest module" mode with the `noisy_module` check | FreeRTOS family | small, in the bench harness (PR 6 of section 8) |

West modules may be included in the private snapshot only if they are needed for the build and only if the licenses allow it; the size is measured **in the pilot**, not now.

## 4. Pilot: 10 candidates

Composition (confirmed by the owner): **5 FreeRTOS-Plus-TCP + 5 from the FreeRTOS core libraries (coreMQTT, coreHTTP, coreJSON)** instead of 5 mbedTLS (reason in one line in section 1). All 10 are from one FreeRTOS family, so within the cap of 30 of 100. Rationale: the same Unity/CMake/ctest stack, MIT, fixes after 2026-06-30 exist (coreMQTT#383, #382, Plus-TCP#1357). Drawback: the pilot exercises one test stack; therefore the pilot includes measuring the snapshot size and build time and checking `--network none` with submodules in the snapshot. The pilot checks the pipeline and does not change the distribution across sources.

Pilot success (thresholds are my proposals):
1. The pipeline went from `discover` to a `candidates/` PR without manual edits.
2. Every rejection is recorded with a reason code; there are no entries without a reason.
3. At least 3 of 10 passed the whole filter, including the build and the test with `--network none`; build time and size are measured and recorded (they replace the estimates). Those that did not build without network are in the log with `needs_network_dependency`; a module with extra failures — `noisy_module`.
4. A repeated run gives the same baseline results.
5. It is established, on these 10, whether `cplus` judges a Unity candidate in reference mode: either "yes", or the exact reason for refusal (input for the task in section 3).
6. The size of the private snapshot is measured; if modules/submodules are included, their licenses are listed.

The pilot does not run agents and does not publish cases.

## 5. Directory layout, reject log, scripts, workflow

```
candidates/                      # not cases/; publishing and moving only by the owner
  <id>/
    case.yaml                    # schema as in cases/: id, repo, base, upstream_fix, bug_test, reference_selection,
                                 # issue_url, fix_url, license, category, build, test, baseline_reproduction
    meta.yaml                    # source, spdx, fix_date, post_cutoff, upstream_pr, fuzz_origin (empty or a link),
                                 # dedupe_key, mined_run_url, miner_version
    ISSUE.md                     # draft; removed hints are listed in ISSUE.removals.md
    baseline.log                 # 3 runs on base (FAIL) and 3 on fix (PASS), trimmed
  _rejected/<source>.jsonl       # reject log, append-only
  _runs/<run-id>/summary.json    # how many were reviewed, how many dropped per reason
```

Journal entry (JSON line): `{"source","project","ref","fix_commit","stage","reason_code","detail","fix_date","miner_run"}`. `stage`: `discover | static | build | baseline | fix_run | license | issue | cap`. Codes: `no_test_in_diff`, `test_only_fix`, `duplicate_backport`, `base_not_failing_3of3`, `fix_not_passing_3of3`, `build_failed`, `over_30_min`, `needs_hardware`, `needs_network_dependency`, `noisy_module`, `test_not_selectable` (as fmt #4498), `unsupported_by_verifier` (a format from section 3), `license_unclear`, `no_issue_text`, `project_cap`, `fix_runs_not_clean` (in the runs with the fix, any ctest test is red, not only the selected module; stage fix_run), `not_a_behavior_bug` (owner's decision when reviewing a draft: the fix is not about behavior, for example compiler warnings; stage owner_review), `submodule_changed_by_fix` (the fix changes submodule commits: the base cannot be built on the same dependencies; stage baseline). In public results this is "not a candidate", not NOT_VERIFIABLE. Backport deduplication is as in the first version of the plan: one key per substance of the change, backports to branches count as one case (example: mbedTLS #10984 and #10985).

`scripts/mine/`: `discover.py` (GitHub adapters), `filters.py` (test + source in the diff, not a backport, SPDX from the allowlist, date), `baseline.py` (clone, build, 3+3 runs, time limit), `draft.py`, `rejects.py`, `cap.py` (cap of 30% of 100). Tests: recorded API responses (no network), temporary git repositories, schema check against `cases/*/case.yaml`.

`.github/workflows/mine-candidates.yml`: only `workflow_dispatch` (`source`, a list or a query, `max_candidates`); jobs `discover` (no builds, `contents: read`) → `baseline` (matrix, `max-parallel`, `timeout-minutes: 30`, cache) → `collect` (artifact after a secret scan as in `run-claude-code.yml`) → `record` (PR with `candidates/`; the only job with write access; third-party code is built without secrets). No access to `bench-in-*` and no agent keys. Heavy builds only in Actions.

## 6. Changes to docs/protocol.md and docs/DECISIONS.md (after a "yes")

`docs/protocol.md`, section "Candidate selection": selection criteria; backport deduplication; the 30%-of-100 cap; the fields `fix_date`, `post_cutoff` and a separate presentation of results for cases after 2026-06-30; the `fuzz_origin` rule only by a direct reference; a reject log instead of NOT_VERIFIABLE; freezing `bug_test` before the agent runs, with no changes. `docs/DECISIONS.md`, entry BENCH-20: source order by verifier capabilities; `candidates/` separate from `cases/`; the cap; the date boundary without claims about models; Zephyr/NuttX/littlefs wait for product work; west modules in the snapshot only as needed and by license.

## 7. Risks and what we do not do

Risks: Unity in reference mode is not verified (section 0); network during the build (submodules); snapshot sizes and build time (**not verified**); flaky tests (the 3/3 condition); licenses of issue texts (we record SPDX, the owner makes the assessment); third-party code in CI (job isolation); bias toward projects with convenient tests (reflected in the README "Limits").

We do not do: exploits, closed OSS-Fuzz reproductions, publishing cases, `bench-in-*`, moving `candidates/` to `cases/`, running agents, Arduino, changing the verdict method, conclusions about "which agent is better", changes to `cplus` in this PR.

## 8. PR breakdown

Way of working: small PRs; tests and green CI in each; after a PR I write "done, stopped", and the owner merges it. The pilot run in Actions only after the PR with the workflow is merged.

1. `candidates/` schema + validator + docs/protocol.md and DECISIONS.
2. `filters.py`, `rejects.py`, `cap.py` + tests.
3. `discover.py` for GitHub + backport deduplication + fixtures.
4. `baseline.py` for CMake projects + tests + the `mine-candidates.yml` skeleton (discover only).
5. Jobs baseline/collect/record + artifact policy tests.
6. Extending the bench harness `verify_cases.py` for Unity (after the decision on reference semantics; separate from the product).
7. Pilot (after a "yes") and a report with real numbers.
8. Then sources one PR at a time, as `cplus` becomes ready (the section 3 tasks live in D:\c-plus).

## Open questions

None: the owner's answers 1–4 are incorporated (section 2a). The next step is PR 1 of section 8 after this PR is merged.
