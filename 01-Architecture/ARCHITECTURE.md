# Architecture — Flip My PC!

High-level runtime topology, Explorer layout, and module dependency rules for **Flip My PC!**.

---

## 1. Client / Server Data Flow

All economy, ownership, listing generation, repair validation, and pricing live strictly on the server.

```text
[Client UI] (StarterPlayerScripts/UI & ReplicatedStorage/UI)
   │
   │  InvokeServer(...) via ReplicatedStorage/Remotes (RemoteFunctions)
   ▼
[Server Gameplay Systems] (ServerScriptService/Systems/*)
   │  1. Validate player, inputs, ownership, and PartCatalog compatibility
   │  2. Mutate player Cash, OwnedRigs, SpareParts via SessionStore
   ▼
[SessionStore] (ServerScriptService/Core/SessionStore)
   │
   │  FireClient(player, clonedSnapshot) via PlayerStateUpdated (RemoteEvent)
   ▼
[Client UI] updates HUD, Rig Inventory, and Workbench views reactively
```

### Security Boundary
- Clients **never** write `Cash`, `OwnedRigs`, `SpareParts`, `EstimatedValue`, or `Condition`.
- `GetListings` returns sanitized client-safe listing payloads: server-only secrets (`MinAcceptablePrice` and unrevealed `HiddenDefects`) are stripped or redacted before crossing the network.

---

## 2. Studio Explorer Hierarchy

```text
DataModel
├── ReplicatedStorage
│   ├── Shared                  [CORE]
│   │   ├── Contracts           (ModuleScript — types, enums, Remote names)
│   │   └── PartCatalog         (ModuleScript — 14+ starter parts & lookup helpers)
│   ├── Remotes                 [CORE]
│   │   ├── GetListings         (RemoteFunction)
│   │   ├── BuyListing          (RemoteFunction)
│   │   ├── NegotiateOffer      (RemoteFunction)
│   │   ├── RepairPart          (RemoteFunction)
│   │   ├── SwapPart            (RemoteFunction)
│   │   ├── ListRigForSale      (RemoteFunction)
│   │   └── PlayerStateUpdated  (RemoteEvent)
│   └── UI                      [UI] (Phase 1+ view modules & components)
├── ServerScriptService
│   ├── Core                    [CORE]
│   │   ├── Bootstrap           (Script — server startup & contract assertions)
│   │   └── SessionStore        (ModuleScript — swappable player state manager)
│   └── Systems                 [GAMEPLAY] (Phase 1+ MarketplaceService, RepairService, etc.)
├── StarterGui                  [UI] (Phase 1+ ScreenGuis)
├── StarterPlayer
│   └── StarterPlayerScripts
│       └── UI                  [UI] (Phase 1+ ClientBootstrap & controllers)
└── Workspace
    └── Workbench               [GAMEPLAY] (Phase 3+ physical bench & mounted rig)
```

---

## 3. Directed Acyclic Module Dependency Rules

Dependencies flow strictly downward; circular `require` chains are forbidden.

- `ReplicatedStorage.Shared.Contracts` -> *(no dependencies)*
- `ReplicatedStorage.Shared.PartCatalog` -> `Contracts`
- `ServerScriptService.Core.SessionStore` -> `Contracts`, `ReplicatedStorage.Remotes.PlayerStateUpdated`
- `ServerScriptService.Systems.*` -> `Contracts`, `PartCatalog`, `SessionStore`, `ReplicatedStorage.Remotes.*`
- `ReplicatedStorage.UI.*` -> `Contracts`, `PartCatalog`
- `StarterPlayerScripts.UI.*` -> `Contracts`, `PartCatalog`, `ReplicatedStorage.UI.*`, `ReplicatedStorage.Remotes.*`

`ServerScriptService.Core` must **never** `require` modules from `ServerScriptService.Systems` or `ReplicatedStorage.UI` (except `Systems` initialization hooks wired by `Systems` scripts or `Bootstrap` in later phases via explicit registration).

---

## 4. Swappable Persistence Boundary (`SessionStore`)

In Phases 0–3, `SessionStore` holds player state in memory (`Cash = 500`, `OwnedRigs = {}`, `SpareParts = {}`) and exposes immutable snapshot getters and validated mutators (`AddCash`, `SpendCash`, `AddRig`, `UpdateRig`, `RemoveRig`, `AddSparePart`, `ConsumeSparePart`).

In Week 4, `SessionStore` swaps its backing storage to `DataStoreService` / `ProfileStore` using `User_{UserId}` keys and `{ player.UserId }` RTBF tags without requiring any signature changes in `ServerScriptService.Systems.*`.
