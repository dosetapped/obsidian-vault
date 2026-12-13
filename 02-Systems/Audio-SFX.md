# Audio & SFX System — Flip My PC!

Canonical reference for `SoundService`, `ReplicatedStorage.Shared.SoundRegistry`, `ReplicatedStorage.UI.AudioController`, `ServerScriptService.Systems.AudioService`, and `ReplicatedStorage.Remotes.PlaySoundEvent` (Studio v47).

---

## 1. Architecture & Settings Wiring

### `SoundService` Hierarchy
- `SoundService.Master` (`SoundGroup`, default `Volume = 1.0`)
  - `UI` (`SoundGroup`, default `Volume = 0.85`)
  - `SFX` (`SoundGroup`, default `Volume = 0.85`)
  - `Music` (`SoundGroup`, default `Volume = 0.70`)
  - `Ambience` (`SoundGroup`, default `Volume = 0.56`)

`ReplicatedStorage.UI.PhoneSettingsStore` writes directly to `SoundService.Master` (`Master Volume`) and its child groups (`Music` toggle + slider, `Sound Effects` toggle + slider controlling `UI`, `SFX`, and `Ambience`).

### Client Engine (`ReplicatedStorage.UI.AudioController`)
- `AudioController.Init()`: preloads all unique IDs from `SoundRegistry.GetAllUniqueIds()` via `ContentProvider:PreloadAsync`, starts looping `Music_Background` in the `Music` group, and binds `PlaySoundEvent.OnClientEvent`.
- `AudioController.PlayUI(key, overrides?)`: plays a 2D `Sound` routed to the spec's `SoundGroup`, applying `Pitch +/- PitchJitter`, per-key `Cooldown` throttling, max 4 concurrent voices per key, `MaxDuration` fade-outs, optional `LayerKey` / `LayerDelay` secondary chime/thud, and automatic cleanup on `.Ended`.
- `AudioController.Play3D(key, target, overrides?)`: creates a temporary non-colliding `Part` under `Workspace.CurrentCamera.TempClientAudio` anchored at `Vector3` / `BasePart.Position` (`RollOffMaxDistance` from spec or override), cleans up automatically on `.Ended`. Keeps `Workspace` map geometry and `Lighting` untouched.
- `AudioController.AutoBindUI(root)`: scans existing and dynamically added (`DescendantAdded`) `GuiButton` and `TextBox` instances inside `PlayerGui`:
  - Skips buttons with attribute `SilentUI = true`.
  - Binds `MouseEnter` -> `UI_Hover` and `MouseButton1Down` -> `ClickSound` attribute (or `UI_Click` default).
  - Binds `TextBox.Focused` -> `UI_InputFocus`.

### Server Bridge (`ServerScriptService.Systems.AudioService`)
- `AudioService.PlayForPlayer(player, key, overrides?)`: fires `PlaySoundEvent` to a single player.
- `AudioService.PlayInWorld(key, position, range?, overrides?)`: fires `PlaySoundEvent` to all clients with world coordinates for spatialized 3D playback (`Delivery_Doorbell`, `Delivery_BoxDrop`, `Box_Pickup`, `Box_Unpack`).

---

## 2. Complete `SoundRegistry` Catalog (48 Role Keys, 37 Unique IDs)

