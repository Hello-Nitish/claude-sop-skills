# Graphviz Attributes Quick Reference

A cheat-sheet of essential attributes for modern Graphviz styling.

---

## 1. Node Attributes

| Attribute | Values | Description |
| :--- | :--- | :--- |
| `shape` | `box`, `circle`, `ellipse`, `diamond`, `cylinder`, `box3d`, `note`, `none` | Geometry of the node. Use `none` for HTML tables. |
| `style` | `filled`, `rounded`, `dashed`, `dotted`, `bold`, `invis` | Visual treatment. Comma-separated (e.g. `"filled,rounded"`). |
| `fillcolor` | Hex (`"#f8fafc"`) or color name | Interior fill color (requires `style=filled`). |
| `color` | Hex (`"#cbd5e1"`) or color name | Border color. |
| `penwidth` | Float (e.g. `1.5`, `2.0`) | Border stroke thickness. |
| `fontname` | String (`"Inter, Helvetica, Arial"`) | Font family. |
| `fontsize` | Float (e.g. `11`, `12`) | Text size in points. |
| `fontcolor` | Hex (`"#0f172a"`) | Label text color. |
| `margin` | `"x,y"` (e.g. `"0.2,0.1"`) | Internal padding in inches. |
| `width` / `height` | Float (inches) | Minimum dimensions. |
| `fixedsize` | `true` / `false` | If true, forces node to exact width/height. |

---

## 2. Edge Attributes

| Attribute | Values | Description |
| :--- | :--- | :--- |
| `label` | String (`" label "`) | Text along the edge path. Pad with spaces for breathing room. |
| `color` | Hex (`"#64748b"`) | Stroke color of the arrow path. |
| `penwidth` | Float (e.g. `1.2`, `1.5`) | Stroke thickness. |
| `arrowhead` | `vee`, `normal`, `dot`, `diamond`, `none`, `empty` | Style of target arrow. `vee` gives modern sleek look. |
| `arrowtail` | Same as arrowhead | Style of source arrow (for bidirectional). |
| `arrowsize` | Float (e.g. `0.7`, `0.8`) | Scale factor for arrowheads. |
| `dir` | `forward`, `back`, `both`, `none` | Direction of arrows. |
| `style` | `solid`, `dashed`, `dotted`, `bold`, `invis` | Stroke pattern. Use `invis` to guide layout without lines. |
| `constraint` | `true` / `false` | If false, edge does not impact ranking/hierarchy. |
| `minlen` | Integer (default `1`) | Minimum rank distance the edge spans. |
| `lhead` / `ltail` | String (cluster name) | Connects edge to a cluster boundary (requires `compound=true`). |

---

## 3. Graph & Cluster Attributes

| Attribute | Values | Description |
| :--- | :--- | :--- |
| `rankdir` | `TB`, `LR`, `BT`, `RL` | Direction of flow in `dot`. |
| `splines` | `spline`, `ortho`, `polyline`, `curved`, `line`, `false` | Edge routing style (`ortho` for 90-degree angles). |
| `nodesep` | Float (default `0.25`) | Separation between adjacent nodes on same rank. |
| `ranksep` | Float (default `0.5`) | Separation between ranks. |
| `bgcolor` | Hex (`"#ffffff"`) or `"transparent"` | Canvas background color. |
| `compound` | `true` / `false` | Enables cross-cluster edge clipping. |
| `concentrate` | `true` / `false` | Merges multi-edges into shared trunks. |
| `label` | String / HTML | Title of graph or cluster. |
| `labelloc` | `t` (top), `b` (bottom) | Position of cluster/graph label. |
| `labeljust` | `l` (left), `c` (center), `r` (right) | Alignment of label. |
