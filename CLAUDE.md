# orbital - project context for claude code

## what is this project

orbital is an open-source, cross-platform desktop app (Tauri v2 + React 19) that provides a visual interface layer on top of claude code. it lets you monitor agent teams, manage backlogs, edit documentation, and run multiple claude code sessions from one beautiful glassmorphic UI.

## directory structure

```
claude-ui/
├── CLAUDE.md              # this file - project context
├── AGENTS.md              # agent guidelines for working on tickets
├── .claude/
│   └── settings.json      # claude code settings for this project
├── doc/                   # project documentation (13 files, source of truth)
│   ├── README.md          # doc index
│   ├── VISION.md          # product vision and philosophy
│   ├── ARCHITECTURE.md    # system architecture, process model, data flow
│   ├── TECH-STACK.md      # all technology choices with rationale and ADRs
│   ├── FEATURES.md        # feature specs (F1-F8) with user stories
│   ├── REQUIREMENTS.md    # functional + non-functional requirements
│   ├── UI-DESIGN.md       # glassmorphism system, colors, typography, animations
│   ├── AGENT-VISUALIZATION.md  # agent graph design
│   ├── BACKLOG-SYSTEM.md  # backlog/kanban system design
│   ├── SESSION-MANAGEMENT.md   # multi-session, PTY, output rendering
│   ├── DOCUMENTATION-VIEWER.md # doc viewer/editor feature
│   ├── CLAUDE-INTEGRATION.md   # claude code integration protocol
│   └── ROADMAP.md         # milestones M0-M5, ~94 tasks
├── backlog/               # file-based ticket system (94 tickets)
│   ├── data/
│   │   ├── pending/       # tickets not started (M0-001.md through M5-016.md)
│   │   ├── active/        # tickets being worked on
│   │   ├── completed/     # done tickets
│   │   └── blocked/       # blocked tickets
│   ├── templates/         # task.md, bug.md, feature.md
│   └── README.md          # backlog conventions
└── src/                   # (will be created in M0-001)
    ├── ... (react frontend)
    └── src-tauri/ (rust backend)
```

## tech stack

| layer | tech |
|-------|------|
| desktop | Tauri v2 (rust backend, native webview) |
| frontend | React 19 + TypeScript + Vite 6 |
| styling | Tailwind CSS v4 + shadcn/ui (new-york) + oklch colors |
| state | zustand (stores) + jotai (atoms) |
| routing | TanStack Router (memory history) |
| graphs | react-flow (agent visualization) |
| terminal | xterm.js or ghostty-web |
| rust crates | tokio, serde, notify, rusqlite, tantivy, portable-pty |
| tooling | pnpm, biome (lint+format), vitest, playwright |

## conventions

### text style
- **all UI text is lowercase** ("save", "terminal", "settings" - never capitalized)
- all documentation uses lowercase headings
- ticket titles are lowercase

### design system
- **glassmorphism**: 4 depth levels (L0-L3) with increasing blur and opacity
- colors in **oklch** color space for perceptual uniformity
- accent color: emerald green `oklch(0.72 0.19 160)`
- fonts: Inter (UI), JetBrains Mono (code)
- base text: 13-14px, compact spacing
- border radius: 16px panels, 12px cards, 8px buttons
- dark mode first, light mode supported

### code style
- TypeScript strict mode
- biome for linting and formatting (not eslint/prettier)
- path alias: `@/` -> `src/`
- components: PascalCase filenames, kebab-case directories
- rust: standard clippy rules, tokio for async

### commit convention
- conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- reference ticket ID: `feat(M0-001): initialize tauri v2 project`

## backlog workflow

### reading tickets
tickets are in `backlog/data/{status}/` as markdown files with YAML frontmatter.

```bash
# see all pending tickets
ls backlog/data/pending/

# read a specific ticket
cat backlog/data/pending/M0-001.md
```

### working on a ticket
1. read the ticket fully (frontmatter + body + acceptance criteria)
2. check `blockers` field - all blocker tickets must be in `completed/` first
3. move ticket to `active/`: `mv backlog/data/pending/M0-001.md backlog/data/active/`
4. update frontmatter: `status: active`, `assignee: claude-code`, `updated: {today}`
5. implement according to requirements and acceptance criteria
6. verify all acceptance criteria checkboxes can be checked
7. move to `completed/`: `mv backlog/data/active/M0-001.md backlog/data/completed/`
8. update frontmatter: `status: completed`, `updated: {today}`

### ticket priority
- **critical**: must be done first, blocks other work
- **high**: core functionality for the milestone
- **medium**: important but not blocking
- **low**: nice to have

### milestone order
M0 (foundation) → M1 (sessions) → M2 (agents) → M3 (backlog) → M4 (docs) → M5 (polish)

within a milestone, respect the `blockers` field for execution order.

## key documentation to read before coding

| when working on... | read these docs |
|--------------------|-----------------|
| any UI component | UI-DESIGN.md, TECH-STACK.md |
| tauri/rust backend | ARCHITECTURE.md, TECH-STACK.md |
| agent features | AGENT-VISUALIZATION.md, CLAUDE-INTEGRATION.md |
| backlog features | BACKLOG-SYSTEM.md |
| session features | SESSION-MANAGEMENT.md, CLAUDE-INTEGRATION.md |
| doc viewer | DOCUMENTATION-VIEWER.md |
| routing/navigation | ARCHITECTURE.md (routes section) |

## critical path

```
M0-001 (scaffold) ─┬─ M0-007 (tailwind) ── M0-006 (glass) ──> all UI
                    ├─ M0-012 (router) ──> all views
                    ├─ M0-014 (stores) ──> all state
                    └─ M0-003/004 (biome/vitest) ──> all quality
```

## commands (after M0-001 is done)

```bash
pnpm tauri dev        # start development server
pnpm tauri build      # build production binary
pnpm test             # run vitest unit tests
pnpm lint             # run biome linter
pnpm format           # run biome formatter
pnpm check            # biome lint + format check
```
