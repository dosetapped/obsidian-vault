# CLAUDE.md — Agent Entry Pointer

Before reading or modifying any Roblox Studio instances or vault files for **Flip My PC!**:

1. Read [[AGENTS|AGENTS.md]] for strict domain ownership, Team Create script-lock discipline, and `--!strict` Luau rules.
2. Read [[01-Architecture/CONTRACTS|01-Architecture/CONTRACTS.md]] (and `ReplicatedStorage.Shared.Contracts`) before touching any Remote, part type, rig field, or listing field.
3. Check [[01-Architecture/ARCHITECTURE|01-Architecture/ARCHITECTURE.md]] and [[TASKS|TASKS.md]] for your assigned `[CORE]`, `[UI]`, or `[GAMEPLAY]` ticket boundaries.

Do **not** edit scripts outside your assigned domain, do **not** invent uncontracted Remotes or fields, and do **not** run Studio playtests (`start_stop_play`) without `[CORE]` coordination.
