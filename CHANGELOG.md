# Changelog

## v0.5.0 — 2026-12-05

- Share completed shop purchases, including the quantity actually received.
- Configure shop sharing, gathering items and diagnostic logging in SharedLoot.ini.
- Buffer incoming items through death, loading and open menus, then verify inventory changes and report delivery outcomes to peers.
- Filter marked player-dropped items to prevent shared copies when they are picked up again.
- Fix the startup crash when shop sharing is enabled.
- Add pickup-source and delivery diagnostics for troubleshooting.
- Simplify installation instructions and include a compact README in the download.

This release promotes the extensively playtested v0.5.0-test.5 DLL. Its internal diagnostic build label remains v0.5.0-test.5.

Gathering uses an additional item allowlist, so some randomized gathering rewards may be missed. Pending deliveries are held in memory for the current session and character. Reports of missing or duplicated items help guide further updates.

## v0.4.1

Initial public proof of concept with Steam session discovery and shared world loot.
