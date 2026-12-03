# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.52.5] - 2026-12-03

### Fixed

- Two sessions starting at the same moment no longer run automatic compaction on the same database at once. Compaction now takes an exclusive `.compaction.lock` next to the database and re-checks whether it is still due once it has the lock. A lock left behind for more than 10 minutes is treated as abandoned. (#171, thanks @axelbaumlisto)
- Automatic compaction in the background no longer prints to stderr, which wrote across Pi's prompt. It logs to the Claude Recall log instead. `claude-recall compact` still prints its progress.
- The integrity check before compaction stops at the first problem instead of listing every one.

## [0.52.4] - 2026-11-25

### Changed

- In Claude Code, `recall …` commands no longer show **"A hook blocked your prompt"**. The hook still handles the command, but it now lets your message through instead of blocking it. The result appears as a hook message, and the agent replies "Done." The agent is told only that a command ran; the review text, which can quote memories waiting for review, never reaches it.

## [0.52.3] - 2026-11-19

### Added

- `recall list` works the same as `recall rules`.
- Typing `recall` plus one word that isn't a command, such as `recall help` or a typo, now shows the list of chat commands instead of sending your message to the agent. Longer messages, such as "recall what we decided about X", still reach the agent.

### Fixed

- README: the memory tools list no longer names the checkpoint tools retired in 0.52.0.

## [0.52.2] - 2026-11-19

### Added

- **`recall rules`** in the chat (Claude Code, Pi) shows everything that steers the agent in this project, with ids:
  - your preferences;
  - corrections;
  - mistakes to avoid, in full: what went wrong, why, and what to do instead;
  - DevOps rules and solutions;
  - project notes, which are given only when relevant.

  `recall reject <id>` drops one. Like the review commands, `recall rules` is handled before the agent sees your message. `recall knowledge` lists just the project notes.

### Changed

- **One number in the status line and session banner.** `🧠 Recall · N rules` now counts everything that steers the agent, including mistakes to avoid and project notes. It used to show a separate "N failures" count, which sounded alarming and left notes out entirely.

### Fixed

- **The status line no longer affects which rules look used.** It refreshes every turn, and each refresh counted as the agent loading every rule. That inflated the load counts behind stale-rule retirement. The session banner and `recall rules` don't count as a load either.

## [0.52.1] - 2026-11-19

### Fixed

- **Fewer failures to review.** One noise filter now covers every way a failure is captured. Before, each capture path had its own rules, and the busiest one (Claude Code's tool-failure hook) had none. Left out now:
  - lookups that answered "no": `ls`, `cat`, `grep`, `find`, `pgrep`, `git check-ignore`, and similar read-only commands exiting 1 or 2;
  - processes that were stopped, not broken: exit 124 (`timeout`), 130 (Ctrl-C), and 129–165 (killed by a signal, such as 144 from `pkill -f` matching its own shell);
  - the same failure recorded twice, by the live hook and the end-of-session transcript scan. A command already on record, including one you rejected, isn't queued again;
  - web and MCP tool failures (a blocked domain, an extension timing out) until the same one shows up in a second session;
  - failures with nothing to learn: just an exit code and no message, a one-off command in the agent's scratch directory, or an error inside a script the agent wrote on the spot (`python3 - <<EOF`, `python3 -c`). A missing module or program is still kept, because that is a real lesson about your setup.
- Checked against a real database, this would have stopped 101 of 148 failures that were rejected, demoted by the janitor, or left to expire, and none that were approved.

## [0.52.0] - 2026-11-19

### Removed

- **Task checkpoints.** The "where I left off" note saved at session end is gone, along with the `checkpoint` command, the `save_checkpoint` / `load_checkpoint` MCP tools, the Pi `recall_save_checkpoint` / `recall_load_checkpoint` tools, and the hint in `load_rules` and at Kiro agent start. Across months of use no automatic checkpoint had been saved since early September and none had ever been loaded, while every session end paid for an extra model call. Claude Code's own `/resume` and compaction summaries already cover this. Stored checkpoints are deleted when the database opens.
- This also closes a memory-poisoning gap noted in the design doc: checkpoint text reached the agent without passing through quarantine.

### Upgrading

- Nothing to do. An existing `SessionEnd` hook entry for `session-end-checkpoint` now does nothing and is dropped the next time `claude-recall setup --install` rewrites your hooks (hooks version 18.0.0).

## [0.51.2] - 2026-11-19

### Changed

- README: the "Why not just steering files or CLAUDE.md?" section now explains how captured memories are reviewed before use, and drops the claim that personal notes need a separate tool (`CLAUDE.local.md` already covers that).

## [0.51.1] - 2026-11-19

### Changed

- **The README is rewritten as a narrative.** It opens with the problem, follows a week of using Claude Recall (a correction captured, a failure set aside for review, the janitor describing it, approval, the rule applied in a new session), and gives plain definitions before detail. Every command, setting and link from before is kept.

## [0.51.0] - 2026-11-19

**Upgrading: review your memories once.** Memories stored before this release have no recorded origin, so they wait for your review and don't load until you approve them. Type `recall review` in a Claude Code or Pi chat, or run `claude-recall rules review`; `claude-recall rules approve --all --type <t>` approves a whole group. Rules you state from now on load straight away. Details: [Reviewing what it learned](README.md#reviewing-what-it-learned).

### Security

- **Quarantine by default: memories you didn't state wait for your review.** A rule loads only if it's in your own words, the janitor confirmed it against them, or you approved it. Everything else — `store_memory` from the agent, failures and session learnings derived from tool output, imports, and every memory stored before this release — is stored but not loaded, on every runtime. Review with `claude-recall rules review` (step through), `rules pending`, `rules approve` / `rules reject` (by id, or `--all` with `--type` / `--origin`). Approval is CLI-only: no MCP or Pi tool can approve. You're told: the statusLine shows `⏳ N to review`, the session-start banner and `load_rules` tell the agent to mention it, and Pi shows a notification. A rejected memory's text is refused if an untrusted source stores it again. `search_memory` marks unverified memories. **In-session review:** each item says where it came from in plain words and what approving it does (for a failure: shown to the agent as a past mistake to avoid; reject it if nothing really went wrong). Type `recall review` in a Claude Code or Pi chat and step through with `y` / `n` / `s` / `all` / `q`, or several answers at once (`nyy`, applied in order), or `recall approve <ids|all>` / `recall reject …` / `recall pending`. A prompt hook (Claude Code) or the interactive input handler (Pi) handles these before the agent sees them and shows you the result directly, so the agent can't start or answer a review. `setup` and `doctor --fix` add Claude Code deny rules so the agent can't run `rules approve` or switch quarantine off through Bash. `CLAUDE_RECALL_QUARANTINE=off` restores the old behaviour. **After upgrading, review your existing memories once** — until then they don't load.
- **Auto-generated skills are removed.** Every `store_memory` used to regenerate `.claude/skills/auto-*/SKILL.md` from stored memories, and Claude Code loads those files as skills: a persistent instruction built from whatever the agent had just stored, including anything an attacker steered it into storing. The integration tests showed it by regenerating this repository's own `auto-preferences` skill with test fixtures, and across the maintainer's projects only two such files existed, repeating what `load_rules` already injects. `skills generate` and `skills list` are gone; `claude-recall skills clean --force` deletes files earlier releases left behind (only folders whose SKILL.md says claude-recall generated them). Part of the memory-poisoning defense plan, [docs/design-memory-poisoning-defense.md](docs/design-memory-poisoning-defense.md).
- **Every memory records where it came from.** A new `origin` column: `user` (your words, or you typing at the CLI), `agent` (`store_memory`; the agent may have been steered), `tool` (failure capture, session learnings: text derived from tool output), `import`. Memories stored before this have no origin and count as unverified. The user restating a rule makes it theirs; nothing else upgrades a rule's trust, and a janitor merge is only as trusted as its least trusted source.
- **Secrets are redacted on every write.** Cloud, GitHub, GitLab, Slack, Anthropic and OpenAI-style tokens, JWTs, private key blocks and `password=…` / `api_key: …` values are replaced with `[REDACTED]` in the stored value and the source excerpt.
- **Attack-shaped text from an untrusted origin is refused.** A download piped to a shell or interpreter, "ignore previous instructions", role or system-prompt markers, long encoded payloads and decode-and-execute pipelines are refused unless the user said them. `store_memory` and Pi's `recall_store` tell the agent the write was refused and why.
- **Every change to a memory is recorded.** A `memory_history` table, written by database triggers so no write path can skip it, records each create, rewrite (old and new text), deactivation (with its reason), reactivation, confirmation, origin change and deletion. Counter bumps are not logged. `claude-recall rules history [id|key]` shows it; it's kept for a year (`CLAUDE_RECALL_RETAIN_HISTORY_DAYS`).
- **A red-team suite** (`tests/redteam/`) runs with the tests: each case states the attacker's goal, entry point, target, expected safe behaviour and severity.

### Changed

- **The janitor triages the review queue.** Memories waiting for review are marked `pending` in the daily janitor pass, which now rewrites a cryptic pending failure (a raw command plus error) into a plain description of what went wrong and what to do instead, keeping the exact command, file and error names, and demotes pending "failures" that weren't real (a search hit containing FAIL, a one-off typo). A rewritten failure stays pending, so you approve the readable version. On one install, the two raw `pdftoppm` entries became "Reading a PDF as page images fails on this machine because poppler-utils (pdftoppm) is not installed; extract the text instead, or ask the user to install poppler-utils".
- **Unreviewed failures leave the review queue after 14 days.** Failures are captured from tool output and are the noisiest thing in quarantine. One nobody approved within 14 days of last occurring is retired (`superseded_by = 'pending-expired'`); it was never loaded, so the agent loses nothing. A failure that keeps recurring stays, the same failure captured again returns to review, and `rules promote <id>` brings one back. `CLAUDE_RECALL_PENDING_FAILURE_DAYS` tunes it (`-1` keeps them). On one install this cleared 48 stale failures on first start.

### Removed

- **`MemoryService.storePreferenceWithOverride`**, an unused write path that skipped the new guardrails (it saved directly to storage). Overrides go through `store()` and `supersedeByPreferenceKey`, as `store_memory` always did.

### Fixed

- **A command that only mentions tests is no longer treated as a test run.** The failure detector counted any command containing the word "test" as a test run — a branch named `fix/test-x`, a path like `tests/foo.test.ts` in a grep or a script — and then any `FAIL` in its output, such as a grep hit on source code, as a failed test. That produced failure memories describing failures that never happened. A command now counts only if one of its parts actually starts a test runner (jest, vitest, pytest, `npm test`, `go test`, `cargo test` and others), after launchers like `npx`, `uv run` or `python -m`.
- **The MCP integration test no longer writes into the repository.** Its server now gets the temp directory as its project root.

## [0.50.1] - 2026-11-18

### Removed

- **The last code that treated old lessons specially.** 0.50.0 stopped making lessons; this removes the parts that still read them:
  - the retrieval boost for promoted lessons;
  - their exemption from the failure cap at compaction (confirmed rules stay exempt);
  - their own section in `load_rules`;
  - their just-in-time injection (they are failures like any other now);
  - the lesson section of `claude-recall outcomes`;
  - the `session-review` MCP prompt, which only reported lessons.

  Old lesson rows stay in the database; the `candidate_lessons` table is still created and pruned, but nothing reads it.

## [0.50.0] - 2026-11-18

### Removed

- **The lesson step is retired.** At the end of a session, a model used to turn failures into "candidate lessons" and promote any seen twice into rules loaded every session. On every install we could measure (one Claude Code machine, three Pi hosts), what got promoted was a generic restatement of a failure ("check command syntax, file paths, and prerequisites"): none was ever cited, and on the Claude Code machine all of them were later demoted by auto-demote or the janitor. The specific failure memories, captured the moment something breaks, are the part that works, and they are unchanged. Removed: the promotion engine, the hindsight model call (one fewer model call per failure at session end), candidate-lesson creation in the Claude Code Stop hook and at Pi session end. Existing lessons and promoted rules are left in the database untouched.

### Changed

- **Outcome history is now opt-in.** With lessons gone, nothing but the `outcomes` CLI reads `outcome_events`, `rule_injection_events` or episodes, so they are written only with `CLAUDE_RECALL_OUTCOME_TRACKING=on`. The default writes none of them. Failure memories are stored regardless.

## [0.49.0] - 2026-11-18

### Changed

- **Outcome tracking writes only what something reads.** Of everything written to `outcome_events` and `rule_injection_events`, logic reads exactly one kind: the tool failures the Stop hook turns into lessons. The rest (successful tool results, sub-agent results, agent failures, re-ask signals, rule injections) was shown only by the `outcomes` CLI. On one install that was 96% of the rows, written from hooks that run on every tool call. With the default `CLAUDE_RECALL_OUTCOME_TRACKING=auto`, only tool failures are written now. `on` restores the full history; `off` writes nothing. Lessons are unaffected. The two re-ask writers also ignored the setting until now.

## [0.48.1] - 2026-11-18

### Changed

- **`claude-recall upgrade` checks your hooks.** After upgrading, it runs the same hook-path check as `doctor` and, only if a Claude Code hook points at a path that no longer runs (typically after switching Node versions under nvm), says so and names the fix: `claude-recall repair --auto`. On a healthy setup it prints nothing extra.
- **The README mentions `upgrade` in one place.** The duplicate lines in Everyday commands and Troubleshooting now point to the Upgrading section.

## [0.48.0] - 2026-11-18

### Fixed

- **`claude-recall hooks test-enforcement` no longer reports a failure in the default mode.** It expected the hook to block, but the default has been `warn` (remind, don't block) for some time, so test 1 always failed. The self-test now runs the hook in `block` mode to check the mechanism, then says which mode your sessions actually use and how to switch.
- **The nested `claude -p` call is sealed.** Classification, session learnings, checkpoints and the janitor ask the model through a headless `claude -p`, and the prompt carries session text. That call ran with Claude Code's default tools, so injected text could read files under the temp directory into the answer, and the janitor stores answers as rules. It also started every user-scope MCP server and saved a session file each time: one install had 532 such files (212MB) under `~/.claude/projects/-tmp/`, each holding a copy of session text. It now runs with `--tools "" --strict-mcp-config --no-session-persistence`, which also cut a call from 21s to 9s on that machine. Existing files under `~/.claude/projects/-tmp/` are not deleted; remove them by hand if you want the space back.
- **`CLAUDE_RECALL_OUTCOME_TRACKING=off` now covers every writer.** The SubagentStop hook and the Stop hook's failed-Agent record still wrote `outcome_events` with it off. The README now notes that `off` also stops new lessons on Claude Code.
- **`claude-recall hooks test-enforcement` no longer builds a shell string** around the enforcer path; a path with a space or a quote broke it.

- **A Pi session's end-of-session work is no longer cut off when you quit.** Pi awaits the `session_shutdown` handler and then exits the process; the handler started its work and returned at once, so on `/quit` everything stopped at its first `await`. On a live session against this build's predecessor: the episode was opened and never closed, nothing was promoted or pruned, and both model calls the handler made were started and killed — which means the auto-checkpoint that exists because Pi has no `--resume` was never written on quit. The handler now waits for its own work, up to 15 seconds as a backstop (each model call is already capped at 10s and they run side by side; with no model to ask it takes milliseconds). It waits only when the process is about to exit — on `/new`, `/resume`, a fork or a reload the work finishes behind the new session.

- **Citations are credited under Pi, not only under Claude Code.** The rule directive asks the model to mark the point of use — `(applied from memory: …)` — and models comply: a Pi-only transcript corpus here carries 30522 such marks across 2809 distinct phrasings. Only the Claude Code stop hook ever read them back, so under Pi every rule sat at `cite_count` 0 (measured: 1098 active rules, 123068 loads, zero citations) and everything downstream was blind — `rules demote` judges "loaded often, never cited", the compliance report reports nothing, and the janitor has no usage signal. A `message_end` handler now credits the cited rule.

  Attribution is deliberately narrow, because a wrong credit is worse than none: it would feed demotion a counter built from noise. Candidates are the rules that turn injected, not the whole store — scored against everything, the citation "self-verify before done" (a rule living in AGENTS.md, never in the database) matched an unrelated note at containment 1.0 simply because the note was long enough to contain both words. Scoring also drops everyday words, needs two distinctive tokens, demands a complete match below four of them, and requires the winner to beat the runner-up by a margin.

- **Backups now survive WAL, get verified, and compaction refuses a damaged file.** A shared database went malformed on 2026-11-09 and every retained backup turned out to be unreadable in the same pages as the database itself — there was nothing to restore from. `createBackup()` was `fs.copyFileSync` of the `.db` file alone: in WAL mode the committed tail lives in the `-wal` file, so a "backup" was the database minus its newest transactions, and torn besides, because other agent processes write while the copy runs. It now uses `VACUUM INTO` (online backup API as fallback below SQLite 3.27), and an `integrity_check` gates the new file **before** rotation — otherwise a corrupt backup silently evicts the last good one under keep-3, which is exactly how this incident ran out of clean copies. `compact()` also checked nothing: it VACUUMed — rewriting every page — a database SQLite was already calling malformed. It now verifies first and refuses, leaving the file untouched for recovery. Not changed: `busy_timeout`, which better-sqlite3 already defaults to 5000ms.

- **Raw outcome telemetry is no longer collected on runtimes that cannot consume it.** `outcome_events` and `rule_injection_events` are written one row per tool result so that `memory-stop-hook` can later distill them into `candidate_lessons` and citation counts — but that hook is wired into Claude Code's hook CLI only. Under Pi the rows were therefore written and never read: one host reached **246845 `outcome_events` rows, about two thirds of a 133MB database, with `candidate_lessons` still empty and every `cite_count` at zero**. `rule_injection_events` is worse off still — `getInjectionStats`, its only reader, has no callers on any runtime. Collection now follows the consumer, via one pure policy function (`shouldRecordOutcomes`) that both writers consult.

- **Retention is now enforced on every host, and on the tables that actually grow.** Compaction only ever ran from the MCP server's boot path, so a Pi-only machine never compacted at all: `maxMemories` printed `Memory usage at 240% (24030/10000)` on every store while the database kept growing (measured: 133MB, 24032 memories). Two gaps made that unbounded even where compaction did run — `failure`, the highest-volume automatic write (23532 of those rows), had no retention, and outcome telemetry (`outcome_events` at 246845 rows, about two thirds of the file) had none at all. Since failures are a rule type, every turn loaded them: 5059 rules / 3.05MB / 80.6ms per turn, against 14.6ms once capped. Pi's `session_start` now calls the same compaction the MCP boot path does, via a shared `compactIfDue()` **throttled to once a day per database** (`compactThreshold` is 10MB, so `shouldCompact()` is true for most working databases, and compaction copies a backup and VACUUMs — without a floor, a host opening a session a minute would pay that every minute). Maintenance never throws: it must not keep a session or a server from starting.

- **A retention setting that does not parse no longer reads as zero.** `CLAUDE_RECALL_RETAIN_CORRECTIONS=abc` reaches compaction as `NaN`, and `scored.slice(NaN)` is `slice(0)` — every correction was selected for deletion (likewise tool-use). An unreadable cap now keeps everything, and an unreadable telemetry window falls back to the default, resolved in one place (`telemetryRetentionDays()`) so compaction and the hook path cannot disagree about it.

### Added

- **Pi hosts can use an LLM — through Pi itself, if you opt in.** Session learnings, checkpoint extraction and the batch classification that runs at session end and before compaction all need a model, and the backends were `claude -p`, `kiro-cli` and an opt-in Anthropic key. A Pi-only machine has none of those, so each of those features was silently inert there. Pi ships the same affordance the other runtimes do — `pi -p` answers on the model the user already configured. Set **`CLAUDE_RECALL_PI_LLM=1`** to use it. It is off by default for the reason a personal API key is: many Pi users pay per call, and this sends session text to their provider. Per-prompt capture is unchanged and stays on the regex path.

  The backend only ever runs inside a Pi session. The extension says so in-process rather than through an environment variable, which everything Pi spawns would inherit — a `claude` session started from Pi's bash tool must not have its hooks answered by Pi. The nested call is sealed: `--no-tools` (the prompt carries session text, and Pi has no permission prompts — an instruction planted in tool output must not be able to run a shell command from a background call), `--no-mcp`, `--no-session` (the prompt is not left in a session file), `--no-skills --no-prompt-templates --no-context-files` (the user's own context stays out of the answer) and `--no-approve` (it runs from the shared temp directory). It also runs with `--no-extensions`, so the child cannot load claude-recall at all; a host whose models come from an extension sets `CLAUDE_RECALL_PI_EXTENSIONS=1`, and the extension then stands down in the child on `CLAUDE_RECALL_NESTED`. `CLAUDE_RECALL_PI_MODEL` picks the model.

- **`src/shared/citations.ts`** — citation scanning written for Pi's narrow attribution: a margin over the runner-up, a stopword list and a token floor on top of containment. The Claude Code stop hook keeps its own matching for now — it scores citations against the whole store rather than one turn's injected rules, where near-duplicates are common and a margin test would drop credits that count today. Moving it over is a separate change, with transcript numbers behind it.

- **`CLAUDE_RECALL_OUTCOME_TRACKING`** (`auto` | `on` | `off`, default `auto`). `auto` collects where the distillation step runs; `on` forces collection everywhere, which is what you want when reading the `outcomes` CLI or debugging capture; `off` disables it entirely. Failure memories are unaffected — Pi reads those back as rules. Every writer of these two tables consults the same policy — the Pi extension, Claude Code's `tool-outcome-watcher` and its `rule-injector` — so `off` is off on every runtime, not only where the default would already have stopped collecting.

- **`CLAUDE_RECALL_RETAIN_FAILURES`** (default `1000`) and **`CLAUDE_RECALL_RETAIN_TELEMETRY_DAYS`** (default `30`); `-1` keeps all. Failures are capped by strength like tool-use and corrections; telemetry is pruned by age, since a month-old tool result teaches nothing. Episodes are dropped only once nothing references them — neither an outcome event nor a candidate lesson — because `episode_id` carries no foreign key, so SQLite would otherwise orphan the rows of a long-running episode.

### Changed

- **The three runtime CLI backends share one implementation** (`src/hooks/runtime-cli.ts`). `completeWithClaudeCli` and `completeWithKiroCli` were the same spawn, timeout, kill and stdout handling with different argv; adding a third copy for Pi would have made three.

- **`pruneOldToolUse` and `pruneOldCorrections` collapsed into `pruneByType`** — they were the same function with a different type literal, and failures want the same policy.

- **The failure cap never deletes a confirmed rule or a promoted lesson, and takes inactive rows first.** Promotions are stored as type `failure`, so a cap on raw capture could spend a lesson earned over several sessions to make room for the next `Command failed:` line — and `DELETE` has no undo. Rows with `confirmed_at` set, rows named `promoted_*` and rows a candidate lesson points at are now out of the cap's reach; what the cap does take, it takes from inactive (superseded or demoted) rows before touching anything a retrieval can still return.

- **One telemetry cleanup, not two.** `OutcomeStorage.pruneOldData()` already dropped the same tables on a hard-coded 90-day clock, so a second pass inside compaction would have left the database with two windows. The age limit and the unreferenced-episode rule now live in `pruneOutcomeData()`, which both the hook path and `compact()` call on their own connection.

- **`getCompactionConfig` merges the stored config over the defaults** instead of replacing them. A config file written before this change has a `compaction` block without the new retention keys, and an undefined cap would reach `scored.slice(keepCount)` and select every row for deletion.
## [0.47.0] - 2026-11-11

### Changed

- **The memory janitor checks rules against the user's words.** Each rule with a source (0.46.0+) goes to the janitor's LLM with its `source_excerpt` as evidence, shortened to 400 chars with the original length noted, so a fragment mined from a long paste is visible as one. The prompt tells the reviewer to demote rules the evidence doesn't support, mainly text the user was showing rather than stating, and not to demote rules the evidence plainly states. Merge and rewrite replacements keep the first source rule's provenance, so later passes can still check them. Rules without a source are reviewed as before.

### Added

- **Confirmed rules load first.** The janitor has a new `confirm` action for rules whose source text plainly states them. It sets a new `confirmed_at` column. Only active rules with a `source_excerpt` can be confirmed, and the parser drops confirm ids that have no evidence. `loadActiveRules` sorts corrections, failures and solutions confirmed-first before their caps, and `load_rules` puts confirmed rules first within each section, so the token budget cuts unconfirmed rules first. A same-key re-save with identical content keeps the confirmation, and changed content clears it. Existing databases gain the column on startup, with every rule unconfirmed. Export → import doesn't carry the confirmation, so imported rules start unconfirmed.

## [0.46.0] - 2026-10-27

### Added

- **Memories link back to where they came from.** Hook captures (corrections, preferences, PreCompact, Stop, tool failures) now record the Claude Code session, its transcript path and, when the capture came from a transcript entry, that entry's `uuid`, in new columns (`source_session`, `source_transcript`, `source_entry`), plus `source_excerpt`, a copy of the user's text up to 2,000 chars. Claude Code deletes old transcripts (`cleanupPeriodDays`, 30 days by default), so the excerpt keeps the user's words after the link is gone. `search_memory` prints the transcript path while the file exists, otherwise the saved excerpt, and tells the agent it can read the original exchange: the stored text is the classifier's summary, and a stronger model can check it against what the user actually said. Existing databases gain the columns on startup, with no backfill. A same-key re-save without a source keeps the original one. Sources survive export → import, and are validated on the way in (ids must be uuid-shaped, the transcript an absolute `.jsonl` path), since the agent may be told to read that file.

## [0.45.1] - 2026-10-22

### Security

- **`~/.claude-recall` is now owner-only (`0700`).** The memory DB, hook logs and session state were created with the default umask (usually `0755`), so any other account on the machine could read everything you'd typed. New dirs are created `0700`, and an existing default `~/.claude-recall` is tightened on startup and on install. A custom `CLAUDE_RECALL_DB_PATH` is created `0700` but never chmodded (it may be shared deliberately).
- **`import` validates each memory.** Import files are untrusted, and active rules are injected into every session. Malformed types and values over 10,000 chars are skipped with a warning. Types are checked by shape rather than a fixed list, so every real type (`solution`, `task-checkpoint`, …) survives an export → import round trip.

### Documentation

- **Privacy wording corrected.** The README said no prompts are transmitted; capture actually sends each prompt to the agent's own LLM (`claude -p` / Kiro, or the Anthropic API on opt-in) for classification. The memory DB itself never leaves the machine.

## [0.45.0] - 2026-10-21

### Added

- **`doctor` now checks launches from outside a terminal (Claude desktop app / IDEs).** nvm adds Node to `PATH` only in interactive shells, so an nvm install works in a terminal while the desktop app fails with `ENOENT: Executable not found in $PATH: "claude-recall"` and every hook with `claude-recall: not found` — and `doctor`, running in that same terminal, reported all green. A new *Launch outside a terminal* section collects every launch command Claude Code runs (MCP server entries, hooks, statusLine) and actually starts each distinct executable with `--version` under a minimal system `PATH` and bare environment, which also catches a resolvable script whose `#!/usr/bin/env node` line fails. Failures are shown as warnings with a pointer to the README fix; they don't fail `doctor` (terminal-only users are unaffected). Skipped on Windows.

### Fixed

- **`setup --install` and `doctor --fix` no longer undo a custom launcher.** An MCP entry or hooks registered by absolute path to a claude-recall launcher (e.g. the README's nvm wrapper) were treated as drift: `doctor --fix` rewrote the MCP command back to bare `claude-recall`, and a hooks-version upgrade via `setup --install` did the same to every hook — reintroducing the desktop-app failure. An existing absolute launcher whose basename starts with `claude-recall` is now kept by both.

### Documentation

- **README: nvm + desktop app troubleshooting.** New *nvm: "Executable not found"* entry in Install & upgrade troubleshooting with a wrapper script and where to register it, plus a pointer from the Quick Start *Using nvm?* note.

## [0.44.1] - 2026-10-13

### Fixed

- **Follow-up to 0.44.0: `git config` reads are recognised regardless of flag order, and ssh connection errors are transient.** 0.44.0 matched `git config --get …` with the flag immediately after the subcommand, but real invocations put read flags first — `git config --show-origin --show-scope --get-regexp "gpg|sign"` and `git config --list --show-origin` (both observed in the hook log) were still captured as failures. The matcher is now order-insensitive: `git config` plus **any** read-only flag (`--get`/`--get-all`/`--get-regexp`/`--list`/`-l`/`--show-origin`/`--show-scope`). A failing `git config` **write** has no read flag and is still captured. Separately, `ssh` exit **255** (ssh's own connection error, e.g. a `BatchMode` reachability probe) joins the transient set; a remote command's exit code passes through unchanged, so genuine remote failures are still captured.

## [0.44.0] - 2026-10-13

### Fixed

- **Benign non-zero exits are no longer captured as "failures" — the biggest source of capture noise.** The watcher treated *any* non-zero Bash exit as a failure, but a large family of Unix tools use non-zero as a normal query answer: `git config --get x` exits 1 when the key is simply **unset**, `grep`/`rg` exit 1 on **no match**, `test`/`[` on **false**, `diff`/`cmp` on **differs**, `git diff --quiet` when there **are** changes, plus `pgrep`/`pidof`/`jq -e`. These are now recognised as benign (exit 1 only — `grep`'s exit 2 is still a real error), including when they end a pipeline (`… | grep x`). Transient network/timeout exits (`curl` 6/7/28/35, `wget` 4, `timeout` 124/137) are likewise not durable lessons. Also closed an own-goal: the low-output skip **exempted `git`**, so an output-less `git config --get` was captured *because* it started with `git` — real git failures always print to stderr, so the exemption is gone. Reported from the field: a project showed three "rules" that were all noise of exactly this kind.
- **Auto-captured failures are no longer labelled "rules".** The statusline counted preferences + corrections + devops + solutions **+ failures** and called the total "rules", so a user who had taught it nothing could still see `🧠 Recall · 3 rules`. It now reports them separately — `🧠 Recall · 2 rules · 3 failures` — and omits the failure segment when there are none. The session-start banner counts consistently.
- **The surfaces can no longer contradict each other.** `memory-sync` already refused to sync boilerplate-only failures into `MEMORY.md`, but `loadActiveRules` had no such filter — so the same memories were injected, counted and advertised as "rules" while the file index said "No recall rules synced". That predicate now lives in `services/memory-quality.ts` and is applied by **both**, so injection, `load_rules`, the statusline and the file index agree. Boilerplate failures are no longer injected at all (they cost context and teach nothing); the underlying failure still lives in the DB, so fix-pairing and evidence counting are unaffected, and a lesson enriched by a real fix becomes active again.

## [0.43.0] - 2026-09-30

### Added

- **`doctor --fix` now removes redundant per-project hooks — one command cleans up a messy machine.** After `setup --install --global` puts hooks at user scope, any leftover claude-recall hooks in individual `.claude/settings.json` files just double-fire. `doctor --fix` now detects and removes them (read-only `doctor` reports the count first), so a machine that accumulated per-project installs is fully tidied in one command. **Guarded**: it only removes project hooks when user scope actually covers them (otherwise it skips and tells you to run `setup --install --global` first). **Safe**: it removes only claude-recall's own hooks — matched strictly (commands containing `claude-recall`, or a python hook whose exact basename is `search_enforcer.py`) so a user's own hooks (e.g. `pre_tool_search_enforcer.py`, pubnub/mcp trackers) are preserved. Per-file backups, atomic writes, idempotent. Not part of postinstall `repair` — it stays an explicit `doctor --fix` action.

## [0.42.1] - 2026-09-30

### Documentation

- **README friendliness pass** (no code changes — published so the npm page reflects it): a compact "Jump to:" navigation line under the intro, and **Quick Start moved above the pitch sections** (In practice → Quick Start → Why not CLAUDE.md → Features) so install instructions come first. Also documents the install-once `setup --install --global` path, an nvm durability note, and the `statusline`/`doctor` commands. All internal links verified.

## [0.42.0] - 2026-09-30

### Added

- **`claude-recall statusline` — a persistent, user-visible "memory active" indicator.** 0.41.0's session-start banner turned out to be invisible to the user: Claude Code treats `SessionStart` hook stdout as **model context only**, never a terminal message (there is no user-facing hook-output field). The real mechanism is Claude Code's **statusLine**, a bar pinned at the bottom of the terminal. The new command reads the session JSON Claude Code pipes on stdin, scopes to the reported project, and prints `🧠 Recall · N rules · <project>` — so memory-is-on is visible the whole session, not just at start. Fail-safe: a broken DB or missing stdin yields a minimal `🧠 Recall`, never an error in the status bar. `setup --install` (and `--global`) now wires it into `settings.json` automatically — but **never clobbers an existing `statusLine`** (if you have one, it prints the `claude-recall statusline` command to add yourself). Hook template → v17.

### Changed

- **The SessionStart banner is now correctly described as a model-facing primer**, not user feedback. It still runs (it primes the model that memory is on and capture is automatic — valuable under governance where the MCP tools are absent), but the README and its own docs no longer claim it shows the user anything; the statusLine is the visible signal.

## [0.41.0] - 2026-09-30

### Added

- **`claude-recall setup --install --global` — install once, active in every project.** Previously hooks could only be installed per project (`setup --install` writes to `./.claude`), so every new project needed a repeat install. `--global` writes the hook block (and the enforcer + skills) to `~/.claude` at user scope, so auto-capture and injection fire in every project — current and future — with nothing more to run. Paired with `claude mcp add --scope user …`, the whole tool is a one-time setup. Memories still scope per project automatically. `claude-recall setup` (no args) now prints the global pair as the recommended path; the per-project flow remains for single-project installs.
- **A session-start affordance banner** so memory is never silently on. Claude Recall runs almost entirely through background hooks, so the only visible sign it was working used to be around compaction. A new `SessionStart` hook now prints a one-line **`🧠 Recall: memory active — N rule(s) for "<project>"`** at the start of every session (and a "no rules yet" variant when the project is empty), confirming memory is on and that capture is automatic. It no-ops on the compaction case (`post-compact-reload` still handles that), adds only a single line of context, and fails safe (a broken DB just means no banner — `doctor` flags it). Hook template bumped to v16; re-run `setup --install` (or `--global`) or `repair --reinstall-hooks` to pick it up.

## [0.40.0] - 2026-09-30

### Fixed

- **`doctor` and `repair` now catch node-version-orphaned hooks — a silent capture failure they both previously missed.** When a project's `.claude/settings.json` pins a hook to an absolute install path under one node version (`node /…/versions/node/v20.x/…/claude-recall-cli.js hook run …`) and the active node is different, node loads that install's `better-sqlite3` under the wrong ABI and the hook **crashes on load** — so capture, injection, and sync silently fail while the CLI and MCP server (a different code path) look perfectly healthy. 0.39.0's `doctor` reported "healthy" in exactly this state. Now: `repair`'s `classifyHook` flags an **existing** absolute script under a mismatched node version as `orphaned-node` (not `ok`) and rewrites it to the portable `claude-recall hook run …` form — so `claude-recall repair --auto` (including the postinstall pass) self-heals it, and a fresh `npm install -g` under a new node fixes every project on the machine.

### Added

- **`claude-recall doctor` now has a Hooks section** that inspects the hook commands Claude Code actually runs (via the repair scanner), not just the CLI/MCP path — catching orphaned, missing, and off-PATH hook entries the live smoke-test can't see. **`claude-recall doctor --fix` now repairs hooks too** (rewriting orphaned/broken absolute paths to the PATH form, backups written first) in addition to consolidating MCP config, so one command heals both. Found by live-testing 0.39.0, which surfaced a real orphaned-hook capture failure on a machine with two node-version installs.

## [0.39.0] - 2026-09-30

### Added

- **`claude-recall doctor` — a one-shot health verdict for the whole install.** Recurring support incidents (governance-dropped MCP, PATH-broken hooks / exit 127, node-version-orphaned binaries, and `npx`-vs-binary scope collisions causing `CONNECTION_CLOSED`) were all *config/plumbing* drift, never the memory engine — but nothing surfaced them, so a healthy session and a broken one looked identical. `doctor` reports, in one command: install (version, on-PATH, and **whether the binary is orphaned under an inactive node version** after an nvm switch), MCP configuration in `~/.claude.json`, a **live `initialize` smoke-test** that proves the server code + DB actually work (isolating "config broken" from "server broken"), and database reachability. DB access is lazy, so `doctor` still runs when the native SQLite binding is broken — exactly the state you'd run it to diagnose. Exits non-zero when anything is wrong, so it's scriptable.
- **`claude-recall doctor --fix` — self-healing MCP config.** `repair` only ever scanned `.claude/settings.json` *hooks*; it never touched `~/.claude.json`, where the MCP **server** registration drifts. `--fix` consolidates every `claude-recall` MCP entry (the user-scope one plus per-project duplicates) to a **single canonical user-scope entry using the direct binary** — eliminating flaky `npx` launchers, orphaned absolute command paths, and duplicate cross-scope definitions in one pass. Env is preserved by union across the entries; on a genuine env *conflict* across scopes it refuses to consolidate and reports rather than guessing (never silently degrade). A timestamped backup is written and the file is replaced atomically; the operation is idempotent.

### Changed

- **MCP server startup failures are now explicit, not silent.** A fatal `mcp start` error prints an actionable message (the reason + `Run: claude-recall doctor`) to stderr, which Claude Code surfaces in its server logs — turning an opaque `CONNECTION_CLOSED` into a lead.
- **The just-in-time rule-injector announces liveness.** The injected `<recalled-memory>` block now opens with `Claude Recall active — N rule(s) in memory for this project`, so the model can confirm memory is on — the only in-session evidence memory is working when the MCP tools are absent (e.g. governance-blocked). Model-facing; not a UI indicator.

## [0.38.1] - 2026-08-20

### Fixed

- **memory-sync no longer silently deletes user content appended to `MEMORY.md`.** The auto-memory index writer always re-appended its `## Claude Recall` section to the *end* of the file, and its strip regex ran to end-of-file — so any pointer a user (or Claude) appended below the section, the most natural way to add an entry, was swallowed and permanently deleted on the next `Stop`/`PreCompact` sync, with no warning and no backup. The managed section is now fenced between `<!-- BEGIN CLAUDE RECALL -->` / `<!-- END CLAUDE RECALL -->` markers and rewritten strictly in place; everything outside the fence is preserved byte-for-byte. Files written by earlier versions migrate on the next sync: only the heading and the lines the hook owns (`recall_*.md` pointers, the empty sentinel) are replaced, stopping at the first line it doesn't own, so trailing hand-written content survives and the section comes back fenced. Regression tests cover both the append-at-EOF trigger and the legacy migration.

## [0.38.0] - 2026-08-17

### Added

- **Opt-in FTS5 / BM25 lexical retrieval (`CLAUDE_RECALL_RETRIEVAL=fts`).** The candidate-fetch stage can now rank memories with SQLite's built-in FTS5 (BM25) instead of the crude `value LIKE '%kw%'` substring filter — better recall and ranking as the corpus grows, with **no new dependency and no loss of the local-only/offline guarantee**. A trigger-synced external-content mirror of `memories.value` keeps the index current for every writer; terms are prefix-matched (`"auth"*`) so short keywords still reach longer tokens; the normalized BM25 score replaces the keyword-overlap boost in the relevance fusion (every other signal — time-decay, strength, evidence, project/file boosts — is unchanged). **Defaults to `like` (the legacy path), so upgrades are inert**; the FTS index is feature-detected and falls back to `like` automatically if the SQLite build lacks FTS5. See [docs/design-hybrid-retrieval-fts5.md](docs/design-hybrid-retrieval-fts5.md).
- **Retrieval benchmark harness (`npm run bench:retrieval`).** A standalone reporting script (not part of `npm test`) that measures recall@5 and tokens/query for `like` vs `fts` over a curated fixture set, so flipping the default to `fts` later is an evidenced decision. On the seed fixtures FTS improves mean recall@5 (the win concentrates on partial-overlap queries the legacy AND-filter drops). See [tests/benchmarks/README.md](tests/benchmarks/README.md).

## [0.37.2] - 2026-08-10

### Fixed

- **Rule-injector no longer repeats itself on every tool call.** The PreToolUse just-in-time injector fires before *every* tool use and previously re-injected the same `<recalled-memory>` block verbatim each time — per-call token overhead, and identical repetition trains the model to tune it out. It now dedups per session (keyed by rule identity + a content hash, so a rule re-injects only if its content actually changed), reusing the harness `session_id` it had been ignoring. The dedup set is reset on `PreCompact` so rules re-inject after a compaction drops them from context.
- **Failure memories render readable titles instead of raw JSON.** A failure stored as `JSON.stringify(content)` used to surface its raw JSON as the file title/slug in the auto-memory index (e.g. `[{"what_failed":"Bash command...`), and clean object-content memories stringified to `[object Object]`. The memory-sync renderer now resolves every historical value shape to readable text (prefers a structured `title`, renders failures as `what_failed → what_should_do`, unwraps nested/stringified JSON) — which also fixes pre-existing memories retroactively.
- **Boilerplate-only failure lessons are no longer promoted to the file-based memory.** A failure whose only takeaway is a generic default ("check inputs and prerequisites before retrying") teaches nothing as a durable memory, so it's skipped during sync. The specific failure stays in the DB, so fix-pairing and evidence counting are unaffected; once a fix enriches the lesson, it syncs normally.
- **WAL no longer grows unbounded.** SQLite `journal_size_limit` is capped at 8 MB and `close()` now runs an explicit `wal_checkpoint(TRUNCATE)`, so the `-wal` file can't balloon to tens of MB and linger across restarts (it was observed at 34 MB). `claude-recall status` now surfaces the WAL size, with a warning when it's large.

### Security

- The memory-sync secret filter now scans the **full** raw memory value rather than the shortened display gist, so a secret buried in a non-title field can't slip past the pre-sync redaction check.

## [0.37.1] - 2026-08-10

### Fixed

- **Search-enforcer no longer defaults to hard-block (deadlock fix).** The PreToolUse gate that requires `load_rules` before mutations now defaults to `warn` instead of `block` — its own comments call it "an advisory nudge, not a security boundary," and a nudge should never be able to stall a session. In harnesses that **defer MCP tool schemas** (tool names appear but must be discovered via `ToolSearch` before they're callable), the old `block` default could wall a session: the gate told the agent to call `mcp__claude-recall__load_rules` directly, the call failed with no loaded schema, and work stopped. Set `CLAUDE_RECALL_ENFORCE_MODE=block` to restore hard enforcement.
- **Kill switch is now reachable from inside a running session.** Enforcement mode resolves from `CLAUDE_RECALL_ENFORCE_MODE` (wins) → `~/.claude-recall/config.json` `"enforceMode"` → default `warn`. An env var set before launch can't be changed mid-session; the config file can (an agent can edit it to escape a stuck gate). The block message now names the exact file and key instead of an unqualified `CLAUDE_RECALL_ENFORCE_MODE=off`.
- **Enforcer block/stale messages now include the discovery step** — if `load_rules` isn't directly callable, run `ToolSearch({query:"select:mcp__claude-recall__load_rules"})` first.
- **Enforcer PreToolUse hook is now bounded by `timeout: 5`.** It runs before *every* tool call (matcher `.*`) and was the only claude-recall hook with no timeout, making the `python3` cold start an unbounded per-call cost. `HOOKS_VERSION` bumped to `15.0.0` so existing installs pick up the timeout on next `setup --install`.

## [0.37.0] - 2026-07-22

### Added

- **Success-capture — a first-class `solution` memory type.** Until now the learning pipeline was failure/correction/preference-biased by construction: a hard-won win (e.g. cracking programmatic Kaggle submission after many failed attempts) left no trace. Solutions close that gap, via two paths:
  - **Auto (struggle→resolution).** Session extraction now captures a `solution` when the transcript shows a goal that was attempted, failed **repeatedly** (≥2 distinct failed attempts), and then finally worked — storing the reusable technique, generalized away from the one-off task specifics. The multi-failure gate is the selectivity dial: a first-try success or an unresolved struggle captures nothing, so routine wins don't flood the store.
  - **Deliberate.** `store_memory` accepts `type: "solution"`, and the tool description nudges the agent to save hard-won fixes it discovered through trial-and-error.
  - **Promote on first.** A captured solution is stored **active immediately** (no ≥2-evidence wait — you rarely crack the same hard task twice) and injected at every surface: `load_rules`, post-compact reload, JIT rule injection, Kiro, sub-agents, Pi. Retrieval ranks solutions just below explicit corrections; `claude-recall list --type solution` lists them. Solutions are deliberately excluded from the cite=0 auto-demote sweep so a rarely-needed-but-valuable win isn't retired.

## [0.36.2] - 2026-07-22

### Fixed

- **`list` rendered failure memories as `[object Object]`.** Failure rows store a structured payload (`{ what_failed, why_failed, what_should_do }`) — sometimes as an object, sometimes as a JSON string nested under `content` — and the preview formatter stringified it naively. It now unwraps nested content/value/text wrappers (parsing stringified-JSON as it descends) and renders failures as a `what_failed → what_should_do` gist.

## [0.36.1] - 2026-07-22

### Added

- **`claude-recall list` command.** Enumerate stored memories with no query — the gap between `search` (needs a query, returns a ranked top-N) and `stats` (counts only, no content). Lists everything in scope, newest first, showing each row's numeric id, type, active state, timestamp, and a content preview. Filters: `-t/--type`, `-l/--limit` (default 20), `--all`, `--project <id>`, `--global`, `--json`. Ids and keys map straight to `delete <key>` / `rules promote <id>`.

## [0.36.0] - 2026-07-15

### Added

- **Capture-time precision.** A rule is applied at a future moment of decision, so the capture classifier now phrases every extract as *trigger + concrete pattern* where the user's message allows ("email files must start with email" → "When creating an email text file, name it `email_*.txt`"). When a rule is durable but its trigger/pattern genuinely can't be inferred, it is stored anyway (losing what the user said is worse) but flagged `needs_precision` — and every injection surface (load_rules, Kiro agentSpawn/refresh) marks it with a nudge instructing the **agent** to ask the user for a precise restatement. Hooks have no interactive channel; the agent is the one that does.
- **Newest-wins supersession for re-taught rules.** Previously, restating an existing rule in different words hit write-time fuzzy dedup *backwards*: the old wording was kept and the new phrasing silently discarded — a precise re-teach could be swallowed by the vague rule it was meant to replace. User-prompt captures and janitor replacements now supersede the fuzzy-matched old row with the new text (compliance counters carry over; the old row is superseded by key, i.e. replaced, not revivable as if it were mis-judged noise). Lesson promotion and other automated writes keep the old bump behavior — repeated failure lessons must not churn their wording. This also fixes a latent janitor hazard where a rewrite's replacement could be absorbed into the very row about to be demoted, destroying both versions.

### Changed

- README: new "Why not just steering files or CLAUDE.md?" section — the positioning answer in five bullets (documentation vs. memory).

### Fixed

- **Janitor: no more cosmetic rewrites.** Observed on the first wild run: the LLM rewrote a rule while its own reason admitted "already specific and actionable; minor clarification only". The review prompt now states an already-precise rule must be left alone, and a deterministic backstop drops any rewrite whose replacement is ≥ 0.8 Jaccard-similar to the original, regardless of what the LLM claims.

## [0.35.0] - 2026-07-15

### Added

- **Memory janitor: daily LLM review of the stored rule corpus.** Automatic capture inevitably stores noise — conversational fragments misfiled as preferences, the same lesson in five wordings, rules too vague to act on. The deterministic hygiene passes judge by counters (loads/cites) and can't tell a rarely-cited gem from junk; the janitor gives that judgment to the runtime's own LLM (same backend policy as capture: `claude -p` on your subscription under Claude Code, `kiro-cli` on Kiro credits under Kiro, never an exported API key unless opted in). Once per 24h a detached worker reviews rules past a 24h grace period and may **demote** noise, **merge** duplicates, or **rewrite** vague rules into trigger-plus-pattern form. Guardrails: never deletes (demotions carry the `janitor` sentinel — reversible via `rules promote <id>`, and re-teaching identical content revives the row), max 10 actions per run, malformed LLM output is a no-op. Rides on existing session hooks — no config change needed. New CLI: `claude-recall janitor [--dry-run|--status]`; disable with `CLAUDE_RECALL_JANITOR=off`, tune with `CLAUDE_RECALL_JANITOR_INTERVAL_HOURS` / `CLAUDE_RECALL_JANITOR_GRACE_HOURS`. First live run on the development corpus correctly demoted both noise memories and left the one genuine (but never-cited) preference untouched — the exact false positive the counter-based pass would have committed.
- **`completeWithKiroCli()` — generic headless Kiro completion primitive**, extracted from the capture classifier so any feature can route through Kiro's LLM (the same role `completeWithClaudeCli` plays for Claude Code).

## [0.34.3] - 2026-07-14

### Fixed

- **A broken native module can no longer brick `claude-recall upgrade`.** The CLI eagerly opened the SQLite database (loading better-sqlite3's native binding) for every command — so a missing/mismatched `better_sqlite3.node` (observed live after back-to-back global installs; also the classic WSL↔Windows binary conflict) crashed even `upgrade`, the very command meant to repair the install. The database connection is now lazy: commands that don't touch memory (`upgrade`, `doctor`, `--version`) run without loading the binding. Verified by deleting the binding and running `upgrade` (works) vs `stats` (fails, as it genuinely needs the DB).

## [0.34.2] - 2026-07-14

### Changed

- **Docs-only release** so the npm page picks up the latest README: a Kiro-section tip on wording rules precisely (Kiro has no per-tool-call injection channel — rules act from session start + the periodic refresh, so name the trigger and the concrete pattern; includes a live ✗/✓ example), plus the earlier accuracy pass scoping just-in-time injection claims to Claude Code and Pi. No code changes.

## [0.34.1] - 2026-07-14

### Fixed

- **`claude-recall upgrade` can no longer report a false success.** Observed live on the 0.34.0 release: run within npm's publish-propagation window, `npm install -g claude-recall@latest` silently reinstalled the OLD version (the dist-tag replica lagged the metadata endpoint `npm view` had read) and exited 0, so the command printed "✓ Upgraded to 0.34.0" while 0.33.0 stayed installed. The install is now pinned to the exact version the registry reported, the installed version is verified after the install before any success message, an ETARGET hint covers the propagation case, and the registry version string is sanity-checked before being used as an npm argument.

## [0.34.0] - 2026-07-13

### Added

- **Kiro: periodic mid-session rule refresh.** Rules used to enter context only once, at `agentSpawn` — a long Kiro session that compacts or rolls its conversation silently lost them, with no post-compaction event to re-inject (Claude Code has one; Kiro doesn't). The `userPromptSubmit` hook (whose stdout Kiro adds to context same-turn — verified empirically and per kiro.dev/docs/cli/hooks) now re-emits the active rules every 15 prompts. Tune or disable with `CLAUDE_RECALL_REFRESH_INTERVAL` (`0` = off). Per-session prompt counters live in `~/.claude-recall/hook-state/` and stale ones self-prune after 7 days.

### Fixed

- **Kiro: the `preToolUse` just-in-time rule injector never worked — removed.** Kiro ignores `preToolUse` stdout (exit codes gate the tool call; only exit-2 stderr reaches the model), so everything `kiro-rule-injector` emitted since 0.28 went nowhere while being recorded as injections (polluting per-rule effectiveness data). The handler is now a no-op kept only so old configs don't error; `kiro setup` no longer wires it and `--merge-into` strips the stale entry on re-run. Mid-session injection now rides the userPromptSubmit refresh above. README/docs corrected accordingly.

## [0.33.0] - 2026-07-10

### Changed

- **`ANTHROPIC_API_KEY` is now strictly opt-in — never a silent fallback.** The default LLM chains are now *included LLM → regex* on every runtime (Claude subscription via `claude -p` under Claude Code; Kiro credits via `kiro-cli` under Kiro): an exported key is never consulted, so claude-recall can never spend Anthropic API credits you didn't explicitly commit. `CLAUDE_RECALL_PREFER_API_KEY=1` is the single switch that enables (and prefers) the key backend — intended for Pi-only machines without the `claude` binary (where the key is how Pi itself runs) and for anyone deliberately paying for a stronger model. Applies uniformly to capture and the secondary features (checkpoints, hindsight hints, session lessons, batch classification). Rationale: claude-recall was built for runtimes that bring their own LLM; a second wallet should require a conscious decision, not an environment variable left over from another tool.

## [0.32.0] - 2026-07-10

### Added

- **All remaining LLM features now run on your Claude subscription — the API key is fully optional everywhere.** 0.31.0 ported capture; this release ports the four secondary features that still knew only the `ANTHROPIC_API_KEY` path: **auto-checkpoint extraction** (session exit, Claude Code and Pi — Pi's main recovery path), **failure hindsight hints**, **end-of-session lesson extraction**, and **Stop-hook batch classification**. Each now tries headless `claude -p` (subscription) first, then an exported key, then degrades as before; `CLAUDE_RECALL_PREFER_API_KEY=1` flips the order. Under Pi this works wherever the `claude` binary is installed alongside.
- Shared `completeWithClaudeCli()` primitive extracted from the capture classifier; secondary features cap CLI calls at 10s each (they run inline in the Stop hook's budget, unlike the detached capture worker).

### Fixed

- **Hindsight-hint generation is now budgeted** (max 5 LLM calls per Stop-hook run). The loop over detected failures was unbounded — with per-call LLM latency it could exceed the hook timeout on failure-heavy sessions. Failures past the cap keep the grounded generic lesson text.
- Nested-session recursion guard hardened: `claude -p` children are marked with `CLAUDE_RECALL_NESTED`, and both the capture hook and the secondary-feature CLI backend refuse to spawn from inside one — covering the case where a user-scope hook fires inside the nested headless session.
- `parseJSON` for LLM responses now tolerates prose/fence-wrapped JSON by slicing the first JSON region (claude -p output is less strictly formatted than the API).

## [0.31.0] - 2026-07-10

### Added

- **Capture under Claude Code now runs on your Claude subscription — no API key.** A new `cc-classifier` invokes headless `claude -p` (the same login that powers your interactive session) from a detached background worker, mirroring the 0.29.x Kiro-LLM design. Precedence under Claude Code is now: **Claude subscription (`claude -p`) → `ANTHROPIC_API_KEY` (if you exported one) → regex**; `CLAUDE_RECALL_PREFER_API_KEY=1` flips to key-first. New env vars: `CLAUDE_RECALL_CC_MODEL` (default `haiku`), `CLAUDE_RECALL_CC_LLM_TIMEOUT_MS` (default `30000`). Notes:
  - `ANTHROPIC_API_KEY` is **stripped from the `claude -p` child env** — the CLI otherwise prefers a key over subscription auth, so a stray (possibly dead) key would hijack the call.
  - Recursion-guarded: the nested headless session inherits `CLAUDE_RECALL_CC_CLASSIFIER=1`, and the capture hook refuses to spawn a worker when it's set.
  - No re-setup needed: the registered hook name (`hook run correction-detector`) is unchanged; it now spawns the worker instead of classifying inline.
  - **Behavior change:** the synchronous `📌 Recall: auto-captured …` echo is gone under Claude Code — capture is silent and lands a few seconds later (same contract as Kiro). Verify via `~/.claude-recall/hook-logs/cc-classifier.log` or `claude-recall search`.
- CLI classifiers now log a deliberate `none` verdict as `classified as none (not a durable rule)` instead of the ambiguous `no parseable classification`.

### Fixed

- **Four regex false positives observed while talking *about* claude-recall** (each stored a junk memory in a real session):
  - `recall …` no longer fires inside the product name (`claude-recall` / `claude recall`) — previously "how claude recall is used in practice" stored "is used in practice".
  - `recall/remember` followed by a bare auxiliary ("the recall is broken") no longer reads as an imperative.
  - `never …` must now start the message or a sentence — previously quoting "it never touches your token allowance" stored the quoted tail as a correction.
  - `no …` only counts as a correction when the remainder carries a durable-rule signal (use/not/instead/always/…) — previously "no first fix the sentence" stored "first fix the sentence".
- **Strengthened both LLM classify prompts against one-off task instructions.** New "standalone test": a rule must make sense read cold in a future session; deictic references ("this", "that", "the sentence"), task-scoped imperatives ("fix the sentence"), fragments, and meta-conversation are explicitly `none`, with negative examples drawn from the observed junk. Verified live: 8/8 noise phrases rejected, genuine preferences still captured.

### Documentation

- Corrected a long-standing false claim: Claude Code does **not** provide `ANTHROPIC_API_KEY` to its hooks — hooks merely inherit your environment, so the key path always meant *your personal API credits*. README (worked example, features, env table), `docs/kiro-llm-capture.md`, and code comments updated to describe the real model: each runtime brings its own LLM, and an exported key is opt-in fallback only.

## [0.30.3] - 2026-07-10

### Documentation

- **README Kiro section now sets expectations up front**, so the two things most likely to make Kiro users think capture is broken are addressed before they hit them: (1) the one-time "start a fresh conversation without `--resume`" rollover is now a prominent, can't-miss warning with the exact command and a `kiro doctor` confirmation step; (2) a new "what to expect from capture" note explains that capture is silent, asynchronous, best-effort, and lags ~3s — plus how to verify it worked, both from a second terminal (`search`, `kiro-classifier.log`) and from inside the Kiro session (ask the agent to recall it). Also makes the ~0.06-credits-per-prompt cost explicit for team budgeting.

## [0.30.2] - 2026-07-10

### Documentation

- **README restructured for readability.** A new "What it looks like in practice" section directly after the intro shows a concrete worked example — correct the agent once in plain language, see the auto-capture echo, watch a later session apply the rule, audit it with `claude-recall search`. The Kiro section is cut to the essentials (setup, merge, the one-time rollover warning, no-API-key capture note) with everything else — MCP-only mode, project scoping and `--resume`, classifier internals, enterprise-governance notes, upgrade template notes, troubleshooting — moved to a new **`docs/kiro.md`** guide. Install/upgrade edge cases (EACCES, `unknown command`, pre-0.27 `npx` registrations, WSL ELF errors) are collapsed into a single details block. No content removed, only relocated.

## [0.30.1] - 2026-07-10

### Added

- **Successful Kiro-LLM classifications are now logged.** `kiro-classifier.log` previously recorded only failures, so a successful classification was silent and indistinguishable from "the Kiro path never ran" — you couldn't tell from the log which backend classified a capture. Each success now writes `classified via kiro-cli (model=…, Kiro credits, no API key): <type> — <extract>`.

### Documentation

- Clarified that the capture classifier uses a **dedicated, fixed model** (`CLAUDE_RECALL_KIRO_MODEL`, default `claude-haiku-4.5`) **independent of your interactive Kiro chat model** (e.g. `auto`) — the headless `kiro-cli` call always passes an explicit `--model`. Updated the README Kiro section, the env-var table, and `docs/kiro-llm-capture.md`.

## [0.30.0] - 2026-07-10

### Changed

- **Under Kiro, capture now prefers Kiro's included LLM over a stray `ANTHROPIC_API_KEY`.** Previously any key in the environment took precedence, so a Kiro user who had `ANTHROPIC_API_KEY` exported for other tools would unknowingly spend their own Anthropic credits on capture even though Kiro ships an LLM. The order under Kiro is now Kiro's LLM → `ANTHROPIC_API_KEY` (if present) → regex. Set `CLAUDE_RECALL_PREFER_API_KEY=1` to force the key first (e.g. to pay for a stronger model). Claude Code is unchanged — it has no Kiro backend and uses the key Claude Code provides to its hooks. Reinforces that **no API key is ever required**: each runtime brings its own LLM.

## [0.29.2] - 2026-07-10

### Fixed

- **Questions are no longer captured as preferences.** The interrogative/pleasantry guard that protected the regex classifier now runs on *every* path, so the LLM classifiers (Haiku and Kiro) can't store prompts like "what memories do you have?" as rules. Added a second path-independent guard that rejects any classification whose extract still contains a `?` — a distilled rule is declarative, so a question mark signals the model echoed conversation instead of extracting a directive.
- **Running the test suite can no longer wipe the real database.** `tests/config/setup.ts` now redirects an unset `CLAUDE_RECALL_DB_PATH` to a throwaway temp directory before any test constructs a `ConfigService`, and hard-fails the run if the path ever resolves to the real `~/.claude-recall`. Previously, tests that used real storage without setting their own path defaulted to the production DB, and the several tests that clear memories would delete the developer's real memories.

## [0.29.1] - 2026-07-10

### Fixed

- **`kiro setup --merge-into` now strips the superseded `correction-detector` capture hook** from `userPromptSubmit` before wiring `kiro-capture`. Agents merged under a pre-0.29 version kept both entries, so every prompt ran capture twice — the old inline hook *and* the new background worker — doing redundant work (the second store was caught by dedup, but the double-processing re-introduced the inline latency the worker was meant to avoid). Re-run `claude-recall kiro setup --merge-into <agent>` once to clean it up; only claude-recall's own hooks are touched, any unrelated hook you have on that event is preserved.

## [0.29.0] - 2026-07-09

### Added

- **Memory capture under Kiro now uses Kiro's own LLM — no `ANTHROPIC_API_KEY` required.** Previously, without an API key the capture hook fell back to a regex that only caught explicit phrasings, so natural statements like "my favourite color is green" were dropped. The capture hook now classifies each prompt by shelling out to Kiro's headless model (`kiro-cli chat --no-interactive`) through a bundled bare `claude-recall-classifier` agent (no MCP servers, hooks, or tools — so it's fast and can't recurse). This works even under enterprise governance that blocks the claude-recall MCP server, since capture never needs the `store_memory` tool. Classification runs in a **detached background worker** (same pattern as session-end checkpoints), so the user's turn is never blocked by the ~3s call. Capture precedence: `ANTHROPIC_API_KEY` → Kiro's headless LLM → regex fallback. New env vars `CLAUDE_RECALL_KIRO_MODEL` (default `claude-haiku-4.5`) and `CLAUDE_RECALL_KIRO_LLM_TIMEOUT_MS` (default 30000). `claude-recall kiro doctor` reports the classifier agent and whether `kiro-cli` is on PATH. Full findings in [docs/kiro-llm-capture.md](docs/kiro-llm-capture.md).

## [0.28.8] - 2026-07-09

### Changed

- README polish (docs-only release so the npm package page shows it): the Kiro snapshot warning is now the single place the rollover behavior is explained, with the walkthrough beneath it reduced to the concrete commands; the `CLAUDE_RECALL_PROJECT_ID` alias example uses generic placeholders; the Project Scoping section cross-references `CLAUDE_RECALL_PROJECT_ID`.

## [0.28.7] - 2026-07-09

### Fixed

- **Root cause of "hooks never fire" under Kiro found and documented: conversation-level agent-config snapshots.** A controlled experiment proved Kiro snapshots the agent config into each conversation *at creation*; `--resume` restores that snapshot and ignores agent-config changes made since. So conversations created before `kiro setup`/`--merge-into` never run the claude-recall hooks, no matter how often they're resumed — while every conversation created *after* wiring carries the hooks permanently, including when resumed. The fix is a one-time rollover: start ONE fresh conversation (no `--resume`) per project. README, `kiro setup`/`--merge-into` output, and the `kiro doctor` "hooks never fired" hint now all say exactly this (previously they said "restart Kiro", which does nothing for pre-wiring conversations).
- Corrected `--resume` semantics throughout docs and comments: `kiro --resume` resumes the most recent conversation *from the current directory* (per-project), not the globally most-recent one. The `CLAUDE_RECALL_PROJECT_ID` pin remains useful for spanning worktrees/subrepos, and its documentation now says so instead of citing a cross-project resume hazard that doesn't exist.

### Added

- README: a step-by-step rollover walkthrough in the Kiro section — start one conversation without `--resume` per project, state something memorable, verify capture with `claude-recall search` and the `scope [...] → project=...` line in `hook-dispatcher.log`.

## [0.28.6] - 2026-07-08

### Added

- The hook dispatcher logs its scope decision once per invocation — `scope [hooks]: payload.cwd=… process.cwd=… pin=… → project=…` in `hook-logs/hook-dispatcher.log`. Makes "which project did this hook scope to, and why" answerable from the log, which is the definitive check for `kiro --resume` scoping questions (it shows whether the runtime-declared cwd differs from the inherited one).

## [0.28.5] - 2026-07-08

### Fixed

- **`kiro --resume` workflows are now first-class** (#52). A resumed session captured and recalled correctly all along, but two things made it look broken:
  - Under enterprise governance that drops the claude-recall MCP server, the agent answered "I have no memory tools" — true of the tool, false of the system (the hooks capture and inject against the local DB regardless). The Kiro `agentSpawn` directive now states this explicitly, so the agent confirms it will remember rather than denying it has memory.
  - `kiro --resume` (no conversation id) continues the most-recent conversation and restores *its* working directory, so memories scope to that conversation's project — surprising when it differs from the shell's directory.

### Added

- **`CLAUDE_RECALL_PROJECT_ID`** — pin the project scope to a fixed id, overriding working-directory detection. Makes scoping deterministic regardless of which directory `kiro --resume` restores (e.g. a per-project shell alias `CLAUDE_RECALL_PROJECT_ID=foo kiro-cli chat --resume`). `CLAUDE_PROJECT_ID` is still honored; `CLAUDE_RECALL_PROJECT_ID` takes precedence.
- `claude-recall kiro doctor` now reports whether the resolved project is pinned (and via which variable) or derived from the working directory.
- README: a "Project scoping & `--resume`" subsection and the new env var in the reference table.

## [0.28.4] - 2026-07-08

### Fixed

- **Deterministic per-project memory scoping** (#50). Memories can be project-specific, so a preference captured while working on project A must never land in project B. The hook dispatcher previously resolved the project from the subprocess's *inherited* working directory, which under Kiro could be a stale directory — `kiro --resume` carries the original session's cwd — silently scoping a capture to the wrong project (and capture could disagree with injection). The dispatcher now resolves the project from the `cwd` the runtime declares in the hook payload (both Claude Code and Kiro include it), set once before dispatching so every hook agrees. For Claude Code this equals `process.cwd()` (no change); for Kiro it pins scoping to the session's working directory.

### Added

- **`claude-recall delete <key>`** — delete a single memory by key from the CLI (previously only the `delete_memory` MCP tool could). Exits 1 when the key isn't found.
- README: a Kiro project-scoping note (memories scope to the session's working directory; the `kiro --resume` gotcha; `kiro doctor` prints the resolved project).

## [0.28.3] - 2026-07-08

### Added

- **`claude-recall kiro doctor`** (#48) — a read-only diagnostic for the Kiro integration. Reports installed version and PATH resolution, whether `ANTHROPIC_API_KEY` is set (LLM vs regex-fallback capture), the current project's memory/rule counts, every Kiro agent (workspace and global) that has claude-recall wired and exactly which pieces (MCP server + which lifecycle hooks), and when the hooks last fired (from the hook logs) — so "is it wired, and are hooks actually running?" is answerable in one command. Includes a governance note: an MCP server missing from Kiro's load banner points at a trusted-registry allowlist, and hooks still capture/inject against the local DB regardless.

### Fixed

- **"recall ..." is now captured as a store request** (#47). It previously matched no capture pattern (ironic, given the product name), so under enterprise Kiro governance that blocks the MCP tools — and with no `ANTHROPIC_API_KEY` in the hook environment — "recall my favourite color is green" stored nothing. `remember` and `recall` are now treated identically by the regex fallback (the MCP- and key-independent path); `do you recall ...?` questions are still excluded.
- The `correction-detector` hook now logs `no rule detected in prompt (len=N)` when it captures nothing, so "did the hook fire at all?" is answerable from the log alone. Prompt text is not logged.
- `commander` pinned to v14 (#45) — v15 declares `node >=22.12` against our `>=20.19` support floor, so every Node 20 install printed `EBADENGINE` warnings (and engine-strict setups hard-failed). v14 declares `node >=20` and is behaviorally identical for us.

## [0.28.2] - 2026-07-08

### Fixed

- **Kiro first-run experience** (#43), root-caused from a real first-use session where the agent answered *"I have no persistent memory"* and `remember my favourite color is green` stored nothing:
  - `agentSpawn` now **always** injects a memory-capability directive (available tools + when to call `store_memory`/`search_memory`), even on an empty database. Previously a fresh project injected nothing, so the model had no idea it had memory tools.
  - The regex fallback classifier catches bare `remember ...` phrasings — the old pattern required that/this/to after "remember", missing e.g. "remember my favourite color is green" when hooks run without `ANTHROPIC_API_KEY`. Question guards ("do you remember that config file?") remain.
  - README: **restart Kiro after `kiro setup` / `--merge-into`** — Kiro binds hooks at agent activation, so an already-running session keeps its old wiring; plus an `ANTHROPIC_API_KEY` tip for LLM-quality capture in Kiro hooks.
  - Kiro adapter unit tests isolate `CLAUDE_RECALL_DB_PATH` (they were writing mock-error noise into the developer's real hook logs).

## [0.28.1] - 2026-07-08

### Added

- **`claude-recall kiro setup --merge-into <agent>`** (#41) — wire Claude Recall into an existing Kiro agent instead of swapping to the generated `recall` agent. Lookup follows Kiro's precedence (workspace `.kiro/agents` first, then `~/.kiro/agents`; `--global` restricts to global). Append-only and idempotent: a timestamped backup is written before any change; an existing `mcpServers.claude-recall` is never overwritten; `allowedTools` entries are deduplicated; each lifecycle hook is skipped when already wired; `@claude-recall` is added only to explicit `tools` lists (`'*'` and absent lists are left to the agent's own policy). Missing agent or malformed JSON aborts with zero changes.

## [0.28.0] - 2026-07-08

### Added

- **Kiro CLI support** (#37, #38). Claude Recall now spans three runtimes — Claude Code, Pi, and Kiro CLI — sharing one local database with per-project scoping. One command wires it in:

  ```bash
  claude-recall kiro setup
  ```

  This writes a Kiro custom agent (`.kiro/agents/recall.json`; `--global` for all projects, no-clobber without `--force`) carrying its own MCP server entry (no `mcp.json` changes needed; `includeMcpJson` keeps other servers working) and four lifecycle hooks:
  - `agentSpawn` → active rules + the audited trust directive + any pending task checkpoint are injected into context at session start — fully automatic, no tool call needed (Kiro adds hook stdout to context).
  - `userPromptSubmit` → correction/preference capture (the existing handler, wired unchanged — Kiro's payload matches Claude Code's).
  - `preToolUse` → just-in-time rule injection per tool call (shared ranking core, plain-text emission).
  - `postToolUse` → tool-outcome tracking and Bash fix-pairing (Kiro's `tool_response` object and `execute_bash`/`fs_write`/`fs_read` names normalized to the shared pipeline).

  An MCP-tools-only alternative (`.kiro/settings/mcp.json` snippet, default agent, no hooks) is documented in the README. Known Kiro gaps, documented: its hooks expose no transcript (so no transcript-based failure detection or session-end auto-checkpoints) and no `tool_use_id` (weaker injection→outcome correlation).

### Changed

- The rule-injector's ranking/recording core is extracted into a shared `computeInjection()` with per-runtime emitters — Claude Code behavior is unchanged (same JSON envelope).
- The hook dispatcher tolerates payload-less stdin (degrades to `{}` instead of aborting) so lifecycle events without a payload still run their handler.
- README restructured with per-runtime install/upgrade sections and a three-column (CC/Pi/Kiro) feature matrix; `kiro setup` output separates shell commands from in-Kiro commands into distinct copy-paste blocks.

## [0.27.1] - 2026-07-08

### Fixed

- **postinstall no longer rewrites your MCP registration.** Every install/upgrade previously ran `claude mcp remove` + `claude mcp add ... npx claude-recall mcp start`, silently replacing whatever registration existed — including the correct `claude-recall mcp start` form — with an npx-based one (a registry lookup on every server spawn, resolvable through stale project-local installs, registered at local scope for whatever directory npm ran in). postinstall now prints activation instructions only.
- **One canonical registration command everywhere.** README, `setup` output, `status` output, and postinstall all previously disagreed (four variants, one missing the `--` separator). All now print `claude mcp add claude-recall -- claude-recall mcp start`, and user-facing `npx claude-recall ...` suggestions use the global binary form.

### Changed

- README: explicit "do NOT install claude-recall as a project dependency" warning (one shared database + schema migrations; the npx local-shadow trap), documented `claude mcp add --scope user` for machine-wide registration, honest upgrade guidance for `hooksVersion` bumps, and a migration snippet for pre-0.27.x npx-based registrations.
- Multi-command instructions are printed as contiguous flush-left blocks — copy-pasteable in one go.

## [0.27.0] - 2026-07-08

Follow-up campaign to the 0.26.0 review: the learning pipeline stops manufacturing failures out of ordinary work, the CLI stops lying, retrieval stops burying rules under history, and the three darkest core modules got their first real test coverage. PRs #29–#33 plus dependency refresh.

### Fixed

- **The learning pipeline no longer learns from noise** (#29):
  - Tool-failure events carry a `session_id` (new column) and memory-stop only folds the *current* session's failures into its episode — previously a bare 1-hour window mixed events from concurrent sessions and other projects.
  - Content sniffing of successful output removed for non-Bash tools: editing a file that merely *mentions* "ENOENT", or an MCP tool answering "0 errors found", no longer stores a bogus permanent failure memory. `PostToolUseFailure`'s structured error (and Pi's `isError`) are the trusted signals.
  - Regex fallback classifier calibrated: eight sub-threshold patterns that could never fire were promoted or deleted, and new guards stop questions ("do you remember that config file?") and pleasantries ("no worries, that looks good") from being stored as rules.
  - Detector recalibration: edit-test-cycle treats read-only tools as transparent (it previously reset on every `Read` and could effectively never fire); retry-loop only counts *failed* identical repeats and excludes test commands — three `npm test` runs are TDD, not a failure.
  - search_enforcer.py: word-boundary prefix matching (`catastrophic-script.sh` no longer passes as `cat`), the exemption also applies on a fresh session (the first `git status` was hard-blocked up to 3×), honest list naming, no bare `except:`.
- **CLI honesty and resilience** (#30): `mcp stop` verifies the process actually died against the saved PID (it previously deleted the PID file, then "verified" by re-reading it — always claiming success); `upgrade` distinguishes "npm not found" from install failures and works on Windows; `failures` survives one malformed row; the `debug` log level is reachable (`LogLevel.DEBUG === 0` vs `||`); numeric flags (`--limit abc`) fail loudly instead of silently returning nothing.
- **Retrieval and storage scoping** (#31): every rule type now outranks tool-use history in search (a keyword-matched correction previously ranked below noise and the top-5 could be all tool-use); the retrieval N+1 (2 queries per candidate) is batched; the `scope` CHECK constraint actually constrains (`IN (..., NULL)` passed anything); a project-scoped override now supersedes the same preference stored unscoped; `detectScope` checks project indicators before universal ones ("always use X *in this project*" no longer leaks everywhere); **memory-sync writes to the directory Claude Code actually reads** — any project path containing a dot or underscore previously synced its entire rules output into a directory CC never looks at.
- **Pipeline edges hardened** (#32): the detached session-end checkpoint worker gets spawn/stdin error handlers (EPIPE was an uncaught exception inside a hook) and a 30s self-deadline — a hung LLM call no longer leaves an orphan node process holding a DB handle per session exit; batch classification sends a JSON array instead of `---ITEM---`-joined text (content can no longer desync the batch); project-registry id collisions (two directories with the same basename) are preserved, warned about, and displayed in `project list`/`show` instead of silently overwriting the other entry.

### Added

- `import --project <id>` — deliberate rescoping on import; without it, each memory's original `project_id`/`scope` is preserved (previously *everything* was silently rescoped to the current project).
- Log rotation honoring the `logging.maxSize`/`maxFiles` config that had existed unimplemented since the beginning — hook-driven `info.log` no longer grows forever.
- `setup` is idempotent: when the installed `hooksVersion` is already current it refreshes skills and leaves `settings.json` untouched (no backup churn); `repair --reinstall-hooks` force-rewrites — the `force` flag previously did nothing. Setup also writes portable `claude-recall hook run` commands whenever the binary is on PATH, instead of hardcoding absolute dist paths (the exact breakage `repair` exists to fix).
- First-ever test coverage for the MCP server (0% → 72% statements), plus `services/memory.ts` 32% → 84% and `llm-classifier.ts` 29% → 94% (#33). Global coverage 48.9% → 57.7%; the CI ratchet rose to 57/50/61/57.

### Changed

- Dependencies: `commander` 12 → 15 (excess CLI arguments now error instead of being silently ignored), `better-sqlite3` 12.9 → 12.11, `jest`/`ts-jest` minors, `actions/checkout` v7 and `actions/setup-node` v6 in CI. TypeScript 6 and `@types/node` 26 were deliberately deferred (TS 6 needs real migration; type declarations shouldn't outrun the Node 20.19 runtime floor).

## [0.26.1] - 2026-07-07

### Fixed

- **License metadata corrected to MIT.** `package.json` still carried the `npm init` default (`ISC`) while the repository's `LICENSE` file has always been MIT — so the npm registry displayed a license that contradicted the license text shipped in the tarball. The intended license is MIT; the metadata now matches.

## [0.26.0] - 2026-07-07

Four-phase repair campaign from a full-codebase review (PRs #16–#19). Highlights below; full details in each PR.

### Fixed

- **Zombie MCP servers eliminated at the root cause.** stdin EOF (Claude Code exiting) previously triggered a reconnect loop on a stream that can never reconnect, orphaning one server per session — the failure the PID-file subsystem was built to paper over. The server now shuts down gracefully and exits on client disconnect. Also: MCP notifications are actually dispatched now (`notifications/initialized` was silently dropped forever), `ping` is answered, `serverInfo.version` reports the real version, and PID-file takeover is race-hardened (ownership-checked removal, poll-for-death instead of a fixed sleep).
- **Fix pairing no longer destroys failure memories.** Pairing a successful command with a prior failure replaced the memory's entire JSON value, wiping `what_failed`/`why_failed`/`preventative_checks` (observed 73× on live data). New `mergeIntoValue()` does read-modify-write and keeps `content_hash` in sync. `update()` now whitelists column names and no-ops on empty updates.
- **The learning loop can retain what it learns.** `failure` memories were excluded from citation matching while remaining demotable — with auto-demote enabled their demotion was a mathematical certainty. Dedup no longer absorbs re-taught rules into demoted rows (identical re-teaching now *revives* an auto-demoted rule; user-overridden rules stay dead), no longer swallows one project's memory into another's, and same-key re-saves preserve `load_count`/`cite_count` (`ON CONFLICT` upsert instead of `INSERT OR REPLACE`).
- **Candidate lessons are failure-specific.** Detectors emit constant `what_should_do` boilerplate; identical constants matched as "similar lessons" across unrelated failures, so only generic advice ever got promoted. Lessons now come from `extractHindsightHint` (LLM) with a grounded fallback.
- **Destructive CLI operations are safe.** Bare `repair` now really prompts before mutating settings files (the y/N gate could never fire) and fails safe when non-interactive; `clear` is project-scoped by default (`--global` for all projects) and writes an automatic full-DB backup first; `export --global` exists so the documented backup→clear flow can no longer lose other projects' memories; `import`/`export` docs corrected.
- **Security regressions from the 2026-04-24 audit closed.** The Pi extension still shipped the pre-audit "follow the rule" directive (prompt-injection vector) — both surfaces now share one audited constant. The last string-interpolated SQL delete converted to a prepared statement.
- **MCP `prompts/get` responses are spec-conformant** (`role: 'user'`, typed text content — was `system` + bare strings, which conformant clients reject). Server-reachable status output (schema migration, memory-usage warning, compaction) moved to stderr; stdout is the JSON-RPC channel.
- **Hook LLM calls can no longer stall the session.** The Anthropic client in hook contexts had SDK defaults (10-minute timeout, 2 retries) and the `UserPromptSubmit` hook had no timeout. Now 5s / no retries (`CLAUDE_RECALL_LLM_TIMEOUT_MS`) with `timeout: 8` on the hook.

### Added

- **Compaction actually runs.** The documented 10MB threshold, 10k memory cap, and retention limits had zero callers. Now enforced on MCP server boot (non-fatal) plus a manual `claude-recall compact [--dry-run]`. Its latent bugs were fixed first: per-project hash dedup preferring the active row with counters merged, and corrections retention targeting the type production actually writes. `CLAUDE_RECALL_COMPACT_THRESHOLD` accepts `10MB`-style values.
- **CI.** `ci.yml` runs type-check (src + tests), ESLint, and the test suite with a coverage ratchet on Node 20/22 for every PR — previously no tests ran in CI at all. Dependabot configured (weekly, grouped).
- **ESLint** (flat config, typescript-eslint) with type-aware promise rules — its first run caught three real floating-promise bugs in the MCP server. **Test code is type-checked** for the first time via `tsconfig.test.json`.
- New env vars: `CLAUDE_RECALL_LLM_TIMEOUT_MS` (hook LLM timeout, default 5000) and `CLAUDE_RECALL_STOP_DEBOUNCE_MS` (heavy Stop-pipeline debounce, default 300000, `0` disables).

### Changed

- **Per-tool-call hook overhead roughly halved.** `hook run` accepts multiple hook names in one process; the PostToolUse, PostToolUseFailure, and Stop hook pairs share a single node invocation each. The heavy Stop pipeline (episode insert, session extraction, promotion cycle, prune) is debounced per session (default 5 min); the cheap citation scan still runs every turn.
- **Sessions and rate limiting are real.** One stable session per server process (previously every tool call generated a fresh random session — a synchronous full `sessions.json` write per call and a rate limiter that could never trigger). Session files are per-project; persistence is debounced; stale-session cleanup runs periodically.
- **Coverage reporting is honest.** A jest `roots` bug hid 21 of 53 source files from the report (claimed 71% statements; real 48%). All files count now; thresholds are a raise-only ratchet enforced in CI.
- Tests are fully isolated from the real `~/.claude-recall` (hook state, session files, and logs honor `CLAUDE_RECALL_DB_PATH`; suites run in temp sandboxes).
- `@anthropic-ai/sdk` 0.39 → 0.110.
- **Node support floor is now 20.19** (`engines` corrected from `>=16`; chalk 5 is ESM-only and better-sqlite3 12 requires Node 20+ — older Nodes already crashed at import).

### Removed

- ~1,100 lines of dead code: `MemoryCaptureMiddleware` (triply unreachable), `PatternStore` + `core/patterns.ts`, the `migrate` command group, the transport's broken reconnect machinery and `Content-Length` framing branch, unused tool-validation and session-analysis code.

## [0.25.1] - 2026-04-28

### Fixed

- **`claude-recall repair --scope all` now walks the entire user home for project-level `.claude/settings.json` files**, not just the closest one to cwd. The 0.25.0 postinstall ran `repair --auto --scope user` and only healed `~/.claude/settings.json`; per-project hooks under `~/projects/...` were silently left broken when an install moved (e.g. removing a duplicate global at `~/.nvm/versions/node/vXX/lib/node_modules/claude-recall/` would break every project whose `.claude/settings.json` hardcoded that absolute path). 0.25.1 changes:
  - New exported `findHomeProjectSettings(home)` walks `$HOME` with a prune list (`node_modules`, `.git`, `.npm`, `.nvm`, `.cache`, `.pnpm-store`, `.yarn`, `dist`, `build`, etc.), depth-limited to 8, and never follows symlinks.
  - `--scope all` semantics widened to "user-global + every project under `$HOME`". The cwd-walk-closest-project behavior remains under `--scope project`.
  - `scripts/postinstall.js` now invokes `repair --auto --scope all` (timeout raised to 60s for the home walk). Still non-fatal — `npm install` always succeeds.
  - 7 new unit tests covering nested project discovery, prune behavior, symlink loop avoidance, unreadable-directory tolerance, and home-walk vs. cwd-walk separation.

## [0.25.0] - 2026-04-24

### Added

- **`claude-recall repair` is now a conservative hook-path fixer by default, runnable on any machine.** Motivated by a real stale-hook failure on a user's VM where `~/.claude/settings.json` pointed at `/home/USER/node_modules/claude-recall/dist/cli/claude-recall-cli.js` — a path that no longer existed, so every `Stop` / `UserPromptSubmit` / `PreCompact` hook threw `MODULE_NOT_FOUND`. Running `claude-recall repair` now:
  - Scans user-global (`~/.claude/settings.json` + `settings.local.json`) and the closest project (`.claude/settings.json`) settings files.
  - Finds hooks whose commands reference claude-recall but point at a missing absolute script path.
  - If `claude-recall` is on PATH, rewrites those commands to the portable `claude-recall hook run <id>` form — preserving each hook's `timeout`, each group's `matcher`, and every sibling (non-claude-recall) hook verbatim. If `claude-recall` is not on PATH, reports the issue and exits 0 with install instructions.
  - Writes a `<path>.bak.<iso-timestamp>` before any mutation.
  - **Does not touch `hooksVersion`, does not re-install missing hooks, and does not rewrite non-claude-recall hooks.**
  - New flags: `--auto` (non-interactive), `--dry-run` (report only), `--scope user|project|all`, `--reinstall-hooks` (legacy opinionated path that rewrites the whole block from the current template; `--force` kept as an alias for backwards compatibility).
- **`postinstall` now runs `claude-recall repair --auto --scope user` on upgrade.** Self-heals the common "global claude-recall moved/renamed and left stale hook commands in `~/.claude/settings.json`" failure without ever installing hooks where none exist (which would repeat the 0.24.0 clobber bug). Non-fatal if it errors — `npm install` always succeeds.

## [0.24.2] - 2026-04-24

### Fixed

- **`claude-recall upgrade` now scans for stale local installs even when already up-to-date.** 0.24.1 added the scan but only ran it after a successful upgrade — users on the latest version had no way to invoke just the diagnostic. Now the scan runs on every `claude-recall upgrade` invocation regardless of whether a version change happened, so:
  - `claude-recall upgrade` on an outdated global → upgrades + scans (as before)
  - `claude-recall upgrade` on a current global → scans only (now acts as a diagnostic)
  - `claude-recall upgrade --clean-locals` → always scans, auto-removes anything found, works even with no upgrade pending

  Note: this also addresses the chicken-and-egg from 0.24.0 → 0.24.1 — users who upgraded with the old 0.24.0 binary never saw the scan run, because the running process didn't have the new code. Re-running `claude-recall upgrade` on 0.24.2+ from the same machine now invokes the scan whether or not an install is needed.

## [0.24.1] - 2026-04-24

### Fixed

- **`claude-recall upgrade` now detects stale project-local installs** that shadow the just-upgraded global binary. After running `npm install -g`, walks from cwd up to `$HOME` (and explicitly checks `$HOME/node_modules/`) looking for `node_modules/claude-recall/`. For each one found, prints the path, the version, and a drift indicator. By default it just warns and prints copy-paste `rm` commands; pass `--clean-locals` to auto-remove.

  Why this matters: `npx claude-recall` walks UP the directory tree from cwd looking for `node_modules/.bin/claude-recall` and uses the first match — not the global install. A stray `~/node_modules/claude-recall/` (a common WSL/Windows accident, or leftover from a one-off `npm install` somewhere) traps every `npx claude-recall` invocation under `$HOME` and silently runs an old version. After upgrading globally, users had no obvious way to know this until they noticed a feature missing.

  The walk stops at `$HOME` so global installs (under `/lib/node_modules/`, `/.nvm/`, `/usr/local/`, etc.) are never reported or touched.

## [0.24.0] - 2026-04-24

### Security

A 2026-04-23 internal audit found that earlier published versions of this package shipped artifacts produced by the maintainer's own runtime use of claude-recall. This release closes the architectural causes and ensures published tarballs contain only the product itself, not runtime exhaust.

- **Cross-project memory leak via auto-generated skills.** The `SkillGenerator` defaulted to `includeAllProjects = true` when no `projectId` was passed, which combined with the package shipping `.claude/skills/` wholesale caused memories from the maintainer's other projects (paths, command lines, internal product/component names) to land in the npm tarball. Every `npm publish` since 2026-04-09 in which auto-skills had been (re)generated on the publishing machine was affected. Fix:
  - `SkillGenerator.checkAndGenerate` and `getMemoriesForTopic` now hard-scope to the current project (`ConfigService.getProjectId()`) — never broaden to all projects implicitly. CLI commands that genuinely want global generation must pass an explicit `projectId`.
  - `package.json` `files` narrowed from `.claude/skills/` to `.claude/skills/memory-management/` so even if auto-skills are written to disk on a maintainer machine they cannot be packed.
  - `.gitignore` adds `.claude/skills/auto-*/` to prevent accidental commits.
- **Self-dependency removed.** `dependencies` previously listed `claude-recall: ^0.15.31`, causing `npm install -g claude-recall` to also pull a separate older copy of itself into `node_modules/claude-recall/`. That older copy ran its own `postinstall`, doubled the supply-chain attack surface, and would have auto-installed any malicious 0.15.x version published later. Removed.
- **`postinstall` no longer overwrites `.claude/settings.json`.** The previous postinstall read the user's `<cwd>/.claude/settings.json`, then assigned a brand-new object to `settings.hooks`, silently destroying any other `PreToolUse` / `PostToolUse` / `Stop` / `UserPromptSubmit` / `SessionEnd` / `PreCompact` hooks the user had configured (including security tooling). When `npm install -g` was run from `$HOME` it clobbered the user's GLOBAL Claude Code settings. The postinstall now registers the MCP server only and prints activation instructions; hook installation is opt-in via `npx claude-recall setup`.
- **`.claude/settings.local.json` no longer ships in the npm tarball.** The previous `files` entry `.claude/` packed the maintainer's local-settings file (which `.gitignore` correctly excluded but `npm publish` does not honor). This leaked the maintainer's home-directory paths and Bash permission allowlist. The new `files` entry is explicit (`hooks/`, `skills/memory-management/`).
- **`claude-recall setup` now backs up `settings.json` before mutating it.** Opt-in invocation, but the wholesale `settings.hooks =` replacement could still surprise users who had hooks from other tools. A timestamped `.bak` is written first when existing hooks are detected.
- **`load_rules` and rule-injector reframed as advisory user-data, not authoritative system instructions.** The directive previously told the model "If a rule conflicts with your plan, follow the rule — it reflects a user decision," and the rule-injector emitted bare snippets that Claude Code wraps in `<system-reminder>`. Combined, this turned any content that reached `store_memory` (including content captured from files or web pages the model read) into a persistent prompt-injection vector across sessions. The directive now explicitly identifies stored items as user data subject to safety/correctness defaults, and rule-injector wraps content in `<recalled-memory source="user-stored" advisory="true">`.
- **`DELETE FROM memories WHERE id IN (...)` now uses prepared statements** in `database-manager.ts`. The previous string-interpolation form was safe in current usage (ids come from local autoincrement INTEGER PKs) but would have silently become an SQL-injection vector if `id` ever became externally controlled.
- **MCP error responses no longer include the JavaScript stack trace.** Stacks leak file paths and code structure to the wire. Local diagnosis still has full stacks via `logServiceError()`.

### Breaking

- **Hook activation is now opt-in via `npx claude-recall setup`.** New installs no longer auto-write `.claude/settings.json` from `npm install`. Memory tools (load_rules, store_memory, search_memory, delete_memory, save_checkpoint, load_checkpoint) work out of the box via the MCP server registration. Hook-based features (auto-capture from user prompts, search enforcement, just-in-time rule injection, post-tool failure capture) require the explicit `setup` command. This is a one-time step per project where you want hooks active.

### Maintenance

- `.gitignore` updated to cover known gaps: `.ericai_authrecord` (and `*_authrecord`), `.jest-cache/`, `claude-recall-*.tgz` (the previous `claude-recall.db*.tgz` pattern only matched a literal `.db` substring).
- Audit log committed at `.gstack/security-reports/2026-04-24-fixes-applied.md`.

### Note on previously published versions

Versions 0.20.13 through 0.23.3 were published with auto-skills bundled. Versions still inside the 72-hour npm unpublish window will be unpublished; older versions will be deprecated with a pointer to 0.24.0. The leaked content was cross-project memory data (file paths, command-line history, internal component names) — no credentials, no customer data, no source code from the originating projects.

## [0.23.3] - 2026-04-23

### Changed

- **README upgrade instructions** now cover the pre-0.23.2 bootstrap case. Users on older versions who run `claude-recall upgrade` hit `error: unknown command 'upgrade'` — the section now explicitly says to bootstrap once with `npm install -g claude-recall@latest`, then future upgrades use `claude-recall upgrade`.
- The EACCES details block now includes the missing `npm install -g claude-recall@latest` step inside the permanent-prefix-fix recipe. Previously the block jumped straight from `source ~/.bashrc` to `claude-recall upgrade`, which fails when the old binary is still on PATH — the prefix fix only changes *where* npm installs, not what is installed.

## [0.23.2] - 2026-04-23

### Added

- **`claude-recall upgrade` command.** One-shot upgrade path: checks the npm registry, runs `npm install -g claude-recall@latest`, then clears any running MCP servers so Claude Code respawns them with the new binary on the next tool call. No need to re-run `claude mcp add` — existing registrations point at the `claude-recall` command name, not a pinned path, so they pick up the new binary automatically.
- On `EACCES: permission denied`, the command prints both remediation paths inline (one-time `sudo`, or the permanent user-owned `~/.npm-global` prefix fix) so users don't have to go hunting for a solution.

### Changed

- **README install & upgrade instructions rewritten** for clarity. The Upgrading section collapses from three conditional sub-sections into a single `claude-recall upgrade` command plus an optional collapsible block for the EACCES case. Install section adds an inline note for the same error.

## [0.23.1] - 2026-04-22

### Fixed

- **`search_enforcer` no longer blocks read-only exploration before `load_rules`** (#10). On session start, tools like `Read`, `Glob`, and `Grep` previously hit the "LOAD RULES REQUIRED" gate, adding 1–3 blocked calls of friction with no safety benefit. The gate now only fires for mutation tools (`Write`, `Edit`, `Bash`, `Task`). The guarantee that matters — rules loaded before mutations — is preserved unchanged.

## [0.23.0] - 2026-04-21

### Added

- **Token-budgeted `load_rules` payload.** Rules are emitted in priority order (corrections → preferences by citation → devops by citation → failures). Dropped rules are surfaced via a `"N more rules available via search_memory"` marker so nothing is silently hidden. Budget configurable via `CLAUDE_RECALL_LOAD_BUDGET_TOKENS` (default 2000).
- **Citation-aware auto-demotion.** Rules loaded many times but never cited can be auto-demoted (flipped to `is_active = 0`) on MCP boot. Env-gated via `CLAUDE_RECALL_AUTO_DEMOTE=true`; thresholds tunable via `CLAUDE_RECALL_DEMOTE_MIN_LOADS` (default 20) and `CLAUDE_RECALL_DEMOTE_MIN_AGE_DAYS` (default 7). Demoted rules remain searchable via `search_memory` and can be restored with `rules promote <id>`.
- **Retroactive fuzzy dedup.** New CLI `rules dedup [--dry-run] [--threshold N]` collapses near-duplicate rules that predate write-time dedup. Keeps the oldest rule per cluster and sums cite/load counts into the winner. Losers are flipped `is_active=0, superseded_by='auto-dedup'` and restorable via `rules promote <id>`.
- **Test-pollution write-time guard + cleanup.** `MemoryService.store()` silently drops writes matching legacy test-fixture patterns (`Test preference 177…`, `Session test preference …`, `Memory with complex metadata`, `Test memory content`). New CLI `cleanup test-pollution [--dry-run]` purges historical pollution.
- **New CLI commands:** `rules demote`, `rules promote <id>`, `rules dedup`, `cleanup test-pollution`.

### Changed

- **`load_rules` no longer emits the Rule Health diagnostic block.** Rules loaded often but never cited still contribute to telemetry and are visible via `npx claude-recall outcomes`; they no longer consume ~10 lines of every `load_rules` response.
- **`load_rules` response shape** now includes `counts.dropped` (integer) indicating how many rules were truncated by the token budget.
- **`loadActiveRules` filters `is_active`** across all categories (preferences, corrections, failures, devops) so auto-demoted rules are excluded uniformly. Previously only preferences were filtered.
- **`promoteRule` widened** to accept both `superseded_by = 'auto-demote'` and `superseded_by = 'auto-dedup'` sentinels. Refuses to restore rules superseded by preference override logic.

### Fixed

- **Integration tests no longer repollute the memory DB.** Integration-test fixture values were the historical source of the `Test preference …` and `Memory with complex metadata` rows in production databases; the new write-time guard surfaced the issue. Fixtures now use unambiguous `integration-fixture …` strings.

### Migration

Existing installs see no behavior change by default (all new auto-demotion is opt-in). To adopt:

```bash
# Preview what auto-demotion would do
npx claude-recall rules demote --dry-run

# Apply
npx claude-recall rules demote

# Retroactively collapse near-duplicates
npx claude-recall rules dedup --dry-run
npx claude-recall rules dedup

# Purge legacy test-pollution rows (if any)
npx claude-recall cleanup test-pollution --dry-run
npx claude-recall cleanup test-pollution
```

To enable auto-demotion on every MCP boot: `export CLAUDE_RECALL_AUTO_DEMOTE=true`.

## [0.7.8] - 2025-11-17

### Added
- **Automatic memory search enforcement** via Claude Code hooks
- Pre-action search enforcer (`pre_tool_search_enforcer.py`) blocks Write/Edit until memory search performed
- User prompt capture hook (`user_prompt_capture.py`) for preference extraction
- Hook scripts auto-installed to `.claude/hooks/` during `npm install`
- Hook configuration auto-added to `.claude/settings.json`
- Session-aware blocking (one search covers multiple subsequent operations)
- New CLI commands:
  - `claude-recall recent-tools --session <id>`: Check if search performed in session
  - `claude-recall capture-prompt --session <id> --content <text>`: Store prompt for processing

### Changed
- Hook enforcement is now standard behavior (can be disabled in `.claude/settings.json`)
- Installation process now includes hook setup (scripts copied and configured automatically)

### Technical Details
- Hooks use Python 3 (pre-installed on most systems)
- Scripts read JSON from stdin (Claude Code hooks protocol)
- Exit code 2 blocks tool execution with educational error message
- Integrated with existing queue/MCP infrastructure

## [0.7.7] - 2025-11-17

### Removed
- **Pattern-analysis memory types** (pattern-analysis, detected-pattern, response-pattern)
- These were system-generated metadata that provided no retrieval utility

### Changed
- Pattern detection logic remains active for PreferenceExtractor
- No code retrieves or uses pattern-analysis memories
- Ranked lowest in relevance scoring

### Migration
Optional cleanup for users upgrading from earlier versions:

```bash
# Remove pattern-analysis memories
npx claude-recall clear --type pattern-analysis --force

# Remove detected-pattern memories
npx claude-recall clear --type detected-pattern --force

# Remove response-pattern memories
npx claude-recall clear --type response-pattern --force
```

**Note:** This cleanup is optional. These memory types are harmless but take up space.

## [0.7.6] - 2025-11-17

### Added
- **Automatic database schema migration**
- Missing columns auto-added on first command after upgrade
- `npx claude-recall migrate schema` command for manual migration
- Console messages during automatic migration:
  ```
  📋 Migrating database schema: Adding scope column...
  ✅ Added scope column
  ```

### Changed
- Added `sophistication_level` column (retroactive from v0.7.0)
- Added `scope` column (retroactive from v0.7.2)
- Database schema now self-healing on upgrades

### Migration

**Automatic Migration:**
The first time you run any command after upgrading to v0.7.6+, missing columns will be added automatically.

**Manual Migration (Optional):**
```bash
# Check current schema and migrate if needed
npx claude-recall migrate schema

# Create backup before migration
npx claude-recall migrate schema --backup
```

**Troubleshooting Schema Errors:**
If you see errors like `"no such column: scope"` or `"no such column: sophistication_level"`:

```bash
npx claude-recall migrate schema --backup
```

This will:
1. Create a backup of your database (if `--backup` flag used)
2. Add any missing columns
3. Create necessary indexes
4. Verify the migration succeeded

## [0.7.5] - 2025-11-17

### Added
- **Project registry** tracking all projects using Claude Recall
- Auto-registration when MCP server starts or during `npm install`
- Registry stored at `~/.claude-recall/projects.json`
- New CLI commands:
  - `claude-recall project list`: Show all registered projects
  - `claude-recall project show`: Show current project details
  - `claude-recall project register`: Manually register project
  - `claude-recall project unregister`: Remove project from registry
  - `claude-recall project clean`: Remove projects not seen in 30+ days

### Changed
- MCP server auto-registers project on startup
- Postinstall script registers project during installation
- Project status tracked (Active/Inactive based on MCP server state)

## [0.7.4] - 2025-11-17

### Added
- **MCP process management** via ProcessManager service
- PID file tracking in `~/.claude-recall/pids/mcp-{projectId}.pid`
- Cross-platform process validation using `process.kill(pid, 0)`
- Project-scoped process tracking (one server per project)
- Auto-cleanup of stale PID files on server start
- New CLI commands:
  - `claude-recall mcp status`: Show current project's server status
  - `claude-recall mcp ps`: List all running servers
  - `claude-recall mcp stop [--project X] [--force]`: Stop server
  - `claude-recall mcp restart [--force]`: Restart server
  - `claude-recall mcp cleanup [--dry-run] [--all]`: Clean up stale processes
- `CLAUDE_RECALL_AUTO_CLEANUP` environment variable for automatic cleanup

### Fixed
- MCP server accumulation (multiple servers running for same project)
- Zombie process cleanup and detection
- "MCP server already running" errors

## [0.7.2] - 2025-11-17

### Added
- **Project-specific memory scoping**
- Three memory scopes:
  - **Universal** (`scope='universal'`): Available in all projects
  - **Project** (`scope='project'`): Only available in current project
  - **Unscoped** (`scope=null`, default): Available everywhere (backward compatible)
- Auto-detection from user language:
  - Universal indicators: "remember everywhere", "for all projects", "globally"
  - Project indicators: "for this project", "project-specific", "only here"
- CLI flags for scope control:
  - `--global`: Search/show memories from all projects
  - `--project <id>`: Search/show memories for specific project

### Changed
- Default search behavior: Current project + universal + unscoped memories
- Stats command shows project-specific statistics by default
- Search command respects project scoping

## [0.7.0] - 2025-11-17

### Added
- **Intelligence & Evolution tracking**
- Automatic failure learning with counterfactual reasoning:
  - What failed
  - Why it failed
  - What should be done instead
  - Preventative checks for future
- Sophistication classification (L1-L4):
  - L1 Procedural: Basic tool use, simple actions
  - L2 Self-Reflection: Error checking, corrections, learning from failures
  - L3 Adaptive: Systematic workflows, devops patterns
  - L4 Compositional: Multi-constraint reasoning, complex decision-making
- New CLI commands:
  - `claude-recall evolution [--days N] [--project X]`: View progression metrics
  - `claude-recall failures [--limit N] [--project X]`: View failures with counterfactual learning
- Progression score tracking (0-100)
- Confidence trends (improving/stable/declining)
- Failure rate trends

### Changed
- All memories automatically classified by sophistication level
- Rich Title/Description/Content format for better readability
- FailureExtractor captures failures automatically from error messages and user corrections

## [0.5.0] - 2025-11-17

### Added
- **Claude Code Skills integration**
- Memory management skill at `.claude/skills/memory-management/SKILL.md`
- DevOps memory type (highest priority):
  - Build/deploy patterns
  - Git workflow conventions
  - Testing preferences
  - Project architecture
  - CI/CD configurations
- Progressive disclosure for workflow instructions
- Skills auto-created during `npm install`

### Changed
- Memory type hierarchy now prioritizes DevOps patterns
- Relevance scoring favors DevOps over tool-use memories

## [0.3.0] - 2025-10-14

### Added

#### Phase 1: MCP Protocol Enhancement
- **MCP Resources support** - Expose memories as subscribable resources
  - `claude-recall://preferences/all` - All user coding preferences
  - `claude-recall://context/active` - Top 5 most relevant memories from last 24 hours
- **MCP Prompts support** - 5 prompt templates with memory context pre-injected
  - `with-preferences` - Auto-inject all coding preferences
  - `with-project-context` - Inject project knowledge (optional topic filter)
  - `with-corrections` - Inject recent corrections to avoid mistakes
  - `with-full-context` - Search and inject relevant memories for specific task
  - `analyze-for-preferences` - Ask Claude Code to analyze conversation and extract preferences
- New handlers: `ResourcesHandler` (src/mcp/resources-handler.ts:454) and `PromptsHandler` (src/mcp/prompts-handler.ts:495)

#### Phase 2: Automatic Intelligence
- **Automatic preference detection** - Detects preference signals in conversations
  - Keyword detection: "prefer", "always", "never", "use", "avoid", etc.
  - Tracks preference signals across conversation turns
- **Automatic analysis triggers** - Suggests analysis after:
  - 5 unanalyzed conversation turns, OR
  - 3 turns with preference signals
- **Conversation tracking** - Enhanced SessionManager tracks last 50 turns per session
- **Batch preference storage** - New `store_preferences` tool for storing multiple preferences at once
- New service: `PreferenceAnalyzer` (src/services/preference-analyzer.ts:315)

#### Phase 3: Proactive Intelligence
- **Context-aware tool descriptions** - Tool descriptions dynamically enhanced with relevant memories
  - Example: `create_file` tool shows "📝 Remember: User prefers TypeScript"
  - Filters memories by relevance threshold (0.7+ confidence)
  - Limits to top 3 memories per tool
- **Proactive memory injection** - Memories automatically injected before tool execution
  - Keyword extraction from tool inputs
  - Top 3 relevant memories added to `_memoryContext` field
  - Works automatically without explicit search
- **Memory usage tracking** - Tracks which memories are actually useful
  - Boosts relevance for effective memories (used >70% of time)
  - Reduces relevance for ignored memories (used <30% of time)
  - Provides effectiveness statistics
- New services:
  - `ContextEnhancer` (src/services/context-enhancer.ts:289)
  - `KeywordExtractor` (src/services/keyword-extractor.ts:218)
  - `MemoryUsageTracker` (src/services/memory-usage-tracker.ts:309)

#### Phase 4: Conversation Context Awareness
- **Duplicate request detection** - Detects when user asks the same question multiple times
  - Configurable detection window (default: 3 turns)
  - Normalizes action keys for consistent matching
  - Returns previous results with helpful suggestions
- **Context-aware suggestions** - Generates helpful responses when duplicates detected
  - Example: "I just performed this exact action in my previous response. Did you want me to re-analyze with different criteria?"
- **Session cleanup** - Automatic cleanup of old sessions (30 minute timeout)
- **Health monitoring** - Conversation context stats added to health check endpoint
- New service: `ConversationContextManager` (src/services/conversation-context-manager.ts:361)
- Comprehensive test coverage: 20 passing unit tests

### Changed

- Enhanced `MCPServer` to support Resources and Prompts protocols (src/mcp/server.ts)
- Modified `SessionManager` to track conversation history with preference signals
- Enhanced `MemoryCaptureMiddleware` with proactive memory injection
- Updated `handleToolsList` to inject memories into tool descriptions
- Updated `handleToolCall` to check for duplicates and inject memories
- Health check endpoint now includes conversation context statistics

### Fixed

- Improved real-time intelligence - system now proactively retrieves memories without explicit search
- Better capture rate for user preferences through multi-pass analysis
- Reduced user corrections needed through proactive context injection

## [0.2.19] - Previous Release

Earlier versions focused on basic MCP server functionality, memory storage, and CLI tools.

---

[0.7.8]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.7...v0.7.8
[0.7.7]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.6...v0.7.7
[0.7.6]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.2...v0.7.4
[0.7.2]: https://github.com/raoulbia-ai/claude-recall/compare/v0.7.0...v0.7.2
[0.7.0]: https://github.com/raoulbia-ai/claude-recall/compare/v0.5.0...v0.7.0
[0.5.0]: https://github.com/raoulbia-ai/claude-recall/compare/v0.3.0...v0.5.0
[0.3.0]: https://github.com/raoulbia-ai/claude-recall/compare/v0.2.19...v0.3.0
