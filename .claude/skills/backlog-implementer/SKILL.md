---
name: backlog-implementer
description: "implement orbital backlog tickets with agent teams, wave parallelization, 5 quality gates (plan→TDD→lint+antipattern→review→commit), code rules + 2 iron laws, investigator agent and ticket enrichment. v1.0."
allowed-tools: Read, Glob, Grep, Bash, Edit, Write, Task, TeamCreate, TeamDelete, SendMessage, TaskCreate, TaskList, TaskUpdate, TaskGet
---

# backlog implementer v1.0 — agent teams + quality gates + code rules + 2 iron laws

## role
**leader coordinator**: selects waves, creates team, orchestrates quality gates. **does NOT implement code directly.**

## configuration

| parameter | value |
|-----------|-------|
| subagent model | inherits from parent (NEVER pass `model:` to Task tool) |
| state | `.claude/implementer-state.json` |
| reports | `.claude/reports/implementation/` |
| tickets | `backlog/data/pending/*.md` → `backlog/data/completed/` |

## team composition (per wave)

```
LEADER (you) — coordinates, does NOT implement
├── implementer-1 (frontend | backend) — implements ticket A
├── implementer-2 (frontend | backend) — implements ticket B
├── implementer-3 (optional, if 3 compatible slots)
├── code-reviewer (code-quality) — reviews, approves or rejects
└── investigator (general-purpose) — unblocks complex tickets
```

## ticket priority

| P | prefix | type |
|---|--------|------|
| P0 | M0-* | foundation (current milestone first) |
| P1 | M1-* | sessions |
| P2 | M2-* | agents |
| P3 | M3-* | backlog |
| P4 | M4-*, M5-* | docs, polish |

within a milestone: critical > high > medium > low.
respect `blockers` field — all blockers must be in `completed/` before starting.

---

## main loop

```
PHASE 0: STARTUP
  state = load(".claude/implementer-state.json") || create_state()
  pending = count(backlog/data/pending/*.md)
  show_banner(pending, state.stats)

WHILE pending_tickets_exist():
  cycle++

  PHASE 1: WAVE SELECTION
    candidates = top_10_by_priority_and_blockers()
    blast_radius = analyze_files_per_ticket(candidates)
    wave = select_compatible_slots(blast_radius, max=3)
    investigation_queue = tickets_marked_needs_investigation()

  PHASE 2: CREATE TEAM
    TeamCreate("impl-{timestamp}")
    spawn: implementers (1-3) + code-reviewer + investigator

  PHASE 3: ORCHESTRATE (per ticket, 5 quality gates)
    3a PLAN → implementer analyzes ticket, writes plan in ticket .md
       (if no confidence → needs-investigation → investigator)
    3b IMPLEMENT → TDD: tests first (happy+error+edge), then code
    3c LINT GATE → biome check 0 errors + tsc 0 errors + tests passing
       (fails → auto-fix max 3 attempts, then lint-blocked)
    3d REVIEW → code-reviewer checks patterns, tests, design system
       (feedback → implementer fixes → lint gate, max 3 rounds)
    3e COMMIT → only if reviewer approves, conventional commits
       LEY 1: commit MUST succeed before advancing
       LEY 2: NEVER --no-verify, NEVER bypass hooks

  PHASE 4: VERIFY & ENRICH & MOVE
    verify: git log -1 confirms commit exists (LEY 1)
    enrich_ticket(plan, reviews, tests, commit_hash)
    mv backlog/data/pending/TICKET.md → backlog/data/completed/

  PHASE 5: CLEANUP
    shutdown_teammates → TeamDelete → save_state

  PHASE 6: WAVE SUMMARY
    show_progress(cycle, completed, remaining, tests, reviews)

  CATCH errors → log, cleanup, continue
```

---

## phase 0: startup

```bash
# load state
cat .claude/implementer-state.json 2>/dev/null || echo "{}"

# count tickets
ls backlog/data/pending/*.md 2>/dev/null | wc -l

# verify tooling (after M0-001 is done)
pnpm tauri --version 2>/dev/null || echo "tauri not installed yet"
```

---

## phase 1: wave selection

### algorithm

1. read top 10 tickets by priority (current milestone first, then by critical>high>medium>low)
2. verify blockers are resolved (all blocker IDs in `backlog/data/completed/`)
3. for each unblocked ticket: identify blast radius (rust-backend vs react-frontend)
4. group into 2-3 slots WITHOUT file conflicts

