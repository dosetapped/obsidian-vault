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
- **Unified Game-Wide UI/UX Overhaul (`ReplicatedStorage/UI` + `StarterPlayerScripts/ClientBootstrap`):**
  - `UITheme`, `UIComponents` (`CreateStripedHeader`, `CreateModalWindow`, `CreateGlossButton`, `SetGlossButtonColor`, `CreateCloseButton`, `CreateProgressBar`, `CreateTierCard`, `CreateOutlinedLabel`, vector icons), `HotbarController`, `HudController` (Left-Side Stats Panel), `ToastController`, `WorkbenchUI`, `StoreUI`.
  - `PhoneTheme`, `RigThumbnail` (studio-lit 3D `ViewportFrame`s), `PhoneIcons` (`CanvasGroup`-masked squircles w/ isolated `BgFill` gradients & adaptive Light/Dark StatusBar), `PhoneSettingsStore`, `PhoneChatStore`, `PhoneController` (`CanvasGroup` `PhoneScreen` with isolated `WallpaperFrame`, outer `PhoneCloseButton`, `0.6x28` Home bar, dynamic Flipper Wallet), and 4 apps (`PhoneAppMarketplace`, `PhoneAppMessages`, `PhoneAppMaps` updated for ring-road hub, `PhoneAppSettings`).

---

## 2. Current Playable Core Loop (Verified End-to-End)

