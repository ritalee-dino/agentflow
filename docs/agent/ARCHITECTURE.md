# Architecture

## Two halves

1. **Prompt-defined workflow (host-driven).** Everything except the Node runtime below is instructions that a coding-assistant host executes with its own tools (file edits, Git). There are explicitly no hooks, daemons or helper scripts for ordinary work (`references/configuration.md` first paragraph, `references/session.md#notebook-ownership` last item).
2. **Node runtime (`agf`).** Three narrow, explicitly scoped exceptions sharing one launcher (`scripts/agf.js`; listed in `SKILL.md#load-only-the-applicable-procedure` Looper bullet):
   - **Looper**: a coordinator that runs prepared task groups in isolated Git worktrees and integrates them — `agf looper run|status|cleanup` (`references/looper.md#shell-entry--alphabetical`).
   - **Terminal feature CLI** (9.1.0): `agf new-feature|merge-feature|drop-feature` plus `agf shell` — the feature-worktree lifecycle run from a terminal instead of host chat (`references/features.md#terminal-cli`). It does not reuse the looper coordinator.
   - **Standalone initializer** (9.1.2): `agf init [--lang <locale>]` — deterministic fresh-Git setup scaffold (`references/setup.md#standalone-initialization`). Hosts call it for supported fresh Git setup but keep routing, claims, capture, binding and delivery duties.

```mermaid
flowchart LR
  Owner -->|chat commands| Host[Coding assistant host]
  Host -->|loads| SKILL[SKILL.md]
  SKILL -->|demand-loads| Refs[references/*.md]
  Host -->|reads/writes| Records[(ag-dir: ag.json, devlog, artifacts, .tmp)]
  Host -->|git| Repo[(Git repo / worktrees)]
  Host -->|run-tasks| AGF[agf looper run]
  AGF --> Coord[looper.js:run]
  Coord --> Agents[codex / claude / copilot CLI]
  Coord -->|native handoff via inbox| Host
  Coord --> Repo
  Owner -->|terminal| FCLI[agf new/merge/drop-feature]
  FCLI --> Repo
  FCLI -->|conflicts only| Codex[codex exec]
  Owner -->|terminal| INIT[agf init]
  Host -->|fresh Git setup| INIT
  INIT --> Records
  INIT --> Repo
```

## Prompt layer

- **Entrypoint**: `skills/agentflow/SKILL.md`. A preamble paragraph (9.1.4) runs before command/marker detection: text after an unquoted `eli5:` through message end is explanation data, so its commands/markers activate nothing and routing applies only to preceding instructions. Since 9.2.3 the same paragraph loads `references/full-explore.md` on an explicit unquoted `full-explore` (or its active recovery) before setup, dispatch or automatic effects; mentions, examples and `eli5:` payloads never start it. Sections:
  - `#route-before-records` — strict precedence: (1) off-record markers, (2) isolated looper task, (3) configuration/routing, (4) feature lifecycle, (5) retained `.init-pending.owner` recovery, then fresh setup or idle shortcut, (6) owned work.
  - `#load-only-the-applicable-procedure` — which reference to load per situation. Design goal: keep the default load small (CHANGELOG 9.0.0-beta.1). Since 9.2.3 it also tells the host to prefer task-appropriate Impeccable skill guidance when creating or materially editing human-facing HTML (incl. `eli5:` lessons) and to report its absence at delivery.
- **Procedure references** (`skills/agentflow/references/`), each owning one concern:

| Reference | Owns |
| --- | --- |
| `configuration.md` | ag.json discovery/validation, switches, release-check scheduling |
| `session.md` | claim/ownership (since 9.2.3 a continuing operation may outlive the round only with verified registration, live identity, independent supervision and isolated writes; otherwise it stays host-owned), recovery, owner-input capture, project rules/backlog, `#evidence-storage` (`save-evidence` switch decides whether optional round evidence is written or read; 9.1.11, required since schema 14 in 9.1.12; since 9.1.13 produced work files and already-needed drafts are retained with either setting), round evidence, `#inline-comment-intake` (attributable owner notes added beside earlier Replies count as pending input; 9.1.13) |
| `delivery.md` | STATUS/Ask/Reply rendering, receipt, archive, `#questions-during-work` (new owner questions go in the devlog, mid-round in an `## Open questions` section, 9.1.10; yielding for answers closes the round and releases the settled claim, 9.1.11), pre-delivery inline-comment recheck and optional `design-sync` closeout offer (9.1.13), Git delivery (implementation PR description shape, 9.1.13), Reply excerpt rule and flush-left risk paragraph before Questions (9.1.14), `#long-running-work` (close the round with a Reply per accepted phase and continue in the same session, 9.2.3), Git delivery since 9.2.3: pre-edit attribution, task commit, separate commits of eligible remaining checkout changes, whole-checkout rescan, push only task/known-user-edit commits, rename |
| `writing.md#markdown-formatting` | Host selects editable prose and checks the result. Standalone `scripts/format_report.js:formatFile` stages changed bytes beside the draft and checks identity, mode and contents before replacement. |
| `design-sync.md` | `design-sync [scope]` (9.1.13): read-only inventory comparing design-system assets, component catalogs (e.g. Storybook), Figma and code; proposals saved as one devlog approval question with stable item IDs; only expressly approved items are applied, each with its own write/publication authority |
| `work.md` | task modes, host-led visual/media worker selection (`#visual-implementation`, called from `review.md`, `batches.md` and `eli5.md`), execution, RUN/WIP, diffs; test-first (red → smallest green → refactor) for executable behavior changes (9.1.9) |
| `planning.md` | task completion with or without a tracker (`#definition-of-done`), design/tracker creation, `#specification-readiness-and-handoff` (DRAFT vs ready scope for existing designs; 9.1.11), plan-mode, gates |
| `spec-out.md`, `spec-out-template.md`, `spec-out-github.md` | `spec-out` command: interview → Tech/Art investigation → optional prototype → one `design.md` (bundled template) plus linked `tracker.md`; GitHub collaboration rules load only when GitHub is the selected hub; grants no implementation or publication authority (9.1.11) |
| `ux-prototype.md` | sole method for authorized UX prototype planning/creation/revision, inside or outside `spec-out`: synthetic-data isolation, fidelity decisions, UX report, review tour, human acceptance limits (9.1.11) |
| `review.md` | worker settings (latest selectors `gpt-latest-<family>` / `claude-latest-<family>` resolved at first dispatch to the newest stable concrete model supporting the exact effort, 9.1.13), delegation (native/external worker assignments written in English, 9.1.12), planning routes, result review (Intent and decisions / Verification strength checklist items, 9.1.12), `#risk-triage` (`low`/`mid`/`high` per reviewed candidate; mid/high routes to deep review; 9.1.10; since 9.1.12 every implementation-result review answer states the level and a short reason), `3ways` |
| `deep-review.md` | `deep-review` command and automatic mid/high deep review: fresh-context read-only inspection through existing review routes, checks selected via `verification.md` (9.1.12), human handoff (since 9.1.11 limited to blockers, decision-affecting uncertainty, sensitive actions and actual approval requests; 9.1.12 adds the risk statement), review lessons in `<ag-dir>/sys-review.md` (9.1.10) |
| `verification.md` | adaptive verification (9.1.12): pick the cheapest check that distinguishes a named plausible violation from correct behavior; alternatives by failure mechanism (examples, properties, differential, fuzzing, targeted mutation, integration/faults); state/ordering and formal methods with scoped claims and separate implementation correspondence; `#repair-and-stopping` (existing budgets such as looper `max-repairs`, otherwise stop after two unsuccessful repairs of the same failure); acceptance claims. Adds no stage, worker, gate or authority; loaded before consequential validation selection, implementation checks/repairs, result review or an authorized subsystem audit |
| `simple-check.md` | `simple-check` command (fresh independent read-only plan review → PASS/REVISE/BLOCKED) and the canonical `#check` that `planning.md` and `review.md` apply without adding stages (9.1.2) |
| `batches.md` | `append-rounds` staging/advancement |
| `eli5.md` | `eli5:` visual explanations: an interactive animated HTML lesson, preferably one self-contained file with no runtime network dependency; HTML authoring and revision follow `work.md#visual-implementation`; payload never executes; loaded for an unquoted `eli5:` request, and its teaching sections are reused by `full-explore` step 4 (9.1.4, reworked 9.1.6; reuse 9.2.3) |
| `full-explore.md` | `full-explore` command (9.2.3): documentation-only repository walkthrough under `docs/` (or a verified private artifact location); host-coordinated `codewalk` + `product-docs` advisors, native workers only; overrides automatic setup, release lookup and Git delivery (no commits/pushes) |
| `features.md` | feature worktree lifecycle and handoffs; `#terminal-cli` / `#terminal-directory-transition` for the `agf` feature commands |
| `looper.md` | looper contract (authoritative for runtime behavior) |
| `setup.md` | first-time setup, AGENTS.md adoption in consumer projects, `#agf-command-setup` (generated `agf` shell function), `#detected-worker-defaults` (looper routes from detected `codex`/`claude`), `#empty-bootstrap` (one empty commit for repos without HEAD), `#standalone-initialization` (`agf init` contract and `.init-pending.owner` recovery) |
| `upkeep.md`, `legacy-migration.md` | schema migration, Agentflow 8 migration, install replacement |
| `invariants.md`, `project-rules.md` | system-invariant registry, shared project rules (incl. the Proportionality rule for optional work, 9.2.4) |
| `ag.md` + `advisors/*.md` | optional advisor selection and prompts; `advisors/requirements.md` is the shared interview method for `go-hunt` and `spec-out` and owns `#interview-handoff` (9.1.11) |
| `copilot.md`, `windows.md`, `browser-testing.md`, `brownfield.md` (renamed from `browfield.md` in 9.1.10), `product-docs.md`, `product-docs-authoring.md`, `writing.md`, `saving-mode.md` | situational guidance; since 9.1.12 `writing.md`/`configuration.md` split language rules: configured locale for user-facing text, English for machine-facing instructions and worker prompts; since 9.1.14 `writing.md` requires one bullet per item in long series (`#grouped-list-example`) and `copilot.md#standalone-cli` covers proxy pass-through |