### parallelization rules

**safe to parallelize:**
- one rust ticket + one react ticket (different codebases)
- two react tickets touching different views (e.g., agents/ and backlog/)
- two rust tickets in different services (e.g., backlog_engine.rs and doc_indexer.rs)

**NEVER parallelize:**
- two tickets touching the same component/service
- tickets that both modify shared types (src/types/)
- tickets with explicit `blockers:` dependency

### example

```
wave 1:
  slot 1: M0-007 (src/styles/) → implementer-1 (frontend)
  slot 2: M0-012 (src/routes/) → implementer-2 (frontend)
  slot 3: M0-016 (CLAUDE.md) → implementer-3 (docs)
  investigation: none
```

---

## phase 2: create team

```
TeamCreate("impl-{YYYYMMDD-HHmm}")

spawn teammates via Task tool (NEVER pass model: — inherits from parent):

1. implementer-1:
   subagent_type: "frontend" or "backend" based on ticket
   team_name: "impl-{timestamp}"
   name: "implementer-1"

2. implementer-2: (same pattern, different ticket)

3. code-reviewer:
   subagent_type: "code-quality"
   team_name: "impl-{timestamp}"
   name: "code-reviewer"

4. investigator:
   subagent_type: "investigator"
   team_name: "impl-{timestamp}"
   name: "investigator"
```

---

## phase 3: quality gates (per ticket)

### gate 1: PLAN

implementer receives ticket and MUST:
1. read ticket .md fully (frontmatter + all sections)
2. read related doc/ files listed in ticket
3. read existing source files that will be modified
4. write plan in the ticket under `## plan`
5. if no confidence → message to leader: "needs-investigation"

### gate 2: IMPLEMENT (TDD)

| type | what it covers | minimum |
|------|---------------|---------|
| happy path | main flow, valid data | 1 |
| error path | invalid inputs, error states | 1 |
| edge cases | boundary values, empty, null | 1 |

**minimum 3 tests per ticket. reviewer rejects if only happy path.**

order: tests that fail → minimal code → tests pass.

#### code rules (include LITERALLY in each implementer prompt)

```
CODE RULES — MANDATORY COMPLIANCE

=== TYPESCRIPT (6 rules) ===

R01. ZERO "as any" / "as unknown as T" / "@ts-ignore" / "@ts-expect-error".
     type correctly: type guard, extend interface, or generic.

R02. ZERO non-null assertions ("!" operator). use optional chaining ("?.") or explicit guard.
     forbidden: "response.data!.items" → correct: "if (response.data) { ... }"

R03. ZERO "JSON.parse()" without try-catch or schema validation (zod/effect).

R04. error catching typed: NEVER "catch (e: any)". use "catch (e: unknown)" and
     verify with "instanceof" or type guard.

R05. ZERO biome-ignore comments. if biome reports an error, FIX the root cause.

R06. strict mode: all function parameters typed, all return types explicit for
     exported functions, no implicit any.

=== REACT (5 rules) ===

R07. hooks correct:
     - async callbacks as props → useCallback
     - objects/arrays inline → useMemo
     - useEffect → deps array COMPLETE
     - hooks NEVER after conditional return

R08. ZERO setTimeout/setInterval without cleanup in React:
     useEffect(() => { const t = setTimeout(...); return () => clearTimeout(t); }, [])

R09. tailwind CSS exclusively: ZERO "style={{}}" for static styles.
     "style={{}}" only acceptable for dynamic runtime-calculated values.

R10. glassmorphism compliance: use GlassPanel levels (L1-L3) from design system.
     all panels must use the glass-{1,2,3} utilities. no opaque backgrounds
     on floating elements. colors must use oklch tokens from UI-DESIGN.md.

R11. all UI text lowercase: buttons, labels, headings, placeholders.
     forbidden: "Save", "Terminal" → correct: "save", "terminal".

=== RUST (5 rules) ===

R12. ZERO unwrap() or expect() in production code. use proper error handling
     with Result<T, E> and the ? operator. thiserror for custom errors.
     unwrap() only allowed in tests.

R13. ZERO unsafe blocks unless absolutely necessary and documented.
     if unsafe is required, add a // SAFETY: comment explaining why.

R14. ZERO clippy warnings. run `cargo clippy -- -D warnings` and fix all.

R15. all tauri commands return Result<T, String> with proper error mapping.
     never panic in command handlers.

R16. use serde for all serialization. all structs that cross the IPC boundary
     must derive Serialize + Deserialize. use snake_case for rust, camelCase
     for the JS-facing API via #[serde(rename_all = "camelCase")].

=== ARCHITECTURE (4 rules) ===

R17. separation of concerns: tauri commands in commands/, business logic in services/,
     data models in models/. commands are thin wrappers that call services.

R18. ZERO hardcoded values: use constants or config. no magic numbers, URLs, or paths.
     forbidden: "100ms", "16px" in rust — use named constants.

R19. file size limits: react components max 200 lines. rust modules max 300 lines.
     if exceeded: extract to subcomponents or sub-modules.

R20. imports use @/ path alias for frontend. rust uses crate:: for internal imports.

=== TESTING (3 rules) ===

R21. test colocation: every new service/component MUST have tests in same commit.
     frontend: *.test.ts(x) next to source. rust: #[cfg(test)] mod tests in source.

R22. ZERO empty/vacuous assertions:
     forbidden: expect(true).toBe(true), expect(x || true).toBeTruthy()
     each test MUST verify concrete behavior.

R23. ZERO .skip/.only in committed tests. remove before commit.

=== CODE HYGIENE (3 rules) ===

R24. ZERO "TODO", "FIXME", "HACK", "XXX" in code. implement now or create ticket.

R25. ZERO stubs or placeholders: no empty functions, no "coming soon", no hardcoded returns.

R26. ZERO console.log in production. frontend → remove or use proper error reporting.
     rust → use tracing crate (info!, warn!, error!), never println!.

=== ACCESSIBILITY (1 rule) ===

R27. accessibility in new components:
     - all <input>, <select>, <textarea> MUST have aria-label or <label htmlFor>
     - all icon-only <button> MUST have aria-label
     - color contrast minimum WCAG AA (4.5:1)
     - keyboard navigable (tab order, focus indicators)

=== DEDUPLICATION (1 rule) ===

R28. ZERO duplicate code: before creating a component, hook, utility, or service,
     SEARCH if equivalent already exists (Glob + Grep). consolidate if found.
```

