# TASKS.md — Flip My PC! Production Tracker

Ownership tags:
- `[CORE]` — `ReplicatedStorage/Shared`, `ReplicatedStorage/Remotes`, vault docs
- `[GAMEPLAY]` — `ServerScriptService`, `Workspace`, `Lighting`
- `[UI]` — `StarterGui`, `ReplicatedStorage/UI`, `StarterPlayer/StarterPlayerScripts`

---

## Completed — Backend & 3D Garage Workshop
- [x] `CORE-01` `[CORE]` Lock `Contracts` (`12` RemoteFunctions, `3` RemoteEvents, all exact schemas & enums) and `ReplicatedStorage/Remotes`.
- [x] `CORE-02` `[CORE]` Build `PartCatalog` with **37 parody PC/laptop parts** across 7 categories & 5 tiers (`Junk` -> `Mythic`) plus **4 Tool Upgrades** (`ElectricScrewdriver`, `AirCompressor`, `ProScanner`, `RGBKit`).
- [x] `GP-01` `[GAMEPLAY]` Implement `DataService` (`DataStoreService` with `User_{UserId}` RTBF keys, automatic in-memory fallback in Studio, `$250` starter cash, autosave & `BindToClose`).
- [x] `GP-02` `[GAMEPLAY]` Implement `ValuationService` (working vs broken part math, condition, diagnosis bonus, defect penalties, RGB `+22%–30%` hype bonus).
- [x] `GP-03` `[GAMEPLAY]` Implement `MarketplaceService` (26 sketchy listing templates, 4 seller archetypes, Level scaling, ~14% Hidden Jackpots, NPC haggling patience/ghosting state machine).
- [x] `GP-04` `[GAMEPLAY]` Implement `WorkbenchService` (diagnostic scan + Jackpot notifications, 4 repair actions, part swapping, RGB install, dynamic 3D Desktop/Laptop `ActiveRigModel` renderer with dust particles, open panel, broken/jackpot Neon highlights, and RGB glow).
- [x] `GP-05` `[GAMEPLAY]` Implement `ShopAndResaleService` & `Bootstrap` (spare part & tool upgrade purchases, `ListRigForSale`, timed `BuyerOffer` loop every 8–15s, `Accept`/`Decline`/`Counter` resolution, Reputation/Level progression).
- [x] `GP-06` `[GAMEPLAY]` Build stylized 3D Garage Workshop (`Workspace/Workshop`, `MarketplaceDesk`, `Workbench` with `RigAnchor` & `CameraAnchor`, `PartsShelf`, `ProximityPrompt`s with `InteractionType` attributes, `SpawnLocation`, and `Lighting`).
- [x] `CORE-03` `[CORE]` End-to-end Studio playtest smoke test (Server + Client remotes verified, zero errors) and Team Create save.

---

## In Progress / Next — Client UI (`[UI]`)
- [ ] `UI-01` `[UI]` Wire `ClientBootstrap` to `GetInitialState`, `PlayerStateUpdated`, `BuyerOfferReceived`, `NotificationEvent`, and `ProximityPrompt` `InteractionType` triggers (`Marketplace`, `Workbench`, `Shop`) + `CameraAnchor` focus on Workbench.
- [ ] `UI-02` `[UI]` Build HUD (Cash, Level, Reputation, Active Workbench/Sales shortcuts, Toast notifications).
- [ ] `UI-03` `[UI]` Build Marketplace Browser & NPC Haggling modal (`GetListings`, `NegotiateOffer`, `BuyListing`, patience meter, `IsGhosted` lockout).
- [ ] `UI-04` `[UI]` Build Workbench Inspection & Repair panel (`SelectWorkbenchRig`, `RunDiagnostic`, `PerformRepairAction`, `SwapPart`, `InstallRGB`, `ListRigForSale`).
- [ ] `UI-05` `[UI]` Build Parts & Tools Shop + Active Resale / Buyer Offer Inbox (`BuyShopItem`, `RespondToBuyerOffer`).

---

## Polish & Stretch Backlog
- [ ] `POLISH-01` `[GAMEPLAY]` Add spatial 3D repair/POST-beep SFX using Roblox Audio API (`AudioPlayer`, `AudioEmitter`, `Wire`).
- [ ] `POLISH-02` `[GAMEPLAY]` Add animated tool props (spinning screwdriver / compressed-air burst) during `PerformRepairAction`.
- [ ] `POLISH-03` `[CORE]` Add daily market demand multipliers (e.g. `+20% GPU` surge) and leaderboards (`OrderedDataStore`).
