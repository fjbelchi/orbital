# agent guidelines for orbital

## overview

this document defines how claude code agents should work on orbital tickets. follow these guidelines for consistent, high-quality contributions.

## before you start

### 1. understand the project
- read `CLAUDE.md` for project overview
- read the relevant `doc/` files for the area you're working on
- understand the glassmorphism design system in `doc/UI-DESIGN.md`
- understand the architecture in `doc/ARCHITECTURE.md`

### 2. understand your ticket
- read the full ticket markdown file (frontmatter + all sections)
- check `blockers` - all blocker tickets MUST be completed before starting
- check `related` - read related tickets to understand context
- read the acceptance criteria carefully - these are your definition of done

### 3. understand existing code
- always read existing files before modifying them
- follow patterns already established in the codebase
- check for similar components/services already implemented

## working on tickets

### picking up a ticket

```bash
# 1. check blockers are resolved
ls backlog/data/completed/  # verify blocker IDs are here

# 2. move to active
mv backlog/data/pending/{TICKET}.md backlog/data/active/

# 3. update frontmatter
# status: active
# assignee: claude-code (or your agent name)
# updated: {today's date}
```

### executing the work

1. **plan first**: read ticket requirements and acceptance criteria fully before writing code
2. **implement incrementally**: commit after each logical unit of work
3. **test as you go**: run tests after each change, don't defer testing to the end
4. **check acceptance criteria**: verify each checkbox can be checked off
5. **don't over-engineer**: implement exactly what the ticket asks, no more
6. **don't add unrelated changes**: if you find something else to fix, create a new ticket

### completing a ticket

```bash
# 1. verify all acceptance criteria
# 2. ensure tests pass
# 3. move to completed
mv backlog/data/active/{TICKET}.md backlog/data/completed/

# 4. update frontmatter
# status: completed
# updated: {today's date}
```

## coding standards

### typescript / react

```typescript
// components: functional with hooks, no class components
export function AgentNode({ agent, status }: AgentNodeProps) {
  // ...
}

// state: zustand for stores, jotai for derived atoms
import { useAgentStore } from "@/stores/agent-store"
import { useAtomValue } from "jotai"

// imports: use @/ path alias
import { GlassPanel } from "@/components/ui/glass-panel"

// types: prefer interfaces for objects, types for unions
interface AgentNodeProps {
  agent: Agent
  status: AgentStatus
}
type AgentStatus = "active" | "idle" | "completed" | "error"
```

### file organization

```
src/
├── components/
│   ├── ui/              # base design system components (GlassPanel, StatusBadge, etc.)
│   ├── layout/          # app shell (TitleBar, Sidebar, StatusBar)
│   └── shared/          # shared feature components (OutputRenderer, PromptInput)
├── views/
│   ├── dashboard/       # home/overview view
│   ├── agents/          # agent team visualization
│   ├── backlog/         # kanban board and tickets
│   ├── sessions/        # session list and output
│   ├── docs/            # documentation viewer
│   └── settings/        # app settings
├── stores/              # zustand stores
├── atoms/               # jotai atoms
├── hooks/               # custom react hooks
├── lib/                 # utilities, helpers, parsers
├── types/               # typescript type definitions
├── styles/              # global CSS, tailwind config
├── routes/              # TanStack Router route definitions
└── main.tsx             # app entry point
```

### rust (src-tauri/src/)

```
src-tauri/src/
├── main.rs              # tauri app entry
├── lib.rs               # tauri builder setup, command registration
├── commands/            # tauri command handlers (one file per domain)
│   ├── session.rs       # session spawn/kill/list
│   ├── backlog.rs       # ticket CRUD operations
│   ├── docs.rs          # doc listing/reading/searching
│   ├── agents.rs        # team/task/message queries
│   └── settings.rs      # app settings
├── services/            # background services
│   ├── file_watcher.rs  # notify-based file watching
│   ├── session_manager.rs  # PTY/process management
│   ├── backlog_engine.rs   # ticket parsing and indexing
│   ├── doc_indexer.rs      # tantivy search indexing
│   └── mcp_bridge.rs      # optional claude code MCP connection
├── models/              # data structures
│   ├── ticket.rs
│   ├── team.rs
│   ├── task.rs
│   ├── session.rs
│   └── doc.rs
├── db/                  # sqlite operations
│   ├── mod.rs
│   ├── migrations.rs
│   └── queries.rs
└── utils/               # shared utilities
```

### naming conventions

