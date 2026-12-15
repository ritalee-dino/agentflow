# Design decisions

Labels:
- **[Documented]** — stated explicitly in repo docs/prompts/comments (source given).
- **[Implemented]** — strongly supported by code structure/tests.
- **[Inferred]** — deduction; verify before relying on it.

No ADR directory exists; sources are `CHANGELOG.md`, `README.md`, the references and code comments.

## D1. Workflow is instructions-only; no hooks, daemons or helpers — [Documented]

Ordinary behavior is executed by the host with its own tools. Sources: `references/configuration.md` (first paragraph: "Host-driven; no hooks or general runners/helpers"), `references/session.md#notebook-ownership` ("no helper, write lock, heartbeat or daemon"), `references/legacy-migration.md` (migration removes old Agentflow hooks). Consequence: most behavior has no automated tests; correctness depends on host compliance (README "Configuration and limits").

## D2. The looper is a narrow runtime exception — [Documented]

`references/looper.md` intro and `#scope-and-maintenance`: scoped Node coordinator, only `run`/`status`/`cleanup`, no push/release authority; cleanup only through its explicit command/flag (9.1.0). Zero dependencies (`package.json`). Added in 0.3.1 (`CHANGELOG.md`). Since 9.1.0 a second bounded exception exists, the terminal feature CLI (D23), and since 9.1.2 a third, the standalone initializer (D25).

## D3. Small entrypoint, demand-loaded references — [Documented]

CHANGELOG 9.0.0-beta.1: "Reduced the default skill entrypoint and moved detailed procedures behind task-specific loading." `SKILL.md#load-only-the-applicable-procedure` says "do not load all references routinely". Rationale (inferred): reduce context cost per session.

## D4. Records are append-only and resumable by another session — [Documented]

README purpose; `references/delivery.md#notebook-and-delivery` ("History is append-only except STATUS and owner input in the active Ask"). Recovery pointers live in STATUS Current / tracker Recovery so a fresh session can resume without conversation history.

## D5. Settings never grant authority — [Documented]

Repeated in `configuration.md`, `review.md#worker-settings`, `looper.md` ("authorization booleans are not permission"). Authority comes from owner instructions only.

## D6. Exclusive-create claims instead of locks — [Documented] + [Implemented]

Prompt: `session.md#notebook-ownership` (`fs.openSync(path, 'wx')`). Code: `looper-state.js:acquire_claim` uses `wx`; release renames to `*.released-<uuid>` (`archive_claim`) instead of deleting, preserving history. Takeover requires proof that the old process and recorded children stopped (`takeover_claim`, `writer_stopped`).

## D7. Process identity = PID + start time — [Implemented]

`looper-state.js:process_identity` (Linux `/proc` + boot id, Windows CIM CreationDate ticks, `ps lstart`). Test: "PID reuse with a proved different start identity is stopped, without signaling it". Rationale (documented in `looper.md#questions-and-recovery`): never signal a reused PID; unknown identity blocks.

## D8. Coordinator is the sole writer of queue state; workers never commit — [Documented] + [Implemented]

`looper.md#queue-and-records`; `looper.js:run` `save()` checks file unchanged and claims valid; `launch_agent` prompt forbids staging/committing; `commit_task` refuses pre-staged changes without `commit_intent`.

## D9. Serial integration lane with checked expected head — [Documented] + [Implemented]

`looper.md#execute-and-integrate`; `looper-integration.js:target_safe`, `land` (`--ff-only` after ancestry checks). Changed in 9.1.0: compatible same-branch forward movement is recorded (`adopt_target`, `queue.target_adoptions`) and checked results are carried onto the latest head with checks rerun; adoption never marks progress. Branch changes, history rewrites, foreign Git operations and unknown landing effects still stop the lane. Tests: "external forward target movement integrates once …", "startup target movement is adopted before new task workspaces", "adoption refuses branch mismatch, rewrite and foreign operations …".

