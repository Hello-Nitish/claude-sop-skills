# Graphviz Layout Engines Reference

Graphviz packages several distinct layout algorithms, each suited to different graph structures and aesthetic goals.

---

## 1. `dot` — Hierarchical / Directed Graphs

The classic Sugiyama-style algorithm for directed acyclic graphs (DAGs). It minimizes edge crossings and routes edges strictly from top to bottom or left to right.

- **Primary Attributes**:
  - `rankdir`: `"TB"` (top-to-bottom), `"LR"` (left-to-right), `"BT"` (bottom-to-top), `"RL"` (right-to-left)
  - `nodesep`: Minimum horizontal distance between adjacent nodes on the same rank (default: `0.25`, recommended: `0.5`–`0.8`)
  - `ranksep`: Minimum vertical distance between ranks (default: `0.5`, recommended: `0.7`–`1.0`)
  - `ordering`: `"out"` preserves left-to-right edge order from a source node
  - `compound`: `true` enables edges connecting directly to cluster boundaries via `lhead` and `ltail`

---

## 2. `neato` — Spring-Model Undirected Graphs

Uses the Kamada-Kawai algorithm (force-directed layout) which models graph edges as physical springs. It attempts to place nodes so that geometric distances mirror graph-theoretic distances.

- **Best for**: Small to medium undirected networks ($\le 100$ nodes), social networks, peer-to-peer topologies.
- **Key Attributes**:
  - `len`: Preferred edge length (default: `1.0`)
  - `model`: `"shortpath"` (default) or `"circuit"`
  - `mode`: `"major"` (stress majorization) or `"KK"` (Kamada-Kawai)
  - `maxiter`: Maximum iterations for convergence

---

## 3. `fdp` — Force-Directed with Subgraphs

Uses the Fruchterman-Reingold algorithm. Unlike `neato`, `fdp` supports clustered subgraphs (`cluster_*`) and handles larger graphs more gracefully.

- **Best for**: Clustered entity models, subsystem interaction maps where strict hierarchy does not exist.
- **Key Attributes**:
  - `K`: Optimal spring constant / distance parameter
  - `clustering`: Respects nested subgraphs

---

## 4. `sfdp` — Multiscale Large-Graph Layout

A multiscale, multilevel force-directed placement algorithm specifically engineered for large graphs (hundreds to tens of thousands of nodes).

- **Best for**: Big data networks, large dependency trees, citation graphs.
- **Key Attributes**:
  - `overlap`: `"false"`, `"prism"`, `"voronoi"` removes overlapping nodes
  - `repulsiveforce`: Controls repulsive force between nodes
  - `smoothing`: `"triangle"`, `"avg"`

---

## 5. `circo` — Circular Layout

Places nodes on one or more concentric rings or circles. It identifies biconnected components and lays each out on a circle.

- **Best for**: Cyclic workflows, ring architectures (Token Ring, Paxos ring, Raft consensus cycles), feedback loops.
- **Key Attributes**:
  - `mindist`: Minimum distance between nodes on the circle

---

## 6. `twopi` — Radial Layout

Lays out nodes in concentric circles around a central root node. Nodes at graph distance $k$ from the root are placed on circle $k$.

- **Best for**: Single-source hierarchical expansion, star topologies, organization charts centered on an entity.
- **Key Attributes**:
  - `root`: The ID of the central root node
  - `ranksep`: Radial separation between concentric circles

---

## 7. `patchwork` — Squarified Treemaps

Generates squarified treemaps where 2D rectangular areas correspond to numeric weights.

- **Best for**: Visualizing disk space, memory allocation, code module sizes.
- **Key Attributes**:
  - `area`: Size weight of each node
