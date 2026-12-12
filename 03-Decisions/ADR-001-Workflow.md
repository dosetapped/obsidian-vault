# ADR-001: Team Create + Local Studio MCP + Git-Backed Obsidian Vault

- **Status:** Accepted
- **Date:** 2026-12-12
- **Phase:** Phase 0

---

## Context
**Flip My PC!** is built collaboratively over ~4 weeks using multiple AI coding agents (Gemini and Claude) connected to a shared Roblox Team Create place through local Studio MCP servers, alongside a shared Markdown knowledge base.

Without strict boundaries, multi-agent Studio development causes:
1. Script-lock collisions in Team Create when two agents edit the same script.
2. Contract drift (UI inventing Remote names or Gameplay adding uncontracted `RigData` fields).
3. Broken main places when workers run overlapping playtests or edits outside their scope.

---

## Decision
1. **Strict 3-Domain Ownership Split:**
   - `[CORE]` owns `ReplicatedStorage/Shared`, `ReplicatedStorage/Remotes`, `ServerScriptService/Core`, vault docs, and integration playtests.
   - `[UI]` owns `StarterGui`, `ReplicatedStorage/UI`, and `StarterPlayer/StarterPlayerScripts/UI`.
   - `[GAMEPLAY]` owns `ServerScriptService/Systems` and `Workspace/Workbench`.
2. **One Focused `ModuleScript` per Feature:** Minimize file lock contention in Team Create and keep diffs small.
3. **Contract-First Synchronization:** `ReplicatedStorage/Shared/Contracts` and [[01-Architecture/CONTRACTS|CONTRACTS.md]] are the single source of truth for Remotes, enums, and schemas.
4. **Git-Backed Obsidian Vault (`dosetapped/obsidian-vault`):** Architecture docs, system specs, ADRs, and `TASKS.md` live in Git so every agent pulls the latest state before claiming a ticket.
5. **Orchestrator-Led Verification:** Workers build and lint within their domain; `[CORE]` runs `start_stop_play` integration playtests and `save_place`.

---

## Consequences
- Workers can build `[UI]` and `[GAMEPLAY]` tickets in parallel without stepping on each other's scripts.
- Any new Remote or shared type requires a lightweight `[CORE]` contract update first, preventing runtime mismatches.
- Phase 0 `SessionStore` isolates persistence behind a clean server API so Week 4 `DataStoreService` integration requires zero gameplay-system rewrites.
