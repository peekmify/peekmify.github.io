# PeekMify 1.5.0

Free self-contained Windows 10/11 x64 release.

## Highlights

- Adaptive CPU parking selects Windows Default, 50%, or 75% minimum active cores from measured wake P99, clock stability, parked-core state, and CPU headroom.
- Official Windows CPU Sets are used only on confirmed hybrid topologies. FACEIT and Windows system processes are never constrained.
- Input Pipeline Lab measures Raw Input interval stability, p95/p99, click-to-frame, USB topology, and pointer-setting integrity without interacting with CS2.
- Network MTU changes require repeatable high-confidence path measurements. DNS recommendations do not pretend to change established game routes.
- Safe asynchronous cleanup avoids CS2 files, configs, downloads, and shader cache.
- Match Lock uses a new toggle, improved animated status ring, automatic CS2 detection, crash recovery, and full restore.
- Fixed process-save stability, old-report reclassification, and long status text layout.
- 74/74 automated Release tests passed. RU/EN, navigation, server advisor, process save, Match Lock toggle, and restore were smoke-tested.

## Integrity

`PeekMify-Setup-x64.exe`

SHA-256: `09820B74D5F5557565F0BCCB98FFB6791F05F7795B545A186FFDF0784EAF1636`

This free build is not Authenticode-signed. Verify the SHA-256 before running it.

PeekMify does not modify server-side hit registration, inject into CS2, read game memory, install a driver, or disable Windows security.