### A. UI, Hotbar & Phone Haptics
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UI_Hover` | `rbxassetid://10066936758` | `UI` | `0.14` | `1.08` | `0.04` | `Cooldown=0.045` |
| `UI_Click` | `rbxassetid://10128760939` | `UI` | `0.36` | `1.02` | `0.04` | `Cooldown=0.05` |
| `UI_Back` | `rbxassetid://85269525701599` | `UI` | `0.32` | `1.00` | `0.03` | `Cooldown=0.06` |
| `UI_Tab` | `rbxassetid://9117027976` | `UI` | `0.34` | `1.18` | `0.04` | `Cooldown=0.06`, `MaxDuration=0.25` |
| `UI_ToggleOn` | `rbxassetid://9119720940` | `UI` | `0.40` | `1.22` | `0.02` | `MaxDuration=0.28` |
| `UI_ToggleOff` | `rbxassetid://9119720940` | `UI` | `0.36` | `0.86` | `0.02` | `MaxDuration=0.28` |
| `UI_SliderTick` | `rbxassetid://10066936758` | `UI` | `0.18` | `1.32` | `0.03` | `Cooldown=0.07` |
| `UI_InputFocus` | `rbxassetid://10066936758` | `UI` | `0.20` | `0.95` | `0.02` | `Cooldown=0.08` |
| `UI_Error` | `rbxassetid://9113085764` | `UI` | `0.30` | `0.82` | `0.02` | `Cooldown=0.15`, `MaxDuration=0.32` |
| `UI_Toast` | `rbxassetid://105394025391340` | `UI` | `0.28` | `1.06` | `0.03` | `Cooldown=0.18` |
| `Phone_Open` | `rbxassetid://10128766965` | `UI` | `0.42` | `1.12` | `0.02` | `Cooldown=0.12` |
| `Phone_Close` | `rbxassetid://10128766965` | `UI` | `0.36` | `0.84` | `0.02` | `Cooldown=0.12` |
| `App_Open` | `rbxassetid://9119668788` | `UI` | `0.34` | `1.22` | `0.03` | `MaxDuration=0.35` |
| `App_Close` | `rbxassetid://9119668788` | `UI` | `0.28` | `0.88` | `0.03` | `MaxDuration=0.35` |

### B. Bloxbook Marketplace & Messages
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Market_Refresh` | `rbxassetid://9120742716` | `UI` | `0.30` | `1.35` | `0.04` | `MaxDuration=0.40` |
| `Market_OrderPlaced` | `rbxassetid://105394025391340` | `SFX` | `0.50` | `1.04` | `0.02` | Checkout chime |
| `Market_ListedForSale` | `rbxassetid://111664801112913` | `SFX` | `0.48` | `1.06` | `0.02` | Listing posted |
| `Chat_Send` | `rbxassetid://9113263454` | `UI` | `0.34` | `1.45` | `0.04` | `MaxDuration=0.25` |
| `Chat_Receive` | `rbxassetid://127898526237925` | `UI` | `0.40` | `1.04` | `0.03` | Seller reply pop |
| `Chat_PatienceLow` | `rbxassetid://9119144736` | `UI` | `0.36` | `0.78` | `0.02` | `MaxDuration=0.45` |
| `Chat_Ghosted` | `rbxassetid://9125925576` | `UI` | `0.44` | `0.85` | `0.02` | `MaxDuration=0.75` |
| `Offer_Received` | `rbxassetid://87197772183227` | `SFX` | `0.48` | `1.12` | `0.02` | Incoming buyer offer |
| `Offer_Declined` | `rbxassetid://10128766965` | `UI` | `0.32` | `0.72` | `0.03` | Offer dismissed |
| `Sale_KaChing` | `rbxassetid://134810204798705` | `SFX` | `0.62` | `1.02` | `0.02` | `LayerKey="Sale_Shimmer"`, `LayerDelay=0.08` |
| `Sale_Shimmer` | `rbxassetid://9116421550` | `SFX` | `0.30` | `1.30` | `0.03` | `MaxDuration=0.75` |

### C. Maps, Teleport & Progression
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Teleport_Whoosh` | `rbxassetid://9125626602` | `SFX` | `0.46` | `1.28` | `0.03` | `MaxDuration=0.85` |
| `Cash_Tick` | `rbxassetid://10066936758` | `UI` | `0.14` | `1.55` | `0.05` | `Cooldown=0.055` |
| `Level_Up` | `rbxassetid://93219962075549` | `SFX` | `0.64` | `1.00` | `0.00` | Level-up fanfare |