## D10. No extra verifier/gates in the looper — [Documented]

`looper.md` intro and `looper.js:validate` rejects legacy fields `group_gates`, `waves`, `final_checks`, etc. Clean checked merges launch no review; only repairs trigger review + acceptance. Rationale: preserve ordinary task workflow and avoid duplicated review stages (inferred from "no extra supervisor, verifier or whole-group/wave/final gate").

## D11. Repaired-result review may reuse the repairer's provider — [Documented] + [Implemented]

Superseded in 9.1.0: the former rule that CLI repair and CLI review must differ in provider (`looper.js:counterpart`) was removed. `references/looper.md#schema-and-inputs` now allows the available configured provider, including the repairer's, in independently launched fresh sessions, keeping separate review, renewed acceptance and checks, and disclosing repeated provider/model identity; explicit stricter task requirements prevail. Test: "a restarted repair can use the available same-provider fresh reviewer". Rationale (inferred): new configurations default all looper routes to one detected CLI (`setup.md#detected-worker-defaults`).

## D12. Settings live only in `ag.json`; queue cannot override workers/limits — [Documented] + [Implemented]

`looper.md#looper-settings`; `looper.js:validate` rejects `task_worker`, `max_workers`, etc. Test: "queue refuses editable worker and limit overrides". Each attempt saves its resolved selection + `ag.json` digest so resumes are reproducible.

## D13. Coordinator never migrates configuration — [Documented] + [Implemented]

`looper.md#scope-and-maintenance`; `read_settings` throws on legacy/old schema with "migrate … via the host"; since 9.1.13 it also refuses legacy keys at the current schema through `feature-common.js:discover` and its internal `legacySetting` check. Migration is an owner-facing host responsibility (`upkeep.md`).

## D14. Original request is pinned by sha256 — [Documented] + [Implemented]

`looper.md#schema-and-inputs`; `looper.js:request_text`. Prevents silent scope drift between preparation and execution. Test: "request mutation after a native pause blocks resume …".

## D15. Notebook phase is derived from heading order, not labels — [Implemented]

Comment above `looper.js:notebook_rounds`: "Phase comes from the sequence, never from a translated label." Enables `use-lang` localization. Test: "ordinary closeout proves localized phase sequence without reading labels".

## D16. Reversible deletion only (Trash), no force/prune — [Documented]

`features.md#retire-one-worktree`, `windows.md#reversible-cleanup`. The looper cleans up only on explicit `agf looper cleanup` / `run --cleanup`, via macOS Trash, never deleting branches (`looper.md#explicit-cleanup`, `looper-cleanup.js`). Exception: the terminal feature CLI on Windows may permanently delete the exact verified feature checkout and its own UUID claims under a narrow owner exception (`features.md#terminal-cli`, `windows.md#feature-cli`).

## D17. Prefer CLI task routes for the looper — [Documented]

`looper.md#prepare-and-route`: fresh short-lived external sessions per task; native is explicit, never a silent fallback. Since 9.1.0 the bundled template sets Codex CLI routes and new configurations fill routes from detected `codex`/`claude` CLIs (`setup.md#detected-worker-defaults`); existing empty routes still require owner-authorized configuration.

## D18. Blind dual drafting, Codex final synthesis — [Documented]

Changed in 9.1.0 (was "Claude leads planning, Codex challenges", CHANGELOG 0.3.1). `review.md#planning-routes` and `#3ways-compare-before-implementation`: worker planning prefers a Claude draft then Codex challenge and synthesis; on every route using Codex, Codex owns final planning content; `3ways` requires blind Claude/Codex drafts, reciprocal debate and Codex synthesis, with dissent recorded rather than vetoing. Simple work plans directly in the host (CHANGELOG 9.1.0). Rationale beyond the CHANGELOG is not stated.

## D19. Spawned agents are isolated from user config — [Implemented]

