# session management

## overview

orbital can manage multiple claude code sessions simultaneously -- spawning new ones, attaching to existing ones, switching between them, and recovering previous sessions. each session is a running claude code CLI process connected to orbital via PTY.

## session lifecycle

```
                    spawn / attach
                         |
                         v
    +-- session created -----------+
    |  pid, pty, env, workspace    |
    +------------------------------+
         |              |
         v              v
    [active]        [idle]
    (processing)    (waiting for input)
         |              |
         |     prompt   |
         |<-------------|
         |              |
         |   output     |
         |------------->|
         |              |
         v              v
    [completed]     [terminated]
    (natural end)   (user killed / error)
         |              |
         v              v
    +-- session archived ----------+
    |  history saved to sqlite     |
    |  can be resumed              |
    +------------------------------+
```

## spawning sessions

### new session

```rust
#[tauri::command]
fn spawn_session(config: SessionConfig) -> Result<SessionId, Error>;

pub struct SessionConfig {
    pub workspace: PathBuf,          // project directory
    pub initial_prompt: Option<String>, // optional first message
    pub model: Option<String>,       // model override (opus, sonnet, haiku)
    pub env: HashMap<String, String>, // additional env vars
    pub plan_mode: bool,             // start in plan mode
    pub resume_id: Option<String>,   // resume a previous session
}
```

when spawning:
1. create a PTY pair via `portable-pty`
2. spawn `claude` CLI in the PTY with:
   - `CLAUDE_CODE_TASK_LIST_ID` set to orbital's task list
   - `ORBITAL_SESSION_ID` for tracking
   - workspace directory as CWD
3. register the session in sqlite
4. start reading PTY output → parse and emit events
5. if initial_prompt provided, write it to PTY

### attaching to existing

orbital can detect running claude code processes and attach:
1. scan for `claude` processes (via process list)
2. check `~/.claude/ide/*.lock` for active IDE connections
3. offer to attach by connecting to the same task/team files
4. for full PTY attach, the process must have been spawned by orbital

## session list view

```
+-- sessions ----------------------------------------+
|                                                     |
|  [+ new session]            filter: [all projects]  |
|                                                     |
|  +-- session 1 (active) -------------------------+ |
|  |  project: orbital  |  model: opus 4           | |
|  |  started: 10:30  |  tokens: 45.2k  |  $0.32  | |
|  |  status: implementing auth middleware          | |
|  |  files: 3 modified  |  1 agent team active    | |
|  +-----------------------------------------------+ |
|                                                     |
|  +-- session 2 (idle) ---------------------------+ |
|  |  project: mi-auditor  |  model: sonnet 4.5    | |
|  |  started: 09:15  |  tokens: 112k  |  $0.89   | |
|  |  status: waiting for input                     | |
|  |  files: 7 modified  |  no teams               | |
|  +-----------------------------------------------+ |
|                                                     |
|  --- previous sessions ---                          |
|                                                     |
|  +-- session 3 (completed) ----------------------+ |
|  |  project: orbital  |  yesterday 14:22         | |
|  |  "set up tauri project structure"              | |
|  |  tokens: 89k  |  $0.67  |  [resume]           | |
|  +-----------------------------------------------+ |
|                                                     |
+-----------------------------------------------------+
```

### session card metadata

| field | source | update frequency |
|-------|--------|-----------------|
| project | CWD of claude process | static |
| model | statusline data or process args | on change |
| started | process spawn time | static |
| tokens | statusline data | real-time (per statusline update) |
| cost | statusline data | real-time |
| status | last output line summary | on output |
| files modified | git status in project dir | every 30s |
| agent teams | `~/.claude/teams/` | on file change |

## output viewer

### parsing claude code output

claude code's terminal output is parsed into structured blocks:

