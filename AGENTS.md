# AGENTS.md — Flip My PC! Master Collaboration Rules

Master operating rules for all Gemini and Claude agents collaborating on **Flip My PC!** (dosetap Studios) via Roblox Team Create, local Studio MCP, and this Git-backed Obsidian vault.

---

## 1. Strict Domain Ownership

Agents **must never** create, edit, rename, or delete scripts or instances outside their assigned domain.

| Role | Owned Studio Paths | Owned Vault / Ops Scope |
| :--- | :--- | :--- |
| **Lead Systems & World Engineer (`[CORE]` / `[GAMEPLAY]`)** | `ReplicatedStorage/Shared`<br>`ReplicatedStorage/Remotes`<br>`ServerScriptService`<br>`Workspace`<br>`Lighting` | Vault docs, `CONTRACTS.md`, `TASKS.md`, backend playtests, `save_place` |
| **Client UI Engineer (`[UI]`)** | `StarterGui`<br>`ReplicatedStorage/UI`<br>`StarterPlayer/StarterPlayerScripts` | Client HUD, Marketplace/Haggle modal, Workbench view, Shop & Resale view |

---

## 2. Team Create Discipline

- **One focused `ModuleScript` per system:** Keep scripts modular and single-purpose (`DataService`, `ValuationService`, `MarketplaceService`, `WorkbenchService`, `ShopAndResaleService`, `Bootstrap`) to avoid script-lock collisions.
- **Inspect before editing:** Always read `01-Architecture/CONTRACTS.md` and inspect Studio instances before modifying code.

---

## 3. Contract-First Rule

- **Single source of truth:** `ReplicatedStorage.Shared.Contracts` and [[01-Architecture/CONTRACTS|CONTRACTS.md]].
- **Never invent** Remote names, `PartCategory`, `PartTier`, `RepairAction`, `DefectType`, `SellerArchetype`, `RigData` fields, or `ListingData` fields outside `Contracts`.
- Always resolve Remote instances via `Contracts.Remotes.<Key>` inside `ReplicatedStorage.Remotes`.
- All `RemoteFunction` handlers must validate arguments defensively on the server and return `ActionResult`.

---

## 4. Luau Code Style & Modern Engine Standards

- **Strict typing:** Every script **must** begin with `--!strict` on line 1.
- **Static `require` paths:** Use direct dot paths (e.g., `require(ReplicatedStorage.Shared.Contracts)`), never `WaitForChild` inside `require(...)`.
- **Modern Roblox APIs:** Use `task.*`, `User_{UserId}` DataStore keys with `{ player.UserId }` RTBF userIds metadata, and modern Roblox Audio API (`AudioPlayer`, `AudioEmitter`, `Wire`) for future audio additions.
