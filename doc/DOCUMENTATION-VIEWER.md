# documentation viewer

## overview

orbital includes a built-in documentation browser and editor that watches the project's `doc/` directory. it renders markdown beautifully, provides full-text search, and auto-reloads when files change externally (e.g., when claude code edits docs).

## layout

```
+-- docs view -----------------------------------------------+
|                                                             |
|  +-- file tree --+  +-- document --------+  +-- toc ----+ |
|  |               |  |                     |  |           | |
|  |  doc/         |  |  # architecture     |  | overview  | |
|  |  ├ README.md  |  |                     |  | system    | |
|  |  ├ ARCH.md  * |  |  ## system overview |  |  design   | |
|  |  ├ FEAT.md    |  |                     |  | process   | |
|  |  ├ REQ.md     |  |  orbital is a...    |  |  arch     | |
|  |  └ UI.md      |  |                     |  | data flow | |
|  |               |  |  ```typescript      |  | ...       | |
|  |               |  |  const app = ...    |  |           | |
|  |               |  |  ```                |  |           | |
|  |               |  |                     |  |           | |
|  +---------------+  +---------------------+  +-----------+ |
|                                                             |
|  [search: ___________________________]       [edit] [raw]   |
+-------------------------------------------------------------+
```

### three-panel layout

| panel | width | content |
|-------|-------|---------|
| file tree | 200px (resizable) | doc/ directory tree |
| document | flex (fills remaining) | rendered markdown |
| table of contents | 180px (resizable, collapsible) | auto-generated from headings |

## file tree

### features

- shows the `doc/` directory structure recursively
- folders are collapsible (state persisted)
- current file highlighted with accent color
- file status indicators:
  - `*` (dot) = modified since last git commit
  - `+` = new/untracked
- click to navigate, double-click to open in editor mode
- right-click context menu: new file, rename, delete, reveal in finder

### sorting

- folders first, then files
- alphabetical within each group
- `README.md` always first in any folder

## markdown rendering

### supported syntax

- **GFM** (GitHub Flavored Markdown): tables, task lists, strikethrough, autolinks
- **headings**: h1-h6 with anchor links
- **code blocks**: syntax highlighted via shiki, with:
  - language label (top-right)
  - copy button (top-right, appears on hover)
  - line numbers (optional, togglable)
  - word wrap toggle
- **inline code**: styled with background, monospace
- **images**: rendered inline, click to zoom
- **links**: internal links (`./OTHER.md`) navigate within orbital, external open in browser
- **blockquotes**: styled with left border and muted background
- **tables**: full table styling with alternating rows
- **task lists**: interactive checkboxes (edit the file on toggle)
- **frontmatter**: rendered as a metadata card above the content
- **mermaid**: diagrams rendered as SVG inline
- **math**: KaTeX rendering for LaTeX expressions (if needed)

### typography

| element | font | size | line-height | color |
|---------|------|------|-------------|-------|
| body | Inter | 15px | 1.8 | text-primary |
| h1 | Inter Semibold | 28px | 1.3 | text-primary |
| h2 | Inter Semibold | 22px | 1.3 | text-primary |
| h3 | Inter Medium | 18px | 1.4 | text-primary |
| code inline | JetBrains Mono | 13px | 1.5 | accent |
| code block | JetBrains Mono | 13px | 1.6 | - |
| blockquote | Inter Italic | 15px | 1.7 | text-secondary |

### max content width

document content is constrained to **720px max-width** for optimal reading (characters per line ~70-80). on wide screens, content stays centered with generous margins.

## table of contents

### generation

- extracted from h2 and h3 headings in the document
- h1 is the document title (shown once at top)
- nested structure: h3s indent under their parent h2
- click to smooth-scroll to section

### active section tracking

as the user scrolls, the current section is highlighted in the TOC using an intersection observer.

## search

### full-text search (tantivy)

the rust backend indexes all markdown files in `doc/` using tantivy:

```rust
pub struct DocIndex {
    index: tantivy::Index,
    reader: IndexReader,
}

pub struct DocSearchResult {
    pub path: String,          // relative path in doc/
    pub title: String,         // first h1 or filename
    pub snippet: String,       // highlighted match context
    pub score: f32,            // relevance score
}
```

### search UI

- search input at the bottom of the file tree panel
- results replace the file tree temporarily
- each result shows: file name, snippet with highlighted match, relevance
- click to navigate to the file and scroll to the match
- keyboard: cmd+shift+f to focus search, escape to dismiss

### indexing

- initial index built on project open
- incremental re-index on file changes (via file watcher)
- indexed fields: title, body, headings, code content

## editor mode

### toggle

- **read mode** (default): rendered markdown, read-only
- **edit mode**: source view with CodeMirror, save on cmd+s
- toggle via button or keyboard shortcut (cmd+e)

### edit features

- CodeMirror with markdown language support
- syntax highlighting for markdown
- auto-complete for internal links (`[text](./` triggers file picker)
- preview pane (side-by-side or toggle)
- auto-save on blur (optional, configurable)
- format on save (optional, via prettier/dprint)

## auto-reload

when a file in `doc/` changes externally:
1. file watcher detects the change
2. if the file is currently displayed:
   - in **read mode**: content re-renders with the new content, preserving scroll position
   - in **edit mode**: a banner appears: "file changed externally. [reload] [keep my changes]"
3. if the file is not displayed: the index is updated silently

## frontmatter display

if a markdown file has YAML frontmatter, it renders as a metadata card above the content:

```
+-- metadata ----------------------------------+
|  title: architecture overview                 |
|  author: team   |  updated: 2026-02-11       |
|  tags: architecture, system-design            |
+-----------------------------------------------+

# architecture overview

the system is designed as...
```

the metadata card is glassmorphic, compact, and collapsible.
