# AGENTS.md — Flip My PC! Master Engineering Rules

Universal rules for all AI agents (Claude Opus, Claude Fable, Gemini) collaborating on **Flip My PC!** via Roblox Team Create, local Studio MCP, and this Git-backed Obsidian vault.

---

## 1. The Golden Rule: `Visuals/` vs. `Anchors/` Separation

When upgrading the 8-plot tycoon map or **ByteCenter** store:
- **Safe to replace freely:** `Plot_X/Visuals/*` and `MainStore/Visuals/*`.
- **NEVER rename, delete, or break attributes on:** `Plot_X/Anchors/*`, `MainStore/Anchors/*`, or `Plot_X/Runtime`.
- See [[01-Architecture/WORLD_ANCHORS|WORLD_ANCHORS.md]] for every required child name, `ProximityPrompt` attribute, and `CFrame` expectation.

---

## 2. Logic vs. Presentation (UI & World)

- **UI styling belongs in `ReplicatedStorage/UI/UITheme`:** Controllers (`HudController`, `PhoneController`, `WorkbenchUI`, `StoreUI`, `ToastController`) handle state binding and remote calls; `UITheme` owns colors, fonts, radii, and factories.
- **Edit-time build utility:** Opus's `ServerStorage._MapBuildKit.Kit` is preserved in `ServerStorage` for edit-time map building (`execute_luau`); never require it at runtime.
- **Keep backup intact:** `ServerStorage._WorldBackup_2026-12-12` holds an earlier single-garage snapshot; do not delete without explicit user approval.

---

## 3. Contract-First & Remote Discipline

- **Single source of truth:** `ReplicatedStorage.Shared.Contracts` and [[01-Architecture/CONTRACTS|CONTRACTS.md]].
- Always reference Remotes via `Contracts.Remotes.<Name>` inside `ReplicatedStorage/Remotes`.
- Never invent uncontracted `RigData`, `ListingData`, `PlayerState`, or `PartInstance` fields without updating `Contracts` first.
- Every server `RemoteFunction` handler in `ServerScriptService/Systems/Bootstrap` runs inside `pcall` and returns `ActionResult` (`{ Success, Message, Data? }`).

---

## 4. Luau Code Style & Modern Roblox Standards

- **Strict typing:** Every script **must** start with `--!strict` on line 1.
- **Static `require` paths:** Always use direct dot paths (`require(ReplicatedStorage.Shared.Contracts)`), never `WaitForChild(...)` inside `require(...)`.
- **Zero-warning Output:** Keep Studio Output clean of red errors and yellow warnings during playtests (`print` informational Studio fallbacks rather than `warn`ing on expected Studio API blocks).
- **Modern Roblox APIs:** Use `task.*`, `User_{UserId}` DataStore keys with `{ player.UserId }` RTBF tags, and the modern Roblox Audio API (`AudioPlayer`, `AudioEmitter`, `Wire`) for new SFX.
