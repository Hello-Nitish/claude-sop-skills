# Setup detail

- **Target home:** a dedicated absolute folder. Relative, empty, parent-traversal and file targets are rejected. Symlinks and junctions in managed paths are refused.
- **Platforms:** install is supported on native Windows and macOS. Check runs anywhere, but it proves nothing about the apps there.
- **Check first:** `--check` writes nothing, starts no subprocesses and downloads nothing. A missing install is a valid result; missing apps are warnings.
- **MCP config:** the fragment has `command` (the absolute Python) and `args` (`art.py --home <home> mcp`). If the Python or the install moves, regenerate it. Adapt only the client's outer wrapper; keep the argument array intact.
- **Hermes:** `hermes plugins enable art-cli` must run with `HERMES_HOME` set to the target profile. The helper does not activate it. Exit code 3 means files are installed but activation is still pending.
- **Vendor CLIs:** setup never downloads them. `bootstrap.py` downloads a pinned official release into a new folder and verifies its digests. Review the staged file before use.
- **Verified by the authors:** Windows 96 tests and macOS 90 tests (six Windows-only skipped), both on fresh profiles. The Windows run found 13 CLIs; macOS found 12.
- **Tests (in the package):** `python -m unittest discover -s tests -p test_setup_art.py -v`.
