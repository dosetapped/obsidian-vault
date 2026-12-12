# AGENTS.md — Flip My PC! Master Collaboration Rules

Master operating rules for all Gemini and Claude agents collaborating on **Flip My PC!** via Roblox Team Create, local Studio MCP, and this Git-backed Obsidian vault.

---

## 1. Strict Domain Ownership Table

Agents **must never** create, edit, rename, or delete scripts or instances outside their assigned domain.

| Role Tag | Agent Role | Owned Studio Paths | Owned Vault / Ops Scope |
| :--- | :--- | :--- | :--- |
| `[CORE]` | Lead Architect & Orchestrator | `ReplicatedStorage/Shared`<br>`ReplicatedStorage/Remotes`<br>`ServerScriptService/Core` | Vault architecture & contracts, `TASKS.md`, integration playtests, `save_place` |
| `[UI]` | UI Worker | `StarterGui`<br>`ReplicatedStorage/UI`<br>`StarterPlayer/StarterPlayerScripts/UI` | UI modules, HUD, marketplace & workbench views |
| `[GAMEPLAY]` | Gameplay Worker | `ServerScriptService/Systems`<br>`Workspace/Workbench` | Marketplace, repair, economy, and physical workbench systems |

Cross-domain changes (new remotes, new `Contracts` fields, shared catalog additions) must be requested as a `[CORE]` ticket rather than improvised by a worker.

---

## 2. Team Create Discipline

- **One focused `ModuleScript` per feature:** Keep scripts small and single-purpose (e.g., `MarketplaceService`, `RepairService`, `MarketplaceView`, `WorkbenchView`) to prevent Team Create script-lock collisions when multiple agents work concurrently.
- **Pull / inspect before editing:** Always inspect current Studio hierarchy (`search_game_tree` / `script_read`) and `git pull` vault docs before starting a ticket.
- **Do not leave dead stubs or scratch scripts** inside shared folders.

---

## 3. Contract-First Rule

- **Single source of truth:** `ReplicatedStorage.Shared.Contracts` and [[01-Architecture/CONTRACTS|CONTRACTS.md]].
- **Never invent** Remote names, `PartCategory`, `PartTier`, `DefectType`, `FormFactor`, `RigData` fields, or `ListingData` fields outside `Contracts`.
- Always resolve Remote instances by looking up `Contracts.Remotes.<Key>` inside `ReplicatedStorage.Remotes` (never hardcode raw string literals for remote names).
- All server `RemoteFunction` handlers must validate client arguments on the server, never trust client-supplied prices or ownership, and return `ActionResult<T>`.

---

## 4. Playtest & Save Discipline

- Workers (`[UI]` and `[GAMEPLAY]`) **do not** run `start_stop_play` (`playtest`) or `save_place` without coordinating with `[CORE]`.
- `[CORE]` owns integration playtest verification, console error audits, and Team Create `save_place` checkpoints.

---

## 5. Luau Code Style & Modern Engine Standards

- **Strict typing:** Every `.luau` / Studio script **must** begin with `--!strict` on line 1.
- **Static `require` paths:** Use direct dot paths (e.g., `require(ReplicatedStorage.Shared.Contracts)`) so Luau's strict typechecker resolves exported types; never pass `WaitForChild(...)` directly into `require(...)`.
- **Clean, self-documenting code:** Do not add unnecessary comments explaining obvious statements. Use concise, descriptive identifiers and small helper functions.
- **Modern Roblox APIs:**
  - Use `task.wait`, `task.spawn`, `task.defer`, `task.delay` (never legacy `wait`/`spawn`/`delay`).
  - Use the modern Roblox Audio API (`AudioPlayer`, `AudioEmitter`, `AudioListener`, `Wire`, `AudioDeviceOutput`) for new Week 4 audio.
  - Use `User_{UserId}` DataStore keys and `{ player.UserId }` userIds metadata for automated RTBF compliance in Week 4.
