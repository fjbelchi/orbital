# ui design system

## design principles

1. **glass is structure**: translucency creates visual hierarchy, not decoration
2. **typography is the interface**: beautiful reading and writing is the core experience
3. **motion is information**: every animation communicates state change
4. **depth is spatial**: shadows and blur create a 3D mental model of the workspace
5. **restraint is elegance**: use color sparingly, let content breathe

## glassmorphism system

### panel levels

the UI uses 4 depth levels, each with increasing opacity and blur:

| level | name | background | blur | border | shadow | usage |
|-------|------|-----------|------|--------|--------|-------|
| L0 | app bg | solid color | none | none | none | app background |
| L1 | surface | rgba(255,255,255,0.04) | 12px | 1px rgba(255,255,255,0.06) | none | sidebar, status bar |
| L2 | panel | rgba(255,255,255,0.08) | 20px | 1px rgba(255,255,255,0.10) | 0 4px 16px rgba(0,0,0,0.08) | main content panels |
| L3 | elevated | rgba(255,255,255,0.14) | 40px | 1px rgba(255,255,255,0.16) | 0 8px 32px rgba(0,0,0,0.12) | dialogs, popovers, cards |

### light mode adjustments

in light mode, glass panels use darker overlays:

| level | background (light) | border (light) |
|-------|-------------------|----------------|
| L1 | rgba(255,255,255,0.60) | 1px rgba(0,0,0,0.06) |
| L2 | rgba(255,255,255,0.75) | 1px rgba(0,0,0,0.08) |
| L3 | rgba(255,255,255,0.85) | 1px rgba(0,0,0,0.10) |

### corner radius

| element | radius |
|---------|--------|
| app window | 12px (macOS native) |
| panels | 16px |
| cards | 12px |
| buttons | 8px |
| inputs | 8px |
| badges | 6px |
| small pills | 999px (full round) |

## color system

### semantic palette (oklch)

```css
:root {
  /* backgrounds */
  --bg-app: oklch(0.12 0.005 260);        /* near-black with blue tint */
  --bg-surface: oklch(0.16 0.005 260);
  --bg-hover: oklch(0.20 0.005 260);

  /* text */
  --text-primary: oklch(0.93 0 0);         /* off-white */
  --text-secondary: oklch(0.65 0 0);       /* muted */
  --text-tertiary: oklch(0.45 0 0);        /* very muted */

  /* accent */
  --accent: oklch(0.72 0.19 160);          /* emerald green */
  --accent-hover: oklch(0.78 0.19 160);
  --accent-muted: oklch(0.72 0.19 160 / 0.15);

  /* status */
  --status-active: oklch(0.72 0.19 160);   /* green */
  --status-pending: oklch(0.78 0.15 80);   /* amber */
  --status-blocked: oklch(0.65 0.25 25);   /* red */
  --status-done: oklch(0.55 0 0);          /* gray */
  --status-idle: oklch(0.60 0.12 250);     /* blue */

  /* priority */
  --priority-critical: oklch(0.65 0.25 25);  /* red */
  --priority-high: oklch(0.75 0.18 55);      /* orange */
  --priority-medium: oklch(0.72 0.15 250);   /* blue */
  --priority-low: oklch(0.55 0 0);           /* gray */
}

/* light mode overrides */
:root.light {
  --bg-app: oklch(0.97 0.002 260);
  --bg-surface: oklch(0.95 0.002 260);
  --bg-hover: oklch(0.92 0.002 260);
  --text-primary: oklch(0.15 0 0);
  --text-secondary: oklch(0.45 0 0);
  --text-tertiary: oklch(0.65 0 0);
}
```

### color usage rules

1. **accent color (emerald)** is used only for:
   - primary actions (buttons, links)
   - active/selected states
   - positive status indicators
   - interactive focus rings

2. **status colors** are used only in badges and indicators, never for large surfaces

3. **text colors** follow the hierarchy: primary → secondary → tertiary

4. **avoid pure black or pure white** -- always use slight tints for warmth

## typography

### font stack

```css
--font-sans: 'Inter', 'SF Pro Display', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Berkeley Mono', 'SF Mono', Menlo, monospace;
```

### type scale

| token | size | weight | line-height | usage |
|-------|------|--------|-------------|-------|
| display | 28px | 600 | 1.2 | page titles |
| heading-1 | 22px | 600 | 1.3 | section titles |
| heading-2 | 18px | 500 | 1.35 | subsection titles |
| heading-3 | 15px | 500 | 1.4 | card titles |
| body | 14px | 400 | 1.6 | main text |
| body-large | 15px | 400 | 1.7 | document reading |
| caption | 12px | 400 | 1.4 | metadata, timestamps |
| code | 13px | 400 | 1.5 | code blocks, terminal |
| badge | 11px | 500 | 1.0 | status badges, labels |
| ui | 13px | 400 | 1.0 | buttons, nav items |

