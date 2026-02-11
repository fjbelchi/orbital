# claude code integration

## overview

orbital integrates with claude code through multiple channels: file system watching (primary), MCP/WebSocket (optional enhanced), and process management (PTY). this document details each integration point.

## integration channels

```
orbital (tauri)
    |
    |-- [1] file watcher ──────> ~/.claude/tasks/     (read)
    |                             ~/.claude/teams/     (read)
    |
    |-- [2] process manager ───> claude CLI process    (spawn/kill/IO)
    |        via PTY
    |
    |-- [3] mcp bridge ────────> claude code WS server (bidirectional)
    |        via WebSocket         on random port
    |
    |-- [4] hooks server ──────> statusline data       (receive)
    |        via unix socket       from claude hooks
    |
    |-- [5] settings manager ──> ~/.claude/settings.json (read/write)
```

## channel 1: file system watching (primary)

this is the **most important** integration. orbital reads claude code's file-based state.

### watched paths

| path | content | update frequency |
|------|---------|-----------------|
| `~/.claude/tasks/{listId}/*.json` | task files (id, subject, status, owner) | per task change |
| `~/.claude/teams/{teamName}/config.json` | team structure (members, roles) | on team create/update |
| `~/.claude/teams/{teamName}/inboxes/*.json` | agent messages | per message |
| `~/.claude/ide/*.lock` | IDE integration lock files | on connect/disconnect |

### task file format

```json
{
  "id": "1",
  "subject": "implement jwt validation",
  "description": "full description...",
  "status": "in_progress",
  "owner": "implementer",
  "activeForm": "implementing jwt validation",
  "blocks": ["3"],
  "blockedBy": [],
  "metadata": {}
}
```

### team config format

```json
{
  "name": "auth-refactor",
  "members": [
    { "name": "lead", "agentId": "lead@auth-refactor", "agentType": "general-purpose" },
    { "name": "researcher", "agentId": "researcher@auth-refactor", "agentType": "Explore" },
    { "name": "implementer", "agentId": "implementer@auth-refactor", "agentType": "general-purpose" }
  ]
}
```

### inbox message format

```json
[
  {
    "from": "implementer",
    "text": "jwt validation implemented and tests passing",
    "summary": "jwt done, tests pass",
    "timestamp": "2026-02-11T10:32:28.000Z",
    "color": "green",
    "read": true
  }
]
```

## channel 2: process management (PTY)

orbital spawns and manages claude code CLI processes.

### spawning

```rust
use portable_pty::{CommandBuilder, PtySize, native_pty_system};

fn spawn_claude_session(config: &SessionConfig) -> Result<Session> {
    let pty_system = native_pty_system();
    let pair = pty_system.openpty(PtySize {
        rows: 24,
        cols: 80,
        pixel_width: 0,
        pixel_height: 0,
    })?;

    let mut cmd = CommandBuilder::new("claude");
    cmd.cwd(&config.workspace);

    // critical env vars
    cmd.env("ORBITAL_SESSION_ID", &session_id);
    cmd.env("CLAUDE_CODE_TASK_LIST_ID", &task_list_id);
    cmd.env("TERM", "xterm-256color");

    if config.plan_mode {
        cmd.env("CLAUDE_CODE_ACTION", "plan");
    }
    if let Some(ref resume_id) = config.resume_id {
        cmd.arg("--resume");
        cmd.arg(resume_id);
    }

    let child = pair.slave.spawn_command(cmd)?;
    // ...
}
```

### PTY I/O

- **output**: read from PTY master → parse into structured blocks → emit events to frontend
- **input**: receive from frontend prompt input → write to PTY master
- **resize**: handle window resize → update PTY size
- **signals**: graceful shutdown via SIGTERM, force kill via SIGKILL after timeout

### output parsing

claude code's output includes ANSI escape codes and structured content. parsing pipeline:

```
raw PTY output
    |
    v
strip ANSI codes (basic text)
    |
    v
detect structured blocks:
    - ``` code blocks
    - tool call markers
    - thinking markers
    - error patterns
    |
    v
emit OutputBlock events to frontend
```

#### statusline detection

claude code emits statusline data via OSC escape sequences:

```
\x1b]1337;StatuslineData;{json}\x07
```

orbital parses these to extract: model, context usage %, cost, session info.

## channel 3: MCP bridge (optional enhanced)

if claude code has an IDE server running, orbital can connect for richer integration.

### discovery

1. scan `~/.claude/ide/*.lock` for lock files
2. read lock file: `{ pid, workspaceFolders, ideName, transport: "ws", authToken }`
3. connect to `ws://localhost:{port}` with `x-claude-code-ide-authorization: {authToken}`

### MCP protocol (JSON-RPC 2.0)

orbital as MCP client sends:
- `initialize` → establish connection
- `tools/list` → discover available tools
- `tools/call` → invoke tools (e.g., openFile)

claude code sends to orbital:
- `selection_changed` → editor selection updates
- `at_mentioned` → file mentions
- `statusline_update` → real-time status data

### when MCP is unavailable

orbital falls back to file-watching only. all core features work without MCP. MCP adds:
- lower-latency status updates
- ability to open files in external editor
- selection broadcasting

## channel 4: hooks server (statusline)

orbital can run a statusline hooks server, similar to spacecake's approach.

### setup

1. orbital writes to `~/.claude/settings.json`:
   ```json
   {
     "hooks": {
       "statusLine": [{
         "type": "command",
         "command": "orbital-statusline-hook"
       }]
     }
   }
   ```

2. the hook script sends statusline data to orbital via unix socket or HTTP

### statusline data

```typescript
interface StatuslineData {
  model: string          // "claude-opus-4-6"
  contextWindow: {
    usedTokens: number
    maxTokens: number
    percentUsed: number
  }
  cost: {
    usd: number
  }
  session: {
    id: string
  }
  workspace: {
    folders: string[]
  }
}
```

## channel 5: settings management

orbital reads and can modify claude code's settings:

### read operations

| setting | path | purpose |
|---------|------|---------|
| model | `~/.claude/settings.json` | default model display |
| permissions | `~/.claude/settings.json` | show permission mode |
| hooks | `~/.claude/settings.json` | verify orbital hook installed |
| projects | `~/.claude/projects/` | session history discovery |

### write operations (careful, minimal)

| setting | purpose |
|---------|---------|
| statusLine hook | install orbital's statusline hook |
| plansDirectory | configure plans output directory |

orbital never modifies model, permissions, or other user settings.

## data correlation

orbital correlates data across channels to build a unified view:

```
session (PTY process)
    |-- task list (file watcher on ~/.claude/tasks/)
    |-- team (file watcher on ~/.claude/teams/)
    |-- statusline (hooks server or MCP)
    |-- output stream (PTY reader)
    |-- backlog (file watcher on project/backlog/)

    unified model:
    {
      session: { id, model, tokens, cost, status },
      team: { name, members, messages },
      tasks: [ { id, subject, owner, status } ],
      backlog: [ { ticketId, assignedTo: agentName } ],
      output: [ structured blocks ],
    }
```

## error handling

| scenario | behavior |
|----------|----------|
| claude code not installed | show setup instructions |
| session crash | detect exit code != 0, show error, offer resume |
| file permission error | show warning, degrade gracefully |
| MCP connection refused | fall back to file watching |
| lock file stale | clean up, re-scan |
| settings.json malformed | read-only mode, show warning |