- **Human docs** (`skills/agentflow/docs/`: `AG-GUIDE.md`/`AG-GUIDE.tw.md`, `CHEATSHEET.md`/`CHEATSHEET.tw.md`, `agv8-agv9-comparison.md`) and READMEs restate behavior for users. `references/looper.md#scope-and-maintenance` requires SKILL.md, configuration, review, both guides, cheatsheet and README to stay aligned when looper behavior changes.

## Persistence (consumer project, prompt layer)

All state is plain files written by the host, under the configured `ag-dir` (default `.agentflow`):

| File | Purpose | Template |
| --- | --- | --- |
| `<ag-dir>/ag.json` | settings, schema 15 (`switches.saving-mode` and, since 9.1.12, `switches.save-evidence` required) | `assets/.agentflow/ag.json` |
| `<ag-dir>/<notebook-name>` | devlog: STATUS + append-only Ask/Reply rounds | `assets/.agentflow/devlog.md` |
| `.<notebook>.owner` beside notebook | session claim JSON `{session, ask, claimed_at}` created with `wx`; released at round close, including when the host yields for owner answers (9.1.11) | — |
| `<ag-dir>/backlog.md`, `<ag-dir>/sys-invariants.md`, optional `<ag-dir>/rules.md` | shared records | assets |
| `<ag-dir>/sys-review.md` (checkout root, or an established review-knowledge record) | review lessons: verified reusable failure mechanisms; created by the owner-facing host on the first qualified lesson, never by delegates or looper tasks; read during risk triage (9.1.10, `deep-review.md#review-lessons`) | — |
| `<ag-dir>/artifacts/A-NNN/` | designs, trackers, reports for an Ask (main/unmanaged checkouts); since 9.1.13 also the save location for already-needed drafts (incl. in-session and worker drafts) regardless of `save-evidence` (`session.md#evidence-storage`) | — |
| `<ag-dir>/features/<name>/artifacts/A-NNN/` | same, for a managed feature (9.1.8; the "selected artifact root" in `session.md#round-evidence`); reaches main at the same relative path by merge, so notebook links stay valid | — |
| `<ag-dir>/.tmp/A-NNN.md` | durable workflow evidence (despite the name); written and read in ordinary recovery only with `save-evidence: on` or an explicit request (9.1.11, `session.md#evidence-storage`) | — |
| `<notebook-stem>.archive.md` | archived rounds when notebook > 750 lines | — |
| `<ag-dir>/features/<name>/<name>.devlog.md` | feature notebook inside `.wts/ft-<name>` | — |
| `<ag-dir>/features/<name>/{merge,snapshot,intake}-state.json`, `.merge-*` workspace | feature CLI merge recovery state (written only by `agf merge-feature`) | — |
| `.agentflow/.init-pending.owner` → `.git/agf-init-completed-<uuid>.json` | `agf init` reservation/interruption marker; renamed into `.git/` only after verified completion, retained on any failure | — |

