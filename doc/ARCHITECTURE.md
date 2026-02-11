# architecture

## system overview

orbital is a Tauri v2 desktop application with a Rust backend and React frontend. it communicates with claude code processes running on the local machine by reading their file-based protocols and optionally connecting via MCP/WebSocket.

```
+------------------------------------------------------------------+
|                         orbital app                               |
|                                                                   |
|  +-- tauri rust backend ----------------------------------------+|
|  |                                                               ||
|  |  +-- session manager --+  +-- file watcher ----------------+ ||
|  |  | spawn/attach claude |  | ~/.claude/tasks/               | ||
|  |  | code processes      |  | ~/.claude/teams/               | ||
|  |  | manage PTY sessions |  | ~/.claude/ide/                 | ||
|  |  +---------------------+  | project/backlog/data/          | ||
|  |                            | project/doc/                   | ||
|  |  +-- backlog engine -----+ +-------------------------------+ ||
|  |  | parse markdown tasks  |                                   ||
|  |  | track status changes  |  +-- mcp bridge ---------------+ ||
|  |  | manage transitions    |  | connect to claude code WS    | ||
|  |  +-----------------------+  | receive statusline data      | ||
|  |                              | broadcast selection events  | ||
|  |  +-- doc indexer ---------+  +-----------------------------+ ||
|  |  | watch doc/ directory   |                                  ||
|  |  | parse markdown + yaml  |                                  ||
|  |  | build search index     |                                  ||
|  |  +-----------------------+                                   ||
|  +--------------------------------------------------------------+|
|                                                                   |
|  +-- react frontend (webview) ----------------------------------+|
|  |                                                               ||
|  |  +-- agent view --+  +-- backlog view --+  +-- doc view --+  ||
|  |  | team graph      |  | kanban board     |  | markdown     |  ||
|  |  | task streams    |  | ticket detail    |  | editor       |  ||
|  |  | status badges   |  | filters/search   |  | search       |  ||
|  |  +----------------+  +-----------------+  +--------------+  ||
|  |                                                               ||
|  |  +-- session view -+  +-- output view ---+  +-- prompt --+   ||
|  |  | session list     |  | rich rendering   |  | input bar  |   ||
|  |  | resume/branch    |  | code highlight   |  | history    |   ||
|  |  | timeline         |  | diff views       |  | templates  |   ||
|  |  +----------------+  +-----------------+  +------------+   ||
|  +--------------------------------------------------------------+|
+------------------------------------------------------------------+
         |                    |                     |
         v                    v                     v
  claude code            claude code           project files
  session 1              session 2             (backlog/, doc/)
```

## process architecture

### tauri v2 model

tauri uses a multi-process architecture:
- **main process** (rust): handles system resources, file I/O, process management, IPC
- **webview process** (webkit/webview2): runs the React UI
- **claude code processes**: spawned or attached child processes running claude code CLI

communication between rust and webview uses tauri's **command** system (invoke from JS, handle in rust) and **event** system (emit/listen bidirectional).

### data flow

```
claude code process
    |
    |-- writes to ~/.claude/tasks/{listId}/*.json  (task files)
    |-- writes to ~/.claude/teams/{teamName}/      (team config + inboxes)
    |-- writes to ~/.claude/ide/{port}.lock         (IDE discovery)
    |
    v
file watcher (rust, notify crate)
    |
    |-- parses task JSON
    |-- parses team config JSON
    |-- detects inbox changes
    |
    v
tauri event system
    |
    |-- emit("tasks:changed", tasks)
    |-- emit("team:updated", team)
    |-- emit("agent:message", message)
    |
    v
react frontend
    |
    |-- zustand store updates
    |-- UI re-renders
    |-- agent graph recalculates
```

### backlog data flow

