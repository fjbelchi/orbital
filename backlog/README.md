# orbital backlog

## structure

```
backlog/
├── data/
│   ├── pending/       # tickets not yet started
│   ├── active/        # tickets currently being worked on
│   ├── completed/     # finished tickets
│   └── blocked/       # tickets waiting on dependencies
├── templates/         # ticket templates
└── README.md          # this file
```

## ticket prefixes

| prefix | category | milestone |
|--------|----------|-----------|
| M0-XXX | foundation (scaffold, build, core shell) | M0 |
| M1-XXX | sessions (claude code connection, I/O) | M1 |
| M2-XXX | agents (team visualization, task tracking) | M2 |
| M3-XXX | backlog (kanban board, ticket management) | M3 |
| M4-XXX | docs (documentation viewer/editor) | M4 |
| M5-XXX | polish (UX, perf, release) | M5 |

## priority levels

| priority | meaning |
|----------|---------|
| critical | blocks other work, must be done first |
| high | core functionality, needed for milestone completion |
| medium | important but not blocking |
| low | nice to have, can be deferred |

## status flow

```
pending → active → completed
            ↓
          blocked → active → completed
```

## conventions

- filenames: `{PREFIX}-{NNN}.md` (e.g., `M0-001.md`)
- all text lowercase (design choice)
- acceptance criteria as checkboxes
- always include related tickets and blockers