## Looper runtime

Modules in `skills/agentflow/scripts/` (dependency direction: `agf.js → {looper, looper-report}`, lazily `looper-cleanup`, `init` and the feature modules; `looper.js → {looper-integration, looper-agent, looper-state, feature-common (discover)}`, lazily `looper-report` (status) and `looper-cleanup` (cleaned queues); `looper-cleanup → {looper-state, looper-integration, looper-agent, looper}`; `looper-integration` and `looper-agent` both use `looper-state`; `looper-integration.js:git` lazily requires `looper-agent.js:resolve_command` on Windows).

| Module | Responsibility | Key symbols |
| --- | --- | --- |
| `agf.js` | argv parsing and dispatch (init / looper / feature / shell), locale lookup, progress observer + 30 s heartbeat, `--cleanup` sequencing, report save, exit codes | `main` |
| `looper.js` | coordinator loop, queue validation, settings discovery/selection, native handoff, answers import, task job, ordinary-review relay, integration loop, target adoption calls, status | `run`, `status`, `validate`, `read_settings`, `select`, `worker`, `notebook_rounds`, `ordinary_closeout`, `ordinary_review_proof`, `project_context`, `contract_changes`, `task_text` |
| `looper-integration.js` | all Git mutations; hooks disabled via `core.hooksPath` | `git`, `prepare_group`, `commit_task`, `target_safe`, `target_identity`, `adopt_target`, `landing_applied`, `prepare_integration`, `verify_integration`, `commit_repair`, `land`, `no_operation`, `changed`, `scoped` |
| `looper-agent.js` | spawn processes with identity tracking, descendants, timeouts (`execute` gained an `interact` mode for piped stdio sessions, 9.1.13; `launch_agent` takes a per-launch `timeout_ms`, default `default_worker_timeout_minutes` = 20, and records it in `launch.json`, 9.1.14); build CLI args per provider; parse results; save `failure.json` with redacted diagnostics (proxy URL userinfo, Basic proxy authorization and credential-bearing Copilot proxy values, 9.1.14); run checks; Windows command resolution; latest-selector resolution through provider catalogs (9.1.13) | `launch_agent`, `default_worker_timeout_minutes`, `execute`, `resolve_latest`, `latest_selector` (internal: `catalog_rows`, `codex_catalog`, `claude_catalog`), `run_checks`, `resolve_command`, `shim_entry`, `observe_descendants`, `validate_result`, `result_schema`, `parse_claude_result`, `parse_copilot_result`, `copilot_environment`, `provider_error`, `diagnostic_text` |
| `looper-cleanup.js` | explicit cleanup of a completed run: holds queue/target claims, journals intent in `queue.cleanup`, moves worktrees/run-root extras to macOS Trash, unregisters exact worktrees, keeps branches | `cleanup`, `assert_completed` |
| `looper-report.js` | presentation only: progress/heartbeat lines, final summary, `results.md` and `evidence/run-<time>-<uuid>.txt`, en/zh-TW strings; never affects scheduling or exit codes | `observer`, `summary`, `details`, `save_report`, `dictionary`, `resolve_locale`, `terminal_text` |
| `looper-state.js` | safe path checks (no symlink/escape), atomic `write_json`, exclusive claims, process identity (Linux `/proc`, Windows CIM via PowerShell, `ps lstart` elsewhere) | `safe_path`, `inspect_path`, `write_json`, `read_json`, `acquire_claim`, `verify_claim`, `release_claim`, `takeover_claim`, `process_identity`, `process_alive`, `writer_stopped` |

