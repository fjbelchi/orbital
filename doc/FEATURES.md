# features

## F1: agent team visualization

### overview
real-time visualization of claude code agent teams. shows team structure, agent relationships, task assignments, and communication flow.

### user stories

- **F1.1**: as a developer, i want to see all active agent teams in a graph view so i can understand the structure at a glance
- **F1.2**: as a developer, i want to see which task each agent is working on so i can track progress
- **F1.3**: as a developer, i want to see messages flowing between agents so i can understand coordination
- **F1.4**: as a developer, i want to click on an agent node to see its full output stream
- **F1.5**: as a developer, i want to see agent status (active, idle, completed) via visual indicators

### data sources

- `~/.claude/teams/{teamName}/config.json` -- team structure (members, roles, agentIds)
- `~/.claude/teams/{teamName}/inboxes/{agentName}.json` -- agent messages
- `~/.claude/tasks/{listId}/*.json` -- task assignments and status

### ui elements

- **team graph**: react-flow powered directed graph showing team lead -> agents with labeled edges
- **agent nodes**: glassmorphic cards with name, role, status badge, current task
- **message edges**: animated edges showing recent message direction
- **task overlay**: each agent node shows its assigned task subject and progress
- **team selector**: dropdown to switch between active teams
- **timeline**: horizontal scrollable timeline of team events

see [AGENT-VISUALIZATION.md](./AGENT-VISUALIZATION.md) for detailed design.

---

## F2: backlog management

### overview
file-based backlog system inspired by mi-auditor. tickets are markdown files with YAML frontmatter, organized by status directories. orbital provides a beautiful kanban view and detail editor.

### user stories

- **F2.1**: as a developer, i want a kanban board view of my backlog so i can see all tickets by status
- **F2.2**: as a developer, i want to create tickets from templates so i can quickly capture work items
- **F2.3**: as a developer, i want to assign tickets to claude code sessions so agents can work on them
- **F2.4**: as a developer, i want to see which agent/team is working on a ticket in real-time
- **F2.5**: as a developer, i want to filter and search tickets by priority, milestone, labels
- **F2.6**: as a developer, i want to drag tickets between columns to change status
- **F2.7**: as a developer, i want a ticket detail view with full markdown body, metadata, and activity log

### ticket format (markdown + yaml frontmatter)

```yaml
---
id: AUTH-001
title: implement jwt token validation
status: active
priority: high
milestone: M1-MVP
created: 2026-02-11
updated: 2026-02-11
assignee: claude-code
labels:
  - authentication
  - backend
blockers: []
related:
  - AUTH-002
  - AUTH-003
estimation: 4h
---

## context

the api currently has no token validation...

## acceptance criteria

- [ ] jwt tokens are validated on every protected route
- [ ] expired tokens return 401 with clear error message
- [ ] token refresh flow works end-to-end

## notes

agent team "auth-refactor" is handling this ticket.
```

### kanban columns

| column | directory | color | description |
|--------|-----------|-------|-------------|
| todo | `backlog/data/pending/` | slate | not yet started |
| in progress | `backlog/data/active/` | blue | being worked on |
| blocked | `backlog/data/blocked/` | red | waiting on dependency |
| done | `backlog/data/completed/` | green | completed |

see [BACKLOG-SYSTEM.md](./BACKLOG-SYSTEM.md) for detailed design.

---

## F3: documentation viewer & editor

### overview
built-in markdown documentation viewer and editor. watches the `doc/` directory and provides a browsable, searchable, editable interface.

### user stories

- **F3.1**: as a developer, i want to browse my project's doc/ directory in a tree view
- **F3.2**: as a developer, i want to read documentation rendered as beautiful markdown
- **F3.3**: as a developer, i want to edit documentation inline with a WYSIWYG or source toggle
- **F3.4**: as a developer, i want full-text search across all documentation
- **F3.5**: as a developer, i want to see a table of contents extracted from headings
- **F3.6**: as a developer, i want docs to auto-reload when changed externally (by claude code)

### rendering features

