# Workbench Repair

Design scope for inspecting purchased rigs, clearing defects, swapping parts, and physical workbench interactions.

---

## Week 1 — MVP Scope (Vertical Slice)
- **Server-Validated Repair (`RepairPart`):**
  - Validates player owns `rigId` via `SessionStore.GetRig`.
  - Clears matching `DefectType` (`Dusty`, `DryThermalPaste`, `LooseCable`, `DeadPart`) from `HiddenDefects`.
  - Increases `RigData.Condition` (clamped `0..1`) and recalculates `RigData.EstimatedValue`.
  - Note: `HiddenJackpot` is a positive discovery trait, not a damage defect; diagnosing it reveals/applies its valuation bonus.
- **Part Swapping (`SwapPart`):**
  - Validates `newPartId` exists in `PartCatalog` and matches `RigData.FormFactor` (`PartSpec.FormFactor == RigData.FormFactor or PartSpec.FormFactor == "Universal"`).
  - Consumes `newPartId` from `SessionStore` spare parts (or purchases from catalog when shop integration lands), returns displaced working part to `SpareParts`, updates `InstalledParts[category]`, and recalculates `EstimatedValue`.

---

## Week 3 — Tactile Workbench Systems (`Workspace/Workbench`)
- **Rig Mounting:** Mounting an owned rig spawns its `Desktop` or `Laptop` assembly onto the workbench anchor in `Workspace/Workbench`.
- **Panel & Screw Removal:** Unscrew and remove side panel / bottom cover before internal parts are interactable.
- **Dust Cleaning (`Dusty`):** Compressed-air spray tool clears dust overlays until cleanliness threshold is met, then invokes `RepairPart(..., "Dusty")`.
- **Thermal Paste (`DryThermalPaste`):** Remove cooler, wipe crusty paste, apply fresh paste bead, remount cooler -> `RepairPart(..., "DryThermalPaste")`.
- **Cable Reseating (`LooseCable`):** Highlight unseated power/SATA connector and snap back into slot -> `RepairPart(..., "LooseCable")`.
- **Diagnostic Scanner (`DeadPart` / `HiddenJackpot`):** Handheld POST/multimeter tool reveals all `HiddenDefects` and flags any `DeadPart` requiring `SwapPart`.

---

## Stretch Scope
- Micro-soldering mini-game for GPU/motherboard trace repair.
- Live POST benchmark screen displaying FPS / wattage headroom (`PowerDrawWatts` check against PSU capacity).
- Custom cable sleeving and RGB lighting strips.