```
project/backlog/data/
    |
    |-- pending/*.md    (yaml frontmatter + markdown body)
    |-- active/*.md
    |-- completed/*.md
    |-- blocked/*.md
    |
    v
backlog engine (rust)
    |
    |-- parses YAML frontmatter (serde_yaml)
    |-- extracts metadata (id, title, status, priority, assignee)
    |-- builds in-memory index
    |-- watches for file changes (hot reload)
    |
    v
tauri commands
    |
    |-- get_backlog_items(filters)
    |-- update_ticket_status(id, new_status)
    |-- create_ticket(template)
    |-- get_ticket_detail(id)
    |
    v
react frontend (backlog view)
```

## key rust services

### session_manager

manages claude code process lifecycle:
- **spawn**: start a new claude code process with configured env vars
- **attach**: connect to an existing claude code process via PID/socket
- **list**: enumerate running claude code sessions
- **kill**: gracefully terminate a session
- **recover**: restore sessions from `~/.claude/projects/` history

uses `tokio` for async process management and `portable-pty` or direct process spawning.

### file_watcher

watches multiple directories for changes:
- `~/.claude/tasks/` -- claude code task files
- `~/.claude/teams/` -- team configurations and inboxes
- `{project}/backlog/data/` -- backlog ticket files
- `{project}/doc/` -- documentation files

uses the `notify` crate with debouncing (100ms) to batch rapid changes.

### backlog_engine

parses and manages the file-based backlog:
- reads markdown files with YAML frontmatter
- maintains an in-memory index for fast filtering/sorting
- handles file moves between status directories (pending/ -> active/ -> completed/)
- generates statistics and metrics

### mcp_bridge

optional MCP connection to claude code for enhanced integration:
- connects via WebSocket to claude code's IDE server
- receives real-time statusline data (model, tokens, cost)
- can send file-open commands and selection updates
- falls back to file-watching if no MCP connection available

### doc_indexer

indexes the doc/ directory for the documentation viewer:
- parses markdown files
- extracts headings for table of contents
- builds a full-text search index (tantivy crate)
- watches for changes and re-indexes

## frontend architecture

### state management: zustand + jotai

- **zustand**: main application stores (sessions, backlog, agents, settings)
- **jotai**: derived atoms for computed views (filtered backlogs, agent graphs, theme)

rationale: zustand for imperative updates from rust events, jotai for reactive derivations in components.

### routing: TanStack Router

```
/                          -- home / dashboard
/sessions                  -- session list
/sessions/:id              -- active session view
/sessions/:id/output       -- session output viewer
/agents                    -- agent team overview
/agents/:teamId            -- team detail with graph
/backlog                   -- backlog board (kanban)
/backlog/:ticketId         -- ticket detail
/docs                      -- documentation browser
/docs/:path                -- document viewer/editor
/settings                  -- app settings
```

### component architecture

```
app
├── layout
│   ├── title-bar (custom, frameless)
│   ├── sidebar (navigation)
│   ├── main-content (routed views)
│   └── status-bar (session info, claude status)
├── views
│   ├── dashboard (overview cards)
│   ├── agent-view (team graph + task streams)
│   ├── backlog-view (kanban + detail)
│   ├── session-view (list + output)
│   ├── doc-view (browser + editor)
│   └── settings-view
└── shared
    ├── glass-panel (glassmorphic container)
    ├── command-palette (cmd+k)
    ├── output-renderer (rich claude output)
    └── prompt-input (styled input)
```

## data persistence

### local storage (tauri plugin-store)
- app settings (theme, fonts, layout preferences)
- window position and size
- recent projects list

### sqlite (via rusqlite)
- session history and metadata
- backlog index cache
- search index
- agent activity log

### file system (source of truth)
- backlog tickets (markdown in `backlog/data/`)
- documentation (markdown in `doc/`)
- claude code state (`~/.claude/`)

the file system is always the source of truth. sqlite caches are rebuilt on startup if stale.

## security model

- **no network calls** except to local claude code processes
- **no telemetry** by default (opt-in analytics only)
- **file system scoped** to project directory + `~/.claude/`
- **no API keys stored** -- claude code manages its own authentication
- tauri's security model: CSP headers, no shell access from webview, command allowlisting
