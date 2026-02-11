# backlog system

## overview

orbital's backlog system is a **file-based ticket management system** inspired by the mi-auditor project pattern. tickets are markdown files with YAML frontmatter, organized in directories by status. orbital provides a visual kanban interface on top of these files.

## directory structure

```
{project}/
└── backlog/
    ├── data/
    │   ├── pending/       # tickets not yet started
    │   ├── active/        # tickets currently being worked on
    │   ├── completed/     # finished tickets
    │   └── blocked/       # tickets waiting on dependencies
    ├── templates/
    │   ├── task.md        # standard task template
    │   ├── bug.md         # bug report template
    │   └── feature.md     # feature request template
    └── README.md          # backlog conventions and prefix guide
```

## ticket format

### filename convention

```
{PREFIX}-{NNN}.md
```

prefixes are configurable per project. default prefixes:

| prefix | category |
|--------|----------|
| FEAT-  | feature |
| BUG-   | bug fix |
| TASK-  | general task |
| DEBT-  | technical debt |
| DOC-   | documentation |
| TEST-  | testing |

### frontmatter schema

```yaml
---
id: FEAT-001                      # unique ticket id (required)
title: "implement user auth"      # short title (required)
status: pending                   # pending | active | blocked | completed (required)
priority: high                    # critical | high | medium | low (required)
milestone: M1-MVP                 # milestone identifier (optional)
created: 2026-02-11               # creation date (required)
updated: 2026-02-11               # last update date (auto-updated)
assignee: unassigned              # claude-code | team-name | unassigned
labels:                           # categorization tags
  - authentication
  - backend
blockers: []                      # list of ticket IDs blocking this
related:                          # related ticket IDs
  - FEAT-002
estimation: 4h                    # time estimate (optional)
---
```

### body structure

```markdown
## context

why this ticket exists and what problem it solves.

## requirements

what needs to be done, in detail.

## acceptance criteria

- [ ] criterion 1
- [ ] criterion 2
- [ ] criterion 3

## notes

additional context, links, references.

## changelog

- 2026-02-11: created by [author]
```

## kanban board

### columns

the kanban board maps directly to the directory structure:

| column | directory | visual |
|--------|-----------|--------|
| **todo** | `data/pending/` | slate glass card, dashed border |
| **in progress** | `data/active/` | blue glass card, solid border |
| **blocked** | `data/blocked/` | red glass card, alert icon |
| **done** | `data/completed/` | green-tinted glass card, checkmark |

### ticket card

each ticket renders as a glassmorphic card in the kanban column:

```
+-- FEAT-001 -------------------+
|  implement user auth           |
|                                |
|  [high] [M1-MVP] [backend]    |
|                                |
|  assignee: auth-team           |
|  [==>          ] 2/5 criteria  |
+--------------------------------+
```

card elements:
- **ticket id**: top-left, monospace, muted
- **title**: main text, semibold
- **priority badge**: colored (critical=red, high=orange, medium=blue, low=gray)
- **milestone badge**: outline style
- **label pills**: small colored tags
- **assignee**: who's working on it (agent name or team)
- **progress bar**: calculated from checked acceptance criteria checkboxes

### drag and drop

dragging a ticket between columns:
1. moves the `.md` file from source directory to target directory
2. updates the `status` field in YAML frontmatter
3. updates the `updated` date
4. triggers file watcher notification for all connected views

### filters

filter bar at the top of the kanban board:

- **priority**: multi-select (critical, high, medium, low)
- **milestone**: dropdown select
- **labels**: multi-select tag picker
- **assignee**: dropdown (unassigned, claude-code, specific teams)
- **search**: free text search across title and body
- **sort**: by priority, created date, updated date

### ticket detail view

clicking a ticket opens a detail panel (slide-in from right):

```
+-- ticket detail ----------------------------------+
|                                                    |
|  FEAT-001                              [edit] [x]  |
|  implement user auth                               |
|                                                    |
|  status: active  |  priority: high  |  M1-MVP     |
|  assignee: auth-team                               |
|  labels: authentication, backend                   |
|  created: 2026-02-11  |  updated: 2026-02-11      |
|                                                    |
|  --- rendered markdown body ---                    |
|                                                    |
|  ## context                                        |
|  why this ticket exists...                         |
|                                                    |
|  ## acceptance criteria                            |
|  [x] criterion 1                                   |
|  [ ] criterion 2                                   |
|  [ ] criterion 3                                   |
|                                                    |
|  --- agent activity ---                            |
|                                                    |
|  10:32 auth-team/implementer started working       |
|  10:35 auth-team/implementer edited src/auth.ts    |
|  10:38 auth-team/test-eng ran test suite           |
|                                                    |
+----------------------------------------------------+
```

## agent integration

### how agents discover tickets

claude code agents can read backlog tickets because they're plain markdown files in the project directory. in the prompt or CLAUDE.md, you can instruct agents to:

```
look at backlog/data/active/ for your assigned tickets.
when you complete a ticket, move it to backlog/data/completed/.
update the acceptance criteria checkboxes as you complete them.
```

### real-time tracking

orbital watches the backlog directories and correlates changes with active agent sessions:
- if an agent edits a ticket file → orbital attributes the change to that agent
- if a ticket file moves between directories → orbital shows the transition in the activity log
- if acceptance criteria checkboxes change → orbital updates the progress bar

### ticket creation by agents

agents can create new tickets by writing markdown files to `backlog/data/pending/`:

```markdown
---
id: BUG-042
title: "null pointer in auth middleware"
status: pending
priority: critical
created: 2026-02-11
assignee: unassigned
labels:
  - bug
  - auth
---

## context

found during implementation of FEAT-001. the auth middleware throws when...
```

orbital detects the new file and adds it to the kanban board instantly.

## rust backend

### backlog engine

```rust
pub struct BacklogEngine {
    root: PathBuf,                        // {project}/backlog/data/
    index: HashMap<String, TicketMeta>,   // in-memory index
    watcher: RecommendedWatcher,          // file watcher
}

pub struct TicketMeta {
    pub id: String,
    pub title: String,
    pub status: TicketStatus,
    pub priority: Priority,
    pub milestone: Option<String>,
    pub labels: Vec<String>,
    pub assignee: String,
    pub file_path: PathBuf,
    pub created: NaiveDate,
    pub updated: NaiveDate,
    pub progress: (u32, u32),            // (checked, total) criteria
}
```

### tauri commands

```rust
#[tauri::command]
fn get_tickets(filters: TicketFilters) -> Result<Vec<TicketMeta>, Error>;

#[tauri::command]
fn get_ticket_detail(id: String) -> Result<TicketDetail, Error>;

#[tauri::command]
fn move_ticket(id: String, new_status: TicketStatus) -> Result<(), Error>;

#[tauri::command]
fn create_ticket(template: String, data: NewTicket) -> Result<TicketMeta, Error>;

#[tauri::command]
fn update_ticket_meta(id: String, updates: TicketMetaUpdate) -> Result<(), Error>;
```

## configuration

### `backlog/README.md` or `.orbital/backlog.toml`

```toml
[backlog]
prefixes = ["FEAT", "BUG", "TASK", "DEBT", "DOC", "TEST"]
columns = ["pending", "active", "blocked", "completed"]
default_template = "task"

[backlog.display]
sort_by = "priority"         # priority | created | updated
group_by = "milestone"       # milestone | label | assignee | none
```