`looper-agent.js:launch_agent`: Codex `--ignore-user-config --ignore-rules --disable hooks/plugins/apps --ephemeral`; Claude `--safe-mode --restricted --setting-sources '' --strict-mcp-config`; Copilot allow-listed env and private `COPILOT_HOME` (`copilot_environment`); since 9.1.14 the allow-list includes standard HTTP(S)/bypass proxy variables, and those whose values contain `@` are added to `--secret-env-vars` so credential-bearing proxies stay out of shell tool environments while credential-free ones remain usable (`references/copilot.md#standalone-cli`, CHANGELOG 9.1.14). Git calls disable hooks via `core.hooksPath` (`looper-integration.js:git`). Docs note these are not OS containment.

## D20. Repository is a release mirror of a private source repo — [Inferred]

Commit messages `release: aglite @ <sha>` / `release: agentflow @ <sha>` and CHANGELOG 0.3.0 ("separate private source repository"). Implication: direct edits here may be overwritten by the next release sync; upstream the change if possible.

## D21. Target config schema comes from the bundled template — [Documented] + [Implemented]

`references/configuration.md#discovery-and-validation`: the target schema is the template's integer `schema-version`, "not the package version or a remote latest release"; versions above it stop. Code: `feature-common.js:discover` reads the target schema from `assets/.agentflow/ag.json`, so bumping the template bumps what the looper accepts. Schema 13 (9.0.0) made `switches.saving-mode` required; schema 14 (9.1.12) made `switches.save-evidence` required (`references/upkeep.md#automatic-migration`). Schema 15 (9.2.2) renames `auto-format` to `pretty-print` and preserves existing opt-outs. Fixtures in `feature*.test.js`/`init.test.js` now read the schema from the template instead of hard-coding it.

## D22. Rename to `agentflow` keeps looper runtime identifiers — [Documented]

CHANGELOG 9.0.0: the looper "retains its bounded runtime and stored identifiers". `aglite-*` branches/worktrees, `.aglite-records/`, `aglite-target-*.owner` and `aglite runner` remain in `looper.js` / `looper-integration.js`. Rationale (inferred): existing queues, claims and worktrees stay recognizable across the rename.

## D23. Terminal feature CLI is a second bounded runtime exception — [Documented] + [Implemented]

CHANGELOG 9.1.0; `references/features.md#terminal-cli`, `SKILL.md#load-only-the-applicable-procedure`. Feature lifecycle commands may run as Node code (`scripts/feature*.js`) but do not reuse the looper coordinator, read main's root notebook or migrate config, and grant no hooks, background services or publication. Caller cwd changes only through the validated `AGF_CD_FILE` channel of a reviewed generated shell function; existing bindings are never auto-upgraded (`setup.md#agf-command-setup`).

## D24. Looper reports are derived, never authoritative — [Documented] + [Implemented]

`looper.md#progress-and-results`: `results.md` and `evidence/run-*.txt` are snapshots; `queue.json` alone owns execution. Report save failures only warn (`agf.js:main`, `looper-report.js:save_report`).

## D25. Standalone initializer is a third bounded runtime exception — [Documented] + [Implemented]

CHANGELOG 9.1.2; `references/setup.md#standalone-initialization` ("the bounded runtime exception for these deterministic setup steps; ordinary host work remains instruction-driven"); `SKILL.md#load-only-the-applicable-procedure`; `references/configuration.md` first paragraph. Invocation authorizes only Git init, the empty bootstrap and a setup-file commit with hooks suppressed — no remote, push, shell-profile write, model call, migration or repair. Hosts keep routing, claims, capture, binding, release checks and delivery. The exclusive `.init-pending.owner` reservation doubles as the interruption marker and is never removed on failure (code comment in `init.js:initialize`), so recovery is host reconciliation rather than automatic retry. Tests: `scripts/init.test.js`.

## D26. One canonical simplicity Check, no new stage — [Documented]

