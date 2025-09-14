Welcome to the drilldraw wiki!


# Core MVP (v0.1) — Drill-Down Diagram Prototyper

## Scope

### 1) Canvas & View
- Infinite pan/zoom
- Zoom-to-fit and 100%
- Snap-to-grid (8px)
- _Optional:_ selection marquee

### 2) Nodes (Rectangles)
- Create / delete / duplicate
- Drag to move (with snapping)
- Inline rename (double-click)
- “Has children” badge when a node contains a sub-diagram

### 3) Edges (Arrows)
- Create by dragging from a node handle to a target node
- Arrowheads; orthogonal or curved paths
- Auto-update path when nodes move
- Delete via selection or context menu

### 4) Drill-Down (Key Differentiator)
- Double-click node → enter its **child diagram**
- Breadcrumb navigation (`Root › …`) with back/forward history
- Create/delete a child space from the node menu
- **Validation:** disallow cross-space edges

### 5) Persistence
- **Autosave** to `localStorage` (throttled)
- **Load** last diagram on app start
- **Export/Import JSON** (versioned schema)

### 6) Basic UI
- **Mode toggle (simple toolbar):** switch between **Nodes** and **Edges** modes
  - Visible toggle with two states: **Nodes** | **Edges**
  - Cursor / toolbar highlight reflects active mode
  - Hotkeys: `N` → Nodes mode, `E` → Edges mode
- **Top toolbar:** Undo/Redo, Fit/100%, Export/Import JSON
- **Left palette:** Select, Rectangle, Arrow, Hand
- **Right sidebar:** Basic properties (node/edge label)

### 7) Editing QoL
- Undo/redo (command stack)
- Keyboard shortcuts: `Del`, `Cmd/Ctrl+Z/Y`, `R` to add rectangle, `N`/`E` to toggle modes

### 8) Export (Light)
- **PNG export** of current view (_optional but recommended for v0.1_)

---

## Acceptance / Demo Script

1. Toggle the **Mode** toolbar to **Nodes** (`N`), create 4 nodes; rename inline.  
2. Switch **Mode** to **Edges** (`E`); connect nodes with arrows.  
3. Drag nodes—edges follow; grid snapping visible.  
4. Double-click a node to enter its child diagram; breadcrumb updates.  
5. Add 2–3 nodes/edges in the child; navigate back; parent shows “has children” badge.  
6. Refresh the page → diagram auto-restores (localStorage).  
7. Export JSON → refresh → Import JSON → full state restored.  
8. Undo/redo several edits; verify keyboard shortcuts and mode toggle.

---

## Definition of Done (Quality Gates)

### Tests
- **Unit:** transform math, snap logic, command stack, parent/child integrity  
- **Widget/Golden:** nodes/edges paint, badge icon, breadcrumb render, drill-down animation keyframes, **mode toggle visual state**  
- **Integration:** create → (Nodes mode) → connect (Edges mode) → drill-down → export → import happy path

### Performance
- Scene with **~200 nodes + 250 edges** averages **≥ ~45 fps** on a mid-range laptop

### Accessibility
- Keyboard focus for nodes, breadcrumb, and **mode toggle**
- Basic semantics on interactive controls (toggle has ARIA role/state)

### Security / Web Hygiene
- Runs under a reasonable **CSP** (no `eval`)

### Docs
- **README:** quickstart, screenshot/GIF, MVP demo checklist
- **TRACEABILITY:** map MVP requirements → tests (include **mode toggle** coverage)

---

## Out of Scope for MVP (v0.1)

- **Mermaid** import/export (next milestone)
- Advanced styling (fonts, themes, icons), grouping, alignment guides
- Presentation mode, templates, full multi-select drag (unless trivial)
- Multi-user collaboration, cloud sync, version history
- **SVG export** (PNG is enough for v0.1)

---

## Minimal Data Model

```text
DiagramSpace {
  id: string
  nodes: Node[]
  edges: Edge[]
}

Node {
  id: string
  label: string
  x: double
  y: double
  childSpaceId?: string   // presence => show “has children” badge
}

Edge {
  id: string
  fromNodeId: string
  toNodeId: string
  kind: "orthogonal" | "bezier"
}
