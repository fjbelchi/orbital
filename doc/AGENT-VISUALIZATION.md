# agent team visualization

## overview

the agent visualization is the signature feature of orbital. it provides a real-time, interactive view of claude code agent teams -- showing their structure, communication, and progress as they work on tasks.

## data model

### team (from `~/.claude/teams/{teamName}/config.json`)

```typescript
interface Team {
  name: string
  members: TeamMember[]
  description?: string
  created_at: string
}

interface TeamMember {
  name: string        // human-readable: "lead", "researcher", "implementer"
  agentId: string     // unique id: "lead@my-team"
  agentType: string   // role type: "general-purpose", "Explore", etc.
}
```

### agent messages (from `~/.claude/teams/{teamName}/inboxes/{name}.json`)

```typescript
interface AgentMessage {
  from: string        // sender agent name
  text: string        // message content
  summary?: string    // short summary (5-10 words)
  timestamp: string   // ISO 8601
  color?: string      // agent color in UI
  read?: boolean
}
```

### tasks (from `~/.claude/tasks/{listId}/*.json`)

```typescript
interface AgentTask {
  id: string
  subject: string
  description: string
  status: "pending" | "in_progress" | "completed"
  owner?: string      // agent name
  blocks?: string[]   // task IDs this blocks
  blockedBy?: string[] // task IDs blocking this
  activeForm?: string // present continuous description
  metadata?: Record<string, unknown>
}
```

## graph visualization

### layout algorithm

teams are rendered as **directed acyclic graphs (DAGs)** using react-flow:

```
              team-lead
             /    |    \
            /     |     \
     researcher  impl-1  impl-2
                   |
              test-eng
```

- **team lead** is always the root node at the top
- **direct reports** are arranged horizontally below the lead
- **sub-agents** (spawned by non-lead agents) are nested below their parent
- **dagre layout** algorithm for automatic positioning

### node design

each agent is a glassmorphic card node:

```
+------------------------------------------+
|  [status dot]  agent-name                |
|  role: general-purpose                    |
|------------------------------------------|
|  task: AUTH-002 implement jwt validation  |
|  [=========>        ] 60%                 |
|------------------------------------------|
|  idle for 12s | 3 messages sent           |
+------------------------------------------+
```

**status dot colors:**
- green (pulsing): actively processing
- amber: idle / waiting for input
- blue: sending/receiving messages
- gray: completed / shut down
- red (pulsing): error state

**node sizing:**
- minimum: 240px wide x 80px tall (collapsed)
- expanded: 320px wide x 160px tall (with task detail)
- click to expand/collapse

### edge design

edges between agents represent communication:
- **solid line**: direct report relationship (lead -> member)
- **animated dash**: recent message sent (last 30s)
- **edge label**: last message summary (truncated to 20 chars)
- **edge color**: matches sender's color assignment

### interaction

- **click node**: expand to show full output stream
- **hover node**: show tooltip with agent details
- **click edge**: show message history between two agents
- **zoom/pan**: standard react-flow controls
- **minimap**: bottom-right corner for large teams

## task stream panel

when an agent node is selected, a side panel shows its activity stream:

```
+-- implementer output --------------------------------+
|                                                       |
|  10:32:14  [task] started AUTH-002                    |
|  10:32:15  [read] src/middleware/auth.ts              |
|  10:32:18  [thinking] analyzing existing auth flow... |
|  10:32:22  [edit] src/middleware/auth.ts:45-67        |
|            + export function validateJWT(...)          |
|  10:32:25  [bash] npm test -- auth                    |
|            > 12 tests passed                          |
|  10:32:28  [message] -> team-lead: "jwt validation    |
|            implemented and tests passing"              |
|  10:32:30  [idle]                                     |
|                                                       |
+-------------------------------------------------------+
```

each entry type has a distinct icon and color:
- `[task]` -- clipboard icon, blue
- `[read]` -- eye icon, gray
- `[thinking]` -- brain icon, purple
- `[edit]` -- pencil icon, green
- `[bash]` -- terminal icon, amber
- `[message]` -- message icon, matches agent color
- `[idle]` -- pause icon, gray
- `[error]` -- alert icon, red

## team overview cards

the top of the agent view shows summary cards for each active team:

```
+-- auth-refactor ----+  +-- docs-update ------+
|  4 agents | 3 tasks  |  |  2 agents | 1 task  |
|  [=====>    ] 40%    |  |  [========] 100%    |
|  lead: active        |  |  lead: shutting down |
+----------------------+  +----------------------+
```

## real-time updates

the rust backend watches the following paths:

| path | event | ui update |
|------|-------|-----------|
| `~/.claude/teams/{name}/config.json` | created | new team appears in graph |
| `~/.claude/teams/{name}/config.json` | modified | team members updated |
| `~/.claude/teams/{name}/config.json` | deleted | team removed from graph |
| `~/.claude/teams/{name}/inboxes/*.json` | modified | new messages on edges |
| `~/.claude/tasks/{listId}/*.json` | modified | task status/assignment updated |

file watcher debounce: 100ms. UI update latency target: < 200ms from file change.

## empty states

- **no teams**: illustration + "no active agent teams. start a team in claude code with TeamCreate."
- **no tasks**: "no tasks assigned yet. create tasks with TaskCreate in claude code."
- **team completed**: faded graph with "completed" badge, auto-archives after 5 minutes.