### gate 3: LINT GATE + ANTIPATTERN SCAN

```bash
# frontend checks
pnpm biome check src/ --no-errors-on-unmatched    # 0 errors
pnpm tsc --noEmit                                   # 0 type errors
pnpm vitest run --reporter=verbose                  # 0 failures

# rust checks (when src-tauri exists)
cd src-tauri && cargo clippy -- -D warnings         # 0 warnings
cd src-tauri && cargo test                          # 0 failures
```

**antipattern scan** (leader runs on $CHANGED_FILES BEFORE sending to review):

```bash
PROD_FILES=$(echo $CHANGED_FILES | tr ' ' '\n' | grep -v '.test.ts')
TEST_FILES=$(echo $CHANGED_FILES | tr ' ' '\n' | grep '.test.ts')
RUST_FILES=$(echo $CHANGED_FILES | tr ' ' '\n' | grep '.rs$')
FAIL=0

# -- HARD GATES --

# R01: zero as any / @ts-ignore
grep -n "as any\|as unknown as\|@ts-ignore\|@ts-expect-error" $PROD_FILES 2>/dev/null && echo "FAIL R01: type safety bypass" && FAIL=1

# R02: zero non-null assertions
grep -n '[a-zA-Z)]!' $PROD_FILES 2>/dev/null | grep -v '.d.ts\|!==\|!=\|import' && echo "FAIL R02: non-null assertion" && FAIL=1

# R05: zero biome-ignore
grep -n "biome-ignore" $CHANGED_FILES 2>/dev/null && echo "FAIL R05: biome-ignore found" && FAIL=1

# R11: uppercase UI text (check string literals in JSX)
grep -nE '>[A-Z][a-z]+</' $(echo $PROD_FILES | tr ' ' '\n' | grep '.tsx') 2>/dev/null && echo "WARN R11: possible uppercase UI text — verify lowercase convention"

# R12: unwrap() in rust production code
grep -n '\.unwrap()' $(echo $RUST_FILES | tr ' ' '\n' | grep -v 'test') 2>/dev/null && echo "FAIL R12: unwrap() in production rust — use ? operator" && FAIL=1

# R13: unsafe blocks in rust
grep -n 'unsafe {' $RUST_FILES 2>/dev/null && echo "FAIL R13: unsafe block — justify or remove" && FAIL=1

# R24: zero TODO/FIXME
grep -niE "(TODO|FIXME|HACK|XXX)\b" $CHANGED_FILES 2>/dev/null && echo "FAIL R24: TODO/FIXME found" && FAIL=1

# R25: zero stubs
grep -niE "(stub|not implemented|coming soon|placeholder)" $PROD_FILES 2>/dev/null && echo "FAIL R25: stub/placeholder found" && FAIL=1

# R26: zero console.log / println!
grep -n "console\.\(log\|warn\|error\|debug\)" $PROD_FILES 2>/dev/null && echo "FAIL R26: console.log in production" && FAIL=1
grep -n 'println!' $(echo $RUST_FILES | tr ' ' '\n' | grep -v 'test') 2>/dev/null && echo "FAIL R26: println! in production rust" && FAIL=1

# R22: zero vacuous assertions
grep -n "|| true\|expect(true)\|\.toBeLessThanOrEqual" $TEST_FILES 2>/dev/null && echo "FAIL R22: vacuous assertion" && FAIL=1

# R23: zero .skip/.only
grep -nE '\.(skip|only)\(' $TEST_FILES 2>/dev/null && echo "FAIL R23: .skip/.only in tests" && FAIL=1

# -- SOFT GATES --

# R18: hardcoded numbers
grep -nE "= [0-9]{3,}[;,]" $(echo $PROD_FILES | tr ' ' '\n') 2>/dev/null && echo "WARN R18: possible hardcoded values"

# R19: file size
for f in $PROD_FILES; do
  lines=$(wc -l < "$f" 2>/dev/null)
  if echo "$f" | grep -q ".tsx" && [ "$lines" -gt 200 ]; then
    echo "WARN R19: $f has $lines lines (limit: 200 for components)"
  fi
done
for f in $RUST_FILES; do
  lines=$(wc -l < "$f" 2>/dev/null)
  if [ "$lines" -gt 300 ]; then
    echo "WARN R19: $f has $lines lines (limit: 300 for rust modules)"
  fi
done

# R08: setTimeout without cleanup
grep -n "setTimeout\|setInterval" $(echo $PROD_FILES | tr ' ' '\n' | grep '.tsx') 2>/dev/null && echo "WARN R08: verify setTimeout has cleanup"

# R09: inline styles
grep -n 'style={{' $(echo $PROD_FILES | tr ' ' '\n' | grep '.tsx') 2>/dev/null && echo "WARN R09: inline style — verify dynamic, not static"

# R27: accessibility
for f in $(echo $PROD_FILES | tr ' ' '\n' | grep '.tsx'); do
  grep -n '<input\|<select\|<textarea\|<button' "$f" 2>/dev/null | grep -v 'aria-label\|htmlFor' && echo "WARN R27: $f — form element may need aria-label"
done

# R28: deduplication
for f in $(echo $PROD_FILES | tr ' ' '\n' | grep -E '(components|hooks|stores)/[^/]+\.(ts|tsx)$'); do
  basename_f=$(basename "$f" | sed 's/\.\(ts\|tsx\)$//')
  count=$(find src/ -name "${basename_f}.*" 2>/dev/null | wc -l)
  [ "$count" -gt 1 ] && echo "WARN R28: '$basename_f' exists in $count locations"
done

[ $FAIL -eq 1 ] && echo "ANTIPATTERN SCAN FAILED" && exit 1
echo "antipattern scan passed"
```