### D. Front-Door Delivery & CarryBox (3D + 2D)
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Delivery_Doorbell` | `rbxassetid://1840084286` | `SFX` | `0.60` | `1.00` | `0.00` | `RollOffMaxDistance=75` |
| `Delivery_BoxDrop` | `rbxassetid://9113722147` | `SFX` | `0.62` | `1.02` | `0.04` | `MaxDuration=0.95`, `RollOffMaxDistance=65` |
| `Box_Pickup` | `rbxassetid://9113577920` | `SFX` | `0.58` | `1.10` | `0.04` | `MaxDuration=0.75`, `RollOffMaxDistance=55` |
| `Box_Unpack` | `rbxassetid://9113826024` | `SFX` | `0.62` | `1.05` | `0.04` | `MaxDuration=0.60`, `RollOffMaxDistance=55`, `LayerKey="Delivery_BoxDrop"`, `LayerDelay=0.18` |

### E. Interactive Workbench Refurbishment
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Workbench_Open` | `rbxassetid://9125610263` | `UI` | `0.40` | `1.22` | `0.02` | `MaxDuration=0.65` |
| `Workbench_Close` | `rbxassetid://9125610263` | `UI` | `0.34` | `0.86` | `0.02` | `MaxDuration=0.55` |
| `Workbench_SelectRig` | `rbxassetid://9116908179` | `SFX` | `0.48` | `1.25` | `0.04` | `MaxDuration=0.45`, `RollOffMaxDistance=50` |
| `Repair_Unscrew` | `rbxassetid://9119004165` | `SFX` | `0.56` | `1.15` | `0.04` | `MaxDuration=0.95`, `RollOffMaxDistance=55` |
| `Repair_ScanStart` | `rbxassetid://9114279576` | `SFX` | `0.42` | `1.12` | `0.03` | `MaxDuration=0.65`, `RollOffMaxDistance=50` |
| `Repair_ScanComplete` | `rbxassetid://9119540621` | `SFX` | `0.48` | `1.15` | `0.02` | `MaxDuration=0.60`, `RollOffMaxDistance=50` |
| `Jackpot_Reveal` | `rbxassetid://73774648241042` | `SFX` | `0.72` | `1.00` | `0.00` | `LayerKey="Sale_Shimmer"`, `LayerDelay=0.05` |
| `Repair_BlowDust` | `rbxassetid://9113046025` | `SFX` | `0.62` | `1.06` | `0.05` | `RollOffMaxDistance=55` |
| `Repair_ThermalPaste` | `rbxassetid://9120626244` | `SFX` | `0.54` | `1.18` | `0.04` | `MaxDuration=0.55`, `RollOffMaxDistance=45` |
| `Repair_ReseatCable` | `rbxassetid://9119314420` | `SFX` | `0.58` | `1.22` | `0.04` | `MaxDuration=0.45`, `RollOffMaxDistance=45` |
| `Repair_SwapPart` | `rbxassetid://75351185811385` | `SFX` | `0.56` | `1.04` | `0.03` | `RollOffMaxDistance=50` |
| `Repair_InstallRGB` | `rbxassetid://9125980459` | `SFX` | `0.54` | `1.22` | `0.02` | `MaxDuration=1.05`, `RollOffMaxDistance=55`, `LayerKey="Sale_Shimmer"`, `LayerDelay=0.25` |

### F. ByteCenter Hardware Store & Background Music
| Key | Asset ID | Group | Vol | Pitch | Jitter | Notes / Options |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Store_Open` | `rbxassetid://109459976848278` | `SFX` | `0.42` | `1.15` | `0.02` | `MaxDuration=1.0` |
| `Store_BuyPart` | `rbxassetid://9119144736` | `SFX` | `0.46` | `1.42` | `0.03` | `MaxDuration=0.28`, `LayerKey="Market_OrderPlaced"`, `LayerDelay=0.09` |
| `Store_BuyTool` | `rbxassetid://87197772183227` | `SFX` | `0.58` | `1.02` | `0.02` | Tool upgrade chime |
| `Music_Background` | `rbxassetid://1843057480` | `Music` | `0.18` | `1.00` | `0.00` | `Looped=true` (`51.5s`) |