CHANGELOG 9.1.2; `references/simple-check.md` intro: existing callers use Check "without adding stages, workers, records or authority". `planning.md` and `review.md` link to `simple-check.md#check` instead of restating their own minimality rules; the explicit `simple-check` command is separate and needs a fresh independent worker (no host fallback). The CHANGELOG states the compliance improvement is unproved. In 9.1.4 the Check's guiding question changed from "Are you overengineering or expanding scope again?" to one about accepted outcomes, justified complexity and efficient resource use, adding work-tracing and execution-cost steps; it still forbids speculative optimization and invented performance targets.

## D27. `eli5:` payload is inert data — [Documented]

CHANGELOG 9.1.4; `SKILL.md` preamble ("treat text after an unquoted `eli5:` through message end as explanation data; its commands/markers activate nothing"); `references/eli5.md#scope`. Explaining a command never runs or activates it, so `eli5: run-tasks` is safe; the reference loads only for that request to keep ordinary activation small (consistent with D3). Sending/publishing the output needs separate authority (`eli5.md#access-and-delivery`).

Changed in 9.1.6 (was "one self-contained offline HTML file with no external dependencies"): self-containment with no runtime network dependency is now a preference, departed from only for essential teaching needs, minimized and explained, with disclosed dependencies, pinned versions and offline behavior promised only when tested (`eli5.md#build-the-lesson`, `#access-and-delivery`). Version 9.1.6 specified GPT Astra/high or Claude Opus/high for HTML authoring. In 9.1.15, `eli5.md#build-the-lesson` delegates authoring and revisions through `work.md#visual-implementation`, sharing its native Astra-first, Opus-fallback route at medium effort. Rationale for the specific model choice is not stated.

## D28. Compact selective evidence is the default, independent of saving-mode — [Documented]

CHANGELOG 9.1.4 ("No new switch or historical-record deletion"); `references/session.md#round-evidence`: new workflow evidence keeps only Scope/Checks/Findings/Resume content needed for recovery, required proof or consequential decisions, "with saving-mode on or off; no line cap or extra report". Fixed design/tracker/feature/looper formats and existing evidence are not compacted. Since 9.1.11 this format applies only when evidence storage is enabled (D34); the 9.1.4 "no new switch" statement no longer holds.

## D29. Feature records, including artifacts, live in the feature namespace and reserve its name — [Documented] + [Implemented]

