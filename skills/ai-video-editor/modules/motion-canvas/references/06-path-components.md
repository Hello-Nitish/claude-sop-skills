## Path Components

**Ray:** `<Ray from={[0,0]} to={[300,200]} endArrow />` — animate with `start(1,1)` / `end(0,1)`
**CubicBezier:** `<CubicBezier p0={..} p1={..} p2={..} p3={..} />`
**QuadBezier:** `<QuadBezier p0={..} p1={..} p2={..} />`
**Spline:** `<Spline points={[..]} smoothness={0.4} />` — smooth curves; `smoothness` controls how round the curve is
**Knot:** `<Spline><Knot position={[-200,0]} /><Knot position={[0,0]} startHandle={[-50,0]} /><Knot position={[200,0]} /></Spline>` — explicit control points with optional handles
