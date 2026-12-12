# World Anchors — `Workspace` Scripted Hierarchy Contract

This document defines every physical node, attribute, and `CFrame` expectation that server and client scripts depend on. **Never rename, remove, or strip attributes from `Anchors/` or `Runtime/`.** Visual geometry under `Visuals/` can be replaced freely.

---

## 1. Top-Level `Workspace` Layout

```text
Workspace
├── Baseplate          (Grass ground, top Y = 0)
├── LobbySpawn         (SpawnLocation at 0, 0.2, 134 — fallback if all 8 plots full)
├── MapBlockout        (Street, sidewalks, crosswalk, ByteCenter plaza — safe to restyle)
├── Plots              (Folder containing Plot_1 through Plot_8)
│   ├── Plot_1         (West side: X = -38, Z = 105, Yaw = +90° facing +X street)
│   ├── Plot_2         (West side: X = -38, Z = 60,  Yaw = +90°)
│   ├── Plot_3         (West side: X = -38, Z = 15,  Yaw = +90°)
│   ├── Plot_4         (West side: X = -38, Z = -30, Yaw = +90°)
│   ├── Plot_5         (East side: X = +38, Z = 105, Yaw = -90° facing -X street)
│   ├── Plot_6         (East side: X = +38, Z = 60,  Yaw = -90°)
│   ├── Plot_7         (East side: X = +38, Z = 15,  Yaw = -90°)
│   └── Plot_8         (East side: X = +38, Z = -30, Yaw = -90°)
└── MainStore          (Central ByteCenter hardware store at 0, 0, -116 facing +Z)
```

---

## 2. Player Plot Hierarchy (`Workspace/Plots/Plot_X`)

Every `Plot_X` (`Model`) carries attributes:
- `PlotIndex: number` (`1..8`)
- `OwnerUserId: number` (`0` when unclaimed, `player.UserId` when claimed)

```text
Plot_X (Model)
├── Visuals/                 (Folder — SAFE FOR FABLE TO REPLACE COMPLETELY)
│   ├── PlotPad, Driveway, GarageFloor
│   ├── BackWall, LeftWall, RightWall, FrontWallLeft, FrontWallRight, FrontHeader, Roof
│   ├── CeilingLight_-10, CeilingLight_0
│   └── WorkbenchTopMesh, WorkbenchBaseMesh, ESDMatMesh
├── Anchors/                 (Folder — DO NOT RENAME OR REMOVE CHILDREN)
│   ├── SpawnPoint           (Part: invisible, CanCollide=false; owner spawns & respawns here)
│   ├── OwnerSign            (Part: contains SurfaceGui -> TextLabel named "OwnerLabel")
│   ├── DeliveryDropZone     (Part: outside front door; attribute DropRadius = 4)
│   └── Workbench            (Part: tabletop height pad; contains ProximityPrompt)
│       ├── RigAnchor        (Part: exact CFrame where ActiveRigModel spawns; +Z faces player)
│       ├── CameraAnchor     (Part: CFrame.lookAt used by WorkbenchUI camera tween)
│       └── ProximityPrompt  (Attributes: InteractionType = "Workbench", PlotIndex = X)
└── Runtime/                 (Folder — server spawns DeliveryBox_* and ActiveRigModel here)
```

### Alignment Expectations
- `Anchors/Workbench/RigAnchor.CFrame`: `Y` should sit directly on top of your new `WorkbenchTopMesh` ESD mat (`Y ≈ 3.58` relative to plot floor `0.5`), with `+Z` pointing toward the garage doorway.
- `Anchors/Workbench/CameraAnchor.CFrame`: `CFrame.lookAt` positioned ~4.4 studs in front of `RigAnchor` and ~1.6 studs above tabletop height so the center viewport frames the 3D PC between `WorkbenchUI`'s left & right sidebars.
- `Anchors/DeliveryDropZone`: Keep `CanCollide = false` (or flush with driveway) right outside the garage doorway so `DeliveryService` spawns `DeliveryBox_*` cleanly in sight of the player.

---

## 3. Central Hardware Store (`Workspace/MainStore`)

```text
MainStore (Model — ByteCenter at 0, 0, -116)
├── Visuals/                 (Folder — SAFE FOR FABLE TO REPLACE COMPLETELY)
│   └── StoreFloor, walls, roof, ByteCenterSign, StoreLEDs, aisle shelves
└── Anchors/                 (Folder — DO NOT RENAME OR STRIP ATTRIBUTES)
    ├── GPU_Aisle            (Part + ProximityPrompt: InteractionType="Store", StoreCategory="GPU")
    ├── CPU_RAM_Aisle        (Part + ProximityPrompt: InteractionType="Store", StoreCategory="CoreParts")
    ├── Storage_PSU_Aisle    (Part + ProximityPrompt: InteractionType="Store", StoreCategory="StoragePSU")
    └── Tools_RGB_Counter    (Part + ProximityPrompt: InteractionType="Store", StoreCategory="ToolsRGB")
```

When moving shelves inside `MainStore/Visuals/`, keep each `MainStore/Anchors/*` Part and its `ProximityPrompt` aligned with the corresponding aisle/counter.
