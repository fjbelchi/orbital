# roadmap

## milestone overview

| milestone | focus | features |
|-----------|-------|----------|
| **M0: foundation** | project scaffold, build system, core shell | tauri setup, react shell, glassmorphism base |
| **M1: sessions** | connect to claude code, basic I/O | session spawn/attach, output rendering, prompt input |
| **M2: agents** | agent team visualization | team graph, task tracking, message flow |
| **M3: backlog** | backlog management system | kanban board, ticket CRUD, file-based storage |
| **M4: docs** | documentation viewer/editor | markdown renderer, search, editor |
| **M5: polish** | UX refinement, performance, release | animations, keyboard shortcuts, packaging |

---

## M0: foundation

> scaffold the project, establish the build pipeline, and create the core UI shell.

### tasks

- [ ] M0-001: initialize tauri v2 project with react + vite + typescript
- [ ] M0-002: configure pnpm workspace (if needed for shared packages)
- [ ] M0-003: set up biome for linting and formatting
- [ ] M0-004: set up vitest for unit testing
- [ ] M0-005: implement custom frameless title bar with window controls
- [ ] M0-006: implement glassmorphism CSS utilities (glass-panel component)
- [ ] M0-007: set up tailwind v4 with oklch color system and design tokens
- [ ] M0-008: implement dark/light theme toggle with system preference detection
- [ ] M0-009: implement sidebar navigation (icon-only, expandable)
- [ ] M0-010: implement status bar component
- [ ] M0-011: implement command palette (cmd+k) with cmdk
- [ ] M0-012: set up tanstack router with memory history and route structure
- [ ] M0-013: create dashboard (home) view with placeholder cards
- [ ] M0-014: set up zustand stores skeleton (sessions, agents, backlog)
- [ ] M0-015: set up CI with github actions (lint, test, build for all platforms)
- [ ] M0-016: create CLAUDE.md with project context for ai-assisted development

### deliverable

a working tauri app shell with navigation between empty views, the glassmorphism design system, and theme support.

---

## M1: sessions

> connect to claude code processes, render output beautifully, and enable prompt input.

### tasks

- [ ] M1-001: implement rust session manager (spawn claude CLI via PTY)
- [ ] M1-002: implement PTY output reader with tokio async
- [ ] M1-003: implement output parser (text, code, tool_call, thinking, error blocks)
- [ ] M1-004: implement OutputRenderer react component with block-specific styling
- [ ] M1-005: implement code block rendering with shiki syntax highlighting
- [ ] M1-006: implement tool call rendering (collapsible cards)
- [ ] M1-007: implement thinking block rendering (collapsible, muted)
- [ ] M1-008: implement prompt input component (auto-grow textarea, cmd+enter)
- [ ] M1-009: implement session list view with session cards
- [ ] M1-010: implement session switching (cmd+1-9, cmd+tab)
- [ ] M1-011: implement statusline parsing (OSC escape sequences)
- [ ] M1-012: implement session metadata display (model, tokens, cost)
- [ ] M1-013: implement sqlite session history storage (rust)
- [ ] M1-014: implement session recovery (--resume flag)
- [ ] M1-015: implement terminal resize handling
- [ ] M1-016: implement graceful session termination

### deliverable

ability to spawn claude code sessions, see output rendered beautifully, send prompts, manage multiple sessions, and resume previous sessions.

---

## M2: agents

> visualize agent teams, their tasks, and inter-agent communication.

### tasks

- [ ] M2-001: implement rust file watcher for ~/.claude/teams/ directory
- [ ] M2-002: implement rust file watcher for ~/.claude/tasks/ directory
- [ ] M2-003: implement team config parser (JSON -> Team struct)
- [ ] M2-004: implement task file parser (JSON -> Task struct)
- [ ] M2-005: implement inbox message parser (JSON -> Message[])
- [ ] M2-006: implement tauri events for team/task/message changes
- [ ] M2-007: implement zustand agent store (teams, tasks, messages)
- [ ] M2-008: implement agent graph view with react-flow
- [ ] M2-009: implement agent node component (glassmorphic card)
- [ ] M2-010: implement edge rendering with message animation
- [ ] M2-011: implement team overview cards
- [ ] M2-012: implement agent detail panel (output stream)
- [ ] M2-013: implement task assignment overlay on agent nodes
- [ ] M2-014: implement team selector dropdown
- [ ] M2-015: implement empty states (no teams, no tasks)

