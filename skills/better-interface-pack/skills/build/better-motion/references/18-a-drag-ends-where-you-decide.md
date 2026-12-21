## A drag ends where you decide

A row that snaps open and closed sets `dragMomentum={false}`, so it lands on a snap point and never where velocity throws it. Set `dragConstraints` to the outermost snap points and `dragElastic` to `0.05`. On release, animate to the nearest snap point with a spring. The commit threshold is half the distance to that point. See [drag.md](../drag.md).

Prefer Motion's gesture props over hand-wired pointer events. `whileTap` also fires on the Enter key, and `whileHover` ignores touch. The table is in [drag.md](../drag.md#gesture-props).