### Looper persistence (run-root = `<artifact-root>/A-NNN-<name>/planned/`)

`prepare-tasks` places the run-root under the selected artifact root: `<ag-dir>/features/<feature>/artifacts/` in a managed feature, otherwise `<ag-dir>/artifacts/` (9.1.8, `looper.md#prepare-and-route`). This is prompt-defined; the coordinator receives the run-root path explicitly and does not derive it.

- `queue.json` (schema 2) — single source of truth for scheduling, progress, attempts, questions, handoffs, integration; written only by the coordinator through `save()` inside `looper.js:run`, which verifies both claims and that the file was not changed externally.
- `request.md` + `request_sha256`, `group-NNN.md` (task sections `## T01`).
- `inputs/`, `attempts/<uuid>/` (prompt, schema, launch, transcript, exit, result, process, descendants; `failure.json` on launch/execution/result failure; `ordinary-reviews/<request-id>/` for relayed task reviews), `evidence/` (check logs, `run-<time>-<uuid>.txt` run reports), `inbox/` (native results `<uuid>.json`, `answers.json`), `results.md` (generated, hash-bound report).
- `queue.json` also records `target_adoptions[]` (forward target advances) and, after explicit cleanup, `cleanup` (journal of moves/unregistrations; the run-root then keeps only queue/request/group plans).
- `.queue.owner` claim; target claim `aglite-target-<hash>.owner` in the Git common dir. Released claims are renamed `*.released-<uuid>`, never deleted.
- Group worktrees: `<repo>/.wts/aglite-<run_id>-<group>` on branch `aglite-<run_id>-<group>`; integration worktrees `<repo>/.wts/aglite-merge-<run_id>-<group>-<uuid>`. Task notebooks in `<worktree>/.aglite-records/` (git-excluded, never integrated); CLI tasks request ordinary review through `<worktree>/.aglite-records/ordinary-review/<attempt-id>/request.json`.
- These `aglite`-prefixed names are retained runtime identifiers; the 9.0.0 rename to `agentflow` deliberately left them unchanged.

### Concurrency model

- One coordinator per queue and per target branch (exclusive claims with process identity; takeover only if all recorded writers are proved stopped).
- Up to `looper-limits.max-workers` (default 3) groups running tasks; tasks inside a group run sequentially.
- Worker timeout (9.1.14): `read_settings` converts `looper-limits.worker-timeout-minutes` (integer 1–1440, default 20) to `worker_timeout_ms`, and `invoke` passes it to every CLI `launch_agent` call (task, repair, review, acceptance). A task's timer keeps running while it waits for a relayed ordinary review. Native handoffs, catalog lookups (15 s) and checks keep their own limits. On expiry the attempt fails as "Worker timed out" and the group is blocked with work preserved.
- One serial integration lane (FIFO `ready` list, ties broken by group ID); at most one repair may overlap task work.
- `depends_on` groups wait (no slot) until predecessors reach `state: done` (checked integration).
- Target movement (9.1.0): `looper-integration.js:adopt_target` records a same-branch forward advance in `target_adoptions` and moves `expected_head` (at startup, workspace dispatch, integration start/observation, before landing, on races). Branch change, history rewrite, a foreign Git operation (`looper-integration.js:no_operation`; since 9.1.13 also an active `sequencer` or `BISECT_LOG`), or a completed integration missing from the target throws → `lane_error`. A checked result whose base was superseded is carried into a new merge attempt on the latest head with checks rerun.
- Ordinary review relay: a CLI task writes a review request into its records; the coordinator launches a fresh read-only sibling session via `invoke('review')` (role `review` maps to the `acceptance` route in `select`), binds request/source hashes (`ordinary_review_proof`) and settles it before the task slot and claims release. Since 9.1.10 the task host folds deep inspection into this same fresh reviewer and carries risk, handoff and lesson candidates in existing result/evidence text; this is prompt-defined (`review.md#looper-task-review`) with no new transport fields or coordinator change. Since 9.1.12 the coordinator's `invoke` appends the full text of `references/verification.md` to every `repair`, `review` and `acceptance` prompt (task prompts excluded), so those workers get the check/repair policy without loading `SKILL.md`.
- Latest selectors (9.1.13): when `invoke` creates a new attempt, the internal `resolve_worker` (inside `looper.js:run`) calls `select` and, if the model matches `looper-agent.js:latest_selector` (`^(gpt|claude)-latest-<family>$`), `resolve_latest` queries the selected executable's catalog — Codex: `codex app-server` JSON-RPC `initialize` → `config/read` (refuses non-OpenAI provider, `model_catalog_json`, `openai_base_url` or `model_providers.openai` overrides) → paginated `model/list`; Claude: `claude --print … --input-format stream-json` `control_request` `initialize` → `models`. Only CLI `codex`+`gpt` or `claude`+`claude` pairs are resolvable; Copilot CLI and native routes need literal pairs. The newest visible versioned model supporting the exact effort wins (numeric version comparison; equal-rank distinct models throw); the attempt's saved `selection` holds the concrete `model` plus `selector`. Catalog processes are tracked like workers (15 s timeout, 2 MiB cap); provider diagnostics are replaced by generic messages. A saved attempt with an unresolved selector is refused, and renewed attempts after a failed or host-retried attempt reuse the previous concrete selection (`invoke(..., retry_selection)`). Configuration is never rewritten.