- GFM (GitHub Flavored Markdown) support
- syntax highlighted code blocks (shiki)
- mermaid diagram rendering
- YAML frontmatter rendered as metadata card
- table of contents sidebar from headings
- internal link resolution (`[link](./other-doc.md)`)
- image rendering with zoom

see [DOCUMENTATION-VIEWER.md](./DOCUMENTATION-VIEWER.md) for detailed design.

---

## F4: rich output renderer

### overview
claude code's terminal output rendered beautifully with proper typography, syntax highlighting, and interactive elements.

### user stories

- **F4.1**: as a developer, i want to read claude's output with beautiful typography and generous spacing
- **F4.2**: as a developer, i want code blocks in output to be syntax highlighted
- **F4.3**: as a developer, i want to copy code blocks with one click
- **F4.4**: as a developer, i want diff views to show file changes clearly
- **F4.5**: as a developer, i want to scroll through output history with a timeline scrubber
- **F4.6**: as a developer, i want to collapse/expand sections of verbose output
- **F4.7**: as a developer, i want tool calls (file reads, edits, bash) to be visually distinct from prose

### output parsing

claude code's output includes structured elements:
- **prose**: reasoning and explanations
- **code blocks**: with language tags
- **tool calls**: bash, read, write, edit operations
- **tool results**: output from tools
- **thinking blocks**: internal reasoning (collapsible)
- **errors**: error messages and stack traces

each element type gets distinct visual treatment in the output renderer.

---

## F5: prompt input

### overview
a beautiful, ergonomic prompt input for sending messages to claude code sessions.

### user stories

- **F5.1**: as a developer, i want a rich text input with markdown preview
- **F5.2**: as a developer, i want command history accessible via up/down arrows
- **F5.3**: as a developer, i want @file mentions with autocomplete from the file tree
- **F5.4**: as a developer, i want to attach images by paste or drag
- **F5.5**: as a developer, i want prompt templates for common workflows
- **F5.6**: as a developer, i want to send the same prompt to multiple sessions

### input features

- auto-expanding textarea (grows with content)
- markdown syntax highlighting in the input
- file path autocomplete triggered by `@`
- template picker triggered by `/`
- keyboard shortcut: `cmd+enter` to send, `shift+enter` for newline
- prompt history with search

---

## F6: session management

### overview
manage multiple claude code sessions simultaneously. resume previous sessions, branch from checkpoints, and organize by project.

### user stories

- **F6.1**: as a developer, i want to see all active claude code sessions in a list
- **F6.2**: as a developer, i want to switch between sessions with keyboard shortcuts
- **F6.3**: as a developer, i want to resume a previous session where i left off
- **F6.4**: as a developer, i want to start a new session with a specific context/prompt
- **F6.5**: as a developer, i want to see session metadata: duration, tokens used, cost, files modified
- **F6.6**: as a developer, i want to kill a session gracefully
- **F6.7**: as a developer, i want sessions organized by project
- **F6.8**: as a developer, i want a session timeline showing key events (file edits, tool calls, errors)

### session data sources

- process list of running `claude` CLI processes
- `~/.claude/projects/` -- project-specific session history
- `~/.claude/settings.json` -- claude code configuration

see [SESSION-MANAGEMENT.md](./SESSION-MANAGEMENT.md) for detailed design.

---

## F7: command palette

### overview
global command palette (cmd+k) for quick navigation and actions.

### commands

- navigate to any view (agents, backlog, docs, sessions)
- open any documentation file
- switch to any active session
- create new ticket
- create new session
- toggle theme (light/dark)
- open settings
- search across everything (tickets, docs, sessions)

---

## F8: global dashboard

### overview
home view showing an overview of everything: active sessions, team status, backlog progress, recent docs.

### dashboard cards

- **active sessions**: count + list with status indicators
- **agent teams**: active teams with member count and progress
- **backlog summary**: progress bar (done/total) + recent activity
- **recent docs**: last edited documentation files
- **cost tracker**: total tokens and USD cost across all sessions today
- **quick actions**: new session, new ticket, open docs
