# TASKS.md — Flip My PC! Production Roadmap

## Completed Tonight (Playtest-Verified, Zero Errors)
- [x] **Studio Audit & Cleanup:** Preserved Opus's `ServerStorage._MapBuildKit.Kit` & `_WorldBackup_2026-12-12`; unified all systems cleanly.
- [x] **8-Slot Tycoon Map Blockout (`Workspace`):** Built central street/plaza, `LobbySpawn`, `Plot_1..8` (`Visuals/`, `Anchors/`, `Runtime/`), and `MainStore` (**ByteCenter**) with 4 interactive aisles.
- [x] **Locked Contracts & Catalog:** `Contracts.luau` + `PartCatalog.luau` (37 parody parts across 5 tiers + 4 upgradeable tools) + 17 Remotes in `ReplicatedStorage/Remotes`.
- [x] **Full Core Gameplay Loop (`ServerScriptService/Systems`):**
  - [x] `PlotService` (auto-assign `Plot_1..8`, `OwnerSign`, spawn/respawn teleport, disconnect cleanup).
  - [x] `DataService` (`$300` starter cash, `User_{UserId}` DataStore + clean Studio in-memory fallback).
  - [x] `MarketplaceService` (26 sketchy templates, ~14% Hidden Jackpots, NPC haggling patience/ghosting).
  - [x] `DeliveryService` (tiny cardboard `DeliveryBox` at `DeliveryDropZone`, owner-only pickup -> `CarryBox` tool -> unpack onto `Workbench/RigAnchor`).
  - [x] `WorkbenchService` & `ValuationService` (per-plot 3D `ActiveRigModel` renderer, diagnostic scan, 4 repair actions, part swap, RGB install, 40%–180% ROI valuation).
  - [x] `StoreAndResaleService` & `Bootstrap` (ByteCenter shopping, `ListRigForSale`, timed `BuyerOffer` loop, `Accept`/`Counter`/`Decline`, Reputation & Level progression).
- [x] **Game-Wide UI/UX Overhaul (`ReplicatedStorage/UI` & `ClientBootstrap`, Studio v36):**
  - [x] `UI-01` `[UI]` Unified Design System (`UITheme`, `UIComponents`): FredokaOne bold outlined typography, cyan diagonal-striped headers, glossy coral-red `X` close buttons, dark-slate recessed trays, 5 rarity tier gradients (`Junk -> Mythic`), glossy 3D-lip buttons (`ButtonLabel` overlay), and yellow-lime cash/XP styling.
  - [x] `UI-01a` `[UI]` Left-Side Stats Panel (`HudController`) & Modular Bottom Hotbar (`HotbarController`): rolling yellow-lime Cash counter + floating `+/-$X` popups, `LVL`/XP bar, `Plot #X` pill, clickable alert CTA, Slot 1 **Phone `[P]`** (with badge & active gold state; `Tab` freed for leaderboard), and dynamic Gold Slot 2 **CarryBox `[2]`**.
  - [x] `UI-01b` `[UI]` **Smartphone (`PhoneController`, `PhoneTheme`, `PhoneIcons`, `PhoneApp*`):** Switched `PhoneScreen` to `CanvasGroup` (`20px` `UICorner`) with isolated `WallpaperFrame` / `BgFill` gradients (zero corner clipping, crisp pure-white icons), outer `PhoneCloseButton` (`X`), `0.6x28` Home Indicator bar, top-left `< Home` / `< Back` navigation across all 4 apps (`Marketplace`, `Messages`, `Maps` updated for ring-road hub, `Settings`), and `28px` bottom safe area.
  - [x] `UI-02` `[UI]` Overhauled `WorkbenchUI` (striped top header + Condition bar + Profit tracker + `X` exit, Left Rigs & Defects rail, Right Repair Steps checklist w/ animated diagnostic scan + 7-slot tier-gradient Parts Swapper + Sell CTA), `StoreUI` (`BYTECENTER` striped catalog modal, ordered tabs, live cash pill, 2-col tier-gradient cards w/ owned counts & tool pips), and `ToastController` (outlined banners + Mythic Jackpot banner).
