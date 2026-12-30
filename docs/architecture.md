# Enso — vision and architecture

**Status:** foundational. Written 2026-09-03; runtime and control-plane sections rewritten 2026-09-09
after the #103 freeze, from the code (#102). This is the document a fresh session reads first.

Research that informs these decisions lives in [`concepts/`](./concepts/) — documents on boundaries,
tooling, failure modes, prompt caching, support systems, provider auth, and what to harvest from prior
projects. This document is the *shape*; those are the *why*.

---

## What this is, in one paragraph

Enso is a **pi package** that provides **two surfaces over one agent loop**. pi owns the loop,
the providers, sessions, and compaction. Enso adds tools, guards, state, and skills as
extensions, and presents them through a terminal UI and a web application. Neither surface has its own
brain; both are clients of the same package running against the same pi.

---

## The stance that everything else follows from

**pi owns the loop. There is no second agent.**

Every temptation to build a competing loop — in the web backend, in a worker, in the chat framework —
is refused. The web app is a client. The TUI is a client. An extension is a participant in pi's loop,
never a replacement for it.

This is what makes the whole plan tractable: features are written once as extensions and work in both
surfaces, because they talk to pi's event and tool APIs rather than to a UI.

---

## Runtime shape

Two hosts, one package, shared on-disk state.

```mermaid
graph LR
  subgraph termhost["Host A — terminal"]
    PITUI["pi CLI + TUI"]
  end

  subgraph webhost["Host B — web server (Bun)"]
    SDK["pi SDK, embedded<br/>AgentHost · one AgentSession per thread"]
    REG["thread registry<br/>busy · generation · idle disposal"]
    HTTP["HTTP<br/>prompt · follow (SSE) · dialog · abort"]
  end

  PKG["<b>Enso</b> pi package<br/>extensions · skills · prompts · themes"]
  STATE[("pi session logs<br/>+ <b>~/.enso/</b> config · secrets")]
  BROWSER["browser<br/>TanStack AI (state) · ai-elements (presentation)"]

  PKG --> PITUI
  PKG --> SDK
  PITUI <--> STATE
  SDK <--> STATE
  SDK --> REG --> HTTP
  HTTP <--> BROWSER
```

**Why the web host embeds the SDK rather than driving pi over a chat protocol (#69, #112).** The context
pane has to read the entry array; a run has to outlive the request that started it; a second tab has to
see the first tab's run. Chat protocols (ACP, AG-UI) carry chat, tool calls and interrupts — not
entries, partial tool output, mode, usage or queue state. So the backend embeds pi and speaks its own
wire; the browser derives whatever its renderer wants in memory. Details under *The control plane*.

**Why state is files, not a service.** pi's session log is the durable record and both hosts read it;
`ENSO_HOME` (`~/.enso`, #421) holds harness state and secrets. A service later becomes an optimisation for push (live
alerts) rather than a migration — see *Persistence* below for the one rule this imposes today.

---

## Ownership boundary

```mermaid
graph TB
  subgraph pi["pi — vendor, pinned"]
    L["agent loop"]
    P["providers (60+)"]
    S["sessions · branching · compaction"]
    BT["built-in tools<br/>bash · read · write · edit · grep · find · ls"]
    EV["extension events<br/>tool_call · tool_result · before_agent_start<br/>before_provider_request · session_before_compact"]
  end

  subgraph Enso["Enso — ours"]
    G["guards<br/>path confinement · bash timeout<br/>secret denial · egress"]
    T["tools<br/>ask · git · issues · ci · logs<br/>notes · memory · health"]
    R["renderers<br/>per surface, over one payload"]
    ST["state<br/>~/.enso/ files"]
    SK["skills · prompts"]
  end

  EV --> G
  EV --> T
  BT -.->|"tool_call · first block final"| G
  T --> ST
  T --> R
```

**Guards veto calls to built-ins; they never replace them.** The guard registers no tool at all — in
this repository `registerTool` is called only under `extensions/ask-user/`, `extensions/incident-report/`,
`extensions/web-fetch/` and `extensions/web-search/`, and each of those adds a *new* tool. The guard is one additive `tool_call` handler
(`extensions/guards/index.ts`, decision header *WHY A `tool_call` HANDLER RATHER THAN A TOOL OVERRIDE*):
every extension's handlers run and pi returns on the first `block`, so a denial here is final **whatever
the load order**. An override of `write` would be the opposite — safe only while this package loads first.
What load order therefore decides is the logging configurator
([boot and launchers](./flows/boot-and-launchers.md) invariant 2, `extensions/logging/index.ts`), not the
guard's verdict. ⚠ Tool *identity* is asserted nowhere: a vendor extension registering `write` would
shadow pi's built-in (registered tools are merged over the built-in definitions, first registration per
name winning) and no check in this repository would report it. What survives that case is the veto — the
guard sees the call under that name and gates it exactly as before — which is why the guard, and not the
manifest's order, is the property this boundary rests on.

**What the guard asserts at startup, and what it does not.** At every start it checks that the five
tool names its policy gates (`read`, `write`, `edit`, `bash`, `powershell`) are present in the runtime's live
tool list, pi's `getAllTools()` — `verifyPolicyToolNames` in `harness/core/guard-session.ts`. Presence, not identity: it
catches an upstream rename that would otherwise turn the guard into a silent no-op, and says nothing about
whose implementation answers the name. It never throws — a throwing `session_start` handler wedges print
mode — and a mismatch fails closed by denying every subsequent tool call instead.

<!-- test: packages/harness/extensions/guards/__tests__/guards.test.ts#⚠ the guard registers no tool: it participates through tool_call only, so no load order can un-guard it -->
<!-- test: packages/harness/extensions/guards/__tests__/guards.test.ts#a policy tool missing from pi's registry denies every subsequent call, naming it -->