1. **Join & Plot Assignment:** Joining auto-claims the first open `Plot_1..8`, updates `Anchors/OwnerSign`, sets `player:SetAttribute("PlotIndex", idx)`, and spawns the player inside their garage facing the Workbench.
2. **Smartphone (`[P]` or Hotbar Slot 1):** Open **Bloxbook Marketplace** -> browse 8–10 sketchy PC/laptop listings (~14% chance of a **Hidden Jackpot** `HighEnd`/`Mythic` part inside a cheap dusty rig) -> haggle with NPC sellers (patience bar + archetype replies + ghosting) -> **Buy**. (`[Tab]` stays bound to Roblox's default leaderboard; pressing `P` while typing in Search/Chat is ignored via `gameProcessedEvent`.)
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
- **Upgrading 3D Rigs, Interactive Workbench Tools & Delivery Boxes (`HardwareModelRegistry` Drop-In Pipeline):**
  - `ReplicatedStorage/Shared/HardwareModelRegistry` centralizes 3D mesh resolution and uniform slot fitting across **Claude's hands-on `ReplicatedStorage/Bench/BenchRig`** (Desktop case, glass side panel, motherboard, CPU, RAM x2, GPU, cooler, PSU, storage, laptop internal RAM/SSD/CPU, and animated hand tools `Screwdriver`, `AirCan`, `Syringe`), `WorkbenchService.RenderRig`, `DeliveryService` (both ground `DeliveryBox_*` and carried `CarryBox` tool), and `ReplicatedStorage/UI/RigThumbnail` (Phone Marketplace Browse/Detail/List/Selling 3D `ViewportFrame`s).
  - **How to add or swap any 3D Blender `.glb` model (zero script edits needed):**
    1. In Roblox Studio, run **File -> Import 3D** on the `.glb` files from `/Users/mikea/Desktop/flipapc/blender_exports/` (`01_Hardware/`, `02_Delivery/`, `03_GarageProps/Tool_*.glb`) or `/Users/mikea/Desktop/flipapc/assets/models/` so `MeshPart` + baked `SurfaceAppearance` PBR maps import intact.
    2. Move the imported `Model`s directly into **`ReplicatedStorage/Assets/HardwareModels`** keeping their filenames. Supported registry keys include both `./blender_exports/` names (`DesktopCase_MidTower`, `DesktopCase_GlassPanel`, `Laptop_Standard`, `Motherboard_ATX`, `CPU_Chip`, `RAM_Stick`, `PSU_Unit`, `Cooler_AirTower`, `SSD_NVMe`, `GenericGPU`, `DeliveryBox_Closed`, `DeliveryBox_Open`, `RetailBox_GPU`, `RetailBox_Hardware`, `Tool_CompressedAirCan`, `Tool_ElectricScrewdriver`, `Tool_ThermalPasteSyringe`, `Prop_ESDMat`) and `./assets/models/` names (`DOSETAP_RTX90X_GPU`, `GPU_Budget_DualFan`, `GPU_Junk_Office`, `PC_Case_MidTower`, `PC_Case_SidePanel_Glass`, `Motherboard_Gaming_ATX`, `CPU_Desktop_Processor`, `RAM_Gaming_RGB`, `Storage_NVMe_SSD`, `PSU_Modular_Flagship`, `CPU_Cooler_DualTower`, `Laptop_Gaming_Open`, `Delivery_Cardboard_Box`, `Tool_Air_Duster`, `Tool_Electric_Screwdriver`, `Tool_Thermal_Paste_Syringe`, `Tool_Diagnostic_Scanner`, `Tool_RGB_Kit_Box`).
  - **Resolution order:** Exact `CatalogModelMap[CatalogId]` -> direct template name -> `CategoryDefaults[category]` -> guarded keyword fallback (blocks cross-category collisions like `GlassPanel` vs `DesktopCase` or `RetailBox_GPU` vs `GPU`) -> clean primitive fallback if no mesh is imported yet.
  - **Automatic Normalization, Tool Tip Alignment & PBR Safety:** `Bootstrap` calls `HardwareModelRegistry.NormalizeAllTemplates()` on startup (`Anchored=true`, `CanCollide=false`, `Massless=true`, `PrimaryPart` set). `CloneAndFitToSlot` supports `PivotAt = "Center" | "Bottom" | "MinZ" | "AirCanNozzle"` so interactive tools align their exact working tip/straw to `CFrame.identity`. During `RunDiagnostic`, `ApplyDiagnosticState` attaches a red (`FillTransparency=0.72`) or gold jackpot (`0.76`) `Highlight` without ever overwriting `MeshPart.Color` on textured `SurfaceAppearance` meshes.

---

## 4. Exact UI Polish Guide for Fable

All client UI lives in `ReplicatedStorage/UI/*` and `StarterPlayerScripts/ClientBootstrap` (saved cleanly in Team Create v36):
- **Design System (`UITheme` + `UIComponents`):** Cohesive outlined cartoon-clean style (FredokaOne outlined titles, cyan diagonal-striped headers, coral `X` close buttons, dark-slate recessed trays, glossy 3D-lip buttons via `ButtonLabel`, and `Junk -> Mythic` rarity-gradient cards).
- **HUD & Modular Hotbar (`HudController` + `HotbarController`):** Left-Side Stats Panel (rolling yellow-lime Cash display + floating `+/-$X` popups, `LVL`/XP bar, `Plot #X` badge, clickable alert pill) and bottom-center modular hotbar (`Slot_Phone [P]` + dynamic Gold `Slot_CarryBox [2]`; extend via `HotbarController.RegisterSlot`).
- **Smartphone (`PhoneController` + `PhoneTheme` + `PhoneApp*`):**
  - `PhoneScreen` uses a `CanvasGroup` (`20px` `UICorner`) with `WallpaperFrame` separated inside so child UI and 3D `ViewportFrame`s render without corner clipping or gradient tinting.
  - All 4 apps provide 3 reliable exits (`< Home` / `< Back` top-left button, `0.6x28` Home Indicator bar, and outer `X` close button / `[P]` keybind) with a `28px` bottom safe area.
  - `PhoneAppMaps` dynamically renders `RingStreet` around `MainStore` + `Plot_1..8` bounding boxes and supports safe Quick Travel teleports.
- **`WorkbenchUI`, `StoreUI`, & `ToastController`:** Fully overhauled to match `UITheme`/`UIComponents` (animated diagnostic scan bar, 7-slot tier cards, `BYTECENTER` 2-col hardware catalog with tool level pips, and Mythic Jackpot toasts).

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