- [x] **End-to-End Playtest Verification & Team Create Save (v36).**
- [x] **Game-Wide SFX, UI Haptics & Music Audio System (`UI-03`, Studio v47):**
  - [x] `SoundService.Master` (`1.0`) + child `SoundGroup`s (`UI=0.85`, `SFX=0.85`, `Music=0.70`, `Ambience=0.56`) wired live to Phone Settings (`Master Volume`, `Music`, `Sound Effects`) via `PhoneSettingsStore`.
  - [x] `ReplicatedStorage/Shared/SoundRegistry` with 48 role keys across 37 verified public `rbxassetid://` IDs (37/37 preloaded with `TimeLength > 0`, 0 failures).
  - [x] `ReplicatedStorage/UI/AudioController` (`Init`, `PlayUI`, `Play3D`, `AutoBindUI` across `PlayerGui`, per-key cooldowns, 4-voice concurrency cap, pitch jitter, `MaxDuration` fades, `LayerKey` layering, temp 3D parts under `Workspace.CurrentCamera.TempClientAudio` cleaned on `.Ended`, looping `Music_Background`).
  - [x] `ServerScriptService/Systems/AudioService` (`PlayForPlayer`, `PlayInWorld`) over `ReplicatedStorage/Remotes/PlaySoundEvent` wired across `DeliveryService`, `MarketplaceService`, `WorkbenchService`, `StoreAndResaleService`, `DataService`, and `ClientBootstrap`.
- [x] **3D PBR Hardware Model Integration Pipeline (`MAP-03` Core Pipeline):**
  - [x] Created `ReplicatedStorage/Assets/HardwareModels` folder + `ReplicatedStorage/Shared/HardwareModelRegistry` (`CatalogModelMap` for all 37 parts + 4 tools matching our 30 Blender `.glb` exports, ordered `CategoryDefaults` + keyword fallbacks, `NormalizeAllTemplates`, rotated world-axis AABB `CloneAndFitToSlot`, and PBR-safe `ApplyDiagnosticState` red/gold `Highlight` overlays).
  - [x] Upgraded `WorkbenchService.RenderRig` (fixed camera-facing `+Z` chassis orientation, wired all desktop slots + laptop chassis to `HardwareModelRegistry` with graceful blockout fallback and PBR-safe diagnostic highlights), `DeliveryService` (ground `DeliveryBox` + welded `CarryBox` tool), `Bootstrap` (startup template normalization), and `RigThumbnail` / `PhoneAppMarketplace` (3D PBR studio-lit `ViewportFrame`s + auto-framed bounding-sphere camera + `CreatePartPreview`).
- [x] **Show-Don't-Tell 9-Step Upgrade Tutorial & Brand-New Hardware Economy (`ONB-01`):**
  - [x] Added `PartInstance.IsNew` (`Contracts.NewPartEconomy`: `1.85x` Brand-New Hardware Value + `+5%` Custom Build bonus per Budget+ new part, capped at `+25%`; zero Junk-part downgrade exploit) across `PartCatalog`, `DataService`, `ValuationService`, `WorkbenchService`, `StoreAndResaleService`, and `GamepassService`.
  - [x] Upgraded `OnboardingService` (9 monotonic steps + Creator Hub funnel logging) & starter `"Neighbor's Dusty Starter PC"` (`$65`) with a dead Junk GPU so Diagnostic Scan visually reveals the problem before guiding players to ByteCenter (`Step 6: BuyNewPart`) and back to Workbench `Parts` (`Step 7: InstallNewPart`).
  - [x] Upgraded `StoreUI` (`New PC value: +$208+`, `NEW 1.85x` badge, Step 6 auto-focus on GTX 1650), `WorkbenchUI` (`NEW` tab badge, live `+$XXX!` swap value preview, animated `+$XXX NEW PART!` Value Jump burst, gold `1 NEW +5%` header pill), `PhoneAppMarketplace`, `PhoneAppMaps`, and `OnboardingController` (9 visual pips, glowing `NEW = 2x $` badge, 3D floor trails to ByteCenter & back, non-clipping pointers).

---

## Tomorrow's Fable Sprint