**The boundary is enforced twice, by two sensors.** The vendor gate (`test/vendor-gate.test.ts`, #145)
reads *text*: `@earendil-works/*` is imported, and a vendor extension is named, only under `web/src/host/`
and `harness/extensions/`. `.fallowrc.jsonc` → `boundaries` (#173) reads the *import graph*: the zone
table below is the target layout of the re-cut (workstream 9), and a crossing it reports is either a
planned move or a numbered leak. The graph catches what a text scan cannot — a re-export chain, a
type-only import, a barrel that leaks a zone; the text scan catches what a graph cannot — a vendor's
*name* in a string. Neither replaces the other. A zone is a directory glob, so "may import the
runtime" is not a zone rule; that stays the text scan's. `allowTypeOnly` is granted nowhere: a
type-only crossing is still a dependency.

| Zone | Directory | May import (ours) |
|---|---|---|
| `core-tests` | `packages/core/src/__tests__/` | `core`, `test-support` |
| `core` | `packages/core/src/` (all else) | nothing |
| `test-support` | `packages/test-support/` | `core` |
| `harness-core` | `packages/harness/core/` | `core` |
| `judge-backends` | `packages/harness/extensions/guards/judge-backends.ts` | `core` |
| `harness-extension-tests` | `packages/harness/extensions/**/__tests__/` | `harness-extensions`, `core`, `harness-core`, `judge-backends`, `test-support` |
| `harness-extensions` | `packages/harness/extensions/` (all else) | `core`, `harness-core`, `judge-backends` |
| `host-tests` | `packages/web/src/host/**/__tests__/` | `host`, `core`, `test-support` |
| `page-follow-tests` | `packages/web/src/server/__tests__/follow-page.test.ts` | `server-tests`, `server`, `browser`, `host`, `core`, `test-support` |
| `server-tests` | `packages/web/src/server/**/__tests__/` | `server`, `core`, `host`, `test-support` |
| `browser-tests` | `packages/web/src/**/__tests__/` | `browser`, `core`, `test-support` |
| `host` | `packages/web/src/host/` (all else) | `core` |
| `server` | `packages/web/src/server/` (all else) | `core`, `host` |
| `browser` | `packages/web/src/` (all else) | `core` |
| `site-base` | `scripts/docs/site-base.ts` | nothing |
| `corpus-shapes` | `scripts/corpus-shapes.ts` | `core`, `harness-core` |
| `scripts-tests` | `scripts/__tests__/` | `scripts`, `core`, `site-base`, `judge-backends`, `corpus-shapes`, `test-support` |
| `scripts` | `scripts/` (all else) | `core`, `site-base`, `judge-backends`, `corpus-shapes` |
| `test` | `test/`, `packages/web/e2e/` | `core`, `harness-core`, `harness-extensions`, `judge-backends`, `host`, `host-tests`, `server`, `browser`, `scripts`, `corpus-shapes` |
| `site` | `site/` | `site-base` |

Dogfood Arena lives outside this repository, in `dopamine911/dogfood-arena`: it tests Enso from
outside through a pinned submodule, imports only `@enso/core`, and is not part of Enso's gate. It
consumes `ENSO_UI_EVENTS`, `THREAD_STATUS_WORDS` and core's readers, so a change to those is a
heads-up for the arena, not a blocker.

A package's tests are a zone of their own, listed before the package's zone because a file is in
the first zone that matches: a test may import what the code it tests may, plus `test-support`, the
tests' shared helpers (#951), which production code may not.

Every owned source file must fall in a zone (`coverage.requireAllFiles`; `index.html` is the one
excused file). The storage seam is a forbidden call: `SessionManager.*` from `server` or `browser`
is a finding, beside `no-duplicate-paths`. Severity is `error`: the day-one list (five crossings, all in
the then `rpc/`, recorded on #173) was emptied by moving the files, not by widening a rule.

---

## The control plane

The human-facing layer that creates, inspects, switches between and manipulates pi-backed threads
while pi stays authoritative for execution (#103). Proven viable 2026-09-09 (two receipt runs, second
clean) and frozen; this section is written from the code that passed.

### Nouns

One id, and a strict rule about what to call it. **`thread`** is the noun for the id everywhere it
crosses — routes, browser, wire types. **`session`** is reserved for pi's durable log and pi's own
types (`SessionManager`, `AgentSession`). Before this was written the word carried four
meanings; the Enso-owned names that said "session" and meant "thread" were renamed in #165, and
`test/glossary-gate.test.ts` keeps them from coming back.

[`glossary.md`](./glossary.md) is the authority for every word (#161): this table is the identity
half of its *Thread* domain, kept here because the control plane is read from this page. Its six
domains — Thread, Control, Permission, Observation, Record, Surface — follow invariant 2 below (a
route tells the runtime; the feed ends the run); the renames owed are its *Retired* table; the map
from our words to the vendors' is its vendor map, the one place it names them.

| Noun | Meaning | Id | Minted by | Owner, lifetime |
|---|---|---|---|---|
| **project** | a directory threads run in (#395) | `projectId` (its canonical path, hashed) | the launch directory (`EnsoServerOptions.cwd`), or registered from Enso's page after the standing refusals — and under a root, when the user's config declares any (#866) | the registration; many threads per project, many projects per server |
| **thread** | one conversation | `threadId`, UUID-shaped (`isEnsoThreadId`) | the browser (`crypto.randomUUID()`), or reused from a stored log on resume | the registry's `ThreadEntry` while live; the id outlives it |
| **pi session** | pi's append-only log, and the live `AgentSession` over it | **the same string as `threadId`** (#95) | pi, under the browser's id | 1:1 with the thread; the log outlives everything |
| **run** | one acquisition of a thread: prompt admission → `agent_settled`. Not one prompt — prompts during a run queue into it (#75) | `generation`, per thread, monotonic for the server's lifetime | `acquire()` | the lease; released by the settle observer, or on acceptance where acceptance IS completion (an extension command, a mode change); never by a returning prompt |
| **generation** | the run's number: the stale-lease fence, and the receipt the browser compares against | integer, memory only — **resets when the server restarts**, which is what "lost session" means | server | — |
| **follow** | one browser subscription to a thread: snapshot, then observations with `seq`, then status | none; per page, per thread | `createFollowConnection` | the page |
| **messageId** | one prompt admission; how a `prompt-rejected` names its prompt | UUID | the prompt route | one receipt |
| **dialog** | a question pi is blocked on | `id` from the asking extension | pi | pi's `openDialogs()`; the browser holds one slot (#114) |
| **branch** | pi's root→leaf entry chain, carried verbatim | entry `id`/`parentId` | pi | pi |
| **fork** | pi's `/fork`: a new log whose header names `parentSession` | pi session id | pi | pi |

The comparison with deepseek-harness's vocabulary (#102, #109) lives in the glossary's vendor map.

### Lifecycles

**A thread on the server** (`thread-registry.ts`). Two states while live, and a parked question is
*busy* — there is no third state, matching dsh's `idle | running` with questions beside it.

```mermaid
stateDiagram-v2
  [*] --> idle: acquire() builds the pi session
  idle --> busy: acquire() · generation++ · awaits any abort in flight — POST …/prompt, and POST …/mode, the other acquiring route
  busy --> idle: agent_settled → release() · idle timer armed (30 min)
  busy --> idle: acceptance IS completion → release() with no settle — an extension command, and the mode route
  busy --> busy: POST …/prompt → queued behind the run, listed for every follower (#75)
  busy --> busy: POST …/abort → pi's queue cleared, texts back to the stopping tab (#75) · pi.abort() · settle still ends it
  busy --> busy: POST …/mode → told to the runtime at once, governs the run's next tool call (#618) · 409 only while a restore or delete holds the thread
  idle --> [*]: idle timer → dispose · generation counter kept
```

**A run in the browser** (`follow-connection.ts`). Opened by a receipt (own prompt) or by a status
frame that says busy with no run to match (another tab's — `external-<generation>`). Closed by the
feed's `settled` + `status` for every run the server took, and by the returning POST only where no
frame ever will — see invariant 1. A dropped follow is said as a chunk (`follow-ended`) so the page
can say so; the next follow's snapshot is the resync (#103, #114). A page that stops APPLYING the
follow — a throw while handling a chunk ends TanStack's subscription — closes the socket and says so
too: a warning naming the chunk, and the exception in the run alert and the log
(`follow-connection.ts#consumerStopped`, #915). Before that it kept reading a live follow it no
longer applied, with nothing said. Whatever else breaks between the wire and the screen, the page
checks itself from outside the pipeline (#919, `page-health.ts`): a chunk held by the client past
~10 s (the hand-over watchdog), the server's `/api/stored-threads` row moving on while the page
applied nothing (`page-behind-check.ts`, against `FollowConnection.appliedAt`), a pane's error
boundary, and `window`'s `error`/`unhandledrejection`. Each is logged with the thread and the
page, and raises one banner with Reload, which keeps every composer's draft (`page-reload.ts`).
An `error` event with no error object (another origin's "Script error.", or a nullish `throw null`)
is only logged, with no banner: the event cannot say it was the page's, so the page's own nullish
throw is unbannered as the cost. Any other throw, `throw 'boom'` included, raises the banner. Never
an automatic reload: it could cut someone off mid-answer.

**A dialog.** pi blocks; the follow carries a blocking `extension-ui-request`; an answer is `POST …/dialog`, validated
against the question (#112); every settle path — answered, cancelled, timeout, abort — emits
`dialog-settled` from the host so every follower drops the card (#114). The snapshot lists every open
question so a reconnect renders the card at once.

### Invariants — the sentences every receipt was checked against

1. **The feed is the only source of run state in the browser.** No click and no timer closes a run,
   and nothing the server took as a run ends on a returning POST — with one designed exception: a
   run so quick that the status which ended it arrived before its receipt did is closed by that
   receipt, off feed state already seen (`follow-connection.ts#send`, the fast slash-command case;
   `docs/flows/prompt-run-settle.md` pins it). A prompt that never became a run — a refused image,
   an unreachable or refusing POST, an unreadable receipt, a rejection that beat its own receipt —
   is opened and closed on this side, because no frame will ever name it; and a follow that drops
   closes what is still open as an error rather than leaving it hanging (`follow-connection.ts#followClosed`).
   This is why abort (#116), dialogs (#113, #114) and resume (#95) landed without regressions: each
   added a unary route and changed nothing about how a run ends.
2. **A route tells pi; the feed ends the run.** Four control routes, each answering before its effect
   is visible: `prompt` at admission (202 + receipt), `abort` 200 with the queue it handed back
   (`EnsoAbortReceipt`, #116 / #75) once pi was told, `dialog` 204 when the question was spent, and
   `mode` 204 once the runtime was told — during a run too, where the change governs the run's next
   tool call rather than waiting behind it (#618); 409 only when the host refuses it (a restore or a
   delete holds the thread), and 422 for a mode the thread does not offer (`server/follow.ts#changeThreadMode`).
   Their effects arrive on the follow for every follower alike. `mode` is also the second route that
   ACQUIRES an idle thread ([`routes.md`](./reference/routes.md): *Builds / acquires? yes*), which is why the rule is
   not "a route never releases": the settle observer ends a *run*, and a route releases where
   acceptance IS completion — an extension command (`server/follow.ts#promptThread`, on `onAccepted`) and a
   mode change (`#changeThreadMode`, likewise) — or where the prompt was refused before it became one.
3. **The snapshot is the resync.** Nothing is replayed by cursor; a follow opens with the thread as of
   `asOfSeq` and continues from there.
4. **One live writer per pi session id.** pi appends with no lock. Within the web server the registry
   serialises writers (one `ThreadEntry` per id). Across processes — TUI and web resuming the same id
   in the same cwd — nothing does, and each process's in-memory branch would fork the log silently.
   Rule, not code, until it is needed.
5. **Never present a control as working when it is not.** A stop button that stops nothing is removed
   rather than left (#103 receipt); a mode select that is unsure says `unknown`; a debug pane names a
   MISMATCH between what the page believes and what the server holds instead of hiding one.

### Persistence

**The storage seam is `AgentHost`** (`packages/web/src/host/agent-host.ts`), over `ThreadLog`
(`packages/web/src/host/thread-log.ts`, #801): the only file that touches `SessionManager` or the
session file's contents. The host reads and writes every thread's log through `ThreadLog`, in our words.
`@enso/core` and the browser never see a path except as debug text. Keep it so — this is the state
abstraction #102 §1 asks for, and it costs one test.

What is durable, and where:

| Artefact | Key | Writer | Read |
|---|---|---|---|
| pi session log, `<timestamp>_<threadId>.jsonl` under the project's folder — `ENSO_HOME/projects/<projectIdOf(cwd)>/sessions/` (#552; `projectIdOf` is sixteen hex digits of the real path's SHA-256, `projects.json` the only id↔path map) | thread id | pi — **lazily**: `sessionFile` is null until pi's first flush; the host writes a fork's first file itself when its branch holds no assistant reply, which pi would never flush (#433). The web host and `bun run enso` (`PI_CODING_AGENT_SESSION_DIR`) both file there; a launch first moves the sessions pi filed by encoded cwd under `ENSO_HOME/pi-agent/sessions/` into their folders, never over an existing file, and leaves alone those whose directory is gone | live from the hosted session when the thread is live; cold from the file otherwise; messages are rebuilt from entries on every cold read, so a mapper change applies retroactively. The listing is pi's `listAll` over every project folder and over pi's own session directories, a fork's parent resolved by path, then by file name (the migration moves the parent) |
| the `active_agent` custom entry in that log (the permission mode) | — | Enso's permission-modes extension, on `/<mode>` or `/mode` (#496) | `recordedPermissionMode(entries)`: the last one among the session's entries wins, in file order, the walk the permission engine makes; re-read on every call, never cached (#84, #95, #496) |
| the guards' `enso-guard-denial` custom entry in that log | the refused call's `toolCallId` | the guards extension, on every denial (#387) | live as a `custom-entry` observation; cold, `transcript-to-messages.ts` joins it onto its tool result — what tells a refusal from a failed command after a reload |
| the `enso-run-context` custom entry in that log | — | the `run-context` extension, at a prompt's run start — and at a Continue's `agent_start`, carrying the last record's skills and context files since the transcript's sections are what it runs under (#445) — only when a field differs from the branch's last one (#435); since #551 the tree's snapshot hash is one of the fields, so an edited tree between runs is a new record and an idle one is none | the newest on the branch is the fork point's run context (`GET …/manifest`, the debug drawer) — `null` when it does not read; hashes and paths only, never a file body; pi's context builder skips it |
| the `enso-system-prompt` custom entry in that log | — | the host, when the launch panel's configure chooses a library prompt (#877) — or `null`, pi's default, over one an earlier refused Start applied — before the first request (#443) | at session build by the web host (`host/system-prompt.ts`), and at every run start on every surface by the harness's `system-prompt` extension — so a resume and a fork keep the prompt they started with, in the web and in the terminal alike; the last one counts, `null` reads as the runtime's default; one that does not read refuses the web's build, and in the terminal is said in an error notice — never the runtime's default in silence |
| the `enso-incident-opened`, `enso-incident-resolved`, `enso-incident-report` and `enso-incident-report-missing` custom entries in that log | the incident's id | the guards extension opens one when the risk reaches `incident` (#466); the host's resolve route appends a resolution (#466); the `incident-report` extension appends the agent's report, or that none was filed (#467) | folded by `@enso/core`'s `sessionIncidentsOf` — by the guard at every session start (so a restart never lifts a suspension), by the server for the snapshot, by the page live; the report attaches beside the record and never changes it; a fork carries an open one forward as a new opening naming its source |
| `ENSO_HOME/config.json`'s `security` section | — | operator — `security.judge` is **user-only** (a trusted project's is ignored with a notice); a trusted project's approved `security.incidents` may only **tighten** it, and what would loosen it is ignored with a notice (#753) | read at every session start by the guard (`security.incidents`: halting and the risk thresholds, #466, tightened by the project's approved shared tier once trusted, `sessionIncidentPolicy`), and by the server for the replayed risk (the user's alone) |
| `ENSO_HOME/config.json` (the user's; absent is the defaults) | — | operator | once per session, at its start; a file that is there and unreadable fails closed (#59, #421) |
| `<project>/.enso/config.json` (a project's shared tier, committed with it, over the user's) | — | the project; its `threads` keys also by the project page (`PUT /api/projects/:projectId/settings`, #754) | once per session, only once the project is trusted, and **only as approved** (#753, `ENSO_HOME/projects/<id>/config-approvals.json`): a file changed since its approval leaves the approved text applying, one never approved applies nothing, and the thread is told which; in a thread's tree the tree's copy is held to its project's approval. Merged over the user's — lists combine, `projects.roots`, `claudeCode` and `security` are kept out (#421, #466, #925); `security.incidents` tightens the guard's policy instead (#753). `threads` (tree mode, files to copy, setup commands) is resolved per key by tier instead — local > shared > user > default, a list REPLACING the tier below's — from the project's path, never a thread's tree, read fresh at every new tree and every page load (#754), as approved (#753) |
| `<project>/.enso/config.local.json` (a project's local tier: one person's, gitignored) | — | the operator, or the project page (#754) | its `threads` keys, over the shared tier's, once the project is trusted (#754), as approved (#753). A tier file that is a link, a FIFO, over 64 KiB or not a config Enso reads cannot be approved, is said on the page, and is never overwritten |
| `ENSO_HOME/projects/<id>/config-approvals.json` (#753) | the tier (`shared`, `local`) | the project page: **Approve** (`PUT /api/projects/:projectId/config-approval`, naming the file's SHA-256 as reviewed — a file changed since is a 409) and a Worktrees save, which approves what it writes; written whole through a rename | at every read of a project tier — a session's config, the guard's incident policy, a new tree's settings, the page: each tier's approved text with its SHA-256; one whose text is not the text its hash names, or a file that does not parse, approves nothing |
| `ENSO_HOME/pi-agent/trust.json` | the project's canonical path | pi's `ProjectTrustStore`, under pi's lock: pi's own question, the terminal's `.enso/config.json` question (pi's store handed in by the extensions, #509), the web host's "Trust project", and the project page's Trust and Revoke (`PUT /api/projects/:projectId/trust`, a registered project only; a revoke is an explicit `false`, #873) | read when a session is built; the one project-wide decision gating a project's `.pi/` and `.enso/` (#421). A thread's own "Trust this thread" is an `enso-project-trust` entry on its branch instead (#502) |
| `ENSO_HOME/prompts/<id>.md` (the prompt library) | the file name | the web server, written whole under the precondition each `PUT`/`DELETE /api/prompts/:id` states — a create never over a file that is there, a replace or delete only of the version read (`If-Match`, the file's ETag); the operator may edit the files | on every list and read — the files are the record; a file that does not parse is listed as refused, by name (#443) |
| `ENSO_HOME/secrets.env` | — | operator | per call by the extension that needs it; quarantined from `process.env` |
| `ENSO_HOME/pi-agent/provider-failover.json` | — | seeded at host creation | pi's multi-account extension |
| `ENSO_HOME/projects/<id>/snapshots/<thread-id>` (a thread's snapshot store: a bare repository with its own index, its `objects` a symlink to the project's object store `snapshots/.objects` — which owns every object any of the project's snapshots need, so the checkout's own `git gc` can never take one (#573); a fork's store names its ancestors in `enso-forked-from`, its history reaching the parent's snapshots up to the fork) | thread id, then the commit hash | the `run-context` extension at every run start on both surfaces, through `@enso/core/snapshot-store` (#551): the tracked set and the unignored untracked files as the tree's own repository lists them (`ls-files`, read-only — so the `.gitignore` files above a subdirectory project and `info/exclude` apply, #566), staged exactly into the store's index — never a force-add, never the checkout's own index — and a commit only when the tree differs from the last snapshot. A mint copies into the object store the blobs of the checkout's index it seeds from, read through an alternate given to that one git. A copy tree's store names its project (`enso-copy-of`), and the copy's untracked files are checked against the project's repository (`check-ignore`). A store from before #573 is migrated onto the object store when one of the project's stores is minted, or it is opened or deleted. Removed when its thread is deleted (#571); the object store is then collected (`refs/enso/<thread-id>` for each store's `HEAD`, `git gc --prune=1.hour.ago`), and what only the deleted thread's snapshots reached goes | by hash alone: the `enso-run-context` record names the commit (`snapshot.hash`); nothing reads a store without a record (#555 rule 5) |
| `ENSO_HOME/projects/<id>/trees/<name>` (a thread's tree: its cwd) | a new thread's id; a fresh id for a fork's, whose cwd is fixed before pi picks its id as it branches — so the thread's `enso-thread-tree` entry names its tree, and nothing reads a thread off a tree's path | the web host, at a new thread's FIRST RUN or when a thread is forked (#551), through `@enso/core/thread-tree` — **on by default** (#551 decision 1), unless the project's `threads.tree` turns it off: by tier, the project's local file, its shared file, then the user's (#754). A git worktree on branch `enso/<thread-id>` when the project is a repository's top level, else a copy — at the checkout's state as the user left it (edits and unignored untracked files, never the ignored ones), a fork's at the parent's snapshot at the fork point. Then the host prepares it (`@enso/core/tree-setup`, #754): the project's `threads.copy` paths copied in from the project (never from outside it), its `threads.setup` commands run in the tree in order under the quarantined environment, each with a time limit, stopping at the first failure — which is recorded and logged, never a refused tree. A new thread is built in the checkout and moves at its first run: the tree is minted and prepared, the session — its record, a header naming the tree, what was chosen before — is written as its file, and pi is built again on it. A thread only built (a preview, a permission check, a model chosen) leaves nothing behind | pi, as the thread's cwd: the guards' write boundary is the tree, so one thread's file tools cannot write into another's tree or the checkout — but a worktree shares the checkout's git directory, so bash `git` still reaches the user's refs, config and remotes (#564, by design until #539), and the project's git hooks run there as in the checkout. Trust is the project's (`treeProjectId` maps a tree path to its project). Deleting the thread (`DELETE /api/threads/:threadId[?force=1]`, the header's Delete, #571 — whose dialog first reads `GET …/delete-preview`: the tree and its size on disk (#578), the work in it, the forks whose histories keep its snapshots up to where each forked) disposes the tree after an inventory — untracked, modified, unsnapshotted files, commits on its branch no other ref reaches: a 422 naming them, deleted anyway with `force` — then its store, then every session file under the id; refused 409 while a run or another delete holds the thread, or while the project's stores are being migrated or collected (#573). The id is never given to a new thread again for the server's lifetime (`GET …/history` answers it 410). Settings → Storage (`GET /api/trees`, #578) lists every tree of the projects served — the thread's, or none for a directory no thread records — with its size, the work it holds and each project's snapshot object store, and deletes a thread through the same dialog; sizes count allocated blocks as `du` does, under a time cap, and what was not counted is `partial` or `unreadable`, never `0` |
| the `enso-thread-tree` and `enso-tree-restored` custom entries in that log | — | the web host: the tree a thread runs on (kind, project, path, branch, base snapshot) when it is minted; a restore's snapshot and the safety snapshot taken of the files it replaced (`POST /api/threads/:threadId/restore`, #551), and an undo's (`POST …/restore/undo { safety }`, #565: back to the newest record's `safety`, only when the request names that one, recorded as a restore with its own) — each with the thread held, no run admitted until it is done | the host, for the thread's tree and its project; a restore and a fork read the snapshot at an entry from the `enso-run-context` record at or before it, never from a store without a record (#555 rule 5); an undo reads the newest `enso-tree-restored`; the follow snapshot's `tree` says whether there is a tree to restore |
| the `enso-tree-setup` custom entry in that log | — | the web host, right after the `enso-thread-tree` entry, when the project configures files to copy or setup commands (#754): what was copied and missing, each command's exit code, duration and redacted output tail, and the tier each list came from | `GET /api/threads/:threadId/tree` (`setup`), shown in the thread's "What this thread built" panel; only the entry after the LAST tree record counts, so a fork never shows its source's |

Not durable, by design: `EnsoObservation` (derived from pi events in memory, never written); AG-UI
(derived in the adapter, never on the wire); `generation` and the rest of the registry's `ThreadEntry`
(`packages/web/src/server/thread-registry.ts` — busy, idle timer, abort in flight, the sent tail).

**Run provenance (#102 §3, #126).** pi's log carries `SessionHeader {id, cwd, timestamp,
parentSession}`, `model_change {provider, modelId}`, `thinking_level_change`, and the mode's `active_agent` entry; Enso adds
the rest **into the same log as a custom entry**, the way the mode is recorded — one canonical log, and a
fork inherits it by construction. The `enso-run-context` entry (#435, `@enso/core` `run-context.ts`)
holds the project revision and dirty state, the resolved config's hash and files, the skills, the
context files' hashes, a hash of the permission policy with the mode's preset (`mode.rulesHash`, #496), and
since #551 the tree as a snapshot (`snapshot.hash`: the commit the thread's snapshot store holds of the tree
as the run began — the tree identity `git.revision` is only when `dirty: false`). `GET …/manifest` assembles a thread's fork point
(`EnsoForkPoint`) from the branch alone: identity (thread, leaf entry, parent) and conditions (model,
thinking level, mode, cwd, run context).

### Presentation

The browser is two layers with a fixed seam (#31, #121). **TanStack AI is the state layer** — client,
`createChatHook` slots, the `SubscribeConnectionAdapter` our follow adapter implements. **ai-elements
is the presentation layer**, ported file by file from `vercel/ai-elements` (pinned commit, provenance
header, `Modified:` list, every `import from "ai"` retyped) under `components/ai-elements/`. Rule:
before building a presentation component, check upstream; hand-rolling needs its reason in the file
header. State, the dialog renderer (#27) and the tool-result descriptor renderer (#18) stay ours and
never migrate into that directory.

---

## The end state we are building toward

Two surfaces. The TUI reaches parity with what pi, Claude Code and omp already give. The web app is the
reason the project exists.

```mermaid
graph TB
  subgraph web["Enso web app"]
    CHAT["<b>Chat</b><br/>conversation, tool calls,<br/>permission prompts"]
    CTX["<b>Context</b><br/>composition, per-turn deltas,<br/>compactions, injections<br/><i>view + edit + remove</i>"]
    IDE["<b>Editor</b><br/>Monaco — see the agent's edits,<br/>diffs, file tree"]
    PM["<b>Project</b><br/>code host · issues · CI<br/>PRs, branches, deploy/release"]
    PRE["<b>Preview + Logs</b><br/>running app, build output,<br/>errors — <i>agent-visible</i>"]
    SCR["<b>Scratchpad</b><br/>agent test area"]
    FN["<b>Field notes</b><br/>user and agent"]
    MEM["<b>Memory</b><br/>browse, edit, scope, promote"]
    HL["<b>Health</b><br/>struggle signals, alerts"]
  end
```

Pane provenance, so intent is not lost: **Chat** takes its shape from deepseek-harness. **Context** takes
its interface from `dsh-context` and its data from our own backend, with editing added. **Health** takes
its signal catalogue from Magpie (`concepts/archive/magpie-harvest.md`), carrying the field verdicts rather than
the weights. **Project** is three interfaces, not one.

---

## Phasing

The sequence is deliberate: assemble from what exists, prove the control plane, **then** consolidate —
and only then expand. The original plan put consolidation last, as a backfill once feature-rich; #102
moved it forward so MVP debt does not compound into architectural debt.

```mermaid
graph LR
  P0["<b>Phase 0</b> ✓<br/>Guards + package skeleton<br/><i>Tier 0 of pi-immediate-needs</i>"]
  P2["<b>Phase 2</b> ✓<br/>Web control plane<br/>chat · modes · dialogs · resume · stop"]
  F["<b>Freeze</b> ✓ 2026-09-09<br/>#103's receipt, twice<br/>then feature stop"]
  C["<b>Consolidate</b> ✓ #102<br/>vocabulary · lifecycle · docs<br/>storage seam · renames"]
  H["<b>Hardening</b> ✓ #125<br/>receipts became tests<br/>then the blocker tail + seam gates"]
  L["<b>Lineage</b> ◀ here<br/>durable identity · fork manifests"]
  X["<b>Expansion</b><br/>context · skills · rules experiments<br/>then analysis + rubric"]
  P0 --> P2 --> F --> C --> H --> L --> X
```

**The three gates were each invoked, and each is dated on its issue** — the reason to write them here
is that a phase diagram nobody can check against the record is how a project loses track of which
phase it is in (this section said the opposite a commit ago, and was wrong):

| Gate | Invoked | Receipt |
|---|---|---|
| Freeze (#103) | 2026-09-09 | the MVP procedure run twice clean; *"Frozen now. Feature work stops except correctness/security blockers."* |
| Consolidate (#102) | after the freeze | the cut landed at `07a4eba` |
| Hardened (#125) | 2026-09-09 | a one-run receipt on `main` @ `2b19245`, three headless tabs, the `?debug` drawer read at each step |

**The freeze's one allowed class ran to the end after #125 closed**, before Lineage opened: the
nested-shell guard bypass (#57 — a `-c` payload re-parsed to a depth of 3, with a floor under the raw
scan that refuses unparseable constructs by name); the URL as the thread's source of truth (#142); the
debug records a triage cannot work without (#144 slice 1 — `pid`/`startedAt` per process, time to
first token, the provider's `request-id`) and the page that reads them (#144 slices 2–4 — `GET
/api/logs/tail`, `debug.html`, one timeline per thread, and the day derived); and value-level secret redaction at write (#139).

Beside it, the **seam gates**, because a seam that is not enforced is a seam that has already moved:
`test/vendor-gate.test.ts` (#145 — only the host and the pi extensions may name pi, and the allowlist
is the leak inventory), `test/presentation-gate.test.ts` (#121 — every ported file carries its pin and
none imports the state layer), beside the logging, naming, no-lint-suppressions and coverage-manifest
gates already there. ⚠ Every one of them is a matcher over lines, and every review of one has found the
same failure mode: a spelling the pattern did not cover (`\b` against an `UPPER_SNAKE` prefix, a relative path against
the `@/` alias, a bare specifier against a subpath) or an ordering it got wrong (first-match against
longest-match, which truncated a redaction). Each gate now carries a test for its matcher, not only for
its verdict — the pattern is the thing that rots.

Phase 1 (TUI features: ask · notes · memory · git · health) was not run as a phase; the TUI has what pi
and the guards give it, and TUI features accrue as extensions when the web surface needs the same
thing. Backfill — replacing vendored parts with our own — is no longer a phase; it happens per part
when a part is outgrown, under the rule that a port is preferred to a rewrite (#121).

**Lean on off-the-shelf parts wherever they fit** — vendor extensions, omp code where it lifts cleanly
(`conflict-detect.ts` at 815 lines and two local imports is the cheap one; `ast-edit.ts` at 27 imports
including the Rust core is not). The goal is a whole system early, accepting that pieces change
underneath; starting as a package rather than a fork is what keeps that cheap — omp forked, which is
exactly why its features are hard to lift.

---

## Package structure

Five workspaces: the three below, `packages/test-support/` (the tests' shared helpers) and `site/` (the docs site). The harness is the pi package; core is the shared shapes; web is outside the manifest.

```
Enso/
  packages/
    core/                   # @enso/core — every TypeBox schema and shared type of the product, one place
    harness/                # the pi package
      package.json          #   pi manifest: extensions declared EXPLICITLY, logging first
      core/                 #   guard logic, shell segmentation, egress, web-search
      extensions/           #   logging · guards · web-fetch · web-search · permission-modes · ask-user · write-receipt · system-prompt · run-context · incident-report
      skills/ prompts/ themes/
    web/                    # the web app — outside the pi manifest
      src/server/           #   routes (prompt · follow · dialog · abort), thread registry
      src/host/             #   AgentHost: the storage seam, pi events → observations, dialogs
      src/to-agui.ts        #   the browser's observation → AG-UI adapter, beside follow-connection.ts
      src/components/       #   ai-elements (ported) · shadcn ui
      src/__tests__/        #   tests beside their subjects (also src/*/__tests__/); fakes under server/__tests__/
      e2e/                  #   Playwright, against the real dev server
  scripts/                  # gate, coverage floor, docs generators (scripts/docs/), enso-thread / enso-logs
  test/                     # the gates: text scans over the tree (vendor, glossary, naming, logging, docs, …)
  docs/
    architecture.md         # this file: why
    glossary.md             # what a word means (gated)
    verification.md         # how the repo proves itself
    seams/                  # one page per contract, source verbatim, drift-checked
    flows/                  # one page per control-plane sequence; every pinning test cited and checked
    reference/              # generated tables (core exports, decisions, observations, routes, …)
    concepts/               # the live design notes; concepts/archive/ the pre-build ones
  .fallowrc.jsonc           # fallow: entries, baseline, duplicates, architecture boundaries (the zones)
```

Every path in this tree exists — `test/docs-gate.test.ts` checks the ones it can name, so a move
or deletion fails the docs before it fails a reader. Runtime state is not in the checkout at all: it
lives in the user's `ENSO_HOME` (`~/.enso`, #421) — pi's agent dir, secrets, logs, the project list.

`web/` sits outside the manifest deliberately: pi packages carry only `extensions`, `skills`, `prompts`
and `themes`, and pi does nothing with a frontend. Settings likewise live outside — see `pi-share` for
the pattern of exporting and importing a settings bundle.

---

## The shared core

**All schemas are TypeBox, in `@enso/core`.** One schema library, no bridge, no conversion step.

The reason is not preference — it is where schemas have to travel. Three destinations:

| Destination | Requirement |
|---|---|
| pi's tool API | `registerTool<TParams extends TSchema>` — **TypeBox is mandatory**, pi does not depend on Zod at all |
| HTTP contract, backend to browser, OpenAPI | JSON Schema is the wire format, and **a TypeBox schema literally is a JSON Schema object** |
| SQL queries, if state graduates from files | **Kysely** needs only TypeScript types, and TypeBox produces them via `Static<>` — derived, not duplicated |

TypeBox 1.3.x is zero-dependency, `Schema.Compile()` produces a JIT validator that accepts TypeBox types
or native JSON Schema, and `Parse()` is the equivalent of Zod's `.parse()`.

**Adapter boundaries use explicit mapping, not schema transforms.** A GitHub response is validated for
shape, then translated by a named function — `toIssue(raw): Issue` — rather than transformed inside the
schema. Zod's `.transform()` is convenient and it buries the translation in the schema definition, which
is the wrong place for it when the entire point of the interface is a swappable provider. Validation and
translation stay separate.

⚠ **Unverified, check before relying on it.** TypeBox's handling of coercion, custom error messages and
refinements was not confirmed when this was written; the package exports a `./value` entry point that
likely covers coercion and decode. If one of those becomes load-bearing, confirm rather than assume.

### Persistence, when state outgrows files

**Kysely**, not an ORM and not a schema-first generator. It is a typed SQL query builder that needs only
TypeScript types, which means TypeBox remains the single source for shape:

```ts
// @enso/core — the shape, once
export const SessionRow = Type.Object({ id: Type.String(), started_at: Type.String(), /* … */ })

// the query layer consumes the derived type
interface Database { sessions: Static<typeof SessionRow> }
```

Three artefacts, and only one of them is authored twice — which is the point:

| Concern | Source | Duplicated? |
|---|---|---|
| Shape | TypeBox schema in `@enso/core` | no |
| Query types | `Static<typeof Schema>` fed to Kysely's `Database` | derived |
| DDL / migrations | hand-written SQL via Kysely migrations | **yes, deliberately** |
| Runtime row validation | TypeBox `Parse()` at boundaries where rows arrive from outside | optional |

⚠ Not entirely friction-free: columns with defaults or differing insert-vs-select types need Kysely's
`Generated<T>` / `ColumnType<S, I, U>` wrappers, so the derived interface is annotated rather than a
bare `Static<>`. Small, and local to the `Database` interface.

**Why this beats the schema-first alternative** (`zqlite`, previously top of the harvest list): generated
DDL is the part that fails first. It is fine until the first migration that needs a backfill, a column
rename with data movement, or an index built concurrently — at which point you are hand-writing SQL
anyway, against a generator that thinks it owns the schema. Kysely treats migrations as hand-written from
the start, which is honest about where control is actually needed.

### Tool results: one payload, many renderers

pi's tool contract already separates data from presentation — `{ content, details, isError, usage }`
plus optional `renderCall` / `renderResult`. That is what makes a single feature work in both surfaces.

```mermaid
graph LR
  TOOL["tool execute()"]
  D["details<br/><i>structured, TypeBox-validated</i>"]
  C["content<br/><i>derived, for the model</i>"]
  RT["TUI renderer<br/>pi TUI components"]
  RW["web renderer<br/>React pane"]
  M["model"]

  TOOL --> D
  D -->|"one formatter per kind"| C
  D --> RT
  D --> RW
  C --> M
```

Three rules:

1. **`details` is the contract; `content` is derived from it, never authored separately.** One formatter
   per kind. Otherwise a tool reports "3 open PRs" while `details` holds four, and nothing catches it.
   This also covers the unattended surface, where no renderer exists and `content` is the only channel.
2. **A discriminator on `details` from day one** — `kind`, an open string, no union behind it yet.
   Adding schemas per kind later is additive; retrofitting a discriminator across twenty tools is not.
3. **Every entity carries `id` and `url`.** `url` makes "open the real thing" one click; `id` lets a
   renderer key and diff across updates. And **`truncated` is explicit** whenever a result is bounded —
   a bounded result that does not say so produces confident wrong claims
   (`concepts/archive/agent-failure-modes.md`).

---

## Seams

The contracts the decisions protect: one implementation on each side, a fake for tests, a gate that
names the boundary. One page per seam under [`seams/`](./seams/README.md) — the source verbatim,
who implements and consumes it, what fences it, what crosses it that should not, and what a pivot
costs. This table is read off those pages (`scripts/docs/seams-table.ts`): the leak column is each
page's own lead sentence, so it cannot say a leak is open after the page says it closed.

<!-- generated-block: scripts/docs/seams-table.ts -->
| Seam | Domain | Gate | What crosses it that should not (the page’s own words) |
|---|---|---|---|
| [the dialog vocabulary](./seams/dialog.md) | Control | extension-UI-context tests | The four kinds are the runtime's extension-UI method names — kept, by decision. |
| [the guards](./seams/guards.md) | Permission | `tool-call-participants`; analyzer contract test | L5 — the tool names are the runtime's. |
| [logging](./seams/logging.md) | Record | logging gate | The substrate is vendored, by decision, and it shows in exactly three files. |
| [the observation vocabulary](./seams/observation.md) | Observation | kinds sweeps over `@enso/test-support/observation-kinds`; `observations.md` generated | `EnsoQueue` keeps the runtime's SHAPE, under our words (#216). |
| [the permission mode](./seams/permission-mode.md) | Permission | vendor gate; `code-offenders` stale-row check | The engine's formats, in `@enso/core`. |
| [presentation](./seams/presentation.md) | Surface | presentation gate; `ported-provenance.md` generated | The state layer's message shape crosses two wire payloads. |
| [storage](./seams/storage.md) | Thread, Record | `no-duplicate-paths`; boundaries (the forbidden-call rule) | Nothing of the runtime's persistence format, since L2 |
| [the thread runtime](./seams/thread-runtime.md) | Thread, Control | vendor gate; glossary gate; boundaries | The admission vocabulary is ours now, and the mapping is one table (#216, closed). |
| [the tool result descriptor](./seams/tool-result.md) | Surface | unknown-kind test (`tool-result.test.tsx`); vendor gate | Nothing of ours leaks. |
| [web providers](./seams/web-providers.md) | Permission (egress), Control | vendor gate | Nothing of the runtime's, since L6 closed (#162). |
<!-- /generated-block -->

---

## Decided constraints

Settled. Each carries its reason so a later session can tell when the reason has expired.

| Decision | Reason |
|---|---|
| pi owns the loop; both surfaces are clients | One brain. Features written once work in both. |
| Start as a **package**, never a fork | A package cannot entangle. omp forked and its features are now hard to lift. |
| **One package, multiple extensions** | Vendored and custom side by side, one install, one version. |
| Extensions **enumerated explicitly**, logging first | A directory glob orders by filename, which is incidental; a hand-written manifest is reviewable. What the order decides is the logging configurator — first, so that stays true when an extension logs before `session_start`. It does not decide the guard: that is a `tool_call` block and is final at any position (*Ownership boundary*). |
| On `session_start` assert that the guard policy's tool names are registered | `verifyPolicyToolNames` checks the gated names against pi's live `getAllTools()`: presence, not identity — a tool pi renames would otherwise make the guard a silent no-op. A mismatch fails closed by denying every call, never by throwing (a throwing `session_start` wedges print mode). Tool identity is deliberately not asserted; the veto does not depend on it. |
| **All schemas TypeBox in `@enso/core`** | One library, no bridge. TypeBox is mandatory at pi's tool API and *is* JSON Schema at the HTTP boundary — two of three destinations, zero conversion. |
| Adapter boundaries map explicitly, never via schema transforms | Keeps validation separate from translation, which is what makes a provider swappable. |
| **Durable state is pi's session log plus `ENSO_HOME` files, never process memory only** | Both surfaces read the same files; a service later is optional. The one cost: one live writer per session id (control plane, invariant 4). |
| Web app **embeds the pi SDK** (#69); no chat protocol between server and pi | The context pane needs the entry array; a run must outlive its request; a second tab must see the first's run. ACP and AG-UI carry none of that. |
| The server↔browser wire is **`EnsoObservation`** (`@enso/core` `follow.ts`); AG-UI is a browser-side view, never on the wire, never stored | The ACP reason at the other seam (#112): AG-UI carries chat, tool calls and interrupts — not entries, partial tool output, mode, usage or queue state. A wire that lacks our nouns forces a side channel for every one of them (the `Enso.*` CUSTOM chunks) and made the run the HTTP response, which is where parking (#27) and the no-progress cutoff (#99) came from. TanStack connects through its `SubscribeConnectionAdapter`, whose `send`/`subscribe` split is exactly prompt/follow; the adapter derives AG-UI in memory if a renderer wants it. |
| Context overlays keyed by **entry id**, persisted via `appendEntry()` | Survives restarts and compaction; `session_before_compact` hands `branchEntries`. |
| ⚠ Context edits are **batched, tail-biased** | Prefix-match caching: editing an early entry invalidates everything after it. Measured elsewhere at ~37 reads per cached token. See `concepts/prompt-cache-architecture.md`. |
| **Three git interfaces**, not one — code host · issues · CI | Teams split these routinely. GitHub only now, swappable later. |
| Nothing outside the GitHub adapter imports Octokit types | The only discipline that keeps swappability real. |
| Log wiring ships with **explicit per-source consent**, no filtering | Redaction damages troubleshooting and costs on hot paths. Consent is honest; a partial filter is not. |
| Ingested logs **do not persist in the transcript** by default | The exposure is not the agent seeing a line, it is the line landing in the transcript, the cache, and any session store. |
| Re-anchoring uses a **turn-scoped system message**, never a system-prompt rewrite | Rewriting the prompt per turn invalidates the entire cache. |
| **Prompt/follow split** (#112): every route is unary, the follow is the one stream | The run is not an HTTP response, so nothing parks (#27) and no cutoff kills a slow tool (#99). Snapshot then observations; the snapshot is the resync. |
| **The feed is the only source of run state in the browser** | Abort (#116), dialogs (#114) and resume (#95) each added a route and changed nothing about how a run ends. |
| **The URL names the thread; the page follows it** (#142) | `?thread=<id>` is the active pane's source of truth — the id IS pi's session id (#95), checked with the same `isEnsoThreadId` as the server. Boot adopts a named thread from `/history` before showing a pane and mints (and `replaceState`s) otherwise; the rail pushes; `popstate` walks the same adopt path. Plain `history`, no router: a router is deferred until the query surface grows. |
| **Images cross as bytes, never as a URL** (#68) | `EnsoPromptBody.images` is `{mimeType, data}`; the schema has no `url` field, so a server-side fetch cannot be asked for — `web_fetch`'s allowlist stays the only sanctioned fetch (#54). The browser refuses a URL-sourced part by name before posting. Redaction and caps live where the bytes are counted: 5 MB decoded per image, 20 per prompt, the body read stops at the derived wire cap. pi stores the images in the session's user entry, so the snapshot is where the transcript gets them back — the file is the record, and a snapshot with the user's images is a truthful one (measured 1.7 MB for a 1.2 MB PNG; accepted). |
| **Abort is by thread, not by lease** (#116) | The lease that took the run lives in the prompt route's closure; an operator's stop is "whatever runs now". The stale-lease fence stays on `release`. |
| **A stop hands the queue back — clear-and-restore** (#75) | Daniel's call: stop by accident and what was queued returns to the composer, never delivered unasked on the next turn, never dropped — pi's TUI's behaviour. So the queue must be ours to drain: prompts during a run go to pi (not TanStack's browser queue, invisible to other tabs), `POST …/abort` clears pi's queue before telling it to abort and answers with the texts. |
| **Tool results carry `isError` in the field TanStack reads** (#130) | `state: "output-error"` on `TOOL_CALL_RESULT`; a refused or aborted call reads `error` live exactly as a resumed log does. A call with no result once its run has ended reads `aborted`, never `running…`. |
| **One thread id, pi's session id** (#95) | The browser mints it, pi stores under it, the rail finds it again after a restart. Validated as a filename component at every entry point. |
| **`AgentHost` is the storage seam** | Over `ThreadLog` (`host/thread-log.ts`, #801), the only file that touches `SessionManager` or a session file's contents. Keeps a later store a one-file change. |
| **Run provenance lives in pi's log as custom entries**, never a side file | The mode's `active_agent` entry is the pattern; a fork inherits provenance by construction. What pi does not record is Enso's `enso-run-context` entry (#435). |
| **Logging is one file for the harness, off the loop, and the file is the export** (#132) | LogTape under a typed `ensoLogger`; every process appends to the same day's `ENSO_HOME/logs/enso-YYYY-MM-DD.jsonl` (`process` on every record; dated so nothing is ever renamed under another writer — measured with two processes, 800 lines, none torn), unbuffered (measured: the buffered sink held the last record until the next one), redacted by field name **at write** — the canonical record this harness never rewrites is pi's session log, and a file that is safe at rest is what a user can hand over. A record is an event with properties (`threadId`, `generation`, `toolCallId`), never a sentence with the values baked in. Three tiers on one knob: `info` is the spine (runs, tool calls, guard verdicts, questions, failures), `debug` every observation as a compact line, `trace` with payloads — `ENSO_LOG_LEVEL`, per subtree if wanted; a bad value is a startup error. `test/logging-gate.test.ts` holds the line: no production `console.*`, `@logtape/*` named only where the schema and the configurator live; the configurator is a subpath export (`@enso/core/log-process`) because `@logtape/file` is not tree-shakable and took the page down from the barrel. The browser is a layer like the others: its problems are records first and notices second (one site each), its `info`+ ships to `POST /api/logs` and lands in the same file as `process: browser` with the page's own clock as `at`; the rest stays in a ring the drawer shows. The log route never logs its own failures — a page in a loop must not write its garbage here. |
| **Presentation is ported from ai-elements**, not built (#31, #121) | **Port before you build**: before writing a presentation component for `packages/web`, check `.inspiration/ai-elements/packages/elements/src/`; if a component covers the shape, port it under the #31 procedure (provenance header naming the pinned commit, a `Modified:` list, upstream's `ai` types retyped as they cross). Building from scratch is the exception and the reason goes in the file header — `reasoning.tsx` says why it dropped streamdown. Nine files ported (`conversation`, `message`, `reasoning`, `queue`, `prompt-input`, `attachments`, `terminal`, `model-selector`, `artifact` — the prompt manager's editor panel, #443). #144's log page is the rule working: the shell it needed — header, title, status, actions, a scrolling content region — is upstream's `terminal.tsx`, ported as a subset that drops the copy and clear buttons (an observation surface offers no control) and the `ansi-to-react` default child (the records are structured, not one ANSI string). The composer sits on the ported `PromptInput` for its form, attachments, paste and drop; send and stop stay two buttons of ours because a prompt in flight queues (#75) and a stop is its own act (#116) — upstream's one `PromptInputSubmit` is the named divergence, in the file header. **The seam does not move: ai-elements is presentation, TanStack is state.** "Holds no state" means no APPLICATION state — component-local `useState`/`useRef` (a disclosure's open flag, an IME composing flag, the attachment strip before submit) is what a presentation component is; what may not cross the directory is the state layer itself — our stores, the follow connection, `@enso/core`'s wire schemas, TanStack's client. A component that reads a thread's store stops being replaceable by a re-port. `test/presentation-gate.test.ts` holds both lines: every file carries the pin, no file imports the state layer. |
| **The vendor seam is fenced by a gate, and its allowlist is the leak inventory** (#145) | Only `web/src/host/` and `harness/extensions/` may import `@earendil-works/*` or name a vendor extension (`gotgenes` / `pi-permission-system`, `pi-multi-account`, `cc-safety-net`) in code — `test/vendor-gate.test.ts`, in the shape of the logging gate. Every other site is one allowlist line with its reason and the leak it maps to, so fixing a leak deletes a line and adding a dependency has to say why. The scan reads every source root the repo has — `packages/core/src`, `packages/web/src`, `packages/harness`, `packages/web/e2e`, `scripts`, `test` — with `__tests__` included; until #215 it read three of them with tests skipped, and the twelve unlisted sites that widening found are why the inventory is thirteen rows rather than one. The bundle's `about` was the last import outside the roots; the host exports `AGENT_RUNTIME_VERSION` and the route takes the string. Blind to semantics by construction: `entries: unknown[]` carries pi's persistence format with nothing to match on, and a manifest is out of reach by the same construction — a `package.json` is where a dependency is declared rather than leaked (`test/fallow-config.test.ts` holds that one honest). Adding or removing a root is a design conversation. |
| **The vocabulary is fenced the same way** (#161, #165) | `docs/glossary.md` decides what a word means; its *Retired* table was applied by LSP in one PR, and `test/glossary-gate.test.ts` refuses a retired identifier or file name outside the two vendor roots, with an allowlist that names the one leak kept on purpose (L2) and nothing else. The source-tree gates share one walker and one word-splitter, `test/gate-support.ts`. |
| **Dead code is gated outright, not on growth** (#163, #594) | `fallow dead-code` is gate four of `check:all`, and any finding fails it. #163 started from an identity baseline — the backlog as inventory (54 findings at #163, every one a named symbol), with only a finding not in it failing the build, the same shape as a gate allowlist — and the backlog reached zero at #263. #594 deleted the empty baseline, because re-saving it was the one way left to accept a finding without deciding to. fallow cannot see the runtime's manifest loader, so `.fallowrc.jsonc` lists the four extensions, the Bun plugin and the direct-run scripts as entries with their reasons, and `test/fallow-config.test.ts` holds the extension entries equal to `pi.extensions` in both directions; before that config, 24 of 28 "unused files" were the guards. Vendored components stay in the graph with their findings hidden, so their dependencies count as used. The gate runs in default mode — tests are consumers — because production mode would call a test-only export deletable. |
| **A debugging surface is observation: it reads, it writes nothing, it makes no records, it offers no control** (#144) | The rule stands before the dashboard's first line of code, because a surface that accretes instrumentation is how the log stops being the record. Four parts. *Reads only* — no route it calls creates a session, takes a lease or touches pi (#86: looking must not build). *No records* — the routes it uses do not log themselves (`POST /api/logs` already did not; `GET /api/about` and `GET /api/logs/tail` do not), so the tail never appears in the tail (#97), and the tail is the one where that would have been a feedback loop rather than merely noise. *No control* — stop, abort, answer and prompt stay on the chat page; mixing the two on one surface is how a stop that may stop nothing gets clicked from the wrong tab (invariant 5). *The log is the source, the dashboard is a view* — if a question cannot be answered from the file, fix the file (one home per fact), never add a side channel the bundle cannot see, so a handed-over bundle and the dashboard tell the same story. The three records slice 1 added are exactly that discipline: `pid`/`startedAt` on each process's first record, one `info` line per run at its first delta (time to first token was `debug`-only), and the provider's own `request-id` from `after_provider_response` with an explicit four-header allowlist — never the whole header bag, which would put a credential in the file the redaction manifest calls safe. Slice 2 is the log page itself: `GET /api/logs/tail` streams the day's file as SSE with the reader's own filter — `@enso/core`'s `logLineMatches`, the same comparison `bun run logs` runs, so the page and the terminal cannot disagree about what `--thread` means — applied and capped ON THE SERVER, because shipping a `trace` day so a browser can hide most of it is how a debugging surface becomes the slowest thing in the system. Two things the CLI never had, because a tab is left open for days and a terminal is not: the tail follows the local-midnight rotation onto the new day's file instead of going quiet, and a dropped connection resumes at the byte offset the last frame carried instead of re-rendering the day. Slice 3 is the thread timeline, `debug.html?thread=<id>`: what the host emitted, what the server sent and what was logged, as one list ordered by time — the join the `?debug` drawer, `bun run logs --thread` and `enso-thread events` had left to the reader's eye across three windows. It is `threadTimeline` in `@enso/core`, done in the browser over the two reads the page already makes (`/api/threads/:id/events` and the tail with `thread=`), so the server owes it no fourth route. The join keys are uneven and the page says so: a log record carries `generation`, `seq` and `toolCallId`; an event of either tail carries only its own `sequence`. When that is wanted, the fix is on the tails — never a guess in the join. Slice 4 is the day, derived: `dayStats` in `@enso/core` folds today's file into cost per thread and per model, run and turn durations, time to first token, tool durations joined call → result by `toolCallId`, denials by rule, and the processes that wrote — every number a fold over records, none from a counter, so a bundle and `GET /api/logs/stats` agree by construction. Two of those stats needed records the file did not have, and the rule was applied rather than routed around: an attributed message's usage now lands at `info` (it was `debug`-only, so "what did today cost" was in the file only for whoever was already turned up), and a denial carries its `rule` from a closed vocabulary (`ENSO_GUARD_RULES`) beside the prose reason, because a count over prose is a regex over sentences written to be read. The event names a stat folds over are the templates, declared once (`ENSO_LOG_EVENTS`) and imported by the producers, so a reworded record is a type error rather than a stat that silently reads zero. |
| **Loopback is a network boundary, not an authorization one: the server also checks `Host` and `Origin`** | Binding `127.0.0.1` stops a remote socket and nothing else. A page the operator merely visits can POST to the API — `/api/threads/<id>/prompt` is a CORS-*simple* request (the body is `JSON.parse`d without consulting `Content-Type`, so no preflight is issued) and `threads.acquire` mints a session for any well-formed id, so no existing thread need be known. The side effect is a full run of an agent with unconfined `bash` in the operator's tree; the opaque response costs the attacker nothing. So every request is admitted by one check in the dispatcher: `Host` must name loopback (a hostname that merely *resolves* to 127.0.0.1 is DNS rebinding, and rebinding is what makes the read side — the verbatim branch, the log bundle — same-origin readable), and an `Origin`, when the header is present, must parse and name loopback. Browsers always send it cross-origin; `curl` and this repo's CLIs send none and are unaffected — an ABSENT header is trusted, the literal string `null` is not (#205). That string is a browser declining to name a cross-origin caller, which is what an opaque-origin browsing context sends — a sandboxed iframe, a `file://` page, a `data:` document — so it is exactly the cross-origin case the row exists to refuse; trusting it had left the escalate-mode-then-prompt-then-approve-the-dialog sequence open. Verified live: 403 for `Origin: https://evil.example`, for `Origin: null` (mode change and prompt, with no session acquired on the way), and for `Host: attacker.example`; 200 for the page on either dev port. |
| **`scripts/` is TypeScript** (#269, #308) | bun starts every program there — every `package.json` script that runs one runs `bun scripts/<name>`, `postinstall` included, and the launchers' shebang is `#!/usr/bin/env bun` — and bun loads `.ts` directly, so JavaScript there bought nothing and cost the launchers and the linker their types in JSDoc. #308 moved the six files that predated the rule and turned 39 JSDoc tags into declarations, so the rule has no exceptions left to name. `scripts/tsconfig.json` no longer sets `allowJs`, which is the MECHANISM rather than the gate: a `.mjs` there is outside its `include` and is not type-checked at all. `test/scripts-extensions.test.ts` holds both directions — a non-`.ts` file under `scripts/` fails, and so does prose in `README.md` → *Repo layout* that names one. Its second test holds the REASON: a script entry that reached for another runtime would expire the rule out loud. |
| Load-bearing decisions are **written where the code is**, with the issue number | The issue is the discussion; the comment is the decision. The table below is the index. |

---

## Decisions recorded at the code

The issue is the discussion; the leading source-file header is the decision at the code. The complete
index is generated from those headers:

- [`reference/decisions.md`](./reference/decisions.md) — every owned source file whose leading header
  cites an issue: file, issues, first decision sentence. A new qualifying header changes the page and
  the docs gate fails until it is regenerated.
- [`reference/verification-inventory.md`](./reference/verification-inventory.md) — the gates and
  ratchets that keep those decisions from moving silently.
- [`seams/`](./seams/README.md) — the contracts the decisions protect, who implements and consumes
  them, what still leaks, and what a pivot costs.

This page keeps the system-level decisions above; it does not duplicate the code-local index. Before
touching a file, read its header and the seam page it belongs to.

### Comments at the code (#485)

A code comment states one of three things, in the present tense, with the issue it comes from:

- **an invariant** — what stays true (tagged `@invariant` when a flow page builds from it);
- **a reason** — why the code has this shape and not the obvious one;
- **a trap** (`⚠`) — what breaks if the obvious change is made.

How it was found — review rounds, dates, measurements, smoke receipts, who noticed — goes in the
commit message. A decision goes to its issue, and its one sentence to the file's leading header,
which [`reference/decisions.md`](./reference/decisions.md) indexes. A comment that tells a story
has to be kept current by hand and nothing checks it; one that states what is true now can be read
against the code, which is what the reviewer's touched-comments list asks of every comment a pull
request puts at risk.

---

## Deferred, deliberately

| Deferred | Why, and what would change it |
|---|---|
| Cross-surface **push** (live alerts, shared presence) | Files give shared *state*; push needs a service. Un-deferred when alerts have to arrive rather than be polled. |
| The **obligation queue** | Design preserved in `concepts/archive/agent-support-systems.md` Part 6. Un-deferred once the tool surface is stable enough to accrue against. |
| **Cross-process coordination** on one session id (TUI and web in the same cwd) | pi appends with no lock; two live writers would fork the log silently. Nothing does it today, so it is a rule (control plane, invariant 4). Un-deferred when both surfaces can mutate the same thread. |
| **Command classification** (argument-level policy) | With confinement and recoverability in place it is friction optimisation, not safety. Accretes from real incidents. |
| Log wiring itself | A later phase. The consent model is decided; the ingestion shape is not. |
| **Extension points** — #16's four properties (priority over load order, registration returns unsubscribe, claim-or-skip, cross-adapter dismissal) at the guards, the tool-result renderers and the dialog renderer (#162 workstream 10) | Built only where a second implementation is real, and measured 2026-09-16: none is. Guards: two `tool_call` participants with aligned fail direction and no arbiter — a third handler is the trigger, and `tool-call-participants.test.ts` fires on it (`seams/guards.md`). Renderers: one surface holds a `EnsoRendererMap`; the terminal has none (`seams/tool-result.md` → *Second implementation*). Dialogs: `createEnsoExtensionUiContext` is implemented once and one card renders it (`seams/dialog.md`). An extension point with one implementation is an interface drawn where no seam was measured — the thing #162's second constraint forbids. |

---

## Open questions

1. **Log source shape** — user points at a file we tail, harness launches the process and owns
   stdout/stderr, or the app posts to an endpoint we expose. Different designs; not yet chosen.
2. **The unattended render target.** A tool needs to know it is running with no operator, where the
   answer is "halt" rather than any UI. Third target alongside TUI and web.
3. **Health collection across subagents.** Subagent transcripts are separate files
   (`<session>/subagents/agent-*.jsonl`), so collection must handle both levels.
4. **TypeBox's coercion / error-message / refinement surface** — unconfirmed, and it is the area Zod is
   strongest in. Confirm if a boundary needs it.

---

## Reading order for a fresh session

1. This document — *The control plane* first if you are touching `packages/web`.
2. [`glossary.md`](./glossary.md) — what every word means, by domain; the vendor map at its end if
   you are coming from pi's or deepseek-harness's vocabulary.
3. [`seams/`](./seams/README.md) — one page per contract: the source verbatim, who implements and
   consumes it, what fences it, what leaks across it, what a pivot costs. Held equal to the code by
   `test/docs-gate.test.ts`. Read the page for the seam you are about to touch.
4. [`flows/`](./flows/README.md) — one page per control-plane sequence: the order of events, the
   invariants it demonstrates, and the tests that pin each — every citation checked by the same gate.
   Read the flow you are about to change before the code that implements it.
5. [`reference/`](./reference/README.md) — generated current facts: routes, observations, core exports,
   environment and configuration, code-local decisions, gates, ratchets and test doubles.
6. [`verification.md`](./verification.md) — what "green" means, how to use the gates and fakes, and
   which runtime proof a change needs.
7. [`../README.md`](../README.md) — quick start and what is built, feature by feature.
8. [`concepts/pi-immediate-needs.md`](./concepts/pi-immediate-needs.md) — what pi lacks, ranked, with
   seams and effort. Phase 0 comes straight from its Tier 0.
9. [`concepts/archive/agent-boundaries.md`](./concepts/archive/agent-boundaries.md) — the boundary model and why
   enforcement location matters more than rule content.
10. [`concepts/harness-design-principles.md`](./concepts/harness-design-principles.md) — progressive
   disclosure, applied seven times.
11. The rest of `concepts/` as needed.
