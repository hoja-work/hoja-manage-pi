# Changelog

## 0.5.4

HOJA-1038: a filed task and its completion comment carry a brief the app lays out (a `kind: "component"` artifact with
JSON content, not an HTML page), as Trebol does since `a2a445ea` (cloverinternational/trebol#489, which replaced the
HTML page from #488). A rewritten task description carries the brief too. Hoja refuses the artifact on some servers, so
the client retries once without it.

- `extensions/hoja-mode/lifecycle.ts`, `extensions/hoja-mode/publish.ts`: replaced verbatim with Trebol `800f7ef`
  (both were identical to `fbb4c58` before, and #489 does not touch them). Description rewrites re-send the brief;
  read-backs and comment digests strip the server's artifact line first; the completion comment carries the evidence brief.
- `.pi/lib/claw/hoja.ts`: Trebol's `a2a445ea` diff against `800f7ef` applied on top of the local copy (`git apply`).
  `buildTaskArtifact`, `buildCompletionArtifact` (a brief from `fitBriefContent`, at most 24,000 bytes), `stripArtifactLine`,
  `HojaArtifactRefusal` and the one-time retry without the artifact. Local edits kept: no `configured` getter, and
  identifier lookups do not return `teamId`.
- `.pi/test/tools/hoja-publish.test.ts`: Trebol's `a2a445ea` test diff against `800f7ef` applied on top of the local copy.
  Its identifier lookup test keeps the local no-`teamId` expectation.
- `.pi/test/tools/hoja-mode.test.ts` and other hoja suites: unchanged.

## 0.5.3

ADR-007 P8: Hoja production renamed the last `issueId` spellings to `taskId` and keeps the old ones only as
temporary, logged compatibility aliases (`p8 compat alias used`). This package sent two of them.

- `.pi/lib/claw/hoja.ts`: `comment()` sends `CommentCreateInput.taskId` (synced with Trebol `1bc0064`,
  cloverinternational/trebol#487). `extensions/hoja-mode` is unchanged upstream since `fbb4c58`.
- `hoja_artifact_upload`: the REST `POST /api/uploads/<id>/complete` body is `{taskId, title}` (was `issueId`).
  The tool's own `issue` parameter is unchanged.
- Tests assert both wire names. Verified with gqlcheck and a live prod comment + upload run with no alias use logged.

## 0.5.2

ADR-007: Hoja production (2026-12-01) deleted the Linear-compatible `issue*` GraphQL surface with no aliases, so every
Hoja read and write from this package failed: `hoja_list`/`hoja_get`, filing, and `hoja_decision_ask`.

- Synced `extensions/hoja-mode` and `.pi/lib/claw/hoja.ts` with Trebol `fbb4c58` (cloverinternational/trebol#486):
  `tasks(filter: TaskFilter)`, `task(id:)`, `taskCreate(TaskCreateInput)` reading payload `.task`,
  `taskUpdate(TaskUpdateInput)`; `buildIssueFilter` is now `buildTaskFilter`. `CommentCreateInput.issueId` is still
  the live spelling and is unchanged. Upstream's `configured` getter and `teamId` on identifier lookups are not part of
  that change and stay out.
- `hoja_decision_ask`: `TaskDecisionCreateInput` takes `taskId`, not `issueId`. Test asserts the spelling.
- `hoja_artifact_upload` is unchanged: the REST complete body still takes `issueId`.
- Verified against the live schema (gqlcheck: 12 valid, 0 invalid) and a live list/get/create/child/update/comment/
  Done/upload/decision/cancel/delete run on prod.

## 0.5.1

HOJA-889: a Builder run on Fireworks DeepSeek (`accounts/fireworks/models/deepseek-v4p1-flash-1017`, HOJA-870) got
`TaskManage: operations is required` nine times in a row, and the task gate then blocked every acting tool, so the
run could only stop and report. pi serves that model over Anthropic Messages. pi-ai's adapter (1.1.0, still in 1.6.1)
seeds a tool call's arguments from `content_block_start.input` but replaces them at `content_block_stop` with
`parseToolCallArguments(<input_json_delta text>)`. When the provider sends the input only in the start event, that
text is empty, so the call reaches the tool as `{}` and pi records no error.

- `extensions/tool-input-recovery` (new, wired in `src/extension/index.ts`): watches `provider_stream_event` for
  Anthropic Messages streams and, on `message_end`, restores a tool call's start-event input. It acts only when the
  finished arguments are exactly `{}`, pi recorded no `argumentsError`, no `input_json_delta` arrived, and the start
  input is a non-empty object. Each restore writes a `hoja-tool-input-recovered` session entry.
- Task gate: two TaskManage failures in a row with empty arguments suspend `[TASK ENFORCEMENT - BLOCKED]`. The gate
  sends a `[TASK ENFORCEMENT - SUSPENDED]` nudge instead of a block, and it re-arms as soon as a TaskManage call
  arrives with arguments.
- TaskManage on `{}` now says the arguments were lost before the tool, not that the call had the wrong shape.
- `packages/tools/taskmanage/test/lost-arguments.test.ts`: recovery, the cases it must leave alone, and the gate's
  suspend and re-arm.

## 0.5.0

HOJA-841: pi can upload artifacts, and a decision can no longer point a person at a file on the runner box. A pi run
on HOJA-837 asked a decision whose context said "open app/artifacts/hojatar-options/index.html": pi had no way to
upload, and its 15 options were cut to 10 by the tool schema.

- `extensions/hoja-artifacts` (new, wired in `src/extension/index.ts`): `hoja_artifact_upload {paths, issue?, titles?, ttlDays?}`,
  ported from hoja-claude-plugin `src/artifacts.ts`: `POST /api/uploads/direct` → PUT the bytes to storage (Hoja
  token only when `put.auth`) → complete with `{issueId, title}`. Returns `url`/`absoluteUrl`/`markdown` per file plus
  per-file `errors`. Same credentials as `hoja_decision_ask` (`HOJA_API_URL`, `HOJA_TOKEN`); relative paths resolve
  against the session cwd. SVG/HTML/JS are refused locally with "render to PNG".
- `hoja_decision_ask`: uploads existing local image/video/PDF files named in question/context/options and swaps in
  the URL; refuses a call that still names a local `.svg`/`.html`, `file://`, `localhost` or absolute
  `/root`/`/tmp`/`/home` artifact path, with the fix. `options.maxItems` 10 → 20 (the server's `MAX_OPTIONS`).
- `.pi/test/tools/hoja-artifacts.test.ts`: upload flow, `put.auth`, the tool, rewrite, refusal, 20 options.

## 0.4.2

- TaskManage shape errors name the call that works (HOJA-822). An unknown top-level field (a
  model guessing `tasks: [...]` or `questions` at the top level) and a missing `operations` now
  answer with `{"operations":[{"key":"t1","op":"create","subject":...}]}`; the task gate's block
  message shows the same call. A delegated run on DeepSeek had retried `tasks` 60 times against a
  bare "unknown top-level field" error and never reached its work.

## 0.4.1

HOJA-817: the skill budget gate no longer blocks every tool when this extension runs on its own. It refills only through `Skill`, which the autogenskills manager registers, and `src/extension/index.ts` does not load that manager, so a Hoja runner's pi (`-e src/extension/index.ts` in its own profile) was blocked after five calls with no way out. The gate now applies only while that manager is loaded (`skillBudgetActive` on `createSwarmBuiltinPipeline`; the runtime passes "the autogenskills budget source exists"). Inside Trebol nothing changes. Test: `.pi/test/runtime/skill-budget-gate.test.ts`.

## 0.4.0

HOJA-802: Pi reports its run state over OSC 7501 (Program Status Protocol rev 0.4) with only this extension loaded, so a Hoja runner can drive `pi -ne -e src/extension/index.ts`.

- `extensions/program-status` (new, wired in `src/extension/index.ts`): ported from Trebol's `extensions/swarm-program-status` (`bb517af`). `session_start` → `idle`, `before_agent_start`/`turn_start` → `working`, `ask_user_question` and extension UI prompts → `blocked` (`kind=question`, `permission` for confirms), `agent_settled` → `done` or `error`, `session_shutdown` → `clear`. Unlike Trebol, `done` waits for `agent_settled`, because hoja-decision can still continue the run from `agent_before_settle`. Sequences carry `app=pi` and go to stderr.
- Gate: `PI_PROGRAM_STATUS=1|0` (what the runner sets), then Trebol's `TREBOL_PROGRAM_STATUS=1|0`, then Trebol's default (stderr is a TTY and `TERM` is not `dumb`).
- One reporter at a time: silent when the host Pi reports natively (TUI mode and the host's pi-tui `ProcessTerminal` has `setProgramStatus`, as in pi 1.1.0 / pi-tui 1.5), silent while Trebol is loaded and on (its own extension reports), and registered once per Pi instance across module copies.
- `.pi/lib/runtime/program-status.ts` and `.pi/test/runtime/program-status.test.ts`: Trebol's OSC 7501 emitter and its suite at `bb517af`, unchanged.
- `.pi/test/ui/program-status.test.ts`: lifecycle, continuation, blocked/resume, error, gate, dedupe and native-deferral cases, asserted through a port of the runner's `Osc7501Parser`.

## 0.3.0

HOJA-799-A-8: Pi waits for a decision answer and continues the same session.

- `extensions/hoja-decision` (new): `hoja_decision_ask` creates a Hoja decision bound to this Pi session (binding from `ctx.sessionManager` and the process, never from the model). The answer is delivered once: as the tool result (`wait_seconds`), at `agent_before_settle` (hold ≤120 s, then a user-role custom message), or, when idle in an interactive session, as a `sendUserMessage` follow-up. `take` is gated locally and by the server's CAS; `delivered` follows the hand-over and `ack` follows the nonce reaching the session's entries. Open decisions are journaled and re-armed on `pi --session` after a crash.
- `.pi/test/tools/hoja-decision.test.ts`: the three stages, double answers, restart and nonce recovery against an in-memory server with the delivery contract.

## 0.2.0

Synced with Trebol `79861a3` (HOJA-757): agents register work without being reminded.

- `.pi/lib/runtime/work-registration.ts` (new, wired in `swarm-builtin-hooks-runtime.ts`): every user-authored prompt gets one line telling the agent how to register it (create a task, activate an open one, or root vs child when a new request arrives mid-task). At `agent_before_settle`, once per turn, a turn whose acting work left the focused task unreconciled, or did work with no task, is continued with a reminder. It never blocks a tool.
- Hoja publication: a child of a task this chat filed is filed as a sub-issue of its parent's issue by default; `hoja:"local"` opts a step out. Before, children stayed local unless promoted, and no agent ever promoted one.
- `HOJA_RULE` and the TaskManage prompt guidance are a four-step registration protocol: a task for every request that changes things, one child per deliverable, a new task for a new request, and reconcile before ending a reply.

## 0.1.1

Synced `extensions/hoja-mode` and `.pi/lib/claw/hoja.ts` with Trebol `4f7490e` (cloverinternational/trebol#479, HOJA-740).

- Published issues are plain Markdown: the task's text plus an `## Acceptance criteria` checklist. The completion comment is a `**Done.**` report with numbered answers and evidence. No `hoja-task` / `hoja-answer` / `hoja-managed` text, "Tracked by" line, status line or question ids.
- Ownership, lost-create reconciliation and comment dedupe are proved from the journal, a title/body fingerprint and the comment body. Issues in the old format are cleaned on their next sync.
- Priority is sent with `issueCreate`.
- Added Trebol's six hoja-mode suites under `.pi/test/tools` (142 tests), so later syncs are verified here.

## 0.1.0

Initial extraction from Trebol `e09781a`.

- Preserved history for TaskManage core, its 13 test suites, the Pi wrapper, the task browser, the Hoja filing layer and their `.pi/lib` dependencies.
- Added `src/extension/index.ts` composing TaskManage + task browser + Hoja filing as one Pi extension.
- Added build/test configuration: `tsc` over `packages/**/src`, `vitest` over all suites.
