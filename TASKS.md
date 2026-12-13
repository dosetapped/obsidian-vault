# TASKS.md — Flip My PC! Production Roadmap

## Completed Tonight (Playtest-Verified, Zero Errors)
- [x] **Studio Audit & Cleanup:** Preserved Opus's `ServerStorage._MapBuildKit.Kit` & `_WorldBackup_2026-12-12`; unified all systems cleanly.
- [x] **8-Slot Tycoon Map Blockout (`Workspace`):** Built central street/plaza, `LobbySpawn`, `Plot_1..8` (`Visuals/`, `Anchors/`, `Runtime/`), and `MainStore` (**ByteCenter**) with 4 interactive aisles.
- [x] **Locked Contracts & Catalog:** `Contracts.luau` + `PartCatalog.luau` (37 parody parts across 5 tiers + 4 upgradeable tools) + 16 Remotes in `ReplicatedStorage/Remotes`.
- [x] **Full Core Gameplay Loop (`ServerScriptService/Systems`):**
  - [x] `PlotService` (auto-assign `Plot_1..8`, `OwnerSign`, spawn/respawn teleport, disconnect cleanup).
  - [x] `DataService` (`$300` starter cash, `User_{UserId}` DataStore + clean Studio in-memory fallback).
  - [x] `MarketplaceService` (26 sketchy templates, ~14% Hidden Jackpots, NPC haggling patience/ghosting).
  - [x] `DeliveryService` (tiny cardboard `DeliveryBox` at `DeliveryDropZone`, owner-only pickup -> `CarryBox` tool -> unpack onto `Workbench/RigAnchor`).
  - [x] `WorkbenchService` & `ValuationService` (per-plot 3D `ActiveRigModel` renderer, diagnostic scan, 4 repair actions, part swap, RGB install, 40%–180% ROI valuation).
  - [x] `StoreAndResaleService` & `Bootstrap` (ByteCenter shopping, `ListRigForSale`, timed `BuyerOffer` loop, `Accept`/`Counter`/`Decline`, Reputation & Level progression).
- [x] **Native iOS Smartphone UI/UX Rebuild (`ReplicatedStorage/UI` & `ClientBootstrap`):**
  - [x] `UI-01` `[UI]` Rebuilt `PhoneController`, `PhoneTheme`, `PhoneIcons` (`CanvasGroup`-masked squircle icons & adaptive Light/Dark StatusBar), `RigThumbnail` (studio-lit 3D `ViewportFrame`s), `PhoneChatStore`, `PhoneSettingsStore`.
  - [x] `UI-01a` `[UI]` **Bloxbook Marketplace (`PhoneAppMarketplace`):** Light Mode feed, working search & `Desktop`/`Laptop`/price filters, 2-col 3D thumbnail grid, rotating 3D Detail View, `Message` -> haggle thread, `Buy Now`, and `Selling` tab + `ListRigForSale` sheet.
  - [x] `UI-01b` `[UI]` **Messages (`PhoneAppMessages`):** iMessage-style inbox (`All`/`Buying`/`Selling`), persistent chat transcripts, `-10%`/`-20%`/`-30%` + custom offer composer (`NegotiateOffer`), and inline buyer offer Accept/Counter/Decline (`RespondToBuyerOffer`).
  - [x] `UI-01c` `[UI]` **Maps (`PhoneAppMaps`):** Live dynamic 2D Apple Maps canvas tracking player dot, 8 plots, ByteCenter, and waiting delivery box pin, plus Quick Travel `Go` buttons.
  - [x] `UI-01d` `[UI]` **Settings (`PhoneAppSettings`):** iOS grouped Light Mode controls for Master/Music/SFX audio, Low Graphics (No Shadows), and Compact Phone Size.
- [x] **End-to-End Playtest Verification & Team Create Save.**

---

## Tomorrow's Fable Sprint

### `[MAP]` High-Craft 3D World & Models
- [ ] `MAP-01` `[MAP]` Replace `Plot_1/Visuals` greybox garage with detailed cozy garage architecture (brick/wood, pegboard, shelving, garage door, atmospheric lighting) using `_MapBuildKit.Kit`, then propagate across `Plot_1..8`.
- [ ] `MAP-02` `[MAP]` Replace `Workspace/MainStore/Visuals` with full **ByteCenter** Micro Center-style store interior & exterior (marquee, display cases, GPU cages, checkout lanes, parking lot trees/lights).
- [ ] `MAP-03` `[MAP]` Upgrade `WorkbenchService.RenderRig` 3D PC & Laptop models (detailed fans, glass side panel hinge, braided cables, heatpipes) and `DeliveryService` cardboard box art.

### `[UI]` Remaining Polish & Audio
- [ ] `UI-02` `[UI]` Polish `WorkbenchUI` (radial/tactile repair progress bars, tier color badges, clear part-slot visual diagram) and `StoreUI` (ByteCenter branding, hardware cards, tool level pips).
- [ ] `UI-03` `[UI]` Add crisp UI + 3D spatial SFX via Roblox Audio API (`AudioPlayer`, `AudioEmitter`, `Wire`) for phone notifications, box pickups, screwdriver/air-blast repairs, POST beeps, and cash register sales.

### `[GAMEPLAY-DEPTH]` Deeper Mechanics & Progression
- [ ] `GP-01` `[GAMEPLAY-DEPTH]` Add tactile Workbench minigames (4-screw click removal, drag air-duster over dust decals, CPU thermal paste dot).
- [ ] `GP-02` `[GAMEPLAY-DEPTH]` Add 3D hover/click selection on `ActiveRigModel` parts inside `WorkbenchUI`.
- [ ] `GP-03` `[GAMEPLAY-DEPTH]` Add daily market demand multipliers (e.g. `+20% GPU Demand`) and ByteCenter flash deals.
- [ ] `GP-04` `[GAMEPLAY-DEPTH]` Add garage decor/tier upgrades and neighbor plot visiting.

### `[POLISH]` Pre-Release QA
- [ ] `POL-01` `[POLISH]` Multi-player playtest verifying 2+ simultaneous players across `Plot_1` & `Plot_2` (isolated `Runtime/`, owner-only prompts).
- [ ] `POL-02` `[POLISH]` Enable Studio DataStore API access & verify save/load persistence across rejoins.