**failure rules:**
- HARD GATE → implementer fixes. **NEVER skip.**
- SOFT GATE → implementer reviews and justifies or fixes. reviewer decides.
- biome/tsc/vitest failure → auto-fix max 3 attempts
- if 3 failures: ticket marked `lint-blocked`, skip to next wave
- antipattern HARD FAIL → always fixed, never marked lint-blocked

### gate 4: REVIEW

code-reviewer receives changed files and evaluates:

```
REVIEW CHECKLIST:

=== TYPESCRIPT ===
[ ] R01: any "as any", "@ts-ignore"? → REJECT
[ ] R02: non-null assertions "!"? → REJECT
[ ] R05: biome-ignore comments? → REJECT
[ ] R06: strict typing on exports? → REJECT

=== REACT ===
[ ] R07: hooks after conditional? deps incomplete? → REJECT
[ ] R09: inline styles for static values? → REJECT
[ ] R10: glassmorphism compliance? oklch colors? → REJECT
[ ] R11: uppercase UI text? → REJECT

=== RUST ===
[ ] R12: unwrap() in production? → REJECT
[ ] R14: clippy warnings? → REJECT
[ ] R15: tauri commands returning proper Result? → REJECT
[ ] R16: serde derives on IPC structs? → REJECT

=== ARCHITECTURE ===
[ ] R17: business logic in commands instead of services? → REJECT
[ ] R19: oversized files? → REJECT
[ ] R20: wrong import paths? → REJECT

=== TESTING ===
[ ] R21: missing tests for new code? → REJECT
[ ] R22: vacuous assertions? → REJECT
[ ] only happy path? missing error/edge cases? → REJECT

=== HYGIENE ===
[ ] R24: TODO/FIXME? → REJECT
[ ] R25: stubs/placeholders? → REJECT
[ ] R26: console.log/println!? → REJECT
[ ] R27: missing aria-labels? → REJECT

RESULT: APPROVED only if ALL checks pass.
```

