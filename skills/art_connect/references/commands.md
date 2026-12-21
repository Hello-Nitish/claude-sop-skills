# ART-CLI commands

Run from the extracted package or the installed home: `python art.py --home "<absolute-home>" <command>`.

| Command | Purpose | Notes |
|---|---|---|
| `guide [--app X]` | Usage guidance; with `--app`, the native CLI help | Read-only |
| `catalog` | Apps and cached tool inventory | Launches no app |
| `doctor` | Health check of apps and the install | Read-only |
| `refresh --app X` | Re-read an app's tool list into the cache | Queries the native CLI; launches no GUI |
| `search TERM --app X` | Find native tools and editor commands | Paginated; the Hermes tool adds `scope: tools\|commands\|all` |
| `describe APP TOOL` | Exact schema and arguments | Do this before any call |
| `call APP TOOL --args "{...}"` | Run one native tool | Mutations are not retried |
| `batch --file job.json` | Ordered steps in one job; `{"$art_ref":"0:/path"}` reads an earlier result | Save and export in the same batch |
| `native APP -- ARGS` | Original native CLI arguments, no shell | Use for vendor help |
| `rpc APP METHOD --params "{...}"` | Native MCP resources and prompts | Configured routes only |
| `mcp` | stdio MCP server for a client | Needs ping support |

## Setup commands (package root)

| Command | Effect |
|---|---|
| `python setup_art.py --home "<home>" --check` | Read-only state report |
| `... --install --agent cli\|mcp` | Writes the managed install under `<home>/plugins/art-cli` |
| `... --install --upgrade --agent cli` | Upgrade; keeps a backup and prints its path |
| `python install.py uninstall --home "<home>"` | Removes ART-CLI; keeps config and caches; does not remove ArtCraft |
| `python bootstrap.py --app APP --version PINNED --target NEW_DIR` | Opt-in vendor CLI download to a new folder |
| `python scripts/smoke_test.py --home "<home>" --out NEW_DIR` | VectorCraft write-and-reopen test |

## Apps

DesignCraft, WordCraft, PdfCraft, DeckCraft, GridCraft, VectorCraft, PhotoCraft, LightCraft, FigCraft, EffectCraft, FilmCraft, SoundCraft, CADCraft. The release states 13 families; availability depends on the installed version.

## Operator config

`<home>/art-cli/config.json` holds the executable paths and GUI modes. It is never shipped in the package. PhotoCraft needs `apps.photocraft.automation.read_root` and `write_root`, both existing absolute folders.