### `[MAP]` High-Craft 3D World & Models
- [ ] `MAP-01` `[MAP]` Replace `Plot_1/Visuals` greybox garage with detailed cozy garage architecture (brick/wood, pegboard, shelving, garage door, atmospheric lighting) using `_MapBuildKit.Kit`, then propagate across `Plot_1..8`.
- [ ] `MAP-02` `[MAP]` Replace `Workspace/MainStore/Visuals` with full **ByteCenter** Micro Center-style store interior & exterior (marquee, display cases, GPU cages, checkout lanes, parking lot trees/lights).
- [x] `MAP-03` `[MAP]` Imported all 14 core PBR `.glb` hardware & tool models from `/blender_exports/` into `ReplicatedStorage/Assets/HardwareModels` (uploaded to `dosetap Studios` via Open Cloud, unlinked/normalized, `GlassPane` transparency + glTF 180° Y `PivotOffset` calibrated) and wired them live across `BenchRig` / `BenchWork` / `WorkbenchService` / `DeliveryService` / `RigThumbnail` (playtest-verified, 0 errors).

### `[UI]` Audio Integration
- [x] `UI-03` `[UI]` Implemented full game-wide SFX, UI haptics, spatial delivery/repair audio, and background music via `SoundRegistry` (48 roles / 37 verified IDs), `SoundService.Master/{UI,SFX,Music,Ambience}`, `AudioController`, `AudioService`, and `PlaySoundEvent` (Studio v47). Follow-up: optionally upload custom overrides from [[02-Systems/Audio-Upload-Checklist|Audio Upload Checklist]] to the **dosetap Studios** group.

### `[GAMEPLAY-DEPTH]` Deeper Mechanics & Progression
- [ ] `GP-01` `[GAMEPLAY-DEPTH]` Add tactile Workbench minigames (4-screw click removal, drag air-duster over dust decals, CPU thermal paste dot).
- [ ] `GP-02` `[GAMEPLAY-DEPTH]` Add 3D hover/click selection on `ActiveRigModel` parts inside `WorkbenchUI`.
- [x] `GP-03` `[GAMEPLAY-DEPTH]` Added ByteCenter Flash Sales (timed category & store-wide discounts synced to `StoreUI`, `PhoneAppMaps`, and `HudController`) and rotating Market Demand Multipliers (`LiveEventsService` wired into `ValuationService` and `PhoneAppMarketplace`).
- [x] `GP-04` `[GAMEPLAY-DEPTH]` Added 4-tier Garage Progression (`GarageConfig` & `GarageUpgradeService` with runtime LEDs, Neon Studio sign, 3D Rig Showcase Pedestal, extra listing slots, and buyer offer multipliers) plus Neighbor Plot Visiting & Likes inside `PhoneAppMaps`.
- [x] `LIVE-01` `[CORE]` Added 3 physical Global Leaderboard kiosks (`Workspace/GlobalLeaderboards`: Top Cash, Most Flips, Biggest Single Flip) backed by `GlobalLeaderboardService` (`OrderedDataStore` + Studio live-server fallback).
- [x] `LIVE-02` `[CORE]` Added 20-minute Server-Wide Storage Auctions (`AuctionConfig`, `StorageAuctionService`, `AuctionUI`) with 60s bidding, 10s anti-snipe protection, escrow refunds, mystery multi-rig delivery, and Studio-only test trigger.
- [x] `LIVE-03` `[UI]` Added Shopify Shop-app style native Smartphone **Store** app (`GamepassConfig`, `GamepassService`, `PhoneAppStore`) featuring 8 Gamepasses & Starter/GPU Packs (`StarterPack`, `ProGPUVaultPack`, `DoubleCash`, `MythicLuck`, `XRayScanner`, `ExpressDelivery`, `MasterHaggler`, `VIPFlipper`) + 3 repeatable Developer Products (`CashDrop_10000` `$10K Cash Stack`, `CashDrop_2500` `$2.5K Quick Cash`, `MysteryGPUCrate` with transparent 60/30/10 odds) backed by `MarketplaceService.ProcessReceipt` with deduplication + Studio-only free repeatable test buttons.

### `[POLISH]` Pre-Release QA
- [ ] `POL-01` `[POLISH]` Multi-player playtest verifying 2+ simultaneous players across `Plot_1` & `Plot_2` (isolated `Runtime/`, owner-only prompts).
- [ ] `POL-02` `[POLISH]` Enable Studio DataStore API access & verify save/load persistence across rejoins.