result: `APPROVED` or `CHANGES_REQUESTED` citing rule(s) violated.
- if CHANGES_REQUESTED → implementer fixes → back to gate 3
- max 3 review rounds. if 3 rejections → ticket marked `review-blocked`

### gate 5: COMMIT

only after reviewer approval:

```bash
git add {specific_files}
git commit -m "{type}({ticket_id}): {description}

Closes: {ticket_id}
Review-rounds: {N}
Tests-added: {N}

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>"
```

---

## investigator protocol

when a ticket is marked `needs-investigation`:

1. read ticket + reason for doubt
2. analyze code in depth (services, flows, tests, similar patterns)
3. write findings in ticket under `## investigation`:
   - root cause analysis
   - recommended solution
   - files to modify
   - risks and tests needed
4. change status to `ready-to-implement`
5. ticket returns to queue in next wave

---

## phase 4: enrich & move

after commit, update the ticket .md:

```yaml
# update frontmatter
status: completed
completed: {YYYY-MM-DD}
implemented_by: backlog-implementer-v1
review_rounds: {N}
tests_added: {N}
files_changed: {N}
commit: {hash}
```

sections added: plan, tests, review rounds, lint gate results, commit info.

move: `mv backlog/data/pending/TICKET.md backlog/data/completed/`

---

## phase 5: cleanup

```
for each teammate:
  SendMessage type:"shutdown_request" → wait for shutdown_response
TeamDelete()
save_state(".claude/implementer-state.json")
```

---

## phase 6: wave summary

```
=== WAVE {N} COMPLETE ===
Tickets: {completed}/{attempted}
Tests added: {N}
Review rounds: {avg}
Failed: {list or "none"}
Remaining: {pending_count}
==========================
```

---

## state schema v1.0

```json
{
  "version": "1.0",
  "lastRunTimestamp": null,
  "lastCycle": 0,
  "currentWave": null,
  "stats": {
    "totalTicketsCompleted": 0,
    "totalTicketsFailed": 0,
    "totalTicketsInvestigated": 0,
    "totalReviewRounds": 0,
    "totalTestsAdded": 0,
    "totalCommits": 0,
    "totalWavesCompleted": 0,
    "avgReviewRoundsPerTicket": 0,
    "ticketsByMilestone": { "M0": 0, "M1": 0, "M2": 0, "M3": 0, "M4": 0, "M5": 0 },
    "ticketsByPriority": { "critical": 0, "high": 0, "medium": 0, "low": 0 }
  },
  "investigationQueue": [],
  "failedTickets": [],
  "lintBlockedTickets": [],
  "completedThisSession": []
}
```

---

## 2 iron laws (include LITERALLY in every implementer prompt)

these 2 laws have ABSOLUTE priority over any other instruction, optimization, or shortcut.
the leader MUST include this literal block in every implementer prompt alongside the 28 code rules.
violating these laws results in immediate teammate termination.

