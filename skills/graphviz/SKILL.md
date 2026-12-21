---
name: graphviz
description: 'Graphviz DOT diagram skill: design, generate, style, and render architectures, workflows, state machines, ERDs, decision trees, network topologies, and call graphs across layout engines (dot, neato, fdp, sfdp, circo, twopi) with SVG/PNG output. Triggers: graphviz, dot diagram, render dot, visualize graph, ERD graphviz.'
argument-hint: "[dot|neato|fdp|sfdp|circo|twopi|patchwork] [preset]"
---

# 📐 Graphviz — High-Speed Technical Visualization

Declarative DOT architecture, state machine, ERD, and dependency graph generator with instant visual themes and layout engine auto-triage.

---

## ⚡ Step 1: Instant Theme Presets & Auto-Triage

### Visual Presets (Apply Directly in `graph` / `node` / `edge`)
| Preset | Best For | Canvas (`bgcolor`) | Node (`style="filled,rounded"`) | Edge |
| :--- | :--- | :--- | :--- | :--- |
| **`Slate`** *(Default)* | Docs, RFCs, READMEs | `transparent` / `#ffffff` | Fill `#f8fafc`, Border `#cbd5e1`, Text `#0f172a` | `#64748b`, `arrowhead=vee` |
| **`Dark Slate`** | Dark apps, terminal docs | `#0f172a` | Fill `#1e293b`, Border `#334155`, Text `#f8fafc` | `#94a3b8`, `arrowhead=vee` |
| **`Blueprint`** | Cloud / infra topologies | `#0b192c` | Fill `#1e3e62`, Border `#008dff`, Text `#e0f2fe` | `#38bdf8`, `arrowhead=vee` |
| **`Minimalist`** | Papers, print, B&W specs | `#ffffff` | Fill `#ffffff`, Border `#000000`, Text `#000000` | `#000000`, `arrowhead=vee` |

*Semantic Node Accents (Slate)*: Services `#eff6ff`/`#3b82f6` · DB `#ecfdf5`/`#10b981` · Auth `#f5f3ff`/`#8b5cf6` · Queues `#fffbeb`/`#f59e0b` · Alerts `#fff1f2`/`#f43f5e`.

### Layout Engine Auto-Triage ([`references/engines.md`](references/engines.md))
| Topology / Use Case | Engine | Topology / Use Case | Engine |
| :--- | :--- | :--- | :--- |
| DAGs, workflows, call graphs, hierarchies | **`dot`** *(Default)* | Circular rings, cyclic audits | **`circo`** |
| Undirected spring graphs ($\le 100$ nodes) | **`neato`** | Radial star / root-and-spoke trees | **`twopi`** |
| Clustered networks / grouped services | **`fdp`** | Large graphs ($100	ext{–}10,000+$ nodes) | **`sfdp`** |
| Proportional nested treemaps | **`patchwork`** | — | — |

---

## 🎨 Step 2: Clean Styling Floor & Patterns

Always set `fontname="Inter, Arial, sans-serif"`, `splines="polyline"` (or `"ortho"`), `nodesep=0.6`, `ranksep=0.8`, `pad=0.3`, and `compound=true` for cluster edges.
- Load [`references/templates.md`](references/templates.md) for copy-ready Microservices, FSM, `cluster_*` subgraphs, HTML-table cards (`<TABLE ...>`), `rank=same`, and edge ports (`:n/:e/:s/:w`).
- Load [`references/attributes.md`](references/attributes.md) only when tuning specialized Graphviz attributes.

---

## ⚙️ Step 3: Render & Deliver

```powershell
# Vector SVG (recommended) + 300-DPI PNG
dot -Tsvg input.dot -o output.svg && dot -Tpng -Gdpi=300 input.dot -o output.png
```
Or via Python (`graphviz.Digraph('System', format='svg').render('diagram', cleanup=True)`). Save `.dot` + `.svg` into the project or artifact directory and embed with a real `file:///` link (for inline artifact embedding, copy output into `<Artifact Directory>`).