## Feature CLI runtime

Separate from the looper; only the `agf` launcher and some helpers are shared.

| Module | Responsibility | Key symbols |
| --- | --- | --- |
| `feature.js` | `new-feature` (worktree add, notebook scaffold/resume, inherited config copy, optional `--open` editor) and `drop-feature` | `create`, `drop`, `scaffold`, `resumePreparation` |
| `feature-merge.js` | `merge-feature`: snapshot/commit named dirty paths (`--include`), scoped candidate via temporary index + `merge-tree --write-tree`, `codex exec` conflict resolver, checks (10 min each), CAS `update-ref`, retirement records, optional cleanup, auto-commit/auto-push; resumable via `merge-state.json` phases | `merge` |
| `feature-common.js` | context/identity (main = primary registered worktree, `.wts/ft-<name>`, `feature/<name>`), canonical config discovery without migration, legacy-key detection shared with the looper, UUID claims, Trash preflight/disposal, `retire` (since 9.1.13 rewrites lifecycle fields only inside the STATUS block before the first `---`, accepting `# STATUS` or zh-TW `# 狀態`) | `context`, `discover`, `claim`, `retire`, `preflightTrash`, `localLifecycleConfig` |
| `feature-shell.js` | generated zsh/bash/PowerShell `agf` function; `AGF_CD_FILE` destination channel validation/writes | `binding`, `channel`, `destination` |

`feature-common.js:discover` stops on zero/multiple candidate configs or unresolved entries (unreadable `ag.json`, symlinks) with a bounded diagnostic (9.1.4): checked directory, counts, at most three relative examples and next actions, in English or Traditional Chinese via its `diagnosticLocale` option (default `en`; only `init.js` passes a locale). It also rejects non-`on|off` values of the recognized Boolean switches (9.1.11), and since 9.1.12 (schema 14) treats a missing `save-evidence`, like a missing `saving-mode`, as "Configuration migration requires host continuation". Since 9.1.13 legacy keys (old switches, old `review-order` values, `pipeline-roles.cross-check`, `external-workers` objects with `tiers`/`family`) are detected by the internal `legacySetting` helper in `discover`, and the error names the offending key; `looper.js:read_settings` applies the same check, so a legacy field at the current schema is refused there too.

Dependencies: `feature.js → {feature-common, feature-shell, looper-report}`; `feature-merge.js → {feature-common, feature-shell, looper-report, looper-agent:execute, looper-state:process_alive, looper-state:require_host_for_protected_ref}`; `feature-common → looper-state` (and `looper-report` for locale support). Generated records support English and Traditional Chinese only; other locales stop before mutation. Platform: macOS uses Trash; Windows deletes the exact checkout/claims directly (best effort); Linux refuses record operations (`feature-common.js:preflightClaimDisposal`).