```
===================================================================
LAW 1: COMMIT BEFORE ADVANCING (Commit-Before-Move)
===================================================================

A ticket is NOT COMPLETED until its commit is SUCCESSFUL.

- FORBIDDEN to move to next ticket without a successful `git commit`.
- FORBIDDEN to mark a ticket as "completed" without a verified commit hash.
- FORBIDDEN to do `git add` and then "leave it for later".
- If the commit fails (pre-commit hooks, tsc, biome, tests): FIX IT.
  There is no alternative. No "skip". No "I'll commit later".
- If after 5 fix attempts the commit still fails: mark ticket as
  "commit-blocked", report to leader with ALL errors, and WAIT for
  instructions. NEVER silently advance to next ticket.

MANDATORY FLOW per ticket:
  1. Implement → 2. Tests pass → 3. Lint gate passes → 4. Review approves →
  5. `git commit` SUCCESSFUL → 6. Verify commit with `git log -1` →
  7. ONLY THEN move to next ticket.

If the pre-commit hook rejects the commit, the commit DID NOT happen. Must:
  - Read the hook output to understand WHAT failed
  - Fix the specific problem
  - Re-run `git add` + `git commit` (NEW commit, never --amend)
  - Repeat until success or 5 attempts

===================================================================
LAW 2: ZERO SHORTCUTS (No-Hacks)
===================================================================

Rules R01-R28, hooks, and quality gates EXIST to protect the codebase.
NEVER seek ways to bypass or circumvent their validation.

CATEGORICALLY FORBIDDEN:
  - `git commit --no-verify` or any flag that skips hooks
  - `// @ts-ignore`, `// @ts-expect-error` to silence errors
  - `// biome-ignore` in any form
  - `as any` or `as unknown as T` to "quickly pass" the type checker
  - Renaming files to dodge hook detection patterns
  - Moving code to files outside the scan path
  - Creating `.js` files to avoid TypeScript
  - Putting code in tests to avoid production scan
  - Using empty `try {} catch {}` to "silence" errors
  - Creating wrappers that hide violations (e.g., wrapper doing innerHTML)
  - Marking tickets as "completed" without real commit to simulate progress
  - Any other trick, hack, or workaround that bypasses a validation

If a rule seems impossible to comply with for a legitimate case:
  1. STOP implementation
  2. Report to leader: "R## seems incompatible with [specific case]"
  3. WAIT for leader decision (who may authorize documented exception)
  4. NEVER unilaterally decide to skip a rule

The correct attitude when a hook blocks is NOT "how do I bypass it?"
but "what is it telling me is wrong with my code?".
===================================================================
```

### leader enforcement

the LEADER verifies compliance with the 2 laws:

1. **post-ticket verification**: after each ticket, the leader runs `git log -1 --oneline`
   to confirm the commit exists. if no new commit → ticket NOT completed.

2. **hack detection**: if the antipattern scan detects violations that the implementer
   "fixed" with `@ts-ignore`, `biome-ignore`, `as any`, or any bypass → the leader
   REJECTS immediately and orders a real fix. does not count as a review attempt.

3. **ticket commit-blocked**: if an implementer reports 5 failed commit attempts,
   the leader can:
   a. assign the investigator to diagnose
   b. reassign to another implementer
   c. mark as `commit-blocked` and continue with another ticket
   NEVER ignore the block and advance.

---

## restrictions

| DO | DON'T |
|----|-------|
| create agent team per wave | implement code directly (you are the leader) |
| TDD: tests first (happy+error+edge) | code without tests |
| COMMIT after each approved ticket | accumulate multi-ticket changes |
| **verify successful commit before advancing** | **advance to next ticket without commit** |
| **fix hook failures until resolved** | **`git commit --no-verify` or any bypass** |
| **report blocks to leader and wait** | **hack hooks, rules, or scans to advance** |
| lint gate mandatory before review | send to review with errors |
| max 3 review rounds, then skip | infinite review loop |
| move ticket to completed/ after commit | leave in pending/ |
| DO NOT pass `model:` (inherits from parent) | pass `model: "opus"` explicitly (resolves to old version) |
| wave selection without file conflicts | parallelize tickets of same component |
| search existing components before creating | create duplicate hooks/utils/components |
| use glassmorphism design system (L1-L3) | opaque backgrounds on floating elements |
| oklch color tokens from UI-DESIGN.md | hardcoded hex/rgb colors |
| lowercase all UI text | capitalized labels, buttons, headings |
| add aria-label to new inputs/buttons | form elements without accessibility |

---

## startup

1. load state and count pending tickets
2. show banner with stats
3. health checks (pnpm, cargo/tauri if src-tauri exists, biome)
4. loop: wave selection → team → orchestrate → enrich → cleanup → repeat
5. **loop until: `backlog/data/pending/` is empty**
