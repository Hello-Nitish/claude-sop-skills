# Graphviz Styling Block, Color Palettes & DOT Templates

## 0. Global Typography & Canvas Starter Block
```dot
digraph Architecture {
    graph [
        rankdir="TB",              // "TB" or "LR"
        splines="polyline",        // "ortho", "spline", "polyline"
        nodesep=0.6,
        ranksep=0.8,
        bgcolor="transparent",
        fontname="Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif",
        fontsize=12,
        fontcolor="#1e293b",
        compound=true,
        pad=0.3
    ];
    node [
        fontname="Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif",
        fontsize=11,
        fontcolor="#0f172a",
        shape="box",
        style="filled,rounded",
        fillcolor="#f8fafc",
        color="#cbd5e1",
        penwidth=1.5,
        margin="0.25,0.15"
    ];
    edge [
        fontname="Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif",
        fontsize=10,
        fontcolor="#64748b",
        color="#94a3b8",
        penwidth=1.3,
        arrowsize=0.8,
        arrowhead="vee"
    ];
}
```

### Complete Color Palettes (Fill / Border / Text Contrast)
- **Light Slate Neutral**: Fill `#f8fafc` / `#ffffff`, Border `#cbd5e1`, Text `#0f172a`
- **Blue (API / Services)**: Fill `#eff6ff`, Border `#3b82f6`, Text `#1e40af`
- **Emerald (DB / Storage)**: Fill `#ecfdf5`, Border `#10b981`, Text `#065f46`
- **Violet (Auth / Security)**: Fill `#f5f3ff`, Border `#8b5cf6`, Text `#5b21b6`
- **Amber (Queues / Cache)**: Fill `#fffbeb`, Border `#f59e0b`, Text `#92400e`
- **Rose (Alerts / External)**: Fill `#fff1f2`, Border `#f43f5e`, Text `#9f1239`
- **Dark Mode Palette**: Bg `#0f172a` / `#1a1b26`, Node `#1e293b`, Border `#334155`, Text `#f1f5f9`, Edge `#64748b`, Cluster `#161e2e`

---
## 3. Structural Patterns & Techniques

### Subgraphs & Clusters
Any subgraph whose name starts with `cluster_` is rendered with a distinct bounding box.
```dot
subgraph cluster_backend {
    label="Backend Services";
    style="rounded,filled";
    fillcolor="#f1f5f9";
    color="#e2e8f0";
    penwidth=1.2;
    fontcolor="#334155";
    fontsize=13;
    fontname="Inter, Helvetica, sans-serif";
    margin=16;

    api_gateway [label="API Gateway", fillcolor="#dbeafe", color="#3b82f6"];
    auth_service [label="Auth Service", fillcolor="#ede9fe", color="#8b5cf6"];
}
```

### Alignment & Rank Control
Force nodes into the same horizontal or vertical tier using `{ rank=same; ... }`:
```dot
{ rank=same; WebApp; MobileApp; CLIClient; }
{ rank=same; Cache; PrimaryDB; ReplicaDB; }
```

### HTML-Like Labels for Rich Cards & Tables
Use `< ... >` syntax for complex cards with headers, ports, and metadata:
```dot
UserCard [shape=none, margin=0, label=<
    <TABLE BORDER="0" CELLBORDER="1" CELLSPACING="0" CELLPADDING="8" STYLE="ROUNDED" BGCOLOR="#FFFFFF" COLOR="#CBD5E1">
        <TR><TD BGCOLOR="#3B82F6" ALIGN="CENTER"><FONT COLOR="#FFFFFF"><B>UserService</B></FONT></TD></TR>
        <TR><TD ALIGN="LEFT" PORT="p1"><FONT COLOR="#64748B">+ getUser(id: UUID): User</FONT></TD></TR>
        <TR><TD ALIGN="LEFT" PORT="p2"><FONT COLOR="#64748B">+ updateProfile(data): Status</FONT></TD></TR>
    </TABLE>
>];
```

