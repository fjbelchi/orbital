# requirements

## functional requirements

### RF-AGENT: agent visualization

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-AGENT-01 | display active agent teams read from `~/.claude/teams/` | critical | F1 |
| RF-AGENT-02 | render team graph with lead -> member relationships | critical | F1 |
| RF-AGENT-03 | show real-time agent status (active, idle, completed, error) | critical | F1 |
| RF-AGENT-04 | display task assignment per agent from `~/.claude/tasks/` | high | F1 |
| RF-AGENT-05 | show inter-agent messages from inbox files | high | F1 |
| RF-AGENT-06 | animate message flow on edges in real-time | medium | F1 |
| RF-AGENT-07 | click agent node to see output stream | high | F1 |
| RF-AGENT-08 | filter teams by project/workspace | medium | F1 |
| RF-AGENT-09 | show team creation/shutdown timeline | low | F1 |

### RF-BACKLOG: backlog management

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-BACKLOG-01 | parse markdown tickets with YAML frontmatter from `backlog/data/` | critical | F2 |
| RF-BACKLOG-02 | display kanban board with columns: pending, active, blocked, completed | critical | F2 |
| RF-BACKLOG-03 | drag-and-drop tickets between columns (moves files between directories) | high | F2 |
| RF-BACKLOG-04 | ticket detail view with rendered markdown body | critical | F2 |
| RF-BACKLOG-05 | create ticket from template | high | F2 |
| RF-BACKLOG-06 | filter by priority, milestone, label, assignee | high | F2 |
| RF-BACKLOG-07 | search tickets by title and content | high | F2 |
| RF-BACKLOG-08 | show agent assignment status on ticket cards | high | F2 |
| RF-BACKLOG-09 | ticket edit: inline YAML metadata + markdown body editing | medium | F2 |
| RF-BACKLOG-10 | auto-reload on external file changes | critical | F2 |
| RF-BACKLOG-11 | display progress metrics (total, done, in-progress, blocked) | medium | F2 |
| RF-BACKLOG-12 | support custom columns/statuses via configuration | low | F2 |

### RF-DOC: documentation viewer

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-DOC-01 | render markdown files from `doc/` directory as rich HTML | critical | F3 |
| RF-DOC-02 | file tree navigation for doc/ directory | critical | F3 |
| RF-DOC-03 | full-text search across all documentation (tantivy) | high | F3 |
| RF-DOC-04 | auto-generated table of contents from headings | high | F3 |
| RF-DOC-05 | source/rendered toggle for editing | medium | F3 |
| RF-DOC-06 | syntax highlighted code blocks (shiki) | high | F3 |
| RF-DOC-07 | mermaid diagram rendering | medium | F3 |
| RF-DOC-08 | auto-reload on external file changes | critical | F3 |
| RF-DOC-09 | internal link resolution between doc files | medium | F3 |
| RF-DOC-10 | create new doc file from template | low | F3 |

### RF-OUTPUT: output renderer

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-OUTPUT-01 | render claude code output with custom typography (Inter + JetBrains Mono) | critical | F4 |
| RF-OUTPUT-02 | syntax highlight code blocks in output | critical | F4 |
| RF-OUTPUT-03 | one-click copy for code blocks | high | F4 |
| RF-OUTPUT-04 | visually distinguish tool calls from prose | high | F4 |
| RF-OUTPUT-05 | collapsible thinking/reasoning blocks | high | F4 |
| RF-OUTPUT-06 | diff view for file edits | medium | F4 |
| RF-OUTPUT-07 | output timeline scrubber for navigation | medium | F4 |
| RF-OUTPUT-08 | scroll position preservation on new output | high | F4 |

### RF-PROMPT: prompt input

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-PROMPT-01 | auto-expanding textarea with markdown syntax highlighting | high | F5 |
| RF-PROMPT-02 | command history via up/down arrows | high | F5 |
| RF-PROMPT-03 | @file autocomplete from project file tree | medium | F5 |
| RF-PROMPT-04 | cmd+enter to send, shift+enter for newline | critical | F5 |
| RF-PROMPT-05 | image paste/drag support | low | F5 |
| RF-PROMPT-06 | prompt templates via `/` trigger | medium | F5 |

### RF-SESSION: session management

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-SESSION-01 | list all running claude code sessions | critical | F6 |
| RF-SESSION-02 | spawn new claude code session with env config | critical | F6 |
| RF-SESSION-03 | attach to existing claude code session | critical | F6 |
| RF-SESSION-04 | switch between sessions via keyboard (cmd+1-9 or cmd+tab) | high | F6 |
| RF-SESSION-05 | resume previous session from history | high | F6 |
| RF-SESSION-06 | display session metadata (duration, tokens, cost) | high | F6 |
| RF-SESSION-07 | graceful session termination | high | F6 |
| RF-SESSION-08 | organize sessions by project | medium | F6 |
| RF-SESSION-09 | session activity timeline | medium | F6 |
| RF-SESSION-10 | multiple simultaneous active sessions | critical | F6 |

### RF-UI: general interface

| id | requirement | priority | feature |
|----|------------|----------|---------|
| RF-UI-01 | glassmorphic panel design with blur and translucency | critical | all |
| RF-UI-02 | light and dark theme with smooth transitions | critical | all |
| RF-UI-03 | frameless window with custom title bar | high | all |
| RF-UI-04 | command palette (cmd+k) for global navigation | high | F7 |
| RF-UI-05 | responsive layout that works from 1280px to ultrawide | high | all |
| RF-UI-06 | keyboard-first navigation (vim-like optional) | medium | all |
| RF-UI-07 | persistent layout state (panel sizes, sidebar state) | medium | all |
| RF-UI-08 | all text lowercase (design choice, matches spacecake) | high | all |

## non-functional requirements

### RNF-PERF: performance

| id | requirement | target |
|----|------------|--------|
| RNF-PERF-01 | app cold start | < 2 seconds |
| RNF-PERF-02 | file watcher event to UI update | < 200ms |
| RNF-PERF-03 | backlog rendering (1000 tickets) | < 500ms |
| RNF-PERF-04 | full-text search response | < 100ms |
| RNF-PERF-05 | memory usage (idle) | < 150MB |
| RNF-PERF-06 | memory usage (5 active sessions) | < 400MB |

### RNF-COMPAT: compatibility

| id | requirement |
|----|------------|
| RNF-COMPAT-01 | macOS 12+ (monterey and newer) |
| RNF-COMPAT-02 | Windows 10+ (with WebView2) |
| RNF-COMPAT-03 | Linux (Ubuntu 22.04+, Fedora 38+) with webkit2gtk |
| RNF-COMPAT-04 | works with claude code CLI v1.x |
| RNF-COMPAT-05 | arm64 and x86_64 architectures |

### RNF-SEC: security

| id | requirement |
|----|------------|
| RNF-SEC-01 | no external network calls (local only) |
| RNF-SEC-02 | no API keys stored by orbital |
| RNF-SEC-03 | CSP headers enforced on webview |
| RNF-SEC-04 | file system access scoped to project + ~/.claude/ |
| RNF-SEC-05 | no shell command execution from webview |

### RNF-A11Y: accessibility

| id | requirement |
|----|------------|
| RNF-A11Y-01 | full keyboard navigation |
| RNF-A11Y-02 | screen reader compatible (ARIA labels) |
| RNF-A11Y-03 | color contrast ratio >= 4.5:1 (WCAG AA) |
| RNF-A11Y-04 | reduced motion preference respected |
| RNF-A11Y-05 | font size adjustable (12-20px range) |
