# Changelog

[中文](CHANGELOG.zh-CN.md) · English

All notable changes to this repository are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Scope note.** The repository was reshaped twice in October 2026: `87ddab9` replaced the
> dsh-os tree with a standalone Vite application, and `0.2.0` replaced that with the current
> DSH plugin bundle layout. Entries from `0.1.9` downwards describe **dsh-os**, a cross-platform
> atomic OS-interaction surface, which is no longer on the branch tip but remains reachable in
> git history and tagged `v0.1.5` — `v0.1.9`; see
> [Repository history](README.md#repository-history-and-license). `Auto-commit: typecheck-passing snapshot`
> commits are internal checkpoints, not releases.

## [0.31.5] - 2026-11-29

### Fixed

- **A dialog that is on screen is no longer closed after four seconds.** 0.31.4
  armed a single handoff timer when the request was captured, so every dialog —
  including the one a user was reading — was taken away after four seconds and
  the turn fell back to DSH's native prompt. The gate now records the last poll
  per session: while the mounted seat keeps asking for pending dialogs, the
  timer re-arms and the dialog stays. Only a full four seconds without any poll
  (no renderer, closed tab, hidden window) hands the request to DSH.
- A new regression test polls the pending route past the handoff window and
  asserts the dialog survives until it is answered.

### Verified

- `npm run typecheck` clean.
- `npm test`: **236/236** pass.

## [0.31.4] - 2026-11-29

### Fixed

- **The takeover dialogs are back, and they can no longer strand a turn.** 0.31.3
  removed the approval and question interception to stop the polling; that also
  removed the plugin's own dialogs. Both are restored here, with the actual defect
  fixed instead: a captured request that no client renders within four seconds is
  handed back to DSH's native dialog, so a missing or late renderer can no longer
  leave DSH waiting while the turn looks frozen. The queued entry is removed
  before the handoff, so a late client poll cannot answer a request twice.
- **A session switch no longer polls on mount.** The dialog seat waited 800 ms
  and the notification seat fired immediately; both now schedule their first
  request instead of running one during the switch, and the intervals move from
  800/1200 ms to 1200/2500 ms. The visibility listener still resumes immediately
  when a window wakes, so a background tab costs nothing.

### Verified

- `npm run typecheck` clean.
- `npm test`: **235/235** pass, including the restored dialog-gate suite.

## [0.31.3] - 2026-11-29

### Changed

- **The plugin no longer intercepts approval or question dialogs.**
  `dialogs.attach` is gone from activation and from the per-agent hook, so DSH
  renders its own approval and question dialogs again. The intercept existed to
  restyle those callbacks, but it captured the request into a host queue that
  only the plugin's own modal could answer.
- **The conversation dock no longer hosts a polling seat.** The
  `conversation.input.dock` notifications seat (`NotificationHost` +
  `DialogHost`) is removed; the dock now carries the AMP status panel alone.
  That seat re-mounted on every session switch and immediately polled
  `/takeover/pending`, which is the switch latency this release removes.

### Fixed

- **A captured question can no longer strand a turn.** With no renderer mounted
  the queue kept the request open while DSH waited on it, so a turn could look
  frozen; when the renderer did mount late, the dialog sometimes never appeared.
  Both paths disappear with the interception.

### Removed

- **The dialog-interception test suite.** `test/dialogGate.test.mjs` asserted the
  prepended waterfalls, the polled queue and the timed wait claim; eleven of its
  cases described behaviour this release deletes. The `/dialogs/*` routes stay
  registered for compatibility, but nothing attaches the gate, so they report an
  empty queue.

### Verified

- `npm run typecheck` clean.
- `npm test`: **222/222** pass.

## [0.31.2] - 2026-11-18

### Changed

- **Every session-list string now comes from the locale table.** The AMP panel's
  record list (`sessionList.ts`) carried its own `zh ? … : …` ternaries, so the
  six non-Chinese locales fell back to English whatever the interface language
  was. The source-record caption, the technical-records switch and its
  aria-label, the collapsed-context hint, the pagination buttons and the
  `unavailable` suffix are keys in `ampCopy.ts` now, translated for zh/en/ja/es/
  fr/de/ru/pt.
- **State chips follow the interface locale.** `sessionCopy.ts` keeps the full
  Chinese table and adds localized words for the sixteen states a reader meets
  most often in the other seven locales. The long tail renders the raw
  identifier with underscores removed — English words, never Chinese — instead
  of leaking a Chinese label into a Japanese or Spanish panel.
- **The loading skeleton announces itself in the interface language.**
  `LoadingRows` had a hardcoded English `aria-label="Loading"`; it now defaults
  to the localized `loading` string, so screen-reader output matches the page.

### Verified

- `npm run typecheck` clean.
- `npm test`: **235/235** pass.

## [0.31.1] - 2026-11-18

### Added

- **The intake plan preview is a Markdown dialog.** After `plan.propose_draft`
  succeeds, the host queues a notification dialog with the drafted plan rendered
  as Markdown (objective heading plus a `- [ ]` task list). DSH's own plan review
  belongs to the DSH client; this preview is the plan surface the plugin owns.
- **Notification bodies render Markdown.** Every notification surface (snackbar,
  alert, dialog, popover) now renders its body through the same safe Markdown
  component as the question dialogs, instead of plain text.

### Verified

- `npm run typecheck` clean.
- `npm test`: **235/235** pass.

## [0.31.0] - 2026-11-18

### Changed

- **The value model moved off the polled route.** `GET /amp/context` is back to
  cheap counters: it no longer scans the gateway journal, reads or writes
  `benefit-history.json`, prices the selected model or computes the benefit read
  model. That aggregate is served by the new `GET /amp/benefits`, which the panel
  requests once per surface lifetime (deferred past the conversation's first
  paint, never polled) and again only when the details dialog refreshes.
- **The value read model is served through AMP's LRU.** `benefitCache.ts` keys
  the aggregation on every counter it reads (compilations, journal length,
  prompt-cache usage, model selection) and stores the result in AMP's
  `createEntityCache` with a 30 s TTL. The strip prefetch and a later dialog
  open therefore share one computation, while a changed counter still forces a
  fresh read instead of a stale number.
- **Opening a conversation no longer runs the aggregate snapshot.** The composer
  strip polls the small `/amp/status` payload only; modules, journal, sync and
  context load for a surface the user opened (details dialog or settings page).
- **intake now drafts the plan itself.** The tool accepts an optional compact
  `tasks` list (2–6 short titles). When the user picks a proposal, the host
  creates the AMP plan draft with `plan.propose_draft` and mirrors it to the
  harness plan/todos, so no second model step is needed. The popup stays
  blocking; when it cannot be shown, is cancelled or hits its 180 s bound, the
  result now asks the model to ask in plain text instead of failing the turn.
- **Recovery is opt-in.** Activation no longer replays session logs (a pass can
  feed tens of thousands of events through the trackers synchronously). The new
  `POST /amp/recover` route runs one explicit pass and reports its counters;
  `/amp/context` keeps reporting zeroed recovery counters until then.
- **Notification and dialog polling pause while the window is hidden** and
  resume on `visibilitychange`, instead of polling in the background.
- The settings page requests the journal list again (`withLists`), so its
  Journal tab is populated.

### Fixed

- **Conversation loads no longer queue behind AMP aggregation.** The mount-time
  `Promise.all` of five routes (status, modules, journal, sync and the
  220–270 ms `/amp/context` aggregate) ran on the single-threaded host every time
  a conversation was opened or switched, which delayed history loading and left
  the panel reporting an offline host.
- **VCS ignore rules reject cross-drive store paths.** On Windows,
  `path.relative()` returns an absolute path across drives; the host appended
  machine-local `C:/.../Temp/...` paths to the repository's `.gitignore` when a
  test or workspace used a store on another drive.

### Verified

- `npm run typecheck` clean.
- `npm test`: **231/231** pass.

## [0.30.2] - 2026-11-13

### Fixed

- **Opening a conversation no longer waits for the full AMP snapshot.** The
  composer strip used to request status, modules, journal, sync and the heavy
  `/amp/context` aggregate in one `Promise.all` on every mount. It now paints
  from the small status payload first, then loads the aggregate after the first
  frame; journal and list data load only while the detail dialog is open. Status
  polling stays at the configured interval, while the aggregate refreshes at a
  much lower cadence.
- **Activation-time recovery no longer replays closed history.** `recoverContext`
  used to feed every historical event of every session through the trackers
  (53,459 events across 12 sessions in the live profile). It is now scheduled
  after activation and uses `openTurnsOnly`: a session ending in `turn/end`
  advances its cursor without a replay, and an open session is scanned backwards
  only until its latest `turn/start` and user prompt. Live events keep the
  trackers complete afterwards.
- **`/amp/context` is coalesced for two seconds.** A mount and the poll can ask
  for the same aggregate several times in one second; the route now shares one
  snapshot instead of re-reading benefit history and recomputing the read model
  for every request.

### Verified

- `npm run typecheck` clean.
- `npm test`: **227/227** pass.

## [0.30.1] - 2026-11-12

### Added

- **Markdown in question and approval dialogs.** Question titles, details,
  option labels/descriptions and approval reasons now render safe Markdown:
  headings, paragraphs, bullet/ordered/task lists, fenced code, inline code,
  blockquotes, tables, links, bold/italic/strikethrough and horizontal rules.
  Raw HTML is escaped, `javascript:` links are dropped, and links open with
  `rel="noreferrer noopener"`. The parser and renderer live in
  `src/client/markdownCore.ts` and `src/client/markdown.ts`; no HTML is injected.

### Fixed

- **Takeover switches are now enforced, not advisory.** With file-read takeover
  on, native `read` is denied and the model is directed to AMP `workspace.list`
  → `workspace.outline` → `workspace.read`. With search takeover on, native
  `glob`/`grep` are denied and directed to `discover action="search"`. Native
  write/replace remains denied under file-write takeover. The guard resolves the
  live workspace preference on every execution, and the three switches remain
  independent. Guards are installed on every live agent scope and on each new
  `agent/created`, so long-running sibling sessions in other projects are
  covered as soon as the plugin reloads, not only the session that reloaded it.
- **The intake call is compact, so the stream no longer truncates.** The nested
  `questions`/`expansion`/proposal-object schema made one intake call ~2.7 KB.
  With the model's reasoning already consuming the output budget, the stream
  stopped mid-object: `finish.reason = { kind: "error", failure: { code:
  "MALFORMED_RESPONSE", message: "DeepSeek Messages stream: tool input is
  invalid JSON" } }`. The tool now accepts one flat `question` + `options` +
  `summary` + 2-3 string `proposals`, and the host appends the decision
  question. Legacy nested input still normalizes for existing sessions.
- **Host-visible strings follow the interface locale.** Intake-generated labels,
  takeover denial messages and the localized prompt expansion labels now come
  from `src/host/toolCopy.ts` (zh/en/ja/es/fr/de/ru/pt). `AmpHost.locale` is
  updated by the same `onLocale` route that rebuilds the localized catalog, so
  the popup, guard and catalog cannot disagree.

- **Discovery queries are quoted, not bare regexes.** Session logs showed the
  other malformed calls were `attention_manifest_protocol_discover` with
  `"query": foo|bar` (no quotes), so the JSON parser failed even though the
  object was balanced. `query` is now a string schema with a separate
  `queries` array, and the description shows the quoted `"foo|bar"` form.
- **The blocking intake popup has a 180-second ceiling.** The native question
  prompt is the only plugin wait with no bound; if its window is hidden or the
  notification route is stale, a turn can look hung indefinitely. The tool now
  aborts the wait with `question_timeout` and leaves the AMP questions asked,
  so a later turn can still inspect or answer them.

### Verified

- `npm run typecheck` clean.
- `npm test`: **227/227** pass, including six Markdown parser tests, the
  read/search takeover guard test, the all-agent guard installation test, the
  three-question intake regression, the compact-payload regression and the
  injected-locale label test.

## [0.30.0] - 2026-11-12

### Added

- **Post-input intake flow.** The system prompt now tells the agent to run one
  intake pass after each substantive user message: expand the request into a
  goal, assumptions, unknowns and 2–3 approaches; ask 1–2 concrete questions
  through the native popup; then propose the plan.
- **`deepseek_coordination_intake`.** One tool call creates durable AMP
  `question` entities (`clarification` / `decision`), opens the DSH native
  question popup with options and free text, maps selected labels/custom text
  back with `answerQuestion`, and returns the answers plus the chosen approach.
  Proposals add an automatic decision question; `recommended` approaches are
  listed first. Popup cancellation leaves the questions `asked` and is reported
  as `question_cancelled`, never as an invented answer.
- **Expansion input.** `expansion.goal`, `summary`, `assumptions`, `unknowns`
  and `approaches` are normalized, bounded and shown in the decision question;
  large requests can use the AMP `elaboration` surface first.
- Seven pure unit tests for normalization, option ids, proposal ordering,
  answer mapping and invalid shapes (`test/intake.test.mjs`).

### Verified

- `npm run typecheck` clean.
- `npm test`: **216/216** pass.
- Live DSH reload reports `version: 0.30.0`; the new tool is registered and the
  intake prompt section is active.

## [0.29.0] - 2026-11-12

### Added

- Value quantification on the AMP surface. `/amp/context` now publishes a `benefits`
  read model: a 0-100 guardrail quality index (shown as a percentage), net benefit
  (gross saved spend minus injected attention cost), conservative token savings from
  spill/retention/prune, and model-aware cost estimates.
- Pricing follows the host-selected provider/model instead of a hardcoded V4-Pro rate:
  DeepSeek Flash and V4-Pro each have peak/off-peak tariffs, and the effective input
  price blends cache-hit and cache-miss rates by the observed prompt-cache hit rate
  from DSH assistant usage. Models without a published text-token tariff are shown
  as unpriced rather than borrowing another model's rate.
- Static model registry: 41 DSH provider routes and 1,722 unique chat models
  (1,614 from the installed `pi-ai` 1.3.0 catalog plus OpenRouter's 2026-11-12
  catalog, deduped), with 1,585 per-token-priced entries. A generated registry
  module keeps rates in USD per million tokens, supports tiered rates and
  cache-read discounts, and falls back from exact provider/model to a unique
  model id. `GET /amp/models` exposes the same data read-only; `/amp/context`
  reports the registry size in `benefits.registry`.
- The value ledger now separates three different channels instead of one
  "prune" number: **attention prune** (AMP's verified `ContextPruner`, counted
  as a net saving), **context prune** (DSH `compaction/prune` tool-result
  head/tail replacement, shown with record count and original tokens) and
  **context compaction** (`compaction/summary` history summarization, shown
  with count and original tokens). The latter two are display-only because
  their replacement text remains in context; the "Method and assumptions"
  panel states that explicitly.
- Error and execution read models on `benefits`: `errors` reports AMP gateway calls,
  failures, error rate, error-free rate, median/p95 duration and a 0-100 duration score
  against a 250 ms p95 target; `effectiveness` combines quality, duration, ROI and an
  error-free gate into one percentage. The formula is
  `(0.45 × quality + 0.25 × duration + 0.30 × ROI) × error-free`; errors are a
  multiplicative gate, so quality does not double-count them.
- Quality is confidence-shrunk: fewer than four compiles blend toward the neutral 50
  anchor, so one successful run cannot claim 100. No journal sample uses a neutral 50
  duration and a 100% error-free prior instead of hiding the panel.
- The composer strip shows 节约 Token, 节约花费, cache-hit rate, 输出质量% and 综合效益%
  chips; the detail dialog adds five KPI tiles (quality, net benefit, saved tokens,
  saved cost, effectiveness), a saved/injected bar, a per-channel ledger with error
  rate and p95 duration rows, and a "Method and assumptions" disclosure.
- Benefit counters are durable: `/amp/context` merges the live counters with a
  `benefit-history.json` high-water ledger found in the AMP storage directories.
  A DSH restart or plugin reload no longer empties the value panel; the union is
  per-field maximum, so two storage roots cannot overwrite each other.
- Host counters: `tokensInjected`, `spill.bytes` and
  `retention.omittedBytes/omittedItems/omittedUnknown`. Compile-cache reuse is
  reported separately and never counted as prompt tokens.

### Verified

- `tsc -p tsconfig.json --noEmit`: clean.
- `node --test test/*.test.mjs`: 209/209 (new pricing, registry, cache-hit, unpriced, error-rate, p95, effectiveness and restart-history cases).
- `tsdown`: host and client bundles build.
- Live `/amp/models`: 41 providers, 1,722 unique models, 1,585 priced; `/amp/context` keeps
  `deepseek-official/deepseek-flash` on the CNY peak tariff.

## [0.28.0] - 2026-11-11

### Added

- AMP 0.14.0 support: the `question` module (`get`, `list`, `open`) is registered, persisted through the AMP store and covered by tests.
- AMP surfaces for the module catalog: every agent module is defined and activated as a `capability`, and published as a `manifest` with a tool definition (`ampSurface.ts`).
- AMP runtime integration: execution handles page through `RetrievalHandleStore`, `execution.run` batches record behaviour shadow validations, and the host mailbox is backed by `CooperationCoordinator` (`ampCooperation.ts`).
- Host ports: `AmpModel` (`proposeNextStep` / `ModelPort`) and `AmpRuntime` (`ExecutionCoordinator` + receipt sink) (`ampPorts.ts`).

### Fixed

- `turn.respond` now advances the AMP turn through `TurnService.respond`; `intent.submit_clarification` keeps the clarification text and reports rejected transitions.
- `goal.submit_evidence` writes the AMP evidence ledger only when a receipt id is supplied; `task.report_progress` can drive task transitions and `task.list_ready` filters by the ready state.
- `evidence.cite` validates ids against the ledger, `budget.remaining` reports the per-node tree, and `execution.run` returns structured validation errors.
- `workspace.write` creates files through AMP `mount/planWrite/flush` instead of writing content directly.
- `bindingFor` reports `dsh-amp-0.14.0` instead of the stale `dsh-amp-0.9.1`.

### Verified

- `npm test`: 194/194.

## [0.27.7] - 2026-11-10

### Fixed

- Every place that reports the protocol version (ping, discovery catalog, commands, prompt contract, client panel and copy) now says AMP `0.9.1` instead of the stale `0.9.0` literal.

## [0.27.6] - 2026-11-10 - 2026-11-10

### Changed

- Upgraded to `attention-manifest-protocol@0.9.1`, which keeps CRLF edits clean after `flush()` (the buffer is rebased on the committed LF text) and always releases the replace lease (`unmount({ discardDirty: true })`).
- Consecutive CAS replaces on CRLF files now work: previously the first commit reported `dirty: true`, blocked `unmount`, and the leaked lease made the next replace fail with `fence_rejected`.

## [0.27.5] - 2026-11-10 - 2026-11-10

### Changed

- The dock status strip now uses the stronger border token and the accent colour on hover, so its outline is visible in both light and dark themes.
- The detail dialog lists the agent modules that extend the prompt: module name, summary and verb count, matching the prompt contract exactly.

## [0.27.4] - 2026-11-10 - 2026-11-10

### Fixed

- The description DSH shows for this plugin now reports AMP `0.9.0`, seventeen agent modules and sixty-one verbs instead of the stale `0.8.0` text.
- MUI and Emotion moved from runtime to development dependencies: the client bundle already inlines them, so `pnpm add deepseek-coordination` no longer resolves their dependency tree.

## [0.27.3] - 2026-11-10 - 2026-11-10

### Fixed

- Every store layout now ensures .deepseek-coordination/ is ignored by the enclosing VCS, including a custom storePath inside the repository (previously only default workspace layouts did).
- project.outline no longer walks into the internal .deepseek-coordination directory.

## [0.27.2] - 2026-11-10 - 2026-11-10

### Fixed

- project.outline falls back to ersion: 1 for files that cannot be mounted (binary or oversized), which AMP requires and previously made the verb fail in real workspaces.

## [0.27.1] - 2026-11-10 - 2026-11-10

### Fixed

- Reports AMP as `0.9.0` everywhere (ping route, discovery catalog, command labels, prompt contract and client panel) instead of the stale `0.7.9` literal.
- `project.outline` now supplies a positive `version` for the root and directory nodes that AMP `ProjectOutline` requires, so the verb works on real workspaces.
- Normalized CRLF/LF mixtures in `src/host/routes.ts`, `src/host/amp.ts` and `src/index.ts` that AMP refused to edit.

## [0.27.0] - 2026-11-10 - 2026-11-10

### Changed

- Upgraded to `attention-manifest-protocol@0.9.0`.
- `project.outline` is now served by AMP's `ProjectOutline`: the tree is built from the real AMP file outlines (ids, kinds, ranges and version hashes), supports `path` subtrees and `query` candidates, and is rebuilt when the file set changes.
- Outline targets accept AMP's optional `versionHash`, so editing by node id fails with `version_conflict` when the outline was computed from different text.
- Environment seeding from `0.8.1` is inherited: `startSession` seeds only when the host configured `environment.patch` or `source`, and never overwrites a non-zero environment version.
- The agent surface grows to 61 verbs across 17 modules (29 modules in total).

## [0.26.0] - 2026-11-10

### Changed

- **Breaking:** workspace reads, outlines, writes, diffs and replacements now run through AMP's own `Workspace`, `WorkspaceFile` and `NodeFileStorage` instead of the plugin's parallel implementations.
- Write CAS switches to AMP-native `expectedBaseHash` / `expectedBufferVersion`; `expectedRevision` stays accepted as an alias for `expectedBaseHash`.
- `workspace.outline` returns AMP outline entries (`id`, `name`, `kind`, `line`, `endLine`) and therefore covers JSON and every language AMP parses.
- `workspace.document_outline` now parses Office/binary documents through AMP `documentOutline`; unsupported formats report `supported: false` instead of a blanket stub.
- `workspace.diff` returns AMP's structured `FileDiff` (`base`, `baseHash`, `bufferVersion`, `hunks`, `summary`, `truncated`).
- `attention_manifest_protocol_replace` now mounts through AMP `NodeFileStorage`; the plugin no longer ships its own filesystem port.

### Kept

- `workspace.list` and new-file creation stay host-side: AMP has no directory listing and cannot mount a file that does not exist yet.

## [0.25.0] - 2026-11-10

### Added

- **AMP 0.8.0.** The bundled protocol moves from 0.7.9 to 0.8.0: 29 modules and
  60 agent verbs. Two new agent modules are wired into the plugin:
  `elaboration` (`get_build`, `list_diagnostics`, `explain`, `propose`) and
  `draft` (`get`, `list`, `open`, `write`, `patch`, `diff`, `check`). Both reuse
  AMP's own `createElaborationToolHandlers` / `createDraftToolHandlers`, and the
  port resolves the kernel of the workspace the current call is bound to, so one
  plugin instance still serves several workspaces.
- Intent gains the `elaborating` / `elaborated` states, and AMP persists builds
  and drafts in its own stores, so `elaborationOf` and open drafts survive a
  restart.

### Changed

- Surface counts move to 29 modules, 17 agent modules, 60 verbs and 21 DSH
  tools. The prompt contract, discovery catalog, `/amp/status` and the client
  strip read these counts live instead of hard-coding them.

## [0.24.3] - 2026-11-10

### Changed

- Documented the outline-first discipline shared by both takeovers. With
  **Take over file reads** enabled, a file is outlined before it is read and
  content is then taken by outline-node ranges instead of whole-file dumps.
  With **Take over file writes** enabled, the outline is read before any write,
  the change targets an outline node (`replace` `mode: "outline"`) or a range
  inside one, and the revision from that read guards the write. Short files
  with no outline nodes and binary documents are the documented exceptions; a
  write changes the revision, so the next edit starts from a fresh outline.

## [0.24.2] - 2026-11-10

### Fixed

- Session-scoped takeover preferences now resolve the workspace through the
  session registry (`ctx.sessions`) and the last observed root as well as the
  live agent table. A workspace-level switch enabled in the client settings
  applies to the next tool call instead of silently falling back to the
  machine-wide store, which made `coordination_notification` answer
  `DISABLED` while the settings page showed notifications enabled.
- Route registration no longer swallows a duplicate web-server path. A stale
  owner — a reloaded instance that still holds the previous handler — is
  recorded as `routeFailures` and surfaced in `/amp/status`, so a client route
  that keeps answering with the old version is diagnosable. Disposal now
  releases the remaining routes when one route's disposer throws.

## [0.24.0] - 2026-11-07

### Added

- Workspace-scoped AMP persistence: one kernel store per workspace root at
  `<workspace>/.deepseek-coordination/amp.sqlite`, with `host-state.json` for the
  host-side AMP state (status lines, notes, mailboxes, citations, execution
  handles) and `preferences.json` for takeover switches. A restart restores
  plans, draft tasks and status lines; `storage: 'user'` and an explicit
  `storePath` keep the machine-wide and shared-store layouts available, and
  `/amp/status` reports the active layout under `storage`. A workspace inherits
  the machine-wide preferences on first use, and `scripts/migrateStore.mjs`
  copies a legacy store with `VACUUM INTO` while DSH is stopped.
- Bidirectional DSH ↔ AMP binding: sessions, turns, goals, todo plans/tasks and
  tool actions project into the AMP kernel; `attention_manifest_protocol_harness`
  and `/amp goal|mission|plan|todos|feedback` write harness state through its own
  commands and tools.
- Harness feedback triggers from `turn.report`, `goal.submit_evidence` and the
  bridge's explicit `feedback` operation.
- `/deepseek-coordination/amp/sync` for live projection counters and deferred
  settlements; the AMP status bar is capped at the composer card width.
- AMP attention compilation in the real model request: prompt, goal, todo plan,
  recent tools and workspace are compiled under `contextBudgetTokens` and
  injected as `<amp_attention>`; exclusions are recorded and exposed through
  `/deepseek-coordination/amp/context`.

### Changed

- Upgraded `attention-manifest-protocol` from the 0.6-era coordination layer to
  **0.7.9** and adopted its executable kernel, agent surface and gateway.
- Rebuilt the plugin around AMP: fifteen agent-tier module tools plus the
  standalone `attention_manifest_protocol_replace` tool (50 tools, 49 module
  verbs), the `attention_manifest_protocol_discover` bootstrap, 10 skills, 2
  commands, a system-prompt contract and read-only HTTP routes.
- Added `replace` with string, regex, line, UTF-8 byte and outline targets,
  all-matches and CAS guards (`expectedBufferVersion`, `expectedBaseHash`);
  `discover` accepts a single query, an array of queries, or case-insensitive
  regular expressions.
- Registered the eight host-tier AMP modules through the kernel snapshot,
  receipts, evidence and the gateway journal, and kept the four hidden modules
  internal.
- Replaced the old 400 KB client panel with a compact AMP status strip, a module
  dialog and an all-MUI settings page; adapted the client half to DSH
  0.2.2-rc.1 slots, locale and the lazy-CJS bundle envelope. Settings begin with
  direct takeover switches, and file-write takeover is enforced by a tool guard
  that denies native write/replace/edit calls and redirects to AMP.
- Removed the obsolete `semantic-typescript` freeze guard now that 2.0.1 no
  longer mutates global prototypes.

### Fixed

- A settings-page white screen when an unopened store reports `kernel: null`:
  the snapshot signature now treats `null` as absent.
- Empty AMP surfaces after `0.7.9`: session lists tolerate missing workflow
  arrays/context, `/amp/modules` no longer depends on a live tool lookup, and
  session-root resolution falls back to the last workspace. `/amp/status` and
  `/amp/modules` return diagnostics instead of an empty 400.
- Added a settings render-error boundary and `/amp/client-report` so a future
  render failure is visible and reportable instead of blank.

### Removed

- The coordination SQLite schema and service, graph/text/cognition/emotion
  engines, composer dropdowns, takeover and approval dialogs, bundled skill
  files, and the old `src/protocol` compatibility layer.

### Kept

- The `snackbar` / `alert` / `dialog` / `popover` notification components and the
  `coordination_notification` tool.

## Release map

| Version | Date | Commit | Summary |
|---|---|---|---|
| 0.24.0 | 2026-11-07 | — | AMP 0.7.9, replace tool, MUI settings, guarded takeover |
| 0.23.6 | 2026-11-03 | — | Republish documentation encoding fixes |
| 0.23.5 | 2026-11-03 | — | Repair garbled documentation text |
| 0.23.4 | 2026-11-03 | — | No-timeout takeover dialog and MUI restyle |
| 0.23.3 | 2026-11-03 | — | Localized plugin-list metadata refresh |
| 0.23.2 | 2026-11-03 | — | Chinese README tool and route table sync |
| 0.23.1 | 2026-11-03 | — | Release CI test typecheck fix |
| 0.23.0 | 2026-11-03 | — | Tool-layer and context-architecture optimization |
| 0.22.4 | 2026-10-29 | —| Scoped SQL hydration for graph reads |
| 0.22.3 | 2026-10-29 | —| Graph rows partitioned by workspace |
| 0.22.2 | 2026-10-29 | —| Settings white-screen fix |
| 0.22.1 | 2026-10-29 | —| Session-scoped workspace root, . accepted |
| 0.22.0 | 2026-10-29 | —| Broad tasks decomposed into verifiable plan steps |
| 0.21.0 | 2026-10-29 | —| /amp/story, concrete request/plan/ignored, all-MUI panel |
| 0.20.0 | 2026-10-29 | —| Plain-language panel, no composer dropdowns, 16 px floor |
| 0.19.0 | 2026-10-29 | —| Gated `Goal` + `Plan` artifacts from recorded acceptance |
| 0.18.0 | 2026-10-29 | —| Single AMP panel, floating minimize control, `coordination_profession_lock` |
| 0.17.3 | 2026-10-29 | —| Declared tool schema covers `frozen` and `config.compaction` (live-verified) |
| 0.17.2 | 2026-10-29 | —| Live-boundary fix: lossless-JSON tool output, version in /ping |
| 0.17.0 | 2026-10-29 | —| Takeover windows become AMP attention requests, interrupt records and ask receipts |
| 0.16.0 | 2026-10-29 | — | Comprehension →warrant-validated claims and unknowns (T1 only on a verbatim anchor) |
| 0.15.0 | 2026-10-29 | —| AMP v0.1 protocol layer: manifests, frames, receipts, ledger, checkpoints, `/amp/*` |
| 0.14.10 | 2026-10-18 | `8c9ff34` | Project-level dependencies, imports own file cycles, plain-text transcript, context menus |
| 0.14.9 | 2026-10-18 | `12115b5` | Panel mount crash and portal/inset layout |
| 0.14.8 | 2026-10-18 | `26936c1` | Virtualized panels, routed tabs, outline/preview pages, four graph tools |
| 0.14.7 | 2026-10-18 | `d5f80c6` | Preview keeps the selection and resolves the workspace |
| 0.14.6 | 2026-10-18 | `f4549a7` | WebGL2 relationship canvas, priority render queue |
| 0.14.5 | 2026-10-18 | `3927d61` | Semantic canvas zoom, collapsible tree, auto-fit for dense graphs |
| 0.14.4 | 2026-10-18 | `94aa48a` | Resolve the session workspace for graph indexing |
| 0.14.3 | 2026-10-18 | `088e2f6` | Bottom-anchored panels, reducer navigation, workspace indexing |
| 0.14.2 | 2026-10-18 | `5b5fdf8` | Client bundle no longer requires Node builtins |
| 0.14.1 | 2026-10-18 | `c5f333b` | Panel error containment, lazy panel module, escape hatch |
| 0.14.0 | 2026-10-18 | `429d05e` | Read-only workspace & relationship panels, canvas graphs, preview matrix, agent roster, cache-strategy wiring |
| 0.13.0 | 2026-10-18 | `83d3601` | First-class `interface`/`type`/`enumeration`/`namespace` kinds across TS, Java, Rust and PHP |
| 0.12.0 | 2026-10-18 | `84af8b8` | Domain ecosystems: tex, book, markdown, html, languages, office, package managers; kind filter and directory layer |
| 0.11.0 | 2026-10-18 | `19bfedf` | Durable settings, DSH-owned reasoning, cache proxy and brand profiles, dialog and label fixes |
| 0.10.0 | 2026-10-18 | `8a8d0f7` | Settings catalog, durable file layer, turn pipeline, phase freeze, data structures, installable package |
| 0.9.2 | 2026-10-18 | `73a273d` | One dropdown tooltip at a time |
| 0.9.1 | 2026-10-18 | `31f64da` | Restore working dropdown tooltips |
| 0.9.0 | 2026-10-18 | `ad7d59f` | Shared algorithms, blueprint model, P0 parser, global tooltip host |
| 0.8.0 | 2026-10-18 | `bef97b1` | Auto-compaction, service-level takeover, TokenGovernor, settings rewrite |
| 0.7.0 | 2026-10-17 | `8c196ce` | Five dropdowns wired to the workflow, tooltips, i18n, v24 writing scene |
| 0.6.5 | 2026-10-17 | `81b6296` | low/medium/high selector |
| 0.6.4 | 2026-10-17 | `118d5b7` | Workflow switch |
| 0.6.3 | 2026-10-17 | `6aa9bb9` | Permission labels aligned with the host |
| 0.6.2 | 2026-10-17 | `16a38e7` | 统筹, permission options, popover flicker fix |
| 0.6.1 | 2026-10-17 | `dce5374` | Browser `process` crash fix |
| 0.6.0 | 2026-10-17 | `2a33ef0` | Material UI migration |
| 0.5.0 | 2026-10-17 | `d318be5` | MDUI out, plain React in |
| 0.4.0 | 2026-10-17 | `bf32401` | Angular out, MDUI 2 in |
| 0.3.0 | 2026-10-17 | `c118132` | Angular Elements UI and permission takeover |
| 0.2.0 | 2026-10-17 | `2b977cf` | Repository becomes a DSH plugin bundle |
| 0.1.9 | 2026-10-13 | `3ba4a45` | String target read as wildcard |
| 0.1.8 | 2026-10-13 | `8ee68dd` | Stored permission rules enforce; approval seam |
| 0.1.7 | 2026-10-13 | `0a2c2c0` | Activation faults from 0.1.5/0.1.6 |
| 0.1.6 | 2026-10-13 | `42ff514` | Tool description names the tool |
| 0.1.5 | 2026-10-13 | `b29c0e3` | `workflow_plan` and measured prefix cache |
| 0.1.2 | 2026-10-13 | `e4fade7` | Permission commands without `permission.json` |
| 0.1.0—.1.1 | 2026-10-13 | `c2dae0c` | dsh-os initial publication and README rewrite |


## [0.23.6] — 2026-11-03

### Release

- Republished the documentation encoding fixes as a new patch version because npm does not allow overwriting the published 0.23.5 package.

## [0.23.5] — 2026-11-03

### Fixed

- Restored garbled Chinese navigation labels, quotation marks and inline-code delimiters in the English README and changelog.
- Restored scope-inheritance arrows and the metadata-only separator in the AMP conformance document.
- Scanned project-owned source, tests, locales, skills, scripts, workflow configuration and documentation for replacement characters, private-use corruption, control characters and common mojibake patterns. Bundled third-party parser tables and mathematical font mappings were reviewed separately and left intact.

## [0.23.4] — 2026-11-03

### Fixed

- **Takeover dialogs no longer time out, and closing one never opens DSH's default dialog.** `TakeoverGate` no longer arms `clarifyTimeout` on a pending window; the window stays pending until the operator answers or cancels. Cancel now settles fail-closed — an approval answers `cancelled`, a question answers with no selections — instead of calling `next()`, so the host-default dialog never follows the custom one. Only an aborted request signal or plugin unload delegates. `clarifyTimeout` now bounds automatic compaction only.
- **Notification dialogs never expire.** The per-session TTL skips `dialog` items, and a dialog ignores an explicit `duration`; only transient surfaces (snackbar, alert, popover) auto-close or expire.

### Changed

- **The takeover dialog uses MUI's own primitives.** Typography variants, `Stack` spacing, `Divider`, `Chip`, `Alert`, outlined/contained `Button` roles and theme colours replace the hand-written pixel styles. Option descriptions use the caption role, custom answers use an outlined `TextField`, and the dialog scrolls its paper content, so long multi-question forms stay readable.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test`, `npm run build`, `npm run pack:check` (15 required runtime files present).

## [0.23.3] — 2026-11-03

### Changed

- **The plugin list describes the current surface in both languages.** `locale/en.json` and `locale/zh.json` keep `meta.title` and replace `meta.description` with the shipped capability: durable missions/goals/plans/duties, model-facing file/graph/search tools, the AMP v0.1 layer, searchable settings, notifications, approvals, the takeover dialog and the read-only dock. DSH reads these dictionaries without activating the plugin, falling back to the package `description` for English; a host-locale switch needs a client reload or restart to re-read the cached metadata.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (1,159 tests, 1,158 pass, 1 skipped), `npm run build`, `npm run pack:check` (15 required runtime files present, including `locale/*.json`).

## [0.23.2] — 2026-11-03

### Changed

- **The Chinese README matches the shipped surface again.** Its tool table now lists all 24 tools — selection, profession, planning, collaboration, control, knowledge, workspace, environment, notification, approval, search, index, file and graph tools — with the current contracts (summary view, handle reads, `verbosity`, `mode:"paths"`, truncation envelopes). The route table gained the notification, approval, control, knowledge, `/amp/state-card`, `/amp/scope`, `/amp/insights`, `/context/metrics`, `/graph/preview/pdf` and `/graph/revision` endpoints, and the stale "11 tools / 33 routes" counts were removed.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (1,159 tests, 1,158 pass, 1 skipped), `npm run build`, `npm run pack:check` (15 required runtime files present).

## [0.23.1] — 2026-11-03

### Fixed

- **The release workflow's test type check now passes.** `npm run test:tsc` (which type-checks `test/`, unlike `npm run typecheck`) failed on the new suites: the fake `CompactionPort` is imported from `module.js` with typed parameters, the parse-card union is narrowed before reading `fingerprint`, and the state-card fixtures are explicitly typed. No runtime or API change.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (1,159 tests, 1,158 pass, 1 skipped), `npm run build`, `npm run pack:check` (15 required runtime files present).

## [0.23.0] — 2026-11-03

Released 2026-11-03. The tool-layer and context-architecture program, plus the features merged after the 0.22.4 release (source audited 2026-11-03).

### Added

- **Durable missions, goals, plans and collaboration duties.** `coordination_mission` queues an AMP goal as a session mission and admits one at a time by priority then FIFO; `coordination_goal` runs proposed → committed → active → achieved/abandoned; `coordination_plan` refuses a task until its prerequisites are done and a plan until every task is done; `coordination_collaboration` assigns, accepts, starts, submits, verifies, rejects and cancels owner/assignee duties with evidence and owner review. Projections are served by `GET /amp/planning`, `/amp/missions`, `/amp/goals`, `/amp/plans` and `/amp/collaboration`, and the dock gained the matching navigation.
- **Schema 27 and 28.** Schema 27 stores the durable planning projections; schema 28 stores owner/assignee duties and result handoffs. A mutation commits together with its AMP event, so a stored plan or duty always has the ledger entry that describes it.
- **AMP 0.5.0 scoped control and explicit knowledge marks.** `coordination_control` reads and writes registry metadata (`modules`, `skills`, `knowledge`, `protocols`, `environments`, `concepts`) and the interaction/scenario settings over `global → workspace → session`, with inheritance, deletion tombstones, CAS `expectedVersion`, `dryRun` and `applyTo`. `coordination_knowledge` marks a workspace file as knowledge and can retitle, retag or unmark it. Routes: `GET/POST /control/registry`, `GET/POST /control/settings`, `GET/POST /graph/knowledge`.
- **Model-facing notifications.** `coordination_notification` pops one notification in the Web GUI for the calling session: `snackbar`, `alert`, `dialog` or `popover`, with `success`/`info`/`warning`/`error` severity, an optional title, an auto-close duration, an anchor and up to four dismiss-only actions. Delivery is one-way by design — the tool returns as soon as the item is queued, so a modal nobody closes cannot stall the agent loop. The host keeps a bounded in-memory queue per session (20 items, 5-minute TTL, 4,000-character message cap); `GET /notify/pending` drains it for exactly one polling client and `POST /notify` queues an item without the tool registry.
- **A consent dialog the model can call.** `coordination_approve` asks one explicit approve/reject question in a modal MUI dialog and blocks the tool call until the human answers. The window is session-bound and bounded (four waiting per session, 5 s–10 min timeout), and only an explicit click produces `approved`; a timeout, a withdrawn window, an aborted turn or an unloaded plugin settles as `expired`/`cancelled`, never as consent. Routes: `GET /approve/pending`, `POST /approve/answer`, `POST /approve/cancel`.
- **Internal Elasticsearch search.** `coordination_search` runs one `simple_query_string` query against the operator's Elasticsearch through the `@elastic/elasticsearch` 9 client that arrives with `attention-manifest-protocol`. The endpoint and default index come from `COORDINATION_ES_*` environment variables —never from the model — and the client is imported lazily, so a host without the package still boots. Results are bounded (size ≤ 50, from ≤ 1000, `_source` previewed at 6,000 characters); an unreachable cluster returns `UPSTREAM` and a missing index `NOT_FOUND`.
- **`coordination_environment` is no longer empty.** A fresh database is seeded once with `env.local`: project root, resolved `git`/`node`/`npm`/`pnpm`/`python`/`java`/`pwsh` paths and curated host variables (`path`, `pathext`, `psmodulepath`, `home`, `temp`, `shell`, `lang`, `platform`, `arch`). Only known names are collected and credential-shaped names are refused; `PATH`-like values are clipped. Seeding never overwrites an edited record, and the new `refresh` action re-discovers and merges while keeping hand edits.
- **AMP 0.6.0, with handle-addressed reads.** The runtime dependency moves to `attention-manifest-protocol@^0.6.0`. `coordination_read` now accepts a node `handle` (from `coordination_parse` or `coordination_outline`) as an alternative to `path`; its persisted range goes through AMP's new `outlineAddress` bridge, which removes the UTF-8 BOM prefix from byte offsets and fails closed with INVALID_ARGUMENT on reversed or out-of-bounds ranges. `coordination_describe` falls back to the persisted graph when the bounded registry no longer holds a handle, so an outline handle no longer reports "node not found".
- **An empty relation now explains itself.** `coordination_chain` returns `diagnostic: { code: "no_links", hint }` when nodes are indexed but the requested relation has no edges (for example an index built before relation persistence); the hint names the node count and points at `coordination_index rebuild`. A truncated result and an empty workspace stay silent.
- **Panel navigation and insight routes.** The dock mounts fifteen tabs (`files`, `amp`, `missions`, `goals`, `plans`, `collaboration`, `outline`, `imports`, `exports`, `dependencies`, `project`, `cognition`, `capabilities`, `skills`, `knowledge`); `preview`, `insight-detail`, `agents` and `agent` stay routed pages behind rows. `GET /amp/scope?scope=global|default|workspace` returns a bounded scope snapshot (20 sessions / 50 entries / 20 receipts unless overridden) and `GET /amp/insights?session=` returns the session's cognition log, manifest capabilities, skills and knowledge, reporting every source as available or unavailable.

### Changed

- **The settings page is a searchable workspace instead of an always-expanded catalog.** A sticky command bar searches labels, hints, config keys and group titles; a chip rail lists the visible groups with row counts and follows the scroll position; the six common groups start open while the seven technical groups start collapsed behind an `高级` tag, and a search expands whatever it matches. Rows are two-column, the common `host` chip is gone, kind/default/range metadata moved into the row tooltip, and a row that differs from the schema default shows a dot, its default value and `恢复默认`. Saves stay optimistic and now flash `已保存` on the row plus a bottom-right Snackbar. The read-only 关于 / 参考 / 作者 tail is unchanged.
- **The dock mounts its navigation tabs again.** 0.18.0 merged everything into one AMP panel and left the workspace, cognition and knowledge views reachable only by hash; they are now tabs again, next to the planning and collaboration views.
- **Commands renamed, and bundled skill descriptions are localized.** The four read-only human commands are now `/coordination-missions`, `/coordination-goals`, `/coordination-plans` and `/coordination-duties` (previously `coord-*`). Their descriptions and refusal text are localized and re-register on `POST /locale`. The eight bundled skills no longer concatenate English and Chinese into one description: each carries both sentences, the provider returns the one matching the host language on every lookup, and `POST /locale` invalidates the skill catalog so DSH re-lists the other language. `SKILL.md` frontmatter keeps the English sentence only, because the provider is the surface that localizes.
- **`coordination_file` gains `mode: "paths"`.** The same entries as a flat path list (directories end with `/`), one line per entry, with the same `depth`/`limit` bounds and `truncated` flag; `tree` stays the default. On the screenshot's 56-entry directory this is roughly an 80% token reduction.
- **`coordination_search` is registered on demand.** Only `COORDINATION_ES_URL` (or `COORDINATION_ES_SEARCH=1` for the localhost default) puts it in the catalog; an absent backend no longer costs a tool slot every turn or produces guaranteed failing calls.
- **Output trims: compact parse cards, one describe card, a summary selection view.** `coordination_parse` defaults to `verbosity: "compact"` (identity/kind/name/line range per card, no per-node `reference` copy) and keeps complete NodeCards behind `verbosity: "full"`; the earlier shape turned a 1.3 KB file into a 5.5 KB answer. `coordination_describe` stops repeating the card as a top-level `fields` snapshot and a second `reference` (both remain on the card). `coordination_selection` reads default to `view: "summary"` (six dimensions, lock, preset id/name) and return the full `SelectionState` only with `view: "full"`; a patch still answers with the save envelope.
- **Every tool result reports `tookMs`.** A registry-level decorator measures each call once and adds an optional `tookMs` to the declared output schema, so no tool repeats timing code and older schemas stay valid. Only `coordination_index` used to expose duration; a slow scan and a cached hit now look different to the model.
- **The per-turn AMP block is halved, and the context budget is measurable.** The AMP record block now caps at 4,000 characters (was 8,000), clips strings at 160 characters, keeps at most 6 duties / 3 missions / 3 goals / 2 plans / 3 tasks / 6 knowledge paths, sorts duties by content (rank, then id — the `updated` tie-break no longer churns the block) and registers at `order: 900`, so the per-turn block follows the stable guidance instead of preceding it. `GET /context/metrics` reports each tool's characters/tokens, a deterministic catalog hash (a locale switch or description edit changes it), the localized skill-catalog size and the AMP cap.
- **The tool catalog is dieted, and the diet is measured.** AMP `Goal`/`Plan`/`Duty` arguments now declare a one-line wire schema while `execute` validates the complete local schema with identical rejection messages; the 30-value reference `kind` enum is no longer serialized in every reference slot; the control/environment/knowledge descriptions are shorter. Measured by `GET /context/metrics`, the catalog fell from 27,076 to 18,866 characters (≈6,769 → ≈4,717 tokens) with 23 tools.
- **Truncated list projections say how much is missing and how to continue.** `coordination_outline` (file and workspace), `coordination_importation` and `coordination_exportation` now return `truncation: { returned, total, truncated, next? }` alongside the boolean `truncated`. `total` is the number of rows the projection held before the cap, so "1 of 3" is distinguishable from "1 of 300"; `next` names the follow-up call (`limit=2`, `path=src/a.ts`) and is omitted when the cap is already at its maximum.
- **Cache telemetry joins the context budget.** `GET /context/metrics` now reports section hashes for the tool catalog and the localized skill catalog (a changed hash predicts a prefix miss after a locale switch or description edit) and the proxy's cache read ratio: `hitRate`, `inputTokens`, `cachedInputTokens`, samples, window and prefix drift. The cache block reads `proxy.status()`, so it is zeros until the proxy forwards a request, and it never includes prompt content.
- **A durable state card closes the AMP block and survives compaction.** Each per-turn block now ends with `stateCard`: `objective` (the active goal's statement), open `duties` (count plus three ids), the executing `plan` with `done/total` and its next task, one imperative `next` action, and the effective interaction/scenario `constraints`. It is derived from the plugin's SQLite rows on every step, so compacting chat history — which only rewrites messages — cannot drop it, and `durable: true` states that contract. `GET /amp/state-card?session=…` returns the same object; the README's old "8,000 characters / 8 duties" paragraph is corrected to the shipped 4,000-character / 6-duty caps.
- **Wire schemas are lean by default.** Per-property `description` strings (4,198 characters, ~22% of the catalog) are no longer declared to the model; types, enums, `required`, bounds, patterns and defaults remain, so DSH validates exactly as before and every tool still validates against its own schema. The catalog fell from 18,866 to 12,283 characters (≈4,717 → ≈3,071 tokens). `COORDINATION_SCHEMA_DETAIL=full` restores the documented declarations. `/context/metrics` now also reports `parameterDescriptionChars` per tool, which is how the 4,198 was measured.
- **A `core` tool profile reaches the ~2k-token budget.** `COORDINATION_TOOL_PROFILE=core` registers the read/planning surface only (16 tools) and skips control, environment, knowledge, notification, approval and the two workspace mutation tools; from the same per-tool metrics that surface is 5,989 characters ≈ 1,497 tokens, with `/context/metrics` reporting the active `profile`. The default stays `full` (23 tools, 3,071 tokens), because notification and approval are features rather than administration.
- **Automatic compaction now snapshots the state card before rewriting history.** The plugin owns the proposal (`agent/pre-step` → `maybeCompact`), so it captures `stateCardOf(session)` immediately before calling DSH's `compactIfNeeded`, stores it with the per-session compaction bookkeeping, and includes it in the `compaction/auto` event. `GET /amp/state-card?compaction=1` returns `{ current, compaction }`, making the boundary auditable; the live card is rebuilt from durable rows after compaction, so nothing needs to be re-injected from the summary. Tests drive the real `CoordinationService` with a fake `CompactionPort` (captured card, refused compaction keeps none) and cover the route shape.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (1,159 tests, 1,158 pass, 1 skipped), `npm run build`, `npm run pack:check` (15 required runtime files present).
- New render tests: the settings page renders its search field, all thirteen sections and the three read-only tail sections, and starts the technical groups collapsed; the notification centre is covered by queue, TTL and validation tests. Approval windows are covered by settle-once, session-binding, per-session cap, timeout and tool-abort tests, the Elasticsearch projector by request/response/failure tests (no cluster needed), and the bundled provider by localized-description and localized-command tests.


## [0.22.4] — 2026-10-29

### Changed

- **Scoped graph reads push the path prefix into SQL.** `GraphStore.loadNodes(scope)` now filters `path = ? OR path LIKE ? ESCAPE '\'` before applying the hydration limit, and the four graph tools pass their requested file/directory as the scope (`coordination_file` its directory, `coordination_outline` / `_importation` / `_exportation` their file). A directory query no longer competes with the whole workspace for the 50 000-row window, so a subtree is complete even when the workspace-wide tree is truncated. The workspace-level read keeps the bounded window and the `truncated` flag.
- New test: with a two-row hydration window, both `docs` and `src` still load their own subtree, and a missing prefix returns an empty list.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (882 tests, 881 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.22.3] — 2026-10-29

### Fixed

- **Graph nodes and edges are now partitioned by workspace root.** `loadNodes`/`loadEdges` returned every row in the database, so a store rooted at workspace A served workspace B's graph: the tree mixed projects, a path lookup could hit another project's directory, and re-indexing one workspace updated the other's rows. Reads now filter on the row's `project`, which every write already sets.
- **Stored node handles are project-scoped.** `node.handle` is UNIQUE, so the same relative path in two workspaces collided: the second workspace's write moved the first workspace's row to the new project. Rows now store `<projectHandle>\0<domain handle>` and the API keeps returning the domain handle. The `(kind, locator)` unique index is now `(project, kind, locator)` (schema v26); a v25 database drops the old index once on open.
- The bounded rehydration window grew from 10 000 to 50 000 nodes, so a mid-sized workspace no longer loses its earlier directories (docs/test) from the tree; the bound and the `truncated` flag remain.- New regression tests: two stores over one database see only their own nodes/edges, a re-parse still updates in place, and the schema-26 index rebuild keeps every row.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (881 tests, 880 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.22.2] — 2026-10-29

### Fixed

- **The settings section no longer renders a blank pane.** `SectionAccordion` spread `props.children` directly; when a section passed exactly one child, `children` was a React element (not iterable) and the spread threw `TypeError: Spread syntax requires ...iterable[Symbol.iterator] to be a function`, which unmounted the whole settings body — the white screen. Children are now normalised with `React.Children.toArray`, so one child, many children and none all render.
- New render test: the settings section mounts in the DOM shim without throwing.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (880 tests, 879 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.22.1] — 2026-10-29

### Fixed

- **The file and graph tools now resolve the calling session's workspace.** They used to resolve the process-wide default (`host.sandboxPolicy.resolve()` with no session), which is the desktop's last active project — a subagent running in `R:\project\deepseek-coordination` was served `R:\project\lyra`, so `coordination_read docs/amp-conformance.md` answered "file not found" and every path missed. Both tool families now resolve through the same request-scoped resolver the `/graph/*` routes use, passing the tool call's `exec.agent.id` as the session; the cached runtime is recreated when the root changes (the existing per-root guard).
- **`coordination_file` accepts `"."` / `"./"` as the workspace root** instead of rejecting it with `INVALID_ARGUMENT`. Omitting `path` and passing `.` now return the same tree.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (879 tests, 878 pass, 1 skipped), `npm run build`, `npm run pack:check`.
- `integration.test.ts`: `.` returns the session root (not the default), and the tree equals the implicit root request.
- Live probe after install: `coordination_file {path:"."}` → workspace root `R:\project\deepseek-coordination`; `coordination_read docs/amp-conformance.md` returns the requested lines.
## [0.22.0] — 2026-10-29

### Changed

- **A broad task is now decomposed in the plan instead of being recorded as a condition.** Comprehension has always flagged vague task markers as `任务描述过于宽泛（A / B）`; the organizer then carried the whole finding as one generic "resolve the open ambiguity" step. Now `broadTaskMarkers()` extracts the user's own fragments and each becomes its own plan step — `Turn the broad request into a verifiable sub-task: A` — with a concrete acceptance (`"A" has an observable done condition and its evidence is recorded`). The finding never survives as a plan condition, and the remaining ambiguity text (reference ambiguity, short input) still gets its step.
- The same decomposition applies to writing plans, orchestration drafts and writing drafts; `ambiguityWithoutBroadTask()` is the shared filter.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (877 tests, 876 pass, 1 skipped), `npm run build`, `npm run pack:check`.
- `test/broad-task.test.ts`: helper parsing, per-marker steps with acceptance, no residual broad-task condition, a non-broad ambiguity keeps its step, orchestration drafts decompose too.
## [0.21.0] — 2026-10-29

### Added

- **`GET /amp/story?session=…`** — a read-only, non-protocol view that joins the latest turn with its own prompt excerpt (bounded to 220 chars, whitespace-collapsed), goal text, decoded plan steps (`intent` + recorded `expect`) and the latest frame's ignored list. The frame alone carries ids and rationale only, so the panel could not previously say what was asked or planned.
- The panel's first card now shows the **actual request**, the turn ordinal, the profession/interaction/scene labels with their rationale, the goal, and a **plan table** (step no. · intent · acceptance). The ignored card is a table of named items with reason and the exact "reconsidered when …" condition. Actions and trust are tables too.

### Changed

- **The whole panel is MUI components.** Raw `details`/`summary`, `div`/`span` blocks and ad-hoc flex rows are replaced with `Card`/`CardContent`, `Table`/`TableContainer`/`TableBody`/`TableRow`/`TableCell`, `Accordion`/`AccordionSummary`/`AccordionDetails`, `Chip`, `Alert`, `Button`, `Typography` and `Box`. The technical details live in one collapsed MUI `Accordion`.
- The technical-details table now pairs every frame slot's `role · target` with its original `why`, so the rationale text is preserved next to the plain-language summary.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (873 tests, 872 pass, 1 skipped), `npm run build`, `npm run pack:check`.
- Tests: `/amp/story` is joined in a real turn (prompt excerpt, goal, plan); the panel source uses `parseAmpStory`, `MuiTable`, `MuiAccordion` and contains no `h('details')`/`h('summary')`.

### Known limits (stated, not hidden)

- The prompt excerpt is truncated at 220 characters and is the only request text in the panel; the full message stays in the transcript.
- `expect.check` is still recorded acceptance text, not a runnable command (P3b).
## [0.20.0] — 2026-10-29

### Changed

- **The composer no longer carries coordination dropdowns.** The four selects (profession, interaction, scene, validation) and the permission takeover select are removed from `conversation.input.left`; only the takeover dialog and the docked panel remain. DSH's own controls are untouched. Profession / interaction / scene are set through `coordination_selection` or the host config defaults, and are now **displayed in the panel**.
- **The panel is written for a general reader.** One read-only, localized narrative replaces the raw manifest/frame/ledger dump: *what this answer used* (the 职能/交互/情景 triple in plain labels), *what it focused on and set aside* (attention slots as sentences, ignored items with a "will reconsider when conditions change" note), *what it did* (the five latest receipts as read / focus / review / ask / tool call), and *whether the record can be trusted* (one success/broken line plus the verifier's reasons). Digests, ids, slot `why` text, `revisit_if`, capability tiers and limits collapse into a **technical details** block.
- **Panel typography is rem-based with a 1 rem (16 px) floor** (`PANEL_TYPE_SX`). Every small px size in the dock (9–14 px chips, captions, digests) is now at least 16 px; chips grew to `1.5rem` height.

### Added

- `panel.selection` and `panel.plain` copy blocks in zh-CN and en-US, so every new label, sentence and placeholder (`{cycle}`, `{slots}`, `{count}`, `{label}`) is localized; no hardcoded prose in the panel.
- `useAmpSelection` reads `GET /selection?session=…` and reloads with the panel's refresh button; a failed read renders "selection unavailable" instead of a default that would misreport the turn.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (872 tests, 871 pass, 1 skipped), `npm run build`, `npm run pack:check`.
- New source tests: the composer no longer mounts `ComposerControls`; the panel reads the selection and the plain-copy keys; no `fontSize: 9–14` remains in `panel.ts`.

### Known limits (stated, not hidden)

- **Validation is no longer displayed anywhere in the UI.** The level is still enforced server-side and stored per session; it is simply not shown. A future row in the panel would restore visibility without a dropdown.
- The 16 px floor widens the panel's vertical rhythm, so dense content scrolls more than before.
## [0.19.0] — 2026-10-29

### Added

- **`Goal` and `Plan` artifacts, gated on recorded acceptance.** When a turn closes and its plan row is monitorable, the ledger receives a `goal` entry (statement, one success criterion per step) and a `plan` entry (one task per step with a mandatory `expect`, sequential edges, `abandon_if` from the plan's constraint, `commitment_window: 1`). Ids match the refs the frame already cites (`goal-<handle>`, `plan-<handle>`).
- **The gate is explicit.** The pair is emitted only when a goal row exists, every decoded step carries acceptance, the plan carries a constraint, and `validateGoal`/`validatePlan` pass. Otherwise one `plan.deferred` event names the reason (`missing-goal`, `no-steps`, `missing-expect`, `missing-abandon-if`, `invalid-artifact`) and nothing is stored.
- **Both step shapes count.** Plain plan steps (`{ step, acceptance? }`) and orchestration drafts (`{ task, acceptance }`) are tasks of the same plan; both feed the artifact.
- **Protocol port**: `src/protocol/plan.ts` with `Goal`, `Expectation`, `PlanTask`, `Plan`, `validateGoal`, `validatePlan` and the throwing `assertGoal`/`assertPlan` wrappers.
- **Tests**: goal/plan validators (missing criterion, missing expect, empty check, duplicate task id, invalid irreversibility, missing `abandon_if`), the three deferral reasons at the emitter, and a real `CoordinationService` turn whose plan row records acceptance.

### Known limits (stated, not hidden)

- `expect.check` is the recorded acceptance text, not a runnable command; the plugin has no check runner, so the plan is human-monitorable but not yet kernel-monitorable (roadmap P3b).
- `Goal.value` / `priority` are neutral (`0.5` / `1`) because the plugin ranks no goals; `PlanTask.irreversibility` defaults to `1` (undoable with a clear reversal).

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (870 tests, 869 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.18.0] — 2026-10-29

### Changed

- **One docked panel: the AMP attention panel.** The two stacked panels (relationship + workspace) are merged into a single read-only panel that shows the signed manifest, the current frame (slots, exclusions, budget), the latest receipts and the ledger tip with its verification result. The workspace tabs (files/outline/dependencies/imports/exports/agents) are no longer mounted; their hash routes and views stay in the module but nothing opens them.
- **The minimized panel is a floating button, not a title strip.** Collapsing the panel now leaves one round button at the top-right of the conversation (under the header actions, above the transcript); expanding restores the docked column. The persisted state is `{ open, width }`, and a pre-merge `{ openRight, width }` document is migrated so the upgrade keeps the user's expansion choice.
- **Renamed tool `coordination_professionlock` → `coordination_profession_lock`.** The model-facing name, its copy keys, the AMP capability id and every reference follow the new spelling; the tool's behaviour and schema are unchanged.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (864 tests, 863 pass, 1 skipped), `npm run build`.
## [0.17.3] — 2026-10-29

### Fixed

- **The declared tool output schema had drifted from the value.** With the JSON boundary fixed, DSH's next check fired: `coordination_selection` returned `value.frozen` and `value.config.compaction`, and `SELECTION_STATE_SCHEMA` declared neither (both objects are `additionalProperties: false`). The tool therefore failed every call in the live client even though the route, the client and the unit tests were fine.
  - `SELECTION_STATE_SCHEMA` now declares `frozen` (the per-dimension freeze map).
  - `SELECTION_CONFIG_SCHEMA` now declares `compaction` (auto/soft/hard/reserve/recentTurns/cooldown/maxPerSession).
- **Guard**: `test/json-safety.test.ts` walks the projected `SelectionState` (top level and `config`) and asserts the declared schema declares every key, so a projection field can no longer outrun its schema.

### Live verification (desktop client, 0.17.3)

- `coordination_selection` returned a complete `SelectionState` in the running client, including the `frozen` map and `config.compaction`.
- Its call produced an `attend success` receipt; the same chain shows a `reflect success` receipt for a closed turn (`ms = 135246`) as well.
- `GET /amp/verify` → `{ ok: true, reasons: [], tip: sha256:063e1e1…, count: 40, checkpoint: { seq: 0, count: 19 } }` — later appends stay legal against an earlier checkpoint, exactly as §3.6 describes.
- `GET /amp/manifest` reports `coordination_selection` at **T2 / confidence 0.833** with three receipt ids as evidence, i.e. M-1 derivation observed live.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (864 tests, 863 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.17.2] — 2026-10-29

### Fixed

- **A live tool call failed the harness's JSON boundary.** `coordination_selection` returned "value is not lossless JSON" in the running desktop client: DSH detaches every tool result into plain JSON and rejects the whole call when that is lossy. Two plugin projections could carry a present-but-`undefined` key (`presets[].description` and `defaultMode`), and any foreign port shape could add another.
  - `SelectionModule.listPreset` now omits an absent `description` instead of storing it as `undefined`.
  - `SelectionModule.state` only projects `defaultMode` when it is a non-empty string.
  - **A boundary guarantee**: `withAmpReceipts` now detaches every successful tool value through `jsonSafe` (`src/shared/json-safe.ts`) before returning it — nested `undefined` dropped, `NaN`/`Infinity` → `null`, `-0` → `0`, `bigint` → string, `Date` → ISO, `Map`/`Set` → object/array, cycles cut. A changed value is logged at debug level instead of failing the model's call.
- **`GET /deepseek-coordination/ping` now reports the running plugin version** (`version: "0.17.2"`), so a client can tell which build is actually loaded without a restart.

### Added

- `test/json-safety.test.ts`: the live shape (foreign preset catalog + sandbox port without `defaultMode`), a fully absent sandbox port, `jsonSafe` on every lossy type, and the tool wrapper coercing a lossy value while still writing its success receipt.
- `test/helpers.ts` accepts an optional `sandboxPolicy` port.

### Live verification (desktop client, 2026-10-29)

Installed into `%DSH_HOME%\profiles\desktop` with `dsh plugin --profile desktop add`. The running harness hot-loaded the package, and the following was observed **in the live client**:

- `GET /deepseek-coordination/ping` → `{plugin, pong, locale}`; `GET /amp/identity` → a real Ed25519 `kid`.
- `GET /amp/manifest` → 11 capabilities, 1 self-signature, and — verified by an independent canonical-JSON + WebCrypto implementation outside the plugin — `digestMatches: true`, `signatureValid: true`, `kidMatches: true`.
- The ledger already holds real sessions: 19 entries with three frames (4 slots, 2 exclusions each), `turn.opened` mappings, tool receipts (`attend`/`read`), a `reflect` receipt for a closed turn, and mirrored `pipeline.report` events whose prose fields read `[text omitted]`.
- `GET /amp/frame?session=…` returns the live frame (mode, cycle, digest, slots with `why`, `ignored` with `revisit_if`).
- `POST /amp/checkpoint` sealed checkpoint `seq 0` over `count 19`, tip `sha256:c9c3a69…`; `GET /amp/verify` → `{ok: true, reasons: [], checkpoint: {seq: 0, count: 19}}`.
- The served client module `plugins/??deepseek-coordination/client.js&rev=…` is 3,441,910 bytes and appears in `__DSH_BOOT__.entries`.

### Known finding

- A package **update** is not hot-swapped: installing 0.17.1 while the app was running left the old module in memory, so the 0.17.2 fixes take effect after a restart. (`/ping`'s version is the way to confirm which build is live.)
- The plugin declares `inject: ['webServer']`, so a **headless** profile (which mounts no webserver) leaves the entry pending. The composed service does not need the routes, but activation waits for the service; a headless deployment needs a webserver plugin mounted or the inject relaxed.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (864 tests, 863 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.17.0] — 2026-10-29

### Added

- **Takeover windows are AMP attention transactions.** The gate's optional observer announces every window as an `AttentionRequest` (`kind: "attention-request"`) inside an `attention.requested` event, and settles it as an `InterruptRecord` (`kind: "interrupt"`) inside an `interrupt.settled` event plus exactly one `ask` receipt.
- **Fixed, documented policy for the objects.** An approval is `commitment`/urgency 4 targeting the tool; a question is `curiosity`/urgency 3 targeting the window. `cost: { interrupts: 1 }`, `fallback: escalate`, and `expires` is the gate's own `clarifyTimeout`, so the object and the timer agree.
- **Honest settlement mapping.** `allowed-once → granted/success`, answered question → `answered/success`, `rejected → denied/blocked`, cancel/unload → `withdrawn/partial`, timeout → `expired/partial`; `usage.interrupts` is 1 only for `granted`/`answered`, and `usage.ms` is the measured window duration. `granted` is derived from `status` inside the builder, so the two can never disagree.
- **Protocol port**: `src/protocol/social.ts` with `AttentionRequest`, `InterruptRecord`, their validators/builders and `interruptOutcome`.
- **Tests**: object validation (urgency/fallback/status-contradiction), the gate observer (requested + granted/denied/withdrawn/expired), the AMP emitter, and a real `CoordinationService` window driven through `handleApproval` → `answerPendingTakeover`.

### Changed

- `TakeoverGate` accepts an optional `observer` and reports `expired` vs `withdrawn` separately; without an observer its behaviour is unchanged (all existing tests pass untouched).
- `AmpService` is constructed before the gate so the gate can report windows; the construction moved, no public API changed.
- `docs/amp-conformance.md` gains §3.10 and marks P2 done; the gap is now only interrupt *policy* (caps, quiet hours, debt), not the objects.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (859 tests, 858 pass, 1 skipped), `npm run build`, `npm run pack:check`.
## [0.16.0] — 2026-10-29

### Added

- **Comprehension becomes warrant-validated claims.** When a turn closes, its comprehension row is turned into up to four `claim` entries (`intent`, `requirement`, `constraint`, `assumption`) and one `unknown` (the ambiguity), appended to the AMP ledger and summarised by one `cognition.recorded` event.
- **Tier honesty rule.** A claim is promoted to `T1` only when its statement appears **verbatim** in the user's prompt (case/whitespace-insensitive; whole statement or one sentence). Evidence is one `testimony` item with `trust: asserted`, `independence: 1`, `entails: true`, `origin: prompt:<turn>`, a `memory` ref, a ≤200-character excerpt and its `digest`. A paraphrase stays `T0` with no evidence.
- **Confidence is derived, never read.** Every claim's `confidence` is `deriveConfidence({tier, warrant})` (`0.7` for the T1 case, capped by the asserted trust ceiling; `0.35` for T0). The comprehension row's own `confidence` only feeds the unknown's `importance` (`1 − confidence`).
- **Invalid claims are dropped.** `validateClaim` runs before the append; a failing claim is logged and not stored. Placeholders (`none`, `n/a`, `-`, `无`, `暂无`, `不适用`, `null`, `undefined`) produce nothing.
- **Tests**: two kernel-level wiring cases (T1/T0 split, evidence shape, unknown importance, every stored claim validates) and a lifecycle assertion that the real pipeline produces claims.

### Changed

- `AmpTurnFacts` gains an optional `cognition` block; `CoordinationService.ampFactsFor` fills it from the comprehension row and the prompt.
- `docs/amp-conformance.md`: the Warrant section moves from *kernel only* to *wired*, a new §3.9 documents the claim/unknown rules, the invariant table gains W-4b, and the roadmap now marks P1 done with a P1b follow-up.

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (853 tests, 852 pass, 1 skipped), `npm run build`, `npm run pack:check`.

## [0.15.0] — 2026-10-29

### Added

- **AMP v0.1 protocol layer** in `src/protocol/`: common primitives, canonical JSON + `sha256` digests, the id grammar, the AMP error family, the sealed Ed25519 A-surface envelope with its receiver runtime, signed manifests, the frame construction boundary (nine-slot ceiling, required `why`, computed digest, deferred exclusions, ref resolution), receipts/events, the warrant derivation rules (tier gates, confidence derivation, revision) and the append-only ledger with signed, domain-separated checkpoints. Ported from `attention-manifest-protocol` v0.4.1; see `NOTICE`.
- **`AmpService`** (`src/host/amp.ts`): the plugin's state becomes protocol artifacts. A signed manifest whose capability tier/confidence derive from recorded receipts; one frame per turn with an explicit `ignored` list built from the scene-policy knobs this host does not enforce; one `reflect` receipt per turn whose `usage.ms` is measured; one receipt per tool call through `withAmpReceipts`; a whitelisted, redacted projection of module-bus events into the ledger.
- **Schema 25** (`src/host/database.ts`): `amp_object` (hash chain), `amp_key` (Ed25519 identity), `amp_manifest`, `amp_checkpoint`, plus eight triggers that make every AMP table write-once. Additive only — a schema-24 database keeps every row.
- **`/amp/*` routes**: `GET /amp/identity`, `/amp/manifest`, `/amp/frame?session=`, `/amp/receipts`, `/amp/ledger`, `/amp/verify`, and `POST /amp/checkpoint`. Same `{ ok, value | error }` envelope; the private key is never returned.
- **`docs/amp-conformance.md`**: the artifact-by-artifact map, the invariant table with the reference rule ids (A-1, F-2, M-1, W-4, X-1 …), the plugin-concept mapping, the deliberate gaps and a P1–P5 roadmap.
- **Tests**: `test/amp-protocol.test.ts` (kernel: canonical JSON, ids, frame boundary, warrant, envelope tamper/expiry/FIFO, ledger/snapshot/checkpoint, manifest), `test/amp-wiring.test.ts` (derived capability tiers, frame exclusions, measured receipts, SQLite immutability, tamper detection, checkpoint prefix semantics, tool decorator, event redaction), `test/amp-lifecycle.test.ts` (the real `CoordinationService` over a temporary database) and `test/amp-routes.test.ts` (the `/amp/*` route table, including its 400/404 shapes).

### Changed

- **Schema version 25, 68 tables, 15 triggers, 67 indexes.** `test/persistence.test.ts` now asserts the AMP tables arrive on a schema-23 database.
- **`ConfigPatchResult` gains `normalised`**, which `POST /config` already emitted.
- **`GET /ping` requires the GET method**; other verbs now fall through to the 404 envelope.
- **`BUSY` and `UNSUPPORTED_MEDIA` are part of `CoordinationErrorCode`** and have zh-CN/en-US copy, so a typed consumer can exhaust the union.

### Fixed

- **`npm run typecheck` is green again.** `src/host/adapters/sqlite/turn-store.ts` used `PromptSnapshot`/`CommandSnapshot` without importing them.
- **`/graph/intra` resolves the same per-request workspace root as every sibling graph route**; it previously fell back to the default root, so a file could be projected from a different workspace than `/graph/outline` described.
- **The database schema comment no longer breaks the template literal** (a backtick inside the SQL comment terminated the string).

### Verified

- `npm run typecheck`, `npm run test:tsc`, `npm test` (851 tests, 850 pass, 1 skipped), `npm run build`, `npm run pack:check`.

## [0.14.10] — 2026-10-18

### Changed

- **Dependency is now project-level; imports stay file-level.** `/graph/dependencies` returns only project-to-project edges:
  `{ from, to, relation:'depends', kind:'project', medium:'code'|'document', manager?:'npm'|'maven'|'tex', label?, external, cyclic }`.
  Code projects come from `package.json` and `pom.xml` dependency entries (from = the manifest path; to = another workspace project's manifest when the declared name binds, otherwise an `external:true` stub with the package/coordinate as name). Documents come from `\cite`-family commands in `.tex` files; `\ref`/`\label` are deliberately **not** dependencies.
  `/graph/imports` keeps the file-level rows and now reports its own file-level `cyclic` flag and `cycles`, computed over resolved file `depends` edges, so project and file cycles never mix.
- **`NodeKind` gains `dependency` and `citation`.** npm/maven already emitted `dependency` nodes and the chain already persisted them; the projection now reads that evidence instead of synthesising edges.

### Added

- **`\cite` scanning** in the TeX parser: `cite`, `citep`, `citet`, `citealp`, `citealt`, `citeauthor`, `citeyear`, `citeyearpar`, `cites`, with an optional `*`, up to two optional arguments and comma-separated keys; each key becomes a body-free `citation` node with its own span.
- **Project cycle detection** over the project edge set (SCC flags plus a bounded simple-cycle list), sorted `medium → from → to`, still capped at 2,000 links / 50 cycles.

### Fixed

- **Transcript layout and Markdown misuse.** Message bodies are plain text (`white-space: pre-wrap`, `overflow-wrap: anywhere`) — no Markdown, no HTML injection — and rows use fixed slots (`estimateMessageHeight`, `computeRowLayout`, cumulative offsets) so bubbles can no longer overlap. The old transcript path passed a built `rehype-katex` transformer where unified expected a plugin, which threw and silently fell back to raw text for every message; the same misuse in the preview is fixed too.
- **Context menus exist.** `PanelContextMenu` (pointer-anchored MUI `Menu`, Escape/backdrop/selection close) is wired to file rows, directory rows (preview/locate/copy disabled, expand enabled), outline groups/nodes and agent rows; the agents menu adds a read-only info/objective/plan dialog and keeps send/stop disabled with a “host command not wired” tooltip. Copy uses the clipboard API with a textarea fallback and only warns on failure.

## [0.14.9] — 2026-10-18

### Fixed

- **Both panels no longer crash on mount.** MUI `Fade`/`Grow` clone their single child and call `reflow(node)` (`node.scrollTop`) when the appear transition starts. The panel content transition wrapped `PanelScrollProvider`, which renders only a `Context.Provider`, so the transition had no DOM node and threw `Cannot read properties of null (reading 'scrollTop')`; the boundary caught it and both panels rendered the crash chip. Every transition child is now a plain `div`/`span` host element (preview, header status, scope chip and content included), so the ref is always attached and the animation still runs. The same latent bug in the preview transition is fixed.
- **The column is portal-rendered and inset.** The DSH shell has transformed ancestors, so `position: fixed` was resolved against them: the panels overflowed the right edge and ignored the top/bottom gaps. The column now renders through `createPortal(column, document.body)` (SSR falls back to inline), with `top:72 / right:16 / bottom:120`, `width:min(440px, calc(100vw - 32px))` and `maxHeight:calc(100dvh - 192px)`; panel items are `box-sizing:border-box` with `minWidth:0`, so long paths ellipsize instead of widening the panel.
- **Regression tests** mount both panels, flush the transition timers, assert no boundary report and no crash chip, and pin the portal target and the full inset/width contract.

### Changed

- `column.width` and the「重置面板宽度」menu item are no longer used by rendering: the width is now the fixed responsive budget above. The persisted field is kept for schema compatibility.

## [0.14.8] — 2026-10-18

### Added

- **Virtualized panel surfaces.** `visibleTreeRows()` plus `VirtualTree` (`slot(depth, index, value)`) and `VirtualList` (`slot(index, value)`) with separate `VirtualTreeAdapter`/`VirtualListAdapter` factories. Files, outline, agents and dependency rows render through them at a fixed 48 px row height, so a 2000-file workspace no longer mounts 2000 DOM rows.
- **MUI List rows.** Dense `ListItemButton` with `ListItemIcon` + `ListItemText`, `action.hover`/`action.selected`, inset focus ring, ripple, `role="treeitem"`/`aria-level`/`aria-expanded` for trees and `role="option"`/`aria-selected` for lists; `prefers-reduced-motion` drops the transitions and keeps the ripple.
- **Route pages per tab.** Bottom panel: `files`, `outline`, `dependencies`, `imports`, `exports`; top panel: `files`, `agents`, `dependencies`, `imports`, `exports`. Imports and exports are WebGL canvas pages on both panels. `right/preview?path=…` and `left/agent?id=…` are deep-linkable routes that are not tabs.
- **Preview as a routed page.** The preview tab and every eye button are gone; the preview opens inside the panel as a full page with a back button and `Esc`, reusing the existing sanitized Markdown/HTML/code/xlsx/pptx pipeline.
- **Two-level outline.** Global outline roots at the workspace and groups by the **outermost** manifest project; local outline (`outline?path=…`) roots at the file and lists structure nodes only, with back/Esc and preserved scroll and collapse state.
- **Agent detail page.** `left/agent?id=…` renders a read-only virtualized transcript: Markdown → HTML through the shared lazy pipeline, `renderToStaticMarkup`, then DOMPurify plus a second scrub pass; failures degrade to plain text. No composer, no send/retry.
- **Four read-only tools.** `coordination_file`, `coordination_outline`, `coordination_importation`, `coordination_exportation` — bounded, deterministic, body-free, with `truncated` flags and typed `INVALID_ARGUMENT` errors.
- **Workspace tree and project scopes.** `buildTree` echoes the resolved workspace root (never a common prefix) and reports `projects` with `nestedManifests`; `projectScopeOf()` resolves the **outermost** manifest and falls back to the workspace root. `DEFAULT_MANIFEST_NAMES` covers package.json, pom.xml, Cargo.toml, go.mod, pyproject.toml, build.gradle, settings.gradle, composer.json, Gemfile, mix.exs, dune-project; the ignore list still wins.
- **Singleton task queue.** `Task` keeps three queues and drains them one task per `requestAnimationFrame` (high) or `requestIdleCallback` (medium/low, yielding under 4 ms), with `setTimeout(16)` fallbacks, per-task error isolation and zero callbacks while idle.

### Fixed

- **Panels no longer overflow.** The docked column is clamped to `top:72 / bottom:120 / max-height:calc(100dvh - 192px)`; the 320 px minimum height is gone; `splitPanelHeights()` keeps both panels inside the column (both collapse to 48 px when space is short).
- **Search expands from the right.** The title-bar search field opens with a 220 ms horizontal MUI `Collapse` (growing leftwards), closes on the same button, outside click or `Esc`, and clears the query; reduced motion switches instantly.
- **`panel.agentInfo.id` no longer identical across locales** (`代理 ID` / `Agent ID`), which the copy-parity test caught.

## [0.14.7] — 2026-10-18

### Fixed

- **Preview keeps the selected file.** The preview tab now derives its path from `navigation.path ?? lastPathRef.current`, so switching to Preview through the bottom navigation carries the current selection, and the scope chip, the transition key and the view body all read one `viewPath` — they can no longer disagree.
- **Preview resolves the session workspace.** `/graph/preview` still used the synchronous `resolveToolWorkspaceRoot(service)`, which resolves to the install directory in the desktop app and made workspace previews 404. The route now uses the same per-request async resolver as the other graph routes (workspace-relative only, no `root` override) and passes the root to `previewOf(path, root)`; path normalisation, realpath containment and the 64 KiB/Office caps are unchanged.

## [0.14.6] — 2026-10-18

### Changed

- **The relationship canvas renders with WebGL2.** Nodes, edges, arrowheads and dashes are instanced quads/triangles with shader-side dash phase and cycle pulse; node marks stay screen-sized while the world scales (the semantic-zoom fix is preserved). Style buffers rebuild only when hover/selection/detail/theme changes, so animation frames only move a uniform.
- **One priority `RenderTaskQueue` replaces the free-running frame loop.** `INTERACTIVE(0) > ANIMATION(1) > LAYOUT(2)`, same-key coalescing, a single `requestAnimationFrame` pump, an 8 ms budget, throwing tasks isolated, and zero frames while idle; animation is capped near 30 fps.
- **2D draws text only.** Labels and the click ripple live on a transparent overlay that repaints only when the viewport/hover/selection/scene/ripple changes.
- **Cheap fallback.** Without WebGL2, or on shader setup/runtime failure, the previous 2D renderer takes over and the canvas is remounted instead of going blank.
- **Hover no longer re-renders React.** Pointer movement updates a ref and schedules a paint; the 500-row text alternative is memoised per graph/locale.

## [0.14.5] — 2026-10-18

### Fixed

- **Zoom no longer scales the marks.** Node dots, labels, stroke widths, dashes, arrowheads and the click ripple are counter-scaled by `1/scale`, so zooming in exposes detail instead of turning dots into blobs; the viewport still scales positions and edge lengths, and hit-testing (already `(radius + slop) / scale`) stays correct.
- **Tree directories expand and collapse.** `FilesView` rendered `/graph/tree` as a flat list with `onClick: undefined`, so the chevrons were decorative. Directories now toggle on click/Enter/Space with `aria-expanded`, hide descendants through an ancestor-prefix filter, keep the state across refreshes of the same root, and reset when the resolved workspace root changes.
- **Dense graphs open readable.** The canvas now auto-fits on every data/view load (bounding box → scale clamped to `[0.15, 1]`, centred, 48 px padding), grows the layout radius with `√nodeCount` (`min(640, 48 + √n · 40)`), hides inactive labels below `scale 0.55` (hover/selected/traced always labelled), and drops arrowheads plus 1 px edges below `0.3`. Wheel/`+`/`−`/pan set `userAdjusted` so a resize does not fight a manual zoom; the fit button reuses the same path, and the minimum scale is now `0.15`.

## [0.14.4] — 2026-10-18

### Fixed

- **The indexer now finds the session workspace.** `resolveToolWorkspaceRoot()` fell back to `process.cwd()`, which is the install directory in the desktop app, so `POST /graph/index` scanned nothing (`indexed: 0`, 2 ms) while a CLI launched from the repo indexed 155 files. The resolver is now async and request-scoped: explicit `root` → `service.workspaceRoot` → `host.workspaceRoot` → `sandboxPolicy.resolve({ session })` → `workingDirectory.ensure(agent)` (1.5 s timeout) → the session's recorded `workingDirectory` → `cwd`. Every candidate is stat-validated and a non-directory is skipped.
- **A wrong root is now visible.** `/graph/index` returns `root`, and returns `diagnostics: [{ code: 'no-workspace-files', root }]` when nothing matched; the client shows the resolved root in the empty state and uses a warning snackbar (with the path) instead of a success notice when `indexed === 0`.

## [0.14.3] — 2026-10-18

### Fixed

- **Panels stack from the bottom.** The docked column uses `justify-content: flex-end`, so the workspace panel sits at the bottom and its expansion pushes the relationship panel up; equal split is `1 1 0px` for both.
- **Panel internals are a bounded flex chain.** The 320px minimum is gone; header 48px, scope bar fixed, content `flex:1; min-height:0` with its own scroll, nav fixed at 56px. The MUI `Collapse` wrapper joins the fill chain only after `entered`, so height measurement still works.
- **Tab clicks no longer depend on the URL hash.** Each panel owns a `useReducer` view state; the hash is read once at mount and only mirrored with `history.replaceState` inside `try/catch`. DSH's router can no longer clobber a click.
- **An empty graph can be filled deliberately.** `POST /graph/index` walks the workspace (depth ≤ 8, skips `node_modules`/`.git`/`dist`/`.tmp`, allowlisted extensions, 200 files / 10 s, serialized 409 BUSY) and indexes through the existing parser/graph path. The Files empty state offers an「Index workspace」button. Read-only: no writes, no builds, no execution.

### Changed

- **Title bars use `primary.main`**, so both panels read as MUI AppBars.
- **Search is an MUI `Autocomplete`** with 250 ms debounce, keyboard selection and a custom scrollbar (`ScrollBar`, native bar hidden).

## [0.14.2] — 2026-10-18

### Fixed

- **The client bundle no longer requires Node builtins.** `vfile` (pulled in by
  `react-markdown`) imports `node:path`, `node:process` and `node:url` from its
  Node entry and does not publish browser variants through `exports`, so the
  bundler externalised them. DSH's client module table only serves registered
  package ids, so the whole web boot aborted with
  `client-modules: require("node:process") missed the module table`. Three tiny
  browser shims (`src/client/shims/node-{path,process,url}.ts`) are now aliased
  in the client build; the bundle contains no `require("node:*")` and the
  factory only asks the module table for `react`.

## [0.14.1] — 2026-10-18

### Fixed

- **A failing panel can no longer blank the harness.** Both panels, the fixed
  column and the preview subtree are wrapped in error boundaries that render
  `null`, log one `[coordination] panel failed` line with the component stack,
  and surface a small "Panel crashed" chip in the title bar. `panel.ts` is loaded
  through `React.lazy` (with `codeSplitting: false`, so the client stays a single
  file and the module body still runs lazily), which contains failures that
  happen while a dependency is being evaluated.
- **Escape hatch without a reinstall.** `localStorage['coordination.panel.disabled']
  = '1'` mounts nothing.
- **Diagnosability.** `error` and `unhandledrejection` are logged with a
  `[coordination]` prefix; the preview markdown/KaTeX/Prism/DOMPurify stack is
  lazy so it cannot break the initial panel render.

### Changed

- **Release layout note:** the client bundle must remain a single `lib/client.js`
  because the DSH client loader resolves registered ids only and the tarball ships
  one client file.

## [0.14.0] — 2026-10-18

### Added

- **Two read-only workspace panels docked to the right.** A relationship panel
  (files / agents / dependencies / imports / exports) and a workspace panel
  (files / outline / dependencies / imports / preview) share one shell: a tab
  bar with menu, search and minimize/restore, a card body routed by hash
  (`#coordination/panel/right/<view>?path=…`), and flex-based stacking where
  restoring one pushes the other. Both persist only
  `{ openLeft, openRight, width }`; minimized panels keep a 48px title bar and
  there is no floating button.
- **Canvas relationship graphs.** Native 2D canvas with deterministic circular,
  layered and star layouts, directional dash flow, cycle pulsing, hover
  highlighting with a self-drawn tooltip, edge/node hit-testing, click selection,
  wheel zoom, drag-pan, keyboard traversal, and a text alternative. Colours come
  from the MUI theme; `prefers-reduced-motion` renders statically.
- **Preview matrix.** Markdown/GFM with `remark-math` + `rehype-katex`, sanitized
  HTML and `docx` HTML through DOMPurify, Prism-highlighted code (MUI-derived
  theme), plain text, `xlsx` sheets as tables, `pptx` slides as cards. All
  previews are read-only; 64 KiB / row / slide caps surface as `truncated`.
- **Agent roster.** The relationship panel lists the main agent and its
  subagents with objective, status, and an **estimated** progress ring
  (`completed` / `turns` / `unknown`), plus an overall progress bar; clicking an
  entry opens a read-only transcript page.
- **Workspace graph routes.** `GET /graph/tree|outline|dependencies|imports|
  search|preview|intra|agents` and `GET /graph/agents/messages`, plus
  `POST /graph/rebuild`. Queries take an optional `path` scope and an optional
  `kind` filter; dependencies report SCC-based cycles without dropping edges.
  `preview` and `agents/messages` are the only body-bearing routes: bounded,
  `no-store`, never logged or cached.
- **Two-level cache and cycle detection.** L1 per request, L2 keyed by graph
  version + scope + path (capacity 512, FIFO, bodies never cached); iterative
  Kosaraju SCC keeps cycle detection stack-safe.
- **Cache strategy table.** `src/host/cache-strategy.ts` ships 18 presets over 10
  brand + 5 model + 3 agent rows with 18 cited sources; `presetFor()` is wired
  into the proxy for normalize gating and exposed as `status.cacheStrategy`.
- **Proxy service extraction and measurement.** `createProxyService()` owns
  install/status/trace/adapter; `status` now reports `mode`, `upstreamProvider`,
  `metrics { inputTokens, cachedInputTokens, hitRate, window }`, `prefix
  { current, stable, changes }` and `cacheStrategy`. New trace events `compat`,
  `prefix` and `prefix-churn` are structural only.

### Changed

- **Default proxy mode is `measure`.** Enabling the proxy no longer rewrites
  requests; `normalize` requires `proxy.mode`, `proxy.rewrite` or
  `DSH_COORDINATION_PROXY_REWRITE=1`. This makes the baseline observable first.
- **`effortBreaksCache` is tri-state.** No fetched vendor source documents that
  reasoning effort changes the cache key, so every profile reports `'unknown'`
  with `effortEvidence: 'assumed'` instead of a guessed boolean; unknown is never
  read as `false`.
- **`<article>` is a sectioning container in HTML.** HTML/Markdown never emit the
  literary `article`; only the book parser does.
- **License is Apache-2.0** (was MIT).
- **`react-rnd` was removed** after the docked-layout rework.

### Fixed

- **Web-search account fallback under a routed conversation** (host-side):
  recorded route ids no longer defeat the account token; patched in the app asar
  with backup and rollback scripts. Cache and proxy code untouched.
- **`import`/`require` references were dropped** when a declaration skipped its
  initializer, and `handleDeclaration` crashed on a raw token index.
- **Stale parser assertions** now match the new kinds; the public export
  allowlist pins every new module.

## [0.13.0] — 2026-10-18

### Added

- **First-class declaration kinds.** `interface`, `type`, `enumeration` and
  `namespace` join `NodeKind`, and the parsers stop folding them into broader
  kinds:
  - TypeScript: `interface` → `interface`, `type` alias → `type`,
    `enum`/`const enum` → `enumeration`, `namespace`/`module` → `namespace`.
  - Java: `interface` and `@interface` (label `annotation`) → `interface`,
    `enum` → `enumeration`; `record` stays `class` with `label: 'record'`.
  - Rust: `enum` → `enumeration` (label `enum`); `struct`/`trait`/`impl` keep
    `class` with their labels.
  - PHP: `interface` → `interface`, `enum` → `enumeration`; `trait` stays
    `class` with `label: 'trait'`.
- **`enum` remains in the union as a documented legacy spelling** — no parser
  emits it, so old data cannot silently collide with the precise kind.

### Changed

- Declaration locators and reference targets now derive from the mapped kind
  (for example `java:interface:Runner`, `java:enumeration:Mode`), so a handle is
  stable per declaration kind rather than per coarse group.

## [0.12.0] — 2026-10-18

### Added

- **A domain-concept layer, split by ecosystem.** `src/host/text/` ships one parser
  per system, each mapping onto body-free `NodeMetadata`:
  - **tex** — `calculation`/`computation`/`derivation` statements; an explicit
    condition scanner (`\requires`, `\meets`, `\necessary`, `\sufficient`,
    `\adequate`, `\invariant`, `\assumption`, `\hypothesis`, `\guard`,
    `\constraint`, `\goal`). `relation` is set **only** by `\requires`/`\meets`.
  - **book** — `SUMMARY.md` tables of contents (`part`/`chapter`/`section`) and
    front matter (`type: book|article`, `author`→`person`, `venue`). `article` is
    produced **only** here.
  - **markdown** — `chapter` from a level-1 heading, one `link` per link/image,
    one body-free `code` per fenced block, unconditional `document`.
  - **html** — `link` for `a`/`img`/`link`/`script`, `code` for `pre`/`code`;
    `<article>` is a sectioning container mapping to `section`/`document`, never
    to the literary `article`.
  - **javascript/typescript** — `variable` nodes (destructured bindings
    included), `binding`/`scope` (`global|local|static`), and TS `interface`,
    `type`, `enum`, `namespace`.
  - **java**, **python**, **c/c++**, **rust**, **php** — one lexical parser each,
    emitting `importation` references, types, functions/methods and file-scope
    variables; `struct`/`trait`/`implementation`/`interface` nuance lives in
    `label`, not in new kinds.
  - **maven** / **npm** — `project`, `module`, `dependency`, `parent`, `script`
    from `pom.xml` and `package.json`, matched by exact file name.
  - **office** — bounded ZIP + OOXML readers for `docx` (`document`, `chapter`,
    `section`, `link`), `xlsx` (`workbook`, `sheet`, `range`, `formula`),
    `pptx` (`document`, `slide`); `pub`/`accdb` return an explicit
    `unsupported-format` diagnostic instead of guessing.
  - **text** — `sentence` segmentation and `line` ranges (coordinates, not nodes).
- **`kind` filter on `coordination_chain`.** Every node-returning action accepts
  an optional `kind` (trimmed, case-insensitive); a filter narrows traversal and
  returns an empty list rather than an error. Copy landed in both locales.
- **Directory layer.** Indexing `pkg/src/a.ts` creates `directory` nodes for `pkg`
  and `pkg/src` with `contains`/`part_of` edges, idempotent by handle and derived
  only from unambiguous workspace paths.
- **`NodeRecord`** (`src/shared/node-record.ts`): the canonical body-free record
  `{ path, charset, byte:{start,end}, line:{start,end}, fingerprint, dirty,
  summary, brief, description, reference, purpose, children }`, with `number`
  coordinates, a wire round-trip, and a caller-supplied inline depth limit.
- **New dependencies**: `fflate` and `fast-xml-parser`, bundled into the host and
  client artifacts (no runtime `require`).

### Changed

- **Direction invariant.** `part_of` (child→parent) is written only from proven
  evidence; `contains` (parent→child) is best-effort and may be partial. Generic
  `path`/`cycle` traversals skip directory endpoints unless a relation is named.
- **`SUMMARY.md` resolves to the book parser** through the registry's
  filename-first rule; `README.md` and other Markdown stay with Markdown.
- **`TexStatementKind` is an alias of `StatementKind`**, so the parser and the
  enum cannot drift.

### Fixed

- **Dynamic imports and `require` were dropped** when a declaration skipped its
  initializer; a bounded re-scan over the skipped token range restores them.
- **A crash in `handleDeclaration`** (raw token index used as a `sig` index) broke
  files with enough leading whitespace; spans now use the correct position while
  symbols keep the raw token index.
- **`test:tsc` fixture types** (nameless permission preset, `current()` returning
  `undefined`, `Forwarded` missing `model`/`temperature`) are corrected without
  weakening assertions.
- **Stale assertions across the parser suite** now match the new semantics: HTML
  never yields `article`, Markdown `#` always yields `chapter`, and the public
  export allowlist pins the new modules (including an intentionally empty class
  list for `node-record.ts`).

## [0.11.0] — 2026-10-18

### Added

- **Durable settings.** The page persists through the host's own override document
  `<database dir>/config.overrides.json`: a flat `{ "plan.threshold": 0.7 }` map
  written atomically beside the coordination database and merged over the profile
  config on the next start. `POST /config` reports `persisted: true` only when that
  document holds the applied paths. DSH's `ctx.settings.update` is deliberately not
  used — it accepts only `.volatile()` schemas, and a volatile node turns every
  parsed value into a reference wrapper this host cannot adopt.
- **Brand-aware cache profiles.** `src/host/model-brand.ts` classifies the host's
  `resolveModelInfo` identity (provider + model + display name + description) onto
  DeepSeek, OpenAI, Anthropic, Google, xAI, Moonshot, Qwen, Zhipu, Mistral, Meta or
  a conservative unknown profile. Each profile carries `automaticPrefixCache`,
  `explicitCacheBreakpoints`, `minPrefixTokens`, `effortBreaksCache` and
  `stripVolatileHelps`; an explicit-breakpoint family reports no local lever
  instead of pretending one exists.
- **Experimental cache proxy.** An opt-in provider adapter (`coordination-proxy`),
  registered through `ctx.llm.registerAdapter`, forwards each frozen request to the
  real provider after rebuilding it — the only point where the request is still an
  input. `GET /proxy/status` exposes counts and identities only.
- **Release scripts**: `upgrade.ps1` (version bump), `deprecate.ps1` (registry
  deprecation) and `publish.ps1`.

### Changed

- **Reasoning belongs to DSH.** `beginTurn` no longer seeds `scene.reasoningEffort`;
  the turn records what the session's own `requestHeader().config.reasoningEffort`
  carries, and the pipeline no longer reports effort/thinking as deferred gaps.
- **Every numeric control is a number field.** `Slider` is gone; weights and ratios
  use a `TextField type="number"`, and display is rounded to the row's `step`
  (0.01 → two decimals) while the wire keeps exact values.
- **The full-access confirmation is a modal.** An MUI `Dialog` above the tooltip
  layer replaces the inline banner that fought with tooltips and stole pointer
  events from the trigger.
- **The package manager is npm again.** `pnpm-lock.yaml` and
  `pnpm-workspace.yaml` are replaced by `package-lock.json` (lockfile v3); the
  release workflow installs with `npm ci` and caches with `cache: npm`; the
  README commands are `npm ci`, `npm run build`, `npm test` and `npm pack`. The
  pnpm `allowBuilds` allowlist is no longer needed, because npm runs install
  scripts by default.
- **`react-dom` is declared.** Material UI peers on `react-dom`, and npm's
  strict peer resolution refused to auto-install a React 19 `react-dom`
  against the React 18 `react` the module table provides. `react-dom@^18.2.0`
  is now a dependency, so the client bundle inlines the matching React 18 line.
- **The DSH peer range tracks new releases.** `^0.1.0-rc.7 || >=0.2.1-rc.2`
  replaces `^0.1.0-rc.7 || ^0.2.0-rc.0`, which cannot match `0.2.1-rc.2`: a
  SemVer range admits a pre-release only when some comparator repeats its
  `major.minor.patch` with a pre-release of its own, so `^0.2.0-rc.0` stops at
  0.2.0. The client half now compiles against the 0.2.1-rc.2 `-locale`,
  `-ui-settings`, `-ui-slots` and `-ui-conversation` packages the desktop
  runtime ships; `-ui-slots` no longer sits on the 0.1 line and
  `-ui-conversation` is no longer pinned to 0.1.0-rc.8.
  `@deepseek-ai/dsh-client-runtime` and `@deepseek-ai/dsh-host-webserver`
  publish no 0.2.x release, so their devDependencies stay at 0.1.0-rc.8 — a
  0.2.1 `host-webserver` makes the 0.1-line `dsh-client-connection` peer range
  unresolvable, so `npm ci` fails — while their peer ranges still accept the
  0.2.1+ runtime the host provides.

### Fixed

- **Settings writes failed for every row.** `persistConfig` read `ctx.settings`
  without injecting it, tripping Cordis's proxy guard; every `POST /config`
  answered 500. The port is resolved defensively, and persistence now goes through
  the override document.
- **The takeover gate never saw a request.** Both waterfalls were subscribed
  without `{ prepend: true }`, so DSH's own approval/question UI claimed them
  first. (`approval/request` is additionally rejected before the waterfall when the
  deployment approval policy is `never`.)
- **Permission labels showed raw keys.** A catalog returning `name` equal to
  `value` short-circuited the label fallback, so the dropdown showed `read-only`
  instead of 仅可查看. A name identical to the key is now treated as "no label".
- **The proxy adapter could not register.** The plain adapter object lacked
  `providerRetryPolicy`, `imageRequestPricing` and `imageRequestTarget`, which
  `registerAdapter` calls while validating a route. All four hooks are implemented
  and covered by a regression test.
- **Decimal noise in the settings page.** Renormalised weights printed
  `0.15000000000000002`; numbers are now rounded per row step for display only.

### Security

- The cache proxy holds no transport and no credential: it forwards through
  `ctx.llm.stream`, never reads `ctx.credentials`, and the module has no `fetch`,
  `http`, `https`, `net` or `WebSocket` surface. Tracing is structural only
  (provider, model, brand, counts, sizes), refusals name the route only, and only
  `deepseek*` providers are intercepted. Static-invariant tests scan the sources
  for forbidden surfaces.

## [0.10.0] — 2026-10-18

The settings surface, the file layer, the data-structure adoption pass and the
release packaging land together. This is the first version whose built package
is installable as a tarball; the raw `github:` source install remains
unsupported because `lib/` is not committed.

### Added

- **Settings catalog** — 151 controls in 13 groups covering all 155 non-secret
  config leaves exactly once (134 writable host rows). `GET /config` returns
  `{ values, defaults }`; `POST /config` accepts a flat dotted patch, validates
  type/range against the real Schemastery schema, applies live, re-resolves
  invariants (weight normalisation, alias mirror, forced flags, compaction
  clamps), rebuilds `TokenGovernor` when compaction changes, and best-effort
  persists via `ctx.settings.update`. Unknown keys, `databasePath` and
  `database` are rejected; forced/read-only/planned keys are reported as
  `ignored`.
- **Settings page** — MUI accordions (all default-expanded), List rows, six
  scene tables, checkbox/radio/slider/number controls, chips and a retry path.
  The profile nav row gets the Material `sync` glyph because the host shell only
  accepts `{id, order, label}` for a settings section. No composer theme change.
- **File layer** — `coordination_parse`, `coordination_describe`,
  `coordination_chain` and `coordination_read`: bounded parse service, durable
  node/edge/snapshot graph (schema 24), deterministic handles that survive a
  restart, host-only chain projection and the only content-returning tool.
  Parser depth/token/time/cache and dependency-graph caps, chain budgets and
  `tools.maxResultBytes` are live and retune an existing runtime; parser.enabled
  still gates registration. The workspace root comes from the tool option,
  service, host or sandbox policy before `process.cwd()`.
- **Turn pipeline** — normal `command=none` turns drive comprehension (using the
  turn's validation/interaction/scene), organization, plan creation/scoring and
  required Predict rows; scene policy is enforced where ports exist and deferred
  knobs are recorded as diagnostics. The pre-step hook is bounded and never
  blocks `next()`.
- **Phase freeze** — turn → profession, plan → validation, goal → interaction.
  Freezes are re-derived from the host each poll, disable the matching dropdown,
  keep it focusable with an explanatory aria-label/tooltip, and are enforced by
  `POST /selection` (`INVALID_STATE`) as well as the UI.
- **Domain extraction** — Book/Article/Part/Chapter/Section/Paragraph,
  Person/Venue, Condition, Sheet/Cell/Range, CSV/TSV, TeX proof status and
  parser-level domain metadata; body-free and additive to the P0 node model.
- **Data-structure adoption** — `LruList` memo, `BinaryHeap` selection with the
  old total order, shared `hashString`, `RedBlackTree` numeric agreement,
  `OrderedSet` first-seen dedupe and a `Queue` permission-command parser.
  Randomized reference tests and measured caveats are in
  `docs/data-structure-adoption-v24.md`.
- **Packaging** — `prepack` builds before `npm pack`; `npm run pack:check`
  verifies the four runtime files in the tarball and syntax-checks the host
  entry; a tag-triggered GitHub Actions workflow attaches the packed tarball to
  the release.

### Changed

- `parser.enabled`, all parser limits including depth/graph caps, all three
  `chain.*` controls and `tools.maxResultBytes` are writable host rows now that
  the runtime consumes them. Only `parser.enabled` still needs a re-registration
  to add/remove the tools; the other limits retune live.
- The six module-test config literals gained `ui.locale`, `compaction`, `parser`,
  `chain`, `tools` and `scenes`, so `npm run test:tsc` is clean again.

### Fixed

- Installing `github:eloyhere/deepseek-coordination` produced a five-file
  package with no `lib/index.mjs`, then failed at activation with
  `ERR_MODULE_NOT_FOUND`. The repository now ships a verified release tarball;
  raw git installs are documented as unsupported instead of failing silently.
- The `selectContext` heap has an explicit zero-token path and a randomized
  equivalence test, so it cannot strand acceptable candidates or reorder ties.
- Numeric agreement uses the exact predecessor/successor argmax proof, not an
  approximate sample; randomized brute-force comparison covers negatives and
  duplicates.

### Verification

`npm run typecheck` and `npm run test:tsc` are clean; `npm test` is **473 tests,
472 pass, 1 skipped (GC-only), 0 fail**; `npm run build` and
`npm run pack:check` (492,156-byte tarball) are green.

## [0.9.2] — 2026-10-18

### Fixed

- Two dropdown tooltips could remain on screen when an open dropdown was
  dismissed by clicking another dropdown. Each control still owns its MUI
  Tooltip and anchor (no synthetic anchor, no jitter), but a tiny
  `tooltipVisibility` store grants ownership to exactly one id; requesting
  another control closes the previous tooltip immediately. Click, selection,
  menu open, mouseout and mouseleave all release ownership, and the fade-out
  popper is pointer-transparent.

## [0.9.1] — 2026-10-18

### Fixed

- Composer tooltips disappeared and the dropdown row jittered after the global
  tooltip-host refactor. Reverted to one controlled MUI Tooltip per dropdown:
  the trigger keeps its own anchor, no fixed-position synthetic anchor is
  measured, so there is no layout loop. The first click still opens the menu
  (no state change on pointerdown/mousedown); click, selection, menu open,
  mouseout and mouseleave close the tooltip; placement is left/right; the exit
  is a 160 ms Fade and the popper is pointer-transparent.

## [0.9.0] — 2026-10-18

The plugin gains a shared algorithm library, a blueprint-only document model, and a
P0 text/dependency/import parser layer. The composer tooltips also stop overlapping
the open dropdown and now dismiss with a short fade.

### Added

- Shared data-structure library under `src/shared/`: hash/LRU, nodes, binary/B+/
  red-black trees, heaps, stack/deque/queue, ordered maps/sets/skip lists,
  AST/token stream, directed graph, trie, sparse grid. Every export documents
  time/space complexity; `docs/data-structures-report.md` is the adoption contract.
- P0 parser under `src/host/text/`: JS/TS/JSX imports/exports/require/symbols,
  CSS/HTML/Markdown references, TeX theorem/proof/label/math, generic formula
  extraction, dependency graph with topological order/cycle paths, bounded parse
  cache. Blueprint only: no body/content stored; flat `path/byteStart/byteEnd/
  lineStart/lineEnd/fingerprint/charset` metadata.
- `docs/domain-model-v24.md`: 39 concepts, 38 relations, Book/Article, Sheet/
  Formula, Statement/Condition/Require/Meet, Sign, Chain projection (host-only,
  depth ≤ 8, 50 links, ~1,500 tokens), versioned sources.
- `docs/complexity-audit-v24.md`: measured adoptions (indexed ordinal, grouped
  posterior query, batched blockedBy, bounded caches, line scanner memo).
- Tooltip UX: placement left/right, close on click/selection/mouseout/mouseleave,
  no first-click swallowing, fade-out transition, pointer-transparent popper.

### Changed

- `HashLruList`/`HashWeakLruList` are no longer exported; `lru.ts` owns the single
  canonical LRU and composes its variants. Architecture tests enforce the export
  surface, acyclic imports, and no duplicate LRU core.
- Complexity: unbounded provider/effort/compaction/selection caches are bounded;
  SQL uses indexed `MAX(ordinal)` and additive indexes; route ranking avoids N+1.
- 389 tests (388 pass, 1 GC-skip); `tsc` clean; host + client bundles build.

## [0.8.0] — 2026-10-18

Token pressure and human-in-the-loop decisions become first-class: the plugin now
asks DSH to compact when the context crosses a threshold, and intercepts approval
and question waterfalls with a React + Material UI takeover dialog.

### Added

- `TokenGovernor` ([src/host/token.ts](src/host/token.ts)): CJK-aware O(n) token
  estimation (bounded 256-entry memo), budget/threshold planning, O(n log k)
  value-per-token context selection with hash dedupe (no O(n²) MMR), EIG-gated
  retrieval, and a compaction policy. Auto-compaction calls DSH
  `compactIfNeeded('pressure' | 'context-overflow')` at `agent/pre-step` with a
  cooldown, per-session cap, timeout, and fail-safe delegation.
- `compaction` config + settings group: auto switch, 60/70/80/88% soft threshold,
  read-only hard threshold and reserve; `POST /config/compaction` hot-updates the
  live policy.
- Service-level takeover ([src/host/takeover-gate.ts](src/host/takeover-gate.ts)):
  `approval/request` and `user-questions/request` answerers, pending queue,
  `GET /takeover/pending`, `POST /takeover/answer`, `POST /takeover/cancel`.
  Timeout/abort/cancel delegates to `next()`; nothing is auto-approved.
- React + Material UI takeover dialog ([src/client/takeover.ts](src/client/takeover.ts)):
  approval (仅本次允许/拒绝/取消) and question (radio/checkbox/custom) forms,
  queue badge, focus-trapped, visibility-gated polling.
- Settings page rewritten into 7 groups / 28 rows with honest chips
  (本机/主机/强制/只读) and always-visible explanations; full-access permission
  now needs a second confirmation; `PROFESSION_LOCKED` opens a rebuild/abandon
  dialog backed by `POST /profession/rebuild` and `/profession/abandon`.
- v24 file-processing spec (`docs/file-processing-v24.md`):
  JS/TS + CSS/HTML/Markdown parsers, dependency/import graph, size and time caps.
- New `coordination_profession`, `coordination_professionlock` and
  `coordination_selection` tools, localized and re-registered on locale change.

### Verified

- `tsc -p tsconfig.json --noEmit`: clean.
- `npm test`: **263 / 263** passing.
- `tsdown`: host + client artifacts built.

## [0.7.0] — 2026-10-17

The coordination surface becomes a working host+client pipeline: the five composer
dropdowns persist through the host, a tooltip explains every control and option, and
the profession locks for the duration of a task.

### Added

- Host composition: `CoordinationService` on `ctx.coordination`, a coordination
  SQLite database, module wiring, a 60s cleanup effect, and an agent-turn lifecycle
  (`agent/pre-step` opens one locked Turn; `agent/turn-stopping` / `agent/error`
  close it).
- HTTP routes `/deepseek-coordination/{selection,presets,permission,locale,state,ping,echo}`.
  `GET/POST /selection` is the contract the composer actually uses.
- Per-scene execution policy and the v24 **写作 (writing)** scene between 对话 and
  办公: outline → draft → revision, quality score, no bash, optional web.
- All three validation levels search the web and run Bayesian prior/posterior
  updates: low 1×3 current turn, medium 2×5 current session, high 4×8 all local
  content, with high-scope global fusion.
- English/Chinese dictionaries following the DSH locale (`ctx.locale`), including
  tooltips, settings, errors and model-facing tool descriptions.
- 203 host tests (`npm test`), a shared in-memory fixture, and a `test:tsc` gate.

### Changed

- The fifth dropdown is 验证 (low / medium / high), not an ad-hoc 强度 selector.
- 情景 now has six options; the default stays 对话.
- Tooltips are on the trigger and on every option, from one shared copy source.
- The spec lives at `docs/deepseek-coordination-v24.md` (v23 + v24 revision).

## [0.6.5] — 2026-10-17

### Added

- A fourth selector after 情景: 强度, with the options low / medium / high (default medium). It
  belongs to the 工作流 group, so the switch that hides the coordination selectors hides it too.

## [0.6.4] — 2026-10-17

### Added

- A `工作流` switch in the `协调` settings page. It shows or hides the three coordination
  selectors (职能 / 交互 / 情景) in the composer tool row; off, that slot contributes nothing.
  The 权限接管 switch is independent: it still governs hiding the host's access-mode control and
  rendering the replacement dropdown. Both choices persist in `localStorage`; 工作流 defaults on.

## [0.6.3] — 2026-10-17

### Fixed

- The replacement permission dropdown offered guessed labels (只读 / 工作区可写 / 完全权限). The
  host's own menu shows 仅可查看 / 工作区内修改 / 完全权限, and the plugin now uses exactly those
  words. Only the labels are aligned: choosing an entry still dispatches nothing, because the
  `/permission` write path is exposed on `conversation.composer.bar`, not on the slot this
  plugin occupies.

## [0.6.2] — 2026-10-17

### Added

- 交互 gains a fifth option, 统筹, after 收束.

### Changed

- The replacement permission dropdown offers 只读 / 工作区可写 / 完全权限 instead of the single
  完全权限 fallback.

### Fixed

- The composer's "+" popover flashed and closed. The composer re-renders while that menu is open;
  this plugin re-rendered with it, and each render made emotion touch `<head>`, which the host
  treats as outside DOM mutation and closes the popover on. Both slot components are memoised and
  the `sx` object is hoisted so an unrelated re-render no longer regenerates a style rule.

## [0.6.1] — 2026-10-17

### Fixed

- The client half referenced `process`, so the browser threw "import failed: process is not
  defined" and the entire web boot failed ("1 entry did not activate"). MUI and emotion read
  `process.env.NODE_ENV`; the build now defines it (`define: { 'process.env.NODE_ENV':
  '"production"' }`), which also lets the bundler drop the development branches.
- Client bundle: 748.89 kB → 525.35 kB (155.85 → 113.72 kB gzip) as a side effect.

## [0.6.0] — 2026-10-17

The widgets move to Material UI: `@mui/material@9.5.0` with `@emotion/react` and
`@emotion/styled`, rendered through a local `ThemeProvider` so the plugin never reaches into the
host's own theme.

### Added

- MUI `Select`/`MenuItem` for the three selectors and MUI `Switch` for the takeover switch.

### Changed

- `@mui/material` and emotion are bundled into `lib/client.js` (`alwaysBundle`): they are not in
  the host module table. Bundle size 12.80 kB → 748.89 kB (4.56 → 155.85 kB gzip).
- MUI's generics reject this plugin's event shapes, so the two components are narrowed to the
  props actually passed; the runtime components are unchanged.

## [0.5.0] — 2026-10-17

MDUI out, plain React in. The one UI framework the host guarantees is React itself (it arrives
through the module table), so the widgets no longer need a third-party kit.

### Changed

- The dropdowns and the takeover switch are React components owned by this plugin; the popup is
  drawn here (hover state on the trigger, 10px corner radius) instead of by the OS.
- Widget CSS is a string injected once through `ctx.effect`, so the plugin ships no stylesheet
  asset and the build needs no copy step.
- `pnpm build` is a single `tsdown` run again; the host half serves no static files.

### Removed

- `mdui@2.1.5`, `scripts/copy-mdui.mjs`, `lib/static/`, and the `/static/*` route.

## [0.4.0] — 2026-10-17

Angular out, MDUI 2 in. Angular needed a second toolchain (a separate `ng build`, its own
tsconfig, a static-served element bundle) and pinned the plugin to a TypeScript range; MDUI 2 is
framework-agnostic web components, so the widgets are now plain custom elements the React client
half renders directly.

### Added

- `<mdui-switch>` for the permission-takeover switch and `<mdui-select>` / `<mdui-menu-item>` for
  the three selectors, with `mdui@2.1.5`'s component JS bundled into `lib/client.js`.
- `scripts/copy-mdui.mjs`: copies MDUI's stylesheet to `lib/static/mdui.css`, served by the host
  half at `/deepseek-coordination/static/` — version-locked to the bundled JS, no CDN and no
  network requirement.

### Changed

- The `协调` settings page now holds **only** the takeover switch; the selectors live in the
  composer toolbar alone.
- The host half's static route moved from `/elements/*` to `/static/*`; `files` ships `lib/static`
  instead of `lib/elements`.
- `pnpm build` is `tsdown` plus the stylesheet copy; the `build:elements` / `typecheck:elements`
  scripts are gone.

### Removed

- `@angular/core`, `@angular/common`, `@angular/platform-browser`, `@angular/elements`, `rxjs`,
  `tslib`, and the build-side `@angular/cli`, `@angular/build`, `@angular/compiler`,
  `@angular/compiler-cli`.
- `angular.json`, `tsconfig.elements.json`, and `src/elements/**` (the custom element that
  wrapped the three selectors).

## [0.3.0] — 2026-10-17

The plugin grows its first real UI: an Angular custom element mounted into the DSH Web host,
plus the permission takeover of the composer's access-mode control.

### Added

- **Angular Elements app** (`src/elements/`, built to `lib/elements/browser/`): a zoneless,
  standalone Angular 21 component defined as `<dsh-coordination-controls>`. It renders the three
  coordination selectors left to right — 职能 (决策/成果/资源/人员/任职/执行), 交互
  (感情/思维/启发/收束), and 情景 (对话/办公/研究/工程/迭代) — and, when takeover is on, the
  replacement permission dropdown ahead of them.
- **`协调` settings section** (`settings.section`): the permission-takeover switch, the same
  selectors, and Material Symbols (Google Fonts) iconography.
- **Composer mount** (`conversation.input.left`): the element is injected into the free space of
  the composer tool row — the region marked green in the review mock.
- **Permission takeover**: with the switch on, an injected rule hides the host's access-mode
  control (`button[aria-label^="访问模式"]` / `^="Access mode"`) — the blue region — and the
  element renders the replacement dropdown in its place. The choice persists in `localStorage`.
- Host route `GET /deepseek-coordination/elements/*` serving the built bundle from package files,
  path-traversal guarded.

### Changed

- `pnpm build` now runs the Angular element build and the tsdown plugin build in one step
  (`build:elements` / `build:plugin` remain available separately).
- `files` ships `lib/elements`, so an installed copy carries the Angular bundle the host route
  serves; without it the composer mount would load a 404.
- `pnpm-workspace.yaml` allowlists the toolchain's build scripts (esbuild needs its postinstall);
  pnpm 10+ no longer reads the `pnpm` field in `package.json`.

### Known issues

- The replacement dropdown's preset list is a fallback (`完全权限`) until the host's real preset
  inventory is wired through the `permissions` attribute.
- The takeover selector keys off the host control's accessible name; a DSH release that renames
  the label breaks the hide rule until the selector is updated.
- Verified by type check, both builds, a route smoke test and a packed-tarball listing — **not**
  yet in a running DSH profile, so the visual result is unconfirmed.

## [0.2.0] — 2026-10-17

The repository becomes a DeepSeek Harness plugin **bundle**: a dual-face Cordis plugin with a
host half (route surface) and a client half (settings page).

### Added

- Bundle manifest: `dsh.bundle.patch` pointing at `cordis.patch.yml`, `dsh.client`
  (`platform: web`, `immediately: true`, module-table `inject`), and a dual `exports` map
  (`.`, `./client`, `./package.json`) with `main`/`types` on the built host artifact.
- `cordis.patch.yml` — the layer that inserts the `deepseek-coordination` row into a profile's
  bundle roster.
- Dual-face source layout: `src/index.ts` (host half — a `webServer` prefix route at
  `/deepseek-coordination` exposing `ping` and `echo`) and `src/client/index.ts` (client half —
  `zh`/`en` locale dictionaries plus a `settings.section` page that probes the host route).
- `tsdown.config.ts` — two build targets: host as ESM (`lib/index.mjs` + `.d.mts`) and client as
  CJS (`lib/client.js`) wrapped in `window.__ModuleLoader__.load()`, with `neverBundle` rules for
  the host process and the browser module table.
- `tsconfig.json` for type checking only (`noEmit`), and the `build`, `typecheck` and
  `pack:check` scripts.

### Changed

- Version `0.2.0`. The package shape is incompatible with `0.1.9` — entry points, `files` and the
  delivered artifacts all differ, so a minor bump is the semver-correct signal for a `0.x` line.
- Toolchain moved from Vite to `tsdown`, with the DSH client packages declared as both
  `peerDependencies` and `devDependencies` so the plugin shares the host's instances.
- `.gitignore` now ignores `lib/` (build output) instead of `dist/`.

### Removed

- The standalone Vite SPA scaffold introduced in `87ddab9`: `index.html`, `src/main.ts`,
  `src/counter.ts`, `src/style.css`, `src/assets/`, `public/`, the Vite dependency and its
  lockfile.
- The `os` and `bin` fields of the previous manifest, which described the removed `dsh-os`
  launchers; the plugin is platform-agnostic.

### Known issues

- The halves are a scaffold: `ping` and `echo` are the entire host surface, and the settings page
  only reports host liveness. No functional capability is implemented yet.
- Dependency ranges mirror the DSH plugin starter template (`@deepseek-ai/cordis` `^4.0.1`, the
  `@deepseek-ai/dsh-*` client packages `^0.1.0-rc.7`). Re-check them against the DSH release being
  targeted before publishing.
- `engines.dsh` is deliberately omitted, so installation validates the `@deepseek-ai/dsh*` peer
  ranges instead of a declared DSH range.

## [0.1.9] — 2026-10-13

### Fixed

- A string target was read as the wildcard, which disabled every scoped permission rule
  (`b7e02b0`).
- Version bumped to `0.1.9` for that fix (`3ba4a45`).

## [0.1.8] — 2026-10-13

### Added

- The approval seam, wired end to end (`8ee68dd`).

### Fixed

- Stored permission rules were never enforced; they now actually apply (`8ee68dd`).

## [0.1.7] — 2026-10-13

### Fixed

- Activation faults that shipped in `0.1.5` and `0.1.6` (`0a2c2c0`). Two Cordis behaviours every
  mock in the repository was too friendly to reproduce: a row that declares no config receives
  `null` rather than `undefined`, so a `config = {}` default never fires; and an undeclared
  service throws when read through the enforcing proxy, so a `typeof ctx.x?.y === 'function'`
  guard was itself the throwing statement. Guarded in all five entry points.

## [0.1.6] — 2026-10-13

### Fixed

- The tool description never named the tool itself, so the model could not select it
  (`42ff514`).

## [0.1.5] — 2026-10-13

### Added

- The workflow row: intent-first planning (`intake → plan → choose → run`) exposed as the
  `workflow_plan` tool, plus a system-prompt section kept constant so the provider prefix stays
  cached.
- Caching measured rather than asserted: four workflow calls at a 96.6% mean prefix-cache hit,
  with four tool calls and one human interaction on the unavoidable path (`b29c0e3`).

### Changed

- `0.1.3` and `0.1.4` were internal to the checkout and never published; `0.1.5` is the next
  published release after `0.1.2`.

## [0.1.2] — 2026-10-13

### Fixed

- `permission list`, `permission audit` and `permission query` returned
  `E_INTERNAL  The property 'empty' cannot be found on this object` whenever `permission.json`
  did not exist — the state of every installed copy, since the package ships no such file. Under
  `Set-StrictMode -Version Latest` the guard performed the throwing read inside its own test; the
  read now goes through `PSObject.Properties`, a dictionary lookup rather than a property read
  (`e4fade7`).

## [0.1.0 – 0.1.1] — 2026-10-13

Initial publication, preceded by the build-out that began on 2026-10-12 (`c2dae0c`). Releases
`0.1.0` and `0.1.1` were published in the same window, so their boundaries are recorded together.

### Added

- Cross-platform atomic OS-interaction surface: one argument-stable verb set over `file`,
  `environment`, `task`, `service`, `system`, `permission`, `execute`, `window`, `screenshot`,
  `clipboard`, `wait`, `mouse`, `keyboard`, `text` and `structure`, each verb returning a single
  JSON envelope with byte-exact charset, BOM and line-ending handling.
- Native Windows implementation through PowerShell 5.1 (`Add-Type` P/Invoke), a PowerShell 7.6
  port of all 16 modules, and a POSIX implementation — 16 mirrored module pairs, assembled into
  one self-contained artefact per platform by a deterministic build.
- DSH plugin entry points, the bundle patch, and the web client.
- Conformance, encoding, golden-case, permission, plugin, activation, takeover and workflow test
  suites, plus packaging and bundle verification tools.
- Rewritten English README, shipped inside `0.1.1` (`8b8a808`).

### Fixed

- Defects found before publication (`faaa0b7`): `dsh-os7.ps1` was missing from the packed `files`
  list although the plugin resolves that exact name for the 7.6 edition, which would have broken
  every installed copy while working in the checkout; `--encoding` on the Windows batch verbs was
  inert because the computed encoding object was never applied; `Invoke-OneShellCommand` never set
  `StandardOutputEncoding`.
- Version bumped to `0.1.1` (`69a9f61`).

## References

- Repository: <https://github.com/eloyhere/deepseek-coordination>
- Tags: `v0.1.5`, `v0.1.6`, `v0.1.7`, `v0.1.8`, `v0.1.9`
- Last commit of the dsh-os tree: `3ba4a45`
- First commit: `c2dae0c` (2026-10-12)





















