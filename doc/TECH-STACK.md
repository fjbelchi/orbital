# tech stack

## core platform

| layer | technology | rationale |
|-------|-----------|-----------|
| desktop shell | **Tauri v2** | native webview, ~5MB binary, rust backend, cross-platform (mac/win/linux) |
| backend language | **Rust** | performance, safety, excellent file I/O, process management, Tauri native |
| frontend framework | **React 19** | mature ecosystem, hooks, concurrent features, massive component library |
| language | **TypeScript 5.x** | type safety, IDE support, industry standard |
| bundler | **Vite 6** | fast HMR, Tauri integration via `@tauri-apps/cli` |

## frontend dependencies

### ui framework
| package | purpose |
|---------|---------|
| **tailwind css v4** | utility-first CSS, glassmorphism utilities, dark mode |
| **shadcn/ui** | base component library (new-york style), customized for glass aesthetic |
| **radix ui** | accessible primitives (dialog, dropdown, tooltip, tabs, etc.) |
| **framer-motion** | animations (agent graph, panel transitions, micro-interactions) |
| **lucide-react** | consistent icon set |

### state management
| package | purpose |
|---------|---------|
| **zustand** | main stores (sessions, backlog, agents) with event-driven updates from rust |
| **jotai** | derived reactive atoms (filtered views, computed graphs, theme) |
| **immer** | immutable state updates within zustand stores |

### data & rendering
| package | purpose |
|---------|---------|
| **@tanstack/react-router** | file-based routing with type-safe params |
| **@tanstack/react-virtual** | virtualized lists for backlog, file trees, agent logs |
| **@tanstack/react-table** | table views for backlog tickets |
| **react-flow** | agent team graph visualization (nodes + edges) |
| **cmdk** | command palette (cmd+k) |

### editor & rendering
| package | purpose |
|---------|---------|
| **@uiw/react-codemirror** | code blocks in output and doc editor |
| **react-markdown** + **remark-gfm** | markdown rendering for docs and ticket bodies |
| **rehype-highlight** | syntax highlighting in rendered markdown |
| **shiki** | code syntax highlighting for output renderer |
| **yaml** | frontmatter parsing for backlog tickets |
| **gray-matter** | markdown frontmatter extraction |

### terminal
| package | purpose |
|---------|---------|
| **@xterm/xterm** + **@xterm/addon-fit** | embedded terminal for claude code sessions |
| _alternative_: **ghostty-web** | if available/stable, use for higher quality rendering |

## rust backend dependencies

### core
| crate | purpose |
|-------|---------|
| **tauri v2** | app framework, IPC, window management, system tray |
| **tokio** | async runtime for file watching, process management |
| **serde** + **serde_json** + **serde_yaml** | serialization for task files, team configs, ticket frontmatter |

### file system
| crate | purpose |
|-------|---------|
| **notify** | cross-platform file system watching (tasks, teams, backlog, docs) |
| **walkdir** | recursive directory traversal |
| **globset** | file pattern matching for ignore rules |

### process management
| crate | purpose |
|-------|---------|
| **portable-pty** | PTY management for claude code sessions |
| **tokio::process** | async process spawning and management |
| **nix** (unix) / **winapi** (windows) | platform-specific process signals |

### data
| crate | purpose |
|-------|---------|
| **rusqlite** | embedded SQLite for session history, caches, search index |
| **tantivy** | full-text search engine for documentation |
| **pulldown-cmark** | markdown parsing in rust (for indexing) |

### networking
| crate | purpose |
|-------|---------|
| **tokio-tungstenite** | WebSocket client for MCP bridge to claude code |
| **hyper** | HTTP client for claude code hooks server |

## build & development

| tool | purpose |
|------|---------|
| **pnpm** | package manager (fast, disk efficient) |
| **biome** | linting + formatting (replaces eslint + prettier, faster) |
| **vitest** | unit testing |
| **playwright** | e2e testing |
| **tauri-driver** + **webdriver** | desktop e2e testing |
| **cargo** | rust build system |
| **clippy** | rust linting |
| **github actions** | CI/CD pipeline |
| **changesets** | version management and changelog generation |

## design tokens & css

### glassmorphism css utilities

```css
/* base glass panel */
.glass {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 16px;
}

/* elevated glass */
.glass-elevated {
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(40px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
}
```

### fonts

| usage | font | fallback |
|-------|------|----------|
| ui text | **Inter** | SF Pro, system-ui |
| headings | **Inter** (semibold) | SF Pro, system-ui |
| code | **JetBrains Mono** | Berkeley Mono, Menlo, monospace |
| terminal | **JetBrains Mono** | Menlo, Consolas, monospace |

### color system

base palette uses oklch for perceptual uniformity:

| token | light | dark | purpose |
|-------|-------|------|---------|
| bg-app | oklch(0.98 0 0) | oklch(0.12 0 0) | app background |
| bg-glass | rgba(255,255,255,0.08) | rgba(255,255,255,0.06) | glass panel fill |
| accent | oklch(0.72 0.19 160) | oklch(0.72 0.19 160) | primary accent (emerald) |
| text-primary | oklch(0.15 0 0) | oklch(0.93 0 0) | main text |
| text-secondary | oklch(0.45 0 0) | oklch(0.65 0 0) | secondary text |
| status-active | oklch(0.72 0.19 160) | oklch(0.72 0.19 160) | active/running (green) |
| status-pending | oklch(0.75 0.15 80) | oklch(0.75 0.15 80) | pending (amber) |
| status-error | oklch(0.65 0.25 25) | oklch(0.65 0.25 25) | error/blocked (red) |
| status-done | oklch(0.55 0 0) | oklch(0.55 0 0) | completed (muted) |

## key architectural decisions

### ADR-001: tauri v2 over electron

**decision**: use Tauri v2 instead of Electron

**context**: spacecake uses Electron which works well but produces 200MB+ binaries and consumes significant memory. orbital is a companion app that runs alongside other heavy tools.

**rationale**:
- binary size: ~5MB (Tauri) vs ~200MB (Electron)
- memory: uses OS native webview (no bundled Chromium)
- rust backend: better for file watching, process management, search indexing
- v2 is stable with mobile support (future iOS/Android possibility)
- same React frontend code, different shell

**trade-offs**:
- smaller ecosystem than Electron
- webview differences across platforms (WebKit on mac, WebView2 on windows)
- no node.js in backend (need to rewrite spacecake patterns in rust)

### ADR-002: zustand + jotai over pure jotai

**decision**: use zustand for stores, jotai for derived atoms

**context**: spacecake uses pure jotai. orbital has more event-driven state from rust backend.

**rationale**:
- zustand is better for imperative updates from tauri events (`listen("tasks:changed", ...)`)
- jotai is better for derived/computed state in components
- separation of concerns: stores handle data, atoms handle presentation

### ADR-003: file-based backlog over database

**decision**: backlog tickets are markdown files, not database records

**context**: mi-auditor pattern uses markdown files in directories by status.

**rationale**:
- claude code can read/write them natively (no special API needed)
- version controlled with git
- human readable and editable outside orbital
- SQLite cache provides fast queries, files remain source of truth
- agents can create/move tickets by writing files