```typescript
type OutputBlock =
  | { type: "text"; content: string }           // prose/reasoning
  | { type: "code"; content: string; language: string }  // code blocks
  | { type: "tool_call"; tool: string; input: Record<string, unknown> }
  | { type: "tool_result"; content: string; success: boolean }
  | { type: "thinking"; content: string }        // thinking/reasoning
  | { type: "error"; content: string }           // errors
  | { type: "diff"; file: string; hunks: DiffHunk[] }   // file changes
  | { type: "status"; message: string }          // status updates
```

### rendering rules

| block type | rendering |
|------------|-----------|
| text | Inter font, 15px, 1.7 line-height, max-width 72ch |
| code | JetBrains Mono, 13px, shiki highlighting, copy button, line numbers |
| tool_call | glassmorphic card, tool icon, collapsible input |
| tool_result | indented under tool_call, success=green border, fail=red border |
| thinking | collapsible, muted text, brain icon, italic |
| error | red glass card, alert icon, monospace stack trace |
| diff | side-by-side or unified diff view, green/red highlighting |
| status | centered, muted, small text with animated dots |

### output navigation

- **scroll**: smooth scroll with momentum, auto-scroll to bottom on new output (unless user has scrolled up)
- **timeline scrubber**: thin vertical bar on the right showing output density over time, click to jump
- **section markers**: tool calls and errors are marked on the scrubber for quick navigation
- **search in output**: cmd+F within the output view
- **collapse all thinking**: button to hide all thinking blocks at once

## prompt input

### design

```
+-- prompt input -----------------------------------+
|                                                    |
|  [textarea with markdown highlighting]             |
|  write your message here...                        |
|                                                    |
|  [@file] [/template] [attach]        [cmd+enter]  |
+----------------------------------------------------+
```

### features

- **auto-grow**: textarea expands to fit content (max 300px, then scroll)
- **syntax highlighting**: inline markdown syntax colored (headings, code, bold)
- **@file mentions**: typing `@` triggers file path autocomplete from project tree
- **/templates**: typing `/` triggers template picker (common prompts)
- **history**: up/down arrows cycle through prompt history for this session
- **multiline**: shift+enter for newline, cmd+enter to send
- **drag & drop**: drop files to attach/mention them

### prompt templates

stored in `{project}/.orbital/templates/` or global `~/.orbital/templates/`:

```markdown
---
name: "review code"
shortcut: "/review"
description: "ask claude to review recent changes"
---

please review the changes i've made. focus on:
- correctness and edge cases
- security vulnerabilities
- performance implications
- code style consistency

here are the changes:
```

## session recovery

### how it works

1. orbital stores session metadata in sqlite:
   - session ID, project, start time, model
   - last prompt sent
   - conversation summary (if available)
   - process exit code

2. claude code stores conversation history in `~/.claude/projects/{hash}/`

3. to resume: orbital uses `claude --resume` with the session ID or lets the user pick from history

### session history table (sqlite)

```sql
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    project_path TEXT NOT NULL,
    model TEXT,
    started_at DATETIME NOT NULL,
    ended_at DATETIME,
    exit_code INTEGER,
    total_tokens INTEGER,
    total_cost_usd REAL,
    summary TEXT,
    last_prompt TEXT,
    claude_session_id TEXT,       -- claude code's internal session ID
    status TEXT DEFAULT 'active'  -- active, completed, terminated, error
);

CREATE TABLE session_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT REFERENCES sessions(id),
    event_type TEXT NOT NULL,     -- prompt, output, tool_call, error, team_created
    timestamp DATETIME NOT NULL,
    summary TEXT,
    data TEXT                     -- JSON blob
);
```

## keyboard shortcuts

| shortcut | action |
|----------|--------|
| cmd+n | new session |
| cmd+1-9 | switch to session 1-9 |
| cmd+] | next session |
| cmd+[ | previous session |
| cmd+w | close/detach current session |
| cmd+enter | send prompt |
| cmd+k | command palette |
| cmd+shift+k | kill current session |
| escape | dismiss output scroll, return to prompt |