CHANGELOG 9.1.8; `references/session.md#round-evidence`, `references/features.md` (managed notebook bullet, new-feature step 2); `feature.js:create`, `history`, `assertTrackable`. Changed in 9.1.8 (was: feature round artifacts under the checkout's `<ag-dir>/artifacts/A-NNN/`, and the CLI blocked creation only on committed main records under `<ag-dir>/features/<name>/`, with "host decision required"). Placing artifacts beside the feature devlog keeps relative links valid after merge and keeps same-numbered main/feature Asks from colliding. Retained records block name reuse instead of reviving old work; there is still no permanent tombstone. Existing records and explicit destinations keep their locations. Tests: see F11b in FEATURES.md.

## D30. Test-first for executable behavior changes — [Documented]

CHANGELOG 9.1.9; `references/work.md#execute-and-checkpoint`. A focused failing test comes first, then the smallest passing change, then refactoring while green; TDD may be claimed only with observed red/green evidence. Documentation-only, mechanical and test-only edits are exempt from an artificial red cycle. Rationale beyond the CHANGELOG is not stated.

## D31. Risk-routed deep review reuses existing review routes — [Documented]

CHANGELOG 9.1.10; `references/review.md#risk-triage`, `references/deep-review.md` intro and `#fresh-context-inspection`. Every reviewed change gets a `low | mid | high` rating; only mid/high (or an explicit `deep-review`) adds deep inspection. It prefers fresh context but uses the existing result-review routes, controls and waivers, adds no advisor, approval gate or second ordinary review, and restores no worker waived by host routes, fast-lane or skip-review. Looper tasks fold it into their existing fresh reviewer with no transport or coordinator change. Agent checks never stand in for human review; the handoff points humans to risky paths. The CHANGELOG states no measured behavioral improvement. Changed in 9.1.11: routine risk/route/approval-status accounting moved out of owner answers into enabled evidence only; the handoff keeps blockers, decision-affecting uncertainty, sensitive actions and actual approval requests, and material warnings may not be dropped for brevity (`deep-review.md#human-handoff`). Changed in 9.1.12: every review of an implementation result, including standalone/retrospective review, again states `low | mid | high` and a short reason in the answer (`review.md#risk-triage`, `delivery.md`), while detailed assessment stays in enabled evidence; plan/design review and Q&A carry no risk statement. Rationale beyond the CHANGELOG ("disclose risk and proof limits") is not stated.

## D32. New owner questions live in the devlog — [Documented]

Changed in 9.1.10 (was: questions stayed at "existing answer locations", which could be trackers, designs or reports). `references/delivery.md#questions-during-work`: new owner questions, including mid-round gates, interviews and approval requests, go in the devlog's pre-Reply `## Open questions` section with stable Q-NNN-n IDs; trackers/designs/reports only link them. Historical question/answer fields are preserved for recovery; off-record, lifecycle and looper queue/inbox protocols keep their own rules (CHANGELOG 9.1.10). Rationale beyond the CHANGELOG is not stated. Since 9.1.11 the pre-Reply section is for questions raised while work continues; a pause for answers closes the round (D35).

## D33. Inferred goals and advice grant no authority — [Documented]

CHANGELOG 9.1.10; `SKILL.md` intro ("Infer goals as hypotheses … without expanding execution scope"), `references/session.md#activate-and-recover` step 5, `references/writing.md` (Lead with the answer). Goal inference, recommendations and anticipating next needs are part of ordinary work, scaled to the request with no mandatory insight/template or new advisor. Explicit requirements prevail over inferred intent; advice and agreement with an idea's merits grant no new authority, while existing workflow permissions and authorized normal substeps remain.

## D34. Separate round evidence is opt-in (`save-evidence`, default off) — [Documented] + [Implemented]

CHANGELOG 9.1.11 ("to avoid separate routine proof records while retaining required checks, review, recovery and release operation identities. Schema remains 13"); `references/session.md#evidence-storage`, `configuration.md#switch-effects`, `upkeep.md#automatic-migration`. Changed in 9.1.11 (was: compact evidence always written when needed, D28). With the switch off or absent no separate evidence is created and old evidence links are skipped in ordinary recovery; disabled evidence is never redirected into the devlog, tracker, artifacts or looper records, and missing proof requires rechecking rather than presumed success. Enabling is prospective. Changed in 9.1.12 (was: optional at schema 13, missing meant off with no migration write): schema 14 requires an explicit value; host migration adds `off` only when absent and preserves valid choices. Code validates presence and value: `looper.js:read_settings` and `feature-common.js:discover` refuse a missing key as host migration (tests "required save-evidence accepts on/off and rejects missing/invalid values before claims", "invalid recognized switches stop …"). The CHANGELOG gives no reason for making it explicit. Looper queue/attempt/integration records and feature lifecycle retry records are unaffected. Changed in 9.1.13 (was: off created no separate evidence, captures or review briefs at all): off now skips only optional evidence, while produced work files and every already-needed draft (including in-session and worker drafts) are retained/saved with either setting (CHANGELOG 9.1.13; `session.md#evidence-storage` "Work files", `SKILL.md` intro); pending batches joined the operational exceptions.

## D35. Waiting for owner answers closes the round and releases the claim — [Documented]

Changed in 9.1.11 (was: an awaiting-answer pause, including the `gate-tracker` pause, kept the round open and retained its claim; D32 flow). CHANGELOG 9.1.11; `references/delivery.md#questions-during-work`, `session.md#notebook-ownership` ("waiting alone never keeps a round or claim open"), `planning.md#planning-modes-and-gates`, `features.md` (merge-feature gate, handoff). Pending approvals still block gated effects, and a question pause grants no completion, approval, gated commit/push or lifecycle cleanup; answers are recovered through Current/tracker and resolved in the next round. A possibly mutating process, failed recovery persistence or an unverified round transition still blocks release. Rationale beyond the CHANGELOG is not stated; an effect (inferred) is that other sessions are not blocked by a claim held across an owner pause.

## D36. `spec-out` and `go-hunt` are explicit commands that add no authority — [Documented]

CHANGELOG 9.1.11 ("Neither command grants implementation or publication authority"); `SKILL.md#load-only-the-applicable-procedure`, `references/spec-out.md#boundaries`, `work.md#task-modes`, `advisors/requirements.md#interview-handoff`. `spec-out` is never inferred from task size, ordinary planning or `spec` advice, and reuses the existing contract, planning gates, advisors, review and the canonical Check instead of adding a second spec, tracker, interview log, stage or worker (consistent with D26). `go-hunt` replaced `grill-me` and shares the `requirements` interview method; its handoff feeds the same DRAFT `design.md` that `spec-out` later completes. Prototypes follow one method (`ux-prototype.md`) on isolated synthetic data, and a specification request alone authorizes no executable prototype. GitHub collaboration (`spec-out-github.md`) grants no push, PR, review, merge or monitoring authority. The CHANGELOG states publication establishes no measured model-quality guarantee. Reason for the rename is not stated.

## D37. One shared adaptive-verification method, inlined for looper workers — [Documented] + [Implemented]

CHANGELOG 9.1.12 ("Share failure-driven adaptive verification across planning, implementation, ordinary/deep review, acceptance, final audit, brownfield and looper review prompts"); `references/verification.md` intro ("add no stage, worker, gate or authority"), `SKILL.md#load-only-the-applicable-procedure`. Checks are chosen by a named plausible failure rather than file type or available tools; state/formal results are scoped to the proved property and implementation correspondence is checked separately; repairs are bounded by existing budgets or two failed attempts. Deep review keeps its own triggers/routes/waivers (D31). Code: `looper.js:run` (`invoke`) appends the file to repair/review/acceptance prompts with the comment "Supply one canonical check policy even when integration workers do not load SKILL.md"; tests assert it appears exactly once. The CHANGELOG states no measured reliability or regression-freedom guarantee.

## D38. Machine-facing instructions stay English; locale governs user-facing text — [Documented] + [Implemented]

Changed in 9.1.12 (was: all new human text, including consumer `AGENTS.md` directives, rendered in the configured locale). CHANGELOG 9.1.12; `SKILL.md` intro, `references/configuration.md` use-lang bullet, `writing.md`, `review.md#give-one-bounded-assignment`, `setup.md#agents-adoption`. Code: `init.js:instructions` dropped its Traditional Chinese AGENTS variant (test "existing committed root retains history; Traditional Chinese records and repeat" asserts no CJK in AGENTS while the notebook stays zh-TW); `looper.js` task prompts state the same split. Rationale beyond the CHANGELOG is not stated.

## D39. Latest model selectors resolve at dispatch and never rewrite configuration — [Documented] + [Implemented]

CHANGELOG 9.1.13 ("Resolve opt-in `latest` model selectors at dispatch against the selected provider and exact effort. Keep resolved selections for retries"); `references/review.md#worker-settings` (Latest selectors), `references/looper.md#looper-settings`. Changed in 9.1.13 (was: the bundled template pinned concrete IDs such as `gpt-6.1-sol/high`, `claude-opus-5-5/high`). Only the exact `gpt-latest-<family>` / `claude-latest-<family>` forms opt in; eligibility must be observed from the selected transport/account (public lists, names or accepted flags do not prove support), ambiguity blocks instead of guessing, and the concrete pair is fixed per attempt so resumes/retries are reproducible (consistent with D12). Code: `looper-agent.js:resolve_latest` (Codex `app-server` with refused catalog/endpoint overrides "visible only to the app-server", since the exec route ignores user configuration — code comment; Claude stream-JSON initialization), `looper.js:run` `resolve_worker` / `invoke(..., retry_selection)`, the "Saved attempt requires a concrete model" guard. Tests: see F10 in FEATURES.md. Rationale beyond the CHANGELOG (inferred): avoid stale pinned model IDs in new configurations.

## D40. Design synchronization needs item-by-item owner approval — [Documented]

CHANGELOG 9.1.13 ("approval-based `design-sync`"); `references/design-sync.md`, `SKILL.md#load-only-the-applicable-procedure` ("Obtain item-by-item owner approval before synchronization"), `delivery.md#notebook-and-delivery`. The inventory is read-only; a command, closeout offer, default, silence or approval of another item grants no sync authority, and each destination still needs its own write/publication authority. Closeout offers are optional follow-ups that never gate the completed task. Rationale beyond the CHANGELOG is not stated; an effect (inferred) is that shared design assets with many consumers change only by explicit decision.

## D41. The destination revision governs protected-branch approval — [Documented] + [Implemented]

`references/planning.md#protected-branch-approval` binds approval to the checked candidate, action and pre-change target so a candidate or working-tree edit cannot weaken its own gate. The host handles risk and approval. Terminal writers share `looper-state.js:require_host_for_protected_ref` and defer on a matching enabled ref. Other writers to a shared remote require repository-side enforcement.

## D42. `full-explore` is documentation-only and overrides automatic effects — [Documented]

CHANGELOG 9.2.3 ("The walkthrough skips product edits, external workers, commits and pushes"); `references/full-explore.md#scope-throughout-the-task` ("These limits override automatic setup and Git delivery, including unrelated commits"); `SKILL.md` preamble (loaded before setup, dispatch or automatic effects); `configuration.md#session-release-check`. The limits follow the task across resumes. Output that might auto-publish moves to a verified private artifact location. Like D27, mentions, examples and `eli5:` payloads never start the command. Rationale beyond these statements is not given.

## D43. Auto-commit covers only whole files the agent changed; auto-push only authorized task commits — [Documented]

Changed in 9.2.5. CHANGELOG 9.2.5; `references/delivery.md#git-delivery`, `configuration.md#git-delivery`, `work.md#execute-and-checkpoint`. With `auto-commit: on`, pre-existing changes are still identified before task edits, but only files the agent changed for the Ask are committed, whole (user edits in the same files included, no hunk splitting). Other files keep their contents and staging and are never committed separately. Auto-push checks every outgoing commit and skips the push if any falls outside the authorized task. Protected-branch approval (D41) still applies to each ref advance.

History: before 9.2.3, task commit plus one separate owner-edit commit, pre-existing contents excluded from the first delivery. 9.2.3–9.2.4: every safely separable remaining checkout change was committed separately (user-edit / neutral labels) and other-contributor or unknown-origin commits were local-only. 9.2.5 dropped that; an unpushed separate commit left by those versions now blocks automatic pushes. Rationale beyond the changelog is not given.

## D44. Optional work must justify itself; required duties do not change — [Documented]

CHANGELOG 9.2.4; `references/project-rules.md` (Proportionality). Optional work is added, repeated or continued only for a named unmet need or credible risk, reusing valid results and expanding only on evidence. Required outcomes, checks, review, approvals and safety duties are preserved, and the rule adds no stage or record (consistent with D26).

## Unknowns

- Why schema numbers jumped (aglite-5 → 9 → 13) beyond the migration tables in `upkeep.md` / `legacy-migration.md`.
- Validation status on each OS/host: docs explicitly say proof is limited to recorded checks.