### deliverable

real-time agent team visualization showing team structure, task assignments, and message flow.

---

## M3: backlog

> file-based backlog management with kanban board and ticket detail views.

### tasks

- [ ] M3-001: implement rust backlog engine (parse markdown + yaml frontmatter)
- [ ] M3-002: implement backlog file watcher for project/backlog/data/
- [ ] M3-003: implement in-memory ticket index with filtering
- [ ] M3-004: implement tauri commands (get_tickets, get_ticket_detail, move_ticket, create_ticket)
- [ ] M3-005: implement zustand backlog store
- [ ] M3-006: implement kanban board view with 4 columns
- [ ] M3-007: implement ticket card component
- [ ] M3-008: implement drag-and-drop between columns (moves files)
- [ ] M3-009: implement ticket detail slide-in panel
- [ ] M3-010: implement markdown body rendering in ticket detail
- [ ] M3-011: implement filter bar (priority, milestone, labels, search)
- [ ] M3-012: implement ticket creation from templates
- [ ] M3-013: implement ticket metadata editing
- [ ] M3-014: implement backlog progress metrics (header cards)
- [ ] M3-015: implement agent activity log on tickets
- [ ] M3-016: create default backlog templates (task.md, bug.md, feature.md)
- [ ] M3-017: implement backlog configuration (.orbital/backlog.toml)

### deliverable

a visual kanban board for managing file-based backlog tickets, with drag-and-drop, filtering, and real-time updates.

---

## M4: docs

> documentation viewer and editor with search and auto-reload.

### tasks

- [ ] M4-001: implement rust doc indexer (walk doc/ directory, parse markdown)
- [ ] M4-002: implement tantivy full-text search index
- [ ] M4-003: implement doc file watcher for auto-reload
- [ ] M4-004: implement tauri commands (list_docs, get_doc, search_docs)
- [ ] M4-005: implement doc tree navigation sidebar
- [ ] M4-006: implement markdown renderer (react-markdown + remark-gfm + shiki)
- [ ] M4-007: implement table of contents generation and scroll tracking
- [ ] M4-008: implement full-text search UI
- [ ] M4-009: implement editor mode (CodeMirror with markdown support)
- [ ] M4-010: implement frontmatter metadata card
- [ ] M4-011: implement mermaid diagram rendering
- [ ] M4-012: implement internal link resolution
- [ ] M4-013: implement doc creation from template
- [ ] M4-014: implement auto-reload on external changes

### deliverable

a beautiful documentation browser with search, table of contents, and inline editing.

---

## M5: polish

> refine UX, optimize performance, add keyboard shortcuts, and prepare for release.

### tasks

- [ ] M5-001: implement all keyboard shortcuts (see SESSION-MANAGEMENT.md)
- [ ] M5-002: implement framer-motion animations for all transitions
- [ ] M5-003: implement reduced-motion support
- [ ] M5-004: performance audit: cold start < 2s, event-to-ui < 200ms
- [ ] M5-005: memory audit: idle < 150MB
- [ ] M5-006: implement prompt templates system (/trigger)
- [ ] M5-007: implement @file autocomplete in prompt input
- [ ] M5-008: implement prompt history (up/down arrows)
- [ ] M5-009: implement settings view (theme, fonts, layout preferences)
- [ ] M5-010: implement persistent layout state (panel sizes, sidebar)
- [ ] M5-011: set up tauri packaging (DMG, MSI, AppImage)
- [ ] M5-012: set up github releases publishing
- [ ] M5-013: create landing page / README with screenshots
- [ ] M5-014: accessibility audit (WCAG AA compliance)
- [ ] M5-015: write CONTRIBUTING.md for open source contributors
- [ ] M5-016: set up playwright e2e tests for critical flows

### deliverable

a polished, performant, accessible application ready for public release.

---

## future milestones (post-v1)

| milestone | features |
|-----------|----------|
| M6: plugins | plugin API for custom views, custom output renderers, integrations |
| M7: collaboration | share sessions, team dashboards, remote viewing |
| M8: analytics | cost tracking over time, agent efficiency metrics, project insights |
| M9: mobile | tauri v2 mobile support (iOS/Android) for monitoring |
