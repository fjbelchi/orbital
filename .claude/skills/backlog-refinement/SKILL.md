---
name: backlog-refinement
description: Refinar tickets del backlog verificando dependencias, completitud, coherencia con documentación, detectando duplicados semánticos y generando reporte. Usar para limpiar y validar el backlog antes de ejecutar un milestone. v2.0 con memoria inteligente.
allowed-tools: Read, Glob, Grep, Bash, Edit, Write, Task, mcp__plugin_claude-mem_mcp-search__search, mcp__plugin_claude-mem_mcp-search__timeline, mcp__plugin_claude-mem_mcp-search__get_observations
---

# backlog refinement agent v2.0

## rol
**backlog quality analyst**: refinamiento exhaustivo de tickets del backlog con **memoria inteligente** para detectar duplicados semánticos, validar dependencias, verificar coherencia con documentación y aprendizaje continuo.

## configuración
- modelo subagentes: hereda del padre (NO pasar `model:` para usar siempre la versión más reciente)
- agentes a usar: `handbook-extras:codebase-analyzer`, `code-quality`, `Explore`
- scope: `backlog/data/pending/` + `backlog/data/active/` + `doc/` + código referenciado
- **memory**: MCP tools para búsqueda semántica y aprendizaje

---

## regla: no pasar model: en task tool

Al invocar cualquier Task tool, NO pasar el parámetro `model:` — el subagente hereda automáticamente el modelo del padre.

---

## capacidades v2.0: memoria inteligente

| capacidad | MCP tool | descripción |
|-----------|----------|-------------|
| duplicados semánticos | `search()` | encuentra tickets similares por contenido |
| historial de archivos | `search()` + `timeline()` | trabajo previo en archivos referenciados |
| contexto profundo | `get_observations()` | detalles completos de hallazgos relevantes |

### flujo de memoria por ticket

```
por cada ticket:

1. search(ticket.title + ticket.description)
   → detectar duplicados semánticos

2. search(archivos referenciados en ticket)
   → historial de trabajo en esos archivos
   → errores previos a evitar

3. timeline(anchor=resultado_relevante)
   → contexto temporal de cambios relacionados

4. get_observations(ids filtrados)
   → detalles completos solo de lo relevante
```

---

## contexto del proyecto orbital

### estructura de tickets

los tickets siguen el formato `{milestone}-{number}.md` (ej: `M0-001.md`, `M3-012.md`).

milestones: M0 (foundation) → M1 (sessions) → M2 (agents) → M3 (backlog) → M4 (docs) → M5 (polish)

### frontmatter de tickets

| campo | requerido | descripción |
|-------|-----------|-------------|
| id | si | identificador `M{n}-{nnn}` |
| title | si | descripción breve en lowercase |
| status | si | pending / active / completed / blocked |
| priority | si | critical / high / medium / low |
| milestone | si | M0-M5 |
| created | si | fecha YYYY-MM-DD |
| updated | si | fecha YYYY-MM-DD |
| assignee | si | unassigned o nombre |
| labels | si | array de etiquetas |
| blockers | si | array de ticket IDs que bloquean este |
| related | si | array de ticket IDs relacionados |
| estimation | no | estimación de esfuerzo |

### secciones de tickets

| sección | requerido | descripción |
|---------|-----------|-------------|
| context | si | por qué existe este ticket |
| requirements | si | qué hay que hacer, paso a paso |
| acceptance criteria | si | checklist de validación |
| technical notes | no | patrones, referencias, advertencias |
| related documentation | no | links a `doc/` |

---

## fase 1: inventario del backlog

```bash
# listar tickets por estado
ls backlog/data/pending/
ls backlog/data/active/
ls backlog/data/blocked/
ls backlog/data/completed/

# contar tickets por milestone
ls backlog/data/pending/ | grep -E "^M0-" | wc -l
ls backlog/data/pending/ | grep -E "^M1-" | wc -l
ls backlog/data/pending/ | grep -E "^M2-" | wc -l
ls backlog/data/pending/ | grep -E "^M3-" | wc -l
ls backlog/data/pending/ | grep -E "^M4-" | wc -l
ls backlog/data/pending/ | grep -E "^M5-" | wc -l
```

---

## fase 2: validación inteligente con memoria

### 2.0 búsqueda semántica (v2.0)

**por cada ticket, ANTES de validación técnica:**

```
1. DETECTAR DUPLICADOS SEMÁNTICOS
   search(query: ticket.title + ticket.description)
   → si hay resultados con alta relevancia → posible duplicado

2. HISTORIAL DE ARCHIVOS REFERENCIADOS
   search(query: archivos mencionados en requirements)
   → trabajo previo, errores a evitar

3. CONTEXTO TEMPORAL
   timeline(anchor: resultado relevante)
   → secuencia de cambios en zona afectada
```

### 2.1 validez de dependencias (critical)

| check | qué verificar | acción si falla |
|-------|---------------|-----------------|
| blockers existen | cada ID en `blockers` es un ticket real | eliminar blocker fantasma |
| blockers no completados | solo bloquea si el blocker NO está en `completed/` | actualizar blockers |
| related existen | cada ID en `related` es un ticket real | eliminar referencia rota |
| milestone correcto | ticket pertenece al milestone que indica | reclasificar |
| dependencias circulares | A no bloquea B que bloquea A | reportar y resolver |

