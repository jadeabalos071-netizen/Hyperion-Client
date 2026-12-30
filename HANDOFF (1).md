# Project Nexus: handoff

## State (stage 1-2: merge)
Spacev2 2.9.0 and Litematica 0.6.2 are one crate with one Hooks entry point (`src/lib.rs`).
No new modules, GUI, Printer or navigation yet.

## Verified
- `cargo check --target aarch64-linux-android` (Rust 1.99.1): no errors on SDK 814d486a and 4dd63858.
- `schem_core` unit tests: 72 passed.

## Not verified
- In-game behaviour on any device; Starling 0.9.3 compile.
- `cargo sunrise-mod` package checks (tool build did not finish).
- Host tests of the full crate (ran out of disk).

## Architecture
- `src/spacev2/`, `src/litematica/`: original code, paths rewritten to the new module roots.
- `src/schem_core/`: unchanged.
- Six shared hooks: Litematica runs first; if it returns Cancel, Spacev2 is skipped.

## SDK findings
814d486a (Spacev2) is older than 4dd63858 (Litematica). It lacks `ItemIdLookup`;
`src/litematica/item_ids.rs` replaces it using hidden `__private` exports.

## Changes
- 0.1.1: manifest declares `namespaces = ["schem_planner"]` (0.1.0 failed to import without it). SDK package validator accepts it.
- Mod id is now `nexus` (screen and texture ids too). `spacev2.cfg` keeps its name.
  Settings Starling stores per mod id may reset. Schematic files are untouched.
- `side = "both"` (Litematica needs server hooks).

## Risks to test
- Remove the old Spacev2 and Litematica mods first.
- M and N open Litematica screens even if Spacev2 binds them.
- Spacev2 AutoTool/inventory actions may fight the auto-placer for the hotbar.
- Confirm Litematica text shows correctly in-game.

## Build
Import the .smod into Starling and Compile.

## Next
Test on device and fix the log, then add a shared module registry and the new GUI.

License: GPL-3.0-or-later (see LICENSE, NOTICE).
