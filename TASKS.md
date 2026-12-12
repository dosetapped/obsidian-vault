# TASKS.md — Flip My PC! 4-Week Roadmap

Ticket tags map directly to strict domain ownership in [[AGENTS|AGENTS.md]]:
- `[CORE]` — `ReplicatedStorage/Shared`, `ReplicatedStorage/Remotes`, `ServerScriptService/Core`, vault docs, integration playtests
- `[UI]` — `StarterGui`, `ReplicatedStorage/UI`, `StarterPlayer/StarterPlayerScripts/UI`
- `[GAMEPLAY]` — `ServerScriptService/Systems`, `Workspace/Workbench`

---

## Phase 0 — Foundation
- [x] `P0-CORE-01` `[CORE]` Clone & audit Git-backed Obsidian vault; author `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, architecture/system docs, `ADR-001`, and `TASKS.md`.
- [x] `P0-CORE-02` `[CORE]` Scaffold Explorer folders, 7 Remotes, `Contracts`, `PartCatalog` (14 starter parts), `SessionStore`, and `Bootstrap` in Studio.
- [x] `P0-CORE-03` `[CORE]` Run Phase 0 Studio playtest, verify zero console errors, save Team Create place, and push vault to GitHub.

---

## Week 1 — Vertical Slice (Buy -> Diagnose/Repair -> Resell)
- [ ] `W1-UI-01` `[UI]` **Player HUD & Marketplace Browser Shell**
  - **Owns:** `StarterGui/FlipMyPCGui`, `ReplicatedStorage/UI/MarketplaceView`, `StarterPlayer/StarterPlayerScripts/UI/ClientBootstrap`
  - **Scope:** Subscribe to `PlayerStateUpdated` to display live `Cash`, `OwnedRigs` count, and `SpareParts`. Invoke `GetListings` and render listing cards (`Title`, `Description`, `AskingPrice`, `FormFactor`) with a `Buy` button wired to `BuyListing`.
  - **Done when:** Player joins, sees `$500` HUD, browses listings, and buys a rig without console errors.
- [ ] `W1-GAMEPLAY-01` `[GAMEPLAY]` **Marketplace Listing Service & Buy/Sell Handlers**
  - **Owns:** `ServerScriptService/Systems/MarketplaceService`
  - **Scope:** Seed starter `ListingData` using `PartCatalog` and `Contracts`. Bind `GetListings` (redacting `MinAcceptablePrice` and `HiddenDefects`), `BuyListing` (validating cash via `SessionStore`), and `ListRigForSale` (computing payout from `RigData.EstimatedValue`).
  - **Done when:** Client can fetch sanitized listings, purchase a rig into `SessionStore`, and sell an owned rig for cash.
- [ ] `W1-GAMEPLAY-02` `[GAMEPLAY]` **Basic Workbench Diagnose, Repair & Part Swap Handlers**
  - **Owns:** `ServerScriptService/Systems/RepairService`
  - **Scope:** Bind `RepairPart` and `SwapPart` `RemoteFunction`s. Validate rig ownership via `SessionStore`, clear defects, enforce `FormFactor` compatibility via `PartCatalog`, update `Condition` & `EstimatedValue`, and persist via `SessionStore.UpdateRig`.
  - **Done when:** Invoking `RepairPart` or `SwapPart` updates rig condition, spare parts, and estimated resale value on server.
- [ ] `W1-UI-02` `[UI]` **Workbench Diagnose, Repair & Resell Panel**
  - **Owns:** `ReplicatedStorage/UI/WorkbenchView`
  - **Scope:** List owned rigs from `PlayerStateUpdated`, show installed parts and revealed defects, provide repair action buttons (`RepairPart`), spare part swap selector (`SwapPart`), and `Sell Rig` button (`ListRigForSale`).
  - **Done when:** Player can select a bought rig, repair defects, swap a spare part, and resell it in UI.
- [ ] `W1-CORE-01` `[CORE]` **Week 1 Vertical Slice Integration Playtest**
  - **Scope:** Full end-to-end playtest (Buy -> Repair -> Swap -> Resell) with zero console errors; tune starter prices if margins break.

---

## Week 2 — Marketplace Depth
- [ ] `W2-GAMEPLAY-01` `[GAMEPLAY]` **Procedural Listing RNG Generator**
  - **Owns:** `ServerScriptService/Systems/ListingGenerator`
  - **Scope:** Procedurally generate `Desktop` and `Laptop` rigs across `Junk`–`HighEnd` tiers with randomized `Condition`, `HiddenDefects`, and rare `HiddenJackpot` spawns.
- [ ] `W2-GAMEPLAY-02` `[GAMEPLAY]` **Sketchy Description & Clue Generator**
  - **Owns:** `ServerScriptService/Systems/DescriptionGenerator`
  - **Scope:** Map active `HiddenDefects` and `HiddenJackpot` traits to flavor text clues without leaking raw defect enums.
- [ ] `W2-GAMEPLAY-03` `[GAMEPLAY]` **NPC Haggling State Machine (`NegotiateOffer`)**
  - **Owns:** `ServerScriptService/Systems/HaggleService`
  - **Scope:** Implement `NegotiateOffer` using `AskingPrice`, `MinAcceptablePrice`, and `Patience`, returning `Accepted`, `Countered`, or `WalkedAway`.
- [ ] `W2-UI-01` `[UI]` **Haggling Offer & Patience Bar UI**
  - **Owns:** `ReplicatedStorage/UI/HaggleModal`
  - **Scope:** Offer input slider/box, seller counter-offer display, patience indicator, and `WalkedAway` lockout state.
- [ ] `W2-CORE-01` `[CORE]` **Week 2 Marketplace Integration Playtest**

---

## Week 3 — Workbench Tactility
- [ ] `W3-GAMEPLAY-01` `[GAMEPLAY]` **Physical Workbench Rig Mounting**
  - **Owns:** `Workspace/Workbench`, `ServerScriptService/Systems/WorkbenchRigManager`
  - **Scope:** Mount selected `RigData` as an inspectable `Desktop` or `Laptop` rig assembly on the workbench with removable panel/cover state.
- [ ] `W3-GAMEPLAY-02` `[GAMEPLAY]` **Dust Cleaning & Thermal Paste Systems**
  - **Owns:** `ServerScriptService/Systems/CleaningToolSystem`
  - **Scope:** Physical interaction for clearing `Dusty` grime and applying thermal paste for `DryThermalPaste`, backed by `RepairPart`.
- [ ] `W3-GAMEPLAY-03` `[GAMEPLAY]` **Diagnostic Scanner, Cable Reseating & Part Swapping**
  - **Owns:** `ServerScriptService/Systems/DiagnosticToolSystem`
  - **Scope:** Scanner tool reveals `HiddenDefects` / `HiddenJackpot`; cable snap fixes `LooseCable`; slot click swaps `DeadPart` via `SwapPart`.
- [ ] `W3-UI-01` `[UI]` **Workbench Tool Belt & Diagnostic Overlay**
  - **Owns:** `ReplicatedStorage/UI/WorkbenchToolsHUD`
  - **Scope:** Tool selection bar (Screwdriver, Air Duster, Thermal Paste, Diagnostic Scanner) and live part/defect readout overlay.
- [ ] `W3-CORE-01` `[CORE]` **Week 3 Workbench Tactility Integration Playtest**

---

## Week 4 — Meta, Persistence & Polish
- [ ] `W4-CORE-01` `[CORE]` **DataStore / ProfileStore Persistence in `SessionStore`**
  - **Owns:** `ServerScriptService/Core/SessionStore`
  - **Scope:** Persist `Cash`, `OwnedRigs`, `SpareParts`, and tool unlocks under `"User_" .. player.UserId` with `{ player.UserId }` RTBF tags and `BindToClose`.
- [ ] `W4-GAMEPLAY-01` `[GAMEPLAY]` **Tool & Hardware Upgrade Shop System**
  - **Owns:** `ServerScriptService/Systems/UpgradeShopService`
  - **Scope:** Server-validated purchase of Duster, Thermal Kit, Scanner, and Spare Parts stock.
- [ ] `W4-GAMEPLAY-02` `[GAMEPLAY]` **RGB Lighting Mod & Valuation Boost**
  - **Owns:** `ServerScriptService/Systems/RgbModSystem`
  - **Scope:** Apply optional RGB upgrade to repaired rigs for `+10%–15%` resale value boost.
- [ ] `W4-UI-01` `[UI]` **Upgrade & Spare Parts Shop UI**
  - **Owns:** `ReplicatedStorage/UI/ShopView`
  - **Scope:** Clean catalog view for buying spare parts by `PartTier`/`FormFactor` and unlocking workbench tool upgrades.
- [ ] `W4-GAMEPLAY-03` `[GAMEPLAY]` **Audio API (`AudioPlayer`/`AudioEmitter`/`Wire`) & Repair VFX Polish**
  - **Owns:** `ServerScriptService/Systems/WorkbenchAudioVfx`, `Workspace/Workbench`
  - **Scope:** Spatial 3D screw/air-duster/POST-beep audio via modern Audio API and subtle spark/dust particles.
- [ ] `W4-CORE-02` `[CORE]` **Week 4 Release QA Playtest & Final Save**