### text rendering

```css
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  font-feature-settings: 'cv11', 'ss01'; /* Inter alternates */
}

code {
  font-feature-settings: 'liga', 'calt'; /* JetBrains Mono ligatures */
}
```

## component library

### glass panel

the foundational container component:

```tsx
<GlassPanel level={2} rounded="lg" padding="md">
  {children}
</GlassPanel>
```

props:
- `level`: 1 | 2 | 3 (glass depth)
- `rounded`: "sm" | "md" | "lg" | "full"
- `padding`: "none" | "sm" | "md" | "lg"
- `border`: boolean (show border)
- `interactive`: boolean (adds hover effect)

### status badge

```tsx
<StatusBadge status="active" />
<StatusBadge status="idle" pulse />
<StatusBadge status="error" />
```

visual: small dot (6px) + label, with optional pulse animation.

### priority badge

```tsx
<PriorityBadge priority="critical" />
<PriorityBadge priority="high" />
```

visual: colored pill with text.

### agent node (for react-flow)

```tsx
<AgentNode
  name="implementer"
  role="general-purpose"
  status="active"
  task={{ id: "AUTH-002", subject: "implement jwt" }}
/>
```

visual: glassmorphic card with status dot, name, task info.

### ticket card

```tsx
<TicketCard
  id="FEAT-001"
  title="implement user auth"
  priority="high"
  milestone="M1-MVP"
  labels={["auth", "backend"]}
  assignee="auth-team"
  progress={{ checked: 2, total: 5 }}
/>
```

visual: glass card with metadata badges and progress bar.

### output block

```tsx
<OutputBlock type="code" language="typescript" content="..." />
<OutputBlock type="text" content="..." />
<OutputBlock type="tool_call" tool="bash" input={{command: "npm test"}} />
```

visual: type-specific rendering with distinct styling.

## layout system

### app layout

```
+------------------------------------------------------+
| title bar (40px, draggable)              [_ ■ x]     |
+------+-----------------------------------------------+
|      |                                                |
| side | main content area                              |
| bar  | (routed views)                                 |
| 56px |                                                |
|      |                                                |
|      |                                                |
+------+-----------------------------------------------+
| status bar (32px)                                     |
+------------------------------------------------------+
```

### sidebar (collapsed by default)

icon-only sidebar (56px wide) with tooltips:

| icon | view | shortcut |
|------|------|----------|
| grid | dashboard | cmd+1 |
| users | agents | cmd+2 |
| kanban | backlog | cmd+3 |
| book | docs | cmd+4 |
| terminal | sessions | cmd+5 |
| settings | settings | cmd+, |

expand sidebar (200px) with cmd+b or hover intent (300ms delay).

### status bar

```
[session: v2-auth] [model: opus 4] [tokens: 45.2k] [cost: $0.32] [agents: 3/4 active]
```

compact metadata bar, glassmorphic (L1), monospace text.

## animation system

### timing functions

| name | curve | duration | usage |
|------|-------|----------|-------|
| ease-out | cubic-bezier(0, 0, 0.2, 1) | 200ms | opening, appearing |
| ease-in | cubic-bezier(0.4, 0, 1, 1) | 150ms | closing, disappearing |
| ease-in-out | cubic-bezier(0.4, 0, 0.2, 1) | 250ms | moving, resizing |
| spring | spring(1, 80, 10) | variable | interactive elements |

### transitions

| trigger | animation | duration |
|---------|-----------|----------|
| panel open | fade in + scale from 0.95 | 200ms |
| panel close | fade out + scale to 0.95 | 150ms |
| view switch | cross-fade | 200ms |
| card hover | translateY(-2px) + shadow increase | 150ms |
| status change | color transition | 300ms |
| agent spawn | scale up from 0 + fade in | 400ms (spring) |
| agent shutdown | scale down to 0 + fade out | 300ms |
| message flow | animated dash along edge | 1000ms (loop) |
| error | shake (2px, 3 cycles) + border red pulse | 400ms |
| loading | pulse opacity 0.5 → 1.0 | 1500ms (loop) |

### reduced motion

when `prefers-reduced-motion: reduce`:
- all animations become instant (0ms duration)
- pulse animations disabled
- message flow edges become static dashes
- only opacity transitions retained (100ms)