Feature merge and looper landing share `looper-state.js:require_host_for_protected_ref`. It reads the destination commit with replacement objects disabled, validates the canonical configuration and defers enabled refs to the host. Risk assessment and owner approval belong to the host workflow in `references/planning.md#protected-branch-approval`.

## Initializer runtime (9.1.2)

| Module | Responsibility | Key symbols |
| --- | --- | --- |
| `init.js` | `agf init`: verify/initialize the physical Git root, skip complete setups, reserve `.agentflow/` exclusively, empty bootstrap, scaffold config/notebook/backlog/registry/placeholders, adopt AGENTS directives (always English since 9.1.12; generated records stay en/zh-TW), detect `codex`/`claude` routes, commit only generated paths, retire the marker | `initialize`, `locale` (internal: `repository`, `complete`, `scan`, `preflight`, `detect`, `instructions`, `adopt`) |

Dependencies: `init.js → {feature-common (discover, git with hooks disabled, noOperation, roundHeadings), looper-state (checked_file, powershell)}`. Always uses the default ag-dir `.agentflow`. Never migrates, repairs, pushes, writes shell profiles or calls models; partial/legacy/ambiguous state is left for host reconciliation.

## External systems

| System | Used by | Where |
| --- | --- | --- |
| Git | features (host and feature CLI), looper, initializer | `references/features.md`, `feature-merge.js`, `looper-integration.js`, `init.js` |
| `codex exec` | looper CLI route; external review on a Claude host; feature CLI conflict resolver | `looper-agent.js:launch_agent`, `feature-merge.js:merge`, `references/review.md#external-cli-examples--authorized-planningreview` |
| `claude -p` | looper CLI route; external planning/review | same |
| `codex --version` / `claude --version` | initializer route detection only (no model call; skipped on Windows) | `init.js:detect` |
| `copilot` CLI | looper CLI route | `looper-agent.js:launch_agent`, `references/copilot.md` |
| `codex app-server` / `claude --print` stream-JSON | looper latest-selector model catalog lookup at new-attempt dispatch (no model call; 9.1.13) | `looper-agent.js:resolve_latest`, `references/looper.md#looper-settings` |
| Design systems, component catalogs (Storybook), Figma | read for `design-sync` inventories and the `codewalk` advisor's reuse check; writes only for expressly approved items (9.1.13) | `references/design-sync.md`, `references/advisors/codewalk.md` |
| GitHub releases `agfnow/agentflow` | release check by host every 2 days; skipped during active `full-explore` (9.2.3) | `references/configuration.md#session-release-check` |
| GitHub via `gh` (PR/review intake) | `spec-out` when GitHub is the selected collaboration hub; host-run, read-only by default, no push/PR/merge authority (9.1.11) | `references/spec-out-github.md` |
| Impeccable skill (optional, host-provided) | preferred guidance for creating or materially editing human-facing HTML; work continues without it and the host reports the absence at delivery (9.2.3) | `SKILL.md#load-only-the-applicable-procedure` |
| Browserbase `browse` / Stagehand | default browser-test tooling; CLI/code routes retained independent of any browser plugin/connector (9.1.4) | `references/browser-testing.md` |
| OS Trash/Recycle Bin | reversible worktree removal (host); macOS `/usr/bin/trash` for looper cleanup and feature CLI | `references/features.md#retire-one-worktree`, `references/windows.md#reversible-cleanup`, `looper-cleanup.js`, `feature-common.js` |
| Editor (`default-editor`, default `code`) | `agf new-feature --open` | `feature.js:create` |

## Authority and authorization model

There is no user authentication. "Authorization" means owner authority recorded in chat/notebook:

- Settings never grant authority; they only select behavior for already-authorized work (repeated across `configuration.md`, `review.md`).
- Notebook claims coordinate cooperating agent sessions, not security (`session.md#notebook-ownership`).
- Looper `queue.json` `authorization.{execute,worktrees,local_commits}` must be `true` (`looper.js:validate`), but the docs state the booleans themselves grant nothing.
- Spawned agents are constrained by CLI flags (sandbox/read-only/tool allowlists); docs explicitly say these are not OS containment.
