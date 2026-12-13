# FABLE_HANDOFF.md — Flip My PC! Overnight Engineering Briefing

Welcome to **Flip My PC!** (*dosetap Studios*), **Claude Fable**. Everything in the Studio Team Create place (`Flip a PC!`, `placeId: 97365109683320`) is **live, saved, and playtest-verified with zero errors**. Your mission today is to elevate this clean foundation into a high-craft game: replace the greybox map/garage/ByteCenter blockouts with rich 3D art, overhaul the basic UI into final polished visuals, and expand gameplay depth.

---

## 1. Overnight Studio Audit Log

### Kept From Opus's Earlier Session
- **`ServerStorage._MapBuildKit.Kit`** (`ModuleScript`): Edit-time color palette, material map, and `B` part-builder utility. Untouched and ready for your map-building scripts!
- **`ServerStorage._WorldBackup_2026-12-12`**: Snapshot backup of an earlier single-garage build. Kept untouched in `ServerStorage`.

### Built & Verified Tonight
- **8-Plot Tycoon Blockout + Street + Central `ByteCenter` Store** (`Workspace/Plots/Plot_1..8`, `Workspace/MapBlockout`, `Workspace/MainStore`, `Workspace/LobbySpawn`, `Lighting`).
- **Locked Shared Contracts & Catalog** (`ReplicatedStorage/Shared/Contracts`, `ReplicatedStorage/Shared/PartCatalog` with **37 parody parts** across 5 tiers `Junk -> Mythic` + **4 upgradeable tools**, and **16 Remotes** in `ReplicatedStorage/Remotes`).
- **7 Modular `--!strict` Server Systems (`ServerScriptService/Systems`):**
  - `PlotService`, `DataService`, `DeliveryService`, `MarketplaceService`, `WorkbenchService`, `ValuationService`, `StoreAndResaleService`, wired via `Bootstrap`.
- **Native iOS Smartphone & Client UI (`ReplicatedStorage/UI` + `StarterPlayerScripts/ClientBootstrap`):**
  - `PhoneTheme`, `RigThumbnail` (studio-lit 3D `ViewportFrame`s), `PhoneIcons` (`CanvasGroup`-masked squircle icons & adaptive Light/Dark StatusBar), `PhoneSettingsStore`, `PhoneChatStore`.
  - 4 focused apps (zero duplicates, zero filler): `PhoneAppMarketplace`, `PhoneAppMessages`, `PhoneAppMaps` (live 2D dynamic map + Quick Travel), `PhoneAppSettings`.
  - `PhoneController` (Flipper Wallet widget + 3-app dock), `HudController`, `ToastController`, `WorkbenchUI`, `StoreUI`, `UITheme`, `ClientBootstrap`.

---

## 2. Current Playable Core Loop (Verified End-to-End)

1. **Join & Plot Assignment:** Joining auto-claims the first open `Plot_1..8`, updates `Anchors/OwnerSign`, sets `player:SetAttribute("PlotIndex", idx)`, and spawns the player inside their garage facing the Workbench.
2. **Smartphone (`[Tab]` or bottom-right button):** Open **Bloxbook Marketplace** -> browse 8–10 sketchy PC/laptop listings (~14% chance of a **Hidden Jackpot** `HighEnd`/`Mythic` part inside a cheap dusty rig) -> haggle with NPC sellers (patience bar + archetype replies + ghosting) -> **Buy**.
3. **Physical Delivery Loop:** Buying spawns a tiny cardboard `DeliveryBox_*` (with gold `Highlight` + `BillboardGui`) at `Plot_X/Anchors/DeliveryDropZone` right outside the player's front door. Only the plot owner can trigger `"Pick Up Package"`, which equips a `CarryBox` `Tool` in their hands.
4. **Workbench Refurbish:** Interacting with `Plot_X/Anchors/Workbench` while holding `CarryBox` invokes `DeliverBoxToWorkbench`, removes the tool, mounts the rig onto `RigAnchor`, and spawns a live 3D `ActiveRigModel` in `Plot_X/Runtime/`. `WorkbenchUI` tweens the camera to `CameraAnchor` and supports `RunDiagnostic`, `UnscrewPanel`, `BlowDust`, `ApplyThermalPaste`, `ReseatCable`, `SwapPart`, and `InstallRGB`.
5. **Resale & Buyer Offers:** Listing a rig on the Phone (`My Sales`) clears it from the workbench and triggers timed NPC `BuyerOffer`s every 8–15s (`Accept`, `Counter`, `Decline`), paying out Cash, Reputation, Flips Completed, and Level ups.
6. **ByteCenter Hardware Store:** Walking down the street to `MainStore` (**ByteCenter**) and interacting with any of the 4 aisle prompts (`GPU_Aisle`, `CPU_RAM_Aisle`, `Storage_PSU_Aisle`, `Tools_RGB_Counter`) opens `StoreUI` filtered to that aisle for spare parts and tool upgrades.

---

## 3. Exact Map Polish Guide for Fable (`Visuals/` vs `Anchors/`)

