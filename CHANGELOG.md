# Changelog

## 1.2.2

Whole-build rolls now use the same choices as the slot dice, including chambering on the ModulAR15.

## 1.2.1

Fixed greyed-out slot dice on Modul weapons such as the ModulAK2Lite. Each slot die can now pick any other part you can select in that menu, across all pages. Whole-build rolls still follow the weapon author’s Take & Hold rules.

## 1.2.0

Add optional Modular Workshop dice buttons fixed below part/skin menus, clear of paging arrows. Individual rolls exclude the current choice while preserving authored part weights.

Add a compact rainbow build dice beside the workshop platform cog. Reroll parts and skins, including nested slots and the receiver skin, through native menus. Click again to cancel; undocking cancels automatically.

Shorten tooltips, status messages and config descriptions; remove repeated filter hints.

Remove successful-roll notifications and modular build counts. Keep normal hover labels, loading progress, cancellation and errors.

Split compatible rolls into current-section and all-items buttons, with grid/globe icons and lower-right link badges. Filters apply only to all-items rolls. Square footer buttons, matching dropdowns, and equal edge spacing.

## 1.1.0

Add compatible item choices: type and connector toggles, with current-section/tag or all-item scope. The global scope includes modular magazines stored under Firearms.

Use a chain-link icon for compatible rolls, with a grouped dropdown for filter choices.

Recognize byte-encoded magazine flags in bundle metadata, enabling lightweight indexing for ModulAK magazines. Existing indexes rebuild once for the corrected reader.

## 1.0.2

Fix missing buttons with OtherLoaderPatched. Support its native IDs, custom categories, unlocks and bundled spawns while retaining optional support for original OtherLoader. Neither loader is required.

## 1.0.1

Move the metadata reader into the mod DLL, remove the external executable, reuse decompression buffers, and read only relevant fields to reduce allocation pressure. Existing persistent caches remain compatible.

## 1.0.0

First public release: random items, compatible gear and ammo in Item Spawner V2 and its toolbox tablet, with optional auto-fill and persistent background indexing.

## Development versions

- **0.1.14:** Automatic search continuation, loading progress, click-to-cancel, and a shorter README with a spawner preview.
- **0.1.13:** Optional held-item ammo filling, including native Spawn and toolbox tablet placement.
- **0.1.12:** One-shot metadata reset and support for modded ammo IDs without standalone spawner entries.
- **0.1.11:** Persistent background metadata indexing with per-package updates and a lightweight reader.
- **0.1.10:** OtherLoader categories, IDs and bundled spawns; performance checks with modded items.
- **0.1.9:** Generic cleanup for failed item initialization, replacing the sight-specific exclusion.
- **0.1.8:** Reused filter results, indexed loaded connectors, and paced prefab searches with pause limits (removed in 0.1.14).
- **0.1.7:** Rounded, shaded rainbow buttons, grouped ammo controls, and a missing-preview fallback.
- **0.1.6:** Compatible ammo rolls with per-caliber variant toggles.
- **0.1.5:** Tag-search support across every results page.
- **0.1.4:** Reused held-item compatibility queries and added timing measurements.
- **0.1.3:** Nearby held-item checks at one-second intervals within eight metres.
- **0.1.2:** Optional selection before spawning.
- **0.1.1:** Sliding rainbow gradients, compact icons, larger tooltips, and an initial sight-specific guard.
- **0.1.0:** Initial random and compatible item buttons for the classic spawner.
