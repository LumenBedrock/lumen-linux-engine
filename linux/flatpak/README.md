# The engine as a Flatpak module

`lumen-engine.json` builds the engine and installs it into `/app/lib/lumen-engine/`: `bin/mcpelauncher-client`, its `share/`,
`COPYING`, `licences/` (the licence and NOTICE files of every bundled part), `BUILD-INFO.txt` and `SOURCE.txt` with the
SHA-256 of every installed file.

Include it as a module file. Before the build, put next to it: `COPYING` (this repository's `LICENSE`) and `BUILD-INFO.txt`
(`commit <this repository's commit>` and `dirty no|yes`), for example from a `git archive`.

Raise the number of `LUMEN_ENGINE_VERSION` in `overlay-and-version.patch` with every engine release.