| element | convention | example |
|---------|-----------|---------|
| react components | PascalCase | `AgentNode.tsx` |
| react hooks | camelCase with use prefix | `useAgentStore.ts` |
| directories | kebab-case | `agent-graph/` |
| zustand stores | kebab-case with -store | `agent-store.ts` |
| jotai atoms | camelCase with Atom suffix | `themeAtom.ts` |
| rust files | snake_case | `file_watcher.rs` |
| rust structs | PascalCase | `TicketMeta` |
| rust functions | snake_case | `get_tickets()` |
| CSS classes | tailwind utilities | `bg-glass-2 rounded-xl` |
| ticket files | PREFIX-NNN.md | `M0-001.md` |

### glassmorphism css classes

when building UI components, use these tailwind classes for glass effects:

```
glass-1: L1 surface (sidebar, status bar)
glass-2: L2 panel (main content panels)
glass-3: L3 elevated (dialogs, popovers, cards)
```

these will be defined as tailwind utilities in M0-006. until then, use inline styles matching the values in `doc/UI-DESIGN.md`.

### tauri command pattern

```rust
// commands return Result for error handling
#[tauri::command]
async fn get_tickets(
    state: tauri::State<'_, AppState>,
    filters: TicketFilters,
) -> Result<Vec<TicketMeta>, String> {
    state.backlog_engine
        .get_tickets(&filters)
        .map_err(|e| e.to_string())
}
```

```typescript
// frontend invocation
import { invoke } from "@tauri-apps/api/core"

const tickets = await invoke<TicketMeta[]>("get_tickets", {
  filters: { priority: "high", milestone: "M1" }
})
```

### tauri event pattern

```rust
// rust: emit events
app_handle.emit("tasks:changed", &tasks)?;
```

```typescript
// react: listen for events
import { listen } from "@tauri-apps/api/event"

useEffect(() => {
  const unlisten = listen<Task[]>("tasks:changed", (event) => {
    agentStore.getState().setTasks(event.payload)
  })
  return () => { unlisten.then(fn => fn()) }
}, [])
```

## testing expectations

### unit tests (vitest)
- test all utility functions and parsers
- test zustand store actions and selectors
- test react component rendering (basic smoke tests)
- file pattern: `*.test.ts` or `*.test.tsx` next to source file
- aim for coverage on business logic, not UI rendering

### rust tests
- test all parser functions (frontmatter, task JSON, team JSON)
- test backlog engine filtering and sorting
- test file path utilities
- pattern: `#[cfg(test)] mod tests {}` in source files

### e2e tests (playwright - M5)
- critical flows only: launch, navigate, create session
- not required until M5 milestone

## team coordination

### when working as a team

if multiple agents are deployed on orbital tickets:

1. **claim your ticket**: move it to `active/` and set `assignee` to your agent name
2. **respect blockers**: never start a ticket whose blockers aren't in `completed/`
3. **don't touch other agents' files**: if you need a file another agent is editing, wait or coordinate
4. **communicate via commit messages**: reference ticket IDs in commits
5. **milestone discipline**: complete M0 before starting M1, etc.

### parallel work within a milestone

tickets within the same milestone can often be parallelized if they don't share blockers. example for M0:

```
parallel group 1 (no blockers):
  M0-001 (scaffold)    ← must be first
  M0-016 (CLAUDE.md)   ← can start immediately

parallel group 2 (after M0-001):
  M0-003 (biome)
  M0-004 (vitest)
  M0-007 (tailwind)
  M0-012 (router)
  M0-014 (stores)

parallel group 3 (after M0-007):
  M0-006 (glassmorphism) ← blocks most UI
  M0-008 (theme)

parallel group 4 (after M0-006 + M0-012):
  M0-005 (title bar)
  M0-009 (sidebar)
  M0-010 (status bar)
  M0-011 (command palette)
  M0-013 (dashboard)

parallel group 5 (after M0-003 + M0-004):
  M0-015 (CI)
```

## common patterns

### adding a new view

1. create route in `src/routes/`
2. create view component in `src/views/{name}/`
3. add navigation icon to sidebar
4. add to command palette
5. add keyboard shortcut if applicable

### adding a new tauri command

1. define rust handler in `src-tauri/src/commands/{domain}.rs`
2. register in `lib.rs` via `.invoke_handler(tauri::generate_handler![...])`
3. create typescript type in `src/types/`
4. create wrapper function in `src/lib/tauri.ts`
5. use in component via the wrapper

### adding a new zustand store

1. create store in `src/stores/{name}-store.ts`
2. define interface, initial state, actions
3. set up tauri event listeners in store creation
4. export typed hooks: `use{Name}Store`

### adding a new ui component

1. create in `src/components/ui/{name}.tsx`
2. use glassmorphism tokens from design system
3. support dark/light themes via CSS variables
4. add to component index if reusable
5. all text lowercase
