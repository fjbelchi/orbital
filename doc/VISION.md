# vision

## the problem

claude code is extraordinarily powerful but operates in a terminal. when you deploy teams of agents working on backlogs with dozens of tickets, the experience becomes:

- **opaque**: you can't see what each agent is doing without checking individual terminals
- **unorganized**: sessions are ephemeral, context is lost between runs
- **ugly**: terminal output is functional but not optimized for reading complex reasoning
- **disconnected**: backlog tickets, documentation, and agent work live in separate worlds

## the vision

orbital is a **glass cockpit** for AI-assisted development. like an aircraft's glass cockpit replaced dozens of analog instruments with integrated digital displays, orbital replaces the scattered terminal experience with a unified, beautiful interface.

### what you see when you open orbital

```
+------------------------------------------------------------------+
|  orbital                                        session: v2-auth  |
|------------------------------------------------------------------|
|  [agents]  [backlog]  [docs]  [sessions]              cmd+k      |
|------------------------------------------------------------------|
|                                                                   |
|  +-- team: auth-refactor --------+  +-- backlog -----------+     |
|  |                                |  |                      |     |
|  |  lead -----> researcher        |  |  [todo] AUTH-001     |     |
|  |    |            |              |  |  [>>>>] AUTH-002     |     |
|  |    +-------> implementer       |  |  [done] AUTH-003     |     |
|  |    |            |              |  |  [done] AUTH-004     |     |
|  |    +-------> test-engineer     |  |  [todo] AUTH-005     |     |
|  |                                |  |                      |     |
|  +--------------------------------+  +----------------------+     |
|                                                                   |
|  +-- agent output: implementer --------------------------------+ |
|  |                                                              | |
|  |  implementing jwt token validation...                        | |
|  |                                                              | |
|  |  ```typescript                                               | |
|  |  export function validateToken(token: string): Either<...>   | |
|  |  ```                                                         | |
|  |                                                              | |
|  +--------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

## target users

### primary: ai-assisted developers
developers who use claude code daily to build software. they deploy agent teams, manage backlogs, and need visibility into what's happening.

### secondary: tech leads / architects
people who direct AI agents to build features from specs. they need to see progress, review outputs, and maintain documentation.

### tertiary: open source contributors
developers who want to extend orbital with plugins, custom visualizations, or integrations.

## what orbital is NOT

- **not a code editor**: orbital doesn't replace VS Code, Cursor, or Spacecake for editing code. it's a companion that focuses on the orchestration layer.
- **not a claude code fork**: it sits alongside claude code, reading its outputs and managing its sessions.
- **not an API wrapper**: it communicates with claude code processes, not directly with the Anthropic API.

## design philosophy

### glassmorphism as information architecture

the glassmorphic design isn't decoration -- it's functional:
- **translucent panels** create visual depth, helping you understand layer relationships (which agent belongs to which team)
- **blur effects** soften background content so your focus stays on the active panel
- **subtle borders** with light/glow define boundaries without harsh lines
- **depth through shadows** creates a spatial model where active things feel "closer"

### typography as readability

claude code's outputs are dense with code, reasoning, and instructions. orbital uses:
- **variable-width fonts** for prose (Inter/SF Pro)
- **monospace fonts** for code (JetBrains Mono/Berkeley Mono)
- **generous line height** (1.6-1.8 for prose, 1.5 for code)
- **smart contrast** -- not pure black on white, but carefully calibrated for extended reading

### animation as feedback

every state change has a purpose-driven animation:
- agent spawned → fade in + scale up from center
- task status change → smooth color transition
- session switch → cross-fade with slight slide
- error → subtle shake + red pulse on border