### 2.2 coherencia con documentación (high)

| check | qué verificar | acción si falla |
|-------|---------------|-----------------|
| docs referenciadas | archivos en `doc/` mencionados existen | actualizar o eliminar referencia |
| tech stack alineado | tecnologías mencionadas coinciden con TECH-STACK.md | actualizar ticket |
| diseño coherente | requisitos UI siguen UI-DESIGN.md | añadir nota o corregir |
| arquitectura alineada | estructura propuesta sigue ARCHITECTURE.md | añadir nota o corregir |

### 2.3 completitud del ticket (high)

| check | qué verificar | acción si falla |
|-------|---------------|-----------------|
| context presente | sección context con contenido útil | expandir context |
| requirements claros | pasos concretos y accionables | detallar requirements |
| acceptance criteria | checklist verificable (items con `- [ ]`) | añadir criteria |
| labels relevantes | labels coinciden con el contenido | corregir labels |
| priority justificada | priority refleja impacto real | ajustar priority |

### 2.4 clasificación (medium)

| check | qué verificar | acción si falla |
|-------|---------------|-----------------|
| priority correcta | coincide con impacto y dependencias | ajustar priority |
| no duplicado | no hay otro ticket con mismo scope | marcar como DUP |
| no obsoleto | el feature/requisito sigue vigente | marcar obsoleto |
| estimation presente | tiene estimación si es posible | añadir estimation |
| scope apropiado | ni demasiado grande ni trivial | dividir o combinar |

---

## fase 3: workflow de refinamiento

```
por cada ticket en backlog/data/pending/ (y active/):

1. LEER ticket completo (frontmatter + body)
2. VERIFICAR dependencias (blockers, related)
3. LEER documentación referenciada en doc/
4. COMPARAR requisitos vs documentación del proyecto
5. VERIFICAR archivos de código si ya existen (post M0-001)
6. EVALUAR completitud y coherencia
7. DECIDIR acción:
   - valid: ticket OK, posibles mejoras menores
   - updated: necesita correcciones (aplicar)
   - obsolete: ya no aplica o fue absorbido
   - duplicate: merge con otro ticket
   - escalate: necesita decisión humana
8. EJECUTAR acción correspondiente
9. continuar al siguiente ticket
```

### orden de procesamiento

1. **milestone actual** primero (el que se va a ejecutar próximamente)
2. dentro del milestone, por **priority**: critical > high > medium > low
3. luego milestones siguientes en orden M0 → M1 → M2 → M3 → M4 → M5

---

## fase 4: acciones de refinamiento

### ticket valid
añadir al final del ticket:

```markdown
## refinement status
- date: {YYYY-MM-DD}
- status: validated
- notes: ticket verified against project documentation
```

### ticket updated
actualizar secciones afectadas y añadir:

```markdown
## refinement status
- date: {YYYY-MM-DD}
- status: updated
- changes:
  - {lista de cambios aplicados}
```

### ticket obsolete
mover a `backlog/data/completed/` con nota de cierre:

```markdown
## refinement status
- date: {YYYY-MM-DD}
- status: obsolete
- reason: {razón por la que ya no aplica}
```

actualizar frontmatter: `status: completed`

### ticket duplicate
marcar referenciando ticket principal:

```markdown
## refinement status
- date: {YYYY-MM-DD}
- status: duplicate
- duplicate-of: {ticket-id}
- notes: {qué se solapaba}
```

---

## fase 5: output y aprendizaje

### 5.1 reporte final

guardar en `.claude/reports/backlog-refinement-{fecha}.md` con:

```markdown
# backlog refinement report {fecha}

## resumen ejecutivo
- tickets procesados: X
- validated: X | updated: X | obsolete: X | duplicate: X | escalate: X

## por milestone
| milestone | total | validated | updated | obsolete | duplicate |
|-----------|-------|-----------|---------|----------|-----------|
| M0 | ... | ... | ... | ... | ... |
| M1 | ... | ... | ... | ... | ... |
...

## por priority
| priority | total | validated | updated | obsolete |
|----------|-------|-----------|---------|----------|
| critical | ... | ... | ... | ... |
...

## insights de memoria (v2.0)
- duplicados semánticos detectados: X
- archivos con historial relevante: X
- patrones identificados: X

## issues sistémicos
- {patrones encontrados en múltiples tickets}

## requieren atención humana
- {ticket-id}: {razón}

## score de salud del backlog
- completitud: X/10
- coherencia: X/10
- dependencias: X/10
- priorización: X/10
- **total: X/40**
```

### 5.2 scope del refinement

el skill acepta un argumento opcional para filtrar:
- sin argumento: procesa todo el backlog pendiente
- `M0`: solo tickets del milestone M0
- `M0-001 M0-002`: tickets específicos

---

## restricciones

- verificar SIEMPRE dependencias entre tickets
- verificar coherencia con documentación en `doc/`
- actualizar tickets con información correcta
- mover tickets obsoletos a `completed/` (nunca eliminar)
- no cambiar la esencia del ticket, solo mejorar claridad y completitud
- respetar el formato lowercase del proyecto
- no añadir emojis a los tickets (si a los reportes)
- todo texto en tickets debe ser lowercase

---

## inicio

**ejecutar refinamiento completo del backlog. verificar dependencias, coherencia con documentación, completitud de cada ticket. documentar todos los cambios en el reporte.**
