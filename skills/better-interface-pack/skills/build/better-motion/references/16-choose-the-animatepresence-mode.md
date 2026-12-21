## Choose the AnimatePresence mode by where the children sit

| Mode | Use |
| --- | --- |
| `sync`, the default | The children occupy different places and can animate at once |
| `wait` | The new child may enter only after the old one has left |
| `popLayout` | The children cross-fade in the same place |

A child that swaps for another carries a `key` that changes with the state, because the key change is what runs the exit and the enter. A single child that mounts and unmounts needs none. See [layout-animation.md](../layout-animation.md#presence-modes).
