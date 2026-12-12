# Architecture — Flip My PC!

High-level client/server data flow, Explorer hierarchy, and module dependency rules for **Flip My PC!**.

---

## 1. Client / Server Data Flow

All economy, listing generation, haggling, diagnostics, repairs, valuations, and buyer offers run server-authoritatively inside `ServerScriptService/Systems`.

```text
[Client UI] (StarterGui / ReplicatedStorage/UI / StarterPlayerScripts)
   │
   │  InvokeServer(...) via ReplicatedStorage/Remotes (12 RemoteFunctions)
   ▼
[ServerScriptService/Systems/Bootstrap]
   ├── MarketplaceService     (Listings, NPC Haggling, Rig Purchase)
   ├── WorkbenchService       (Mount Rig, Diagnostic, Repairs, Swap, RGB, 3D Rig Render)
   ├── ShopAndResaleService   (Spare Parts/Tool Shop, Resale Listings, Timed Buyer Offers)
   ├── ValuationService       (Condition & Resale Value Formula)
   └── DataService            (DataStoreService + In-Memory Fallback + State Broadcast)
   │
   │  FireClient(player, ...) via PlayerStateUpdated / BuyerOfferReceived / NotificationEvent
   ▼
[Client UI] updates HUD, Marketplace, Workbench, Shop, and Sale Offer modals
```

---

## 2. Studio Explorer Hierarchy

```text
DataModel
├── ReplicatedStorage
│   ├── Shared
│   │   ├── Contracts              (ModuleScript — locked types, enums, Remote names)
│   │   └── PartCatalog            (ModuleScript — 37 parts across 5 tiers + 4 tool upgrades)
│   ├── Remotes
│   │   ├── GetInitialState        (RemoteFunction)
│   │   ├── GetListings            (RemoteFunction)
│   │   ├── NegotiateOffer         (RemoteFunction)
│   │   ├── BuyListing             (RemoteFunction)
│   │   ├── SelectWorkbenchRig     (RemoteFunction)
│   │   ├── RunDiagnostic          (RemoteFunction)
│   │   ├── PerformRepairAction    (RemoteFunction)
│   │   ├── SwapPart               (RemoteFunction)
│   │   ├── InstallRGB             (RemoteFunction)
│   │   ├── BuyShopItem            (RemoteFunction)
│   │   ├── ListRigForSale         (RemoteFunction)
│   │   ├── RespondToBuyerOffer    (RemoteFunction)
│   │   ├── PlayerStateUpdated     (RemoteEvent)
│   │   ├── BuyerOfferReceived     (RemoteEvent)
│   │   └── NotificationEvent      (RemoteEvent)
│   └── UI                         ([UI] Client view modules)
├── ServerScriptService
│   └── Systems
│       ├── DataService            (ModuleScript)
│       ├── ValuationService       (ModuleScript)
│       ├── MarketplaceService     (ModuleScript)
│       ├── WorkbenchService       (ModuleScript)
│       ├── ShopAndResaleService   (ModuleScript)
│       └── Bootstrap              (Script)
├── Workspace
│   ├── SpawnLocation
│   ├── Workbench                  (Bench, ESDMat, Lamp, RigAnchor, CameraAnchor, ProximityPrompt, ActiveRigModel)
│   └── Workshop                   (GarageShell, WallPegboard, CornerStorageRack, MarketplaceDesk, PartsShelf)
└── Lighting                       (Future/ShadowMap indoor lighting, tuned Bloom)
```

---

## 3. World Prompt Attributes
All 3 workshop `ProximityPrompt`s (and their parent station containers) carry an `InteractionType` string attribute:
- `"Marketplace"` -> `Workspace/Workshop/MarketplaceDesk`
- `"Workbench"` -> `Workspace/Workbench`
- `"Shop"` -> `Workspace/Workshop/PartsShelf`