### Edge Ports & Anchors
Route edges precisely through specific node faces: `:n`, `:ne`, `:e`, `:se`, `:s`, `:sw`, `:w`, `:nw`:
```dot
Client:e -> Gateway:w [label=" HTTPS "];
Service:s -> Database:n;
```

---

## 4. Canonical Templates

### A. Microservices System Architecture
```dot
digraph SystemArchitecture {
    graph [rankdir="LR", splines="ortho", nodesep=0.7, ranksep=0.9, bgcolor="transparent", fontname="Inter, Arial"];
    node [shape="box", style="filled,rounded", penwidth=1.5, fontname="Inter, Arial", fontsize=11];
    edge [color="#64748b", penwidth=1.3, arrowsize=0.8, arrowhead="vee", fontname="Inter, Arial", fontsize=10];

    Client [label="Web / Mobile Clients\n(React, iOS)", fillcolor="#f1f5f9", color="#94a3b8"];

    subgraph cluster_ingress {
        label="Edge & Ingress";
        style="filled,rounded";
        fillcolor="#f8fafc";
        color="#cbd5e1";

        CDN [label="Cloudflare CDN", fillcolor="#ffedd5", color="#f97316"];
        Gateway [label="Envoy API Gateway", fillcolor="#dbeafe", color="#3b82f6"];
    }

    subgraph cluster_services {
        label="Core Microservices";
        style="filled,rounded";
        fillcolor="#f8fafc";
        color="#cbd5e1";

        AuthSvc [label="Auth Service\n(Go / JWT)", fillcolor="#ede9fe", color="#8b5cf6"];
        OrderSvc [label="Order Service\n(Rust)", fillcolor="#ede9fe", color="#8b5cf6"];
        PaymentSvc [label="Payment Service\n(Node.js)", fillcolor="#ede9fe", color="#8b5cf6"];
    }

    subgraph cluster_data {
        label="Storage & Streaming";
        style="filled,rounded";
        fillcolor="#f8fafc";
        color="#cbd5e1";

        Kafka [label="Apache Kafka\n(Event Bus)", fillcolor="#fef3c7", color="#f59e0b", shape="box3d"];
        Postgres [label="PostgreSQL\n(Primary DB)", fillcolor="#d1fae5", color="#10b981", shape="cylinder"];
        Redis [label="Redis Cluster\n(Distributed Cache)", fillcolor="#fee2e2", color="#ef4444", shape="cylinder"];
    }

    Client -> CDN -> Gateway;
    Gateway -> AuthSvc [label=" /auth"];
    Gateway -> OrderSvc [label=" /orders"];
    Gateway -> PaymentSvc [label=" /pay"];

    OrderSvc -> Redis;
    OrderSvc -> Postgres;
    OrderSvc -> Kafka [label=" publish"];
    Kafka -> PaymentSvc [label=" consume"];
}
```

### B. Finite State Machine (FSM)
```dot
digraph StateMachine {
    graph [rankdir="LR", splines="spline", bgcolor="transparent", fontname="Inter, Arial"];
    node [shape="circle", style="filled", fillcolor="#f8fafc", color="#64748b", penwidth=1.5, fontname="Inter, Arial", fontsize=11, width=0.9];
    edge [color="#64748b", fontcolor="#475569", fontname="Inter, Arial", fontsize=10, arrowsize=0.8];

    __start [shape="point", width=0.2, color="#0f172a"];
    Draft [fillcolor="#eff6ff", color="#3b82f6"];
    Review [fillcolor="#fef3c7", color="#f59e0b"];
    Approved [fillcolor="#d1fae5", color="#10b981"];
    Published [shape="doublecircle", fillcolor="#ecfdf5", color="#059669", penwidth=2];
    Rejected [fillcolor="#fee2e2", color="#ef4444"];

    __start -> Draft;
    Draft -> Review [label=" Submit "];
    Review -> Approved [label=" Approve "];
    Review -> Rejected [label=" Reject "];
    Rejected -> Draft [label=" Revise "];
    Approved -> Published [label=" Deploy "];
}
```

---