See [[01-Architecture/WORLD_ANCHORS|WORLD_ANCHORS.md]] for the full node list.
- **Upgrading Plots (`Plot_1` -> `Plot_8`):**
  1. Redesign **`Plot_1/Visuals/`** into a cozy high-craft garage (brick/drywall textures, tool pegboards, roll-up door frames, detailed wooden/steel workbench, subtle decor, warm spot lighting). You can use `ServerStorage._MapBuildKit.Kit`!
  2. Adjust `Plot_1/Anchors/Workbench/RigAnchor`, `CameraAnchor`, `OwnerSign`, `DeliveryDropZone`, and `SpawnPoint` CFrames only if your new workbench height/doorway position moves—keep exact names and attributes!
  3. Clone your finished `Visuals/` (and relative `Anchors/` offsets) across `Plot_2..Plot_8` using the exact same plot origins (`X = -38/+38`, `Z = 105, 60, 15, -30`, `Yaw = +90/-90`).
- **Upgrading `ByteCenter` (`Workspace/MainStore`):**
  - Replace `MainStore/Visuals/` with Micro Center-inspired retail art: glass storefront & automatic sliding-door look, bright retail signage, locked GPU display cages, motherboard/CPU wall racks, illuminated `Tools & RGB` tech bar, checkout registers, and parking lot landscaping.
  - Keep `MainStore/Anchors/{GPU_Aisle, CPU_RAM_Aisle, Storage_PSU_Aisle, Tools_RGB_Counter}` and their `ProximityPrompt` attributes (`InteractionType = "Store"`, `StoreCategory`) aligned to each section.
- **Upgrading 3D Rigs & Delivery Boxes:**
  - `WorkbenchService.RenderRig` builds `ActiveRigModel` procedurally on `RigAnchor` and `DeliveryService.createGroundBox` builds `DeliveryBox_*` on `DeliveryDropZone`. Both are clean single functions ready for higher-detail meshes/fans/heatpipes/cables.

---

## 4. Exact UI Polish Guide for Fable

All client UI lives in `ReplicatedStorage/UI/*` and `StarterPlayerScripts/ClientBootstrap`:
- **Smartphone (`PhoneController` + `PhoneTheme` + `PhoneApp*`) is already rebuilt in native iOS Light Mode:**
  - `PhoneIcons.AssetIdOverrides` lets you hot-swap any `rbxassetid://` PNG icons in one line; otherwise icons render cleanly inside `CanvasGroup` squircles (`0.22`).
  - `RigThumbnail` renders live 3D `ViewportFrame`s for Marketplace cards, Listing Detail, and Selling rows.
  - `PhoneAppMaps` dynamically reads `Workspace/Plots` and `Workspace/MainStore` bounding boxes—as you upgrade the 3D map, the live 2D map updates automatically!
- **Remaining UI ready for your polish (`WorkbenchUI`, `StoreUI`, `HudController`):**
  - `WorkbenchUI` and `StoreUI` still use `UITheme.luau` dark panels; you can restyle them to match your visual polish without touching any server script or remote signature.

---

## 5. High-Impact Gameplay Depth Ideas for Tomorrow

1. **Interactive Repair Minigames:** Turn `UnscrewPanel` (click 4 corner screws), `BlowDust` (hold/drag compressed air nozzle over dust spots), and `ApplyThermalPaste` (draw/dot thermal paste on CPU IHS) into tactile 3D/UI interactions before firing `PerformRepairAction`.
2. **3D Clickable Parts on the Workbench:** Add `ClickDetector` or raycast hover tooltips directly onto `ActiveRigModel` parts (`GPU`, `CPU`, `RAM`, `PSU`, `Cooling`) so clicking a glowing red broken part selects that slot in `WorkbenchUI`.
3. **Garage Progression & Decor Unlocks:** Let players spend Cash/Level on `Plot_X/Visuals` upgrades (dual-bench, neon wall signs, display shelf for trophy Mythic builds, faster delivery drone/van).
4. **Daily ByteCenter Restocks & Market Trends:** Add timed `"GPU Shortage (+25% GPU resale)"` or `"ByteCenter Flash Sale (-15%)"` server multipliers.
5. **Social / Visiting Plots:** Allow players to walk into neighbors' garages and inspect their mounted `ActiveRigModel` or display shelf.

---

## 6. Known Quirks & Edge Cases (Save Time Tomorrow!)

1. **Studio MCP `execute_luau` Module Cache:** When running Studio MCP `execute_luau` snippets during a playtest, `execute_luau` runs in its own plugin/command VM—so `require(ServerScriptService.Systems.PlotService)` inside `execute_luau` creates a separate module table instance rather than reading the live game's module upvalues. **Always test live gameplay via Client `RemoteFunction:InvokeServer(...)` or instance attributes (`OwnerUserId`, `PlotIndex`)** rather than inspecting server module upvalues from `execute_luau`.
2. **Studio DataStore Access:** By default in Studio, `DataStoreService` returns `502: StudioAccessToApisNotAllowed`. `DataService` catches this gracefully and uses in-memory session storage (printing an informational line, zero yellow warnings). Enable *Game Settings -> Security -> Enable Studio Access to API Services* when ready to test real DataStore persistence.
3. **Marketplace `NegotiateOffer` vs `ListRigForSale`:** Note the intentional two-sided economy:
   - **Buying (`MarketplaceService`):** `NegotiateOffer` & `BuyListing` use `ListingData`.
   - **Selling (`StoreAndResaleService`):** `ListRigForSale` & `RespondToBuyerOffer` use `ActiveSale` + `BuyerOffer`.
4. **`WorkbenchUI` Camera Restoration:** `ClientBootstrap` restores `CameraType.Custom` on `Escape`, `Exit Workbench`, and `CharacterRemoving`. If you add custom camera transitions, always preserve that cleanup guard.
