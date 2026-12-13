# Audio Upload Checklist (`dosetapped/assets` -> **dosetap Studios**)

Every entry in `ReplicatedStorage.Shared.SoundRegistry` already uses a **verified public Roblox asset ID** (37/37 unique IDs preloaded in Playtest with `TimeLength > 0` and zero 403/load errors).

Use this checklist whenever you want to replace the public fallbacks below with custom uploads from `https://github.com/dosetapped/assets` into the **dosetap Studios** Roblox Group.

> **Hot-Swap Steps:**
> 1. Upload the listed source file to Creator Hub under the **dosetap Studios** Group (so Team Create & live servers both have permission).
> 2. Copy the new `rbxassetid://<ID>`.
> 3. Replace the `Id` string for that key in `ReplicatedStorage.Shared.SoundRegistry` (adjust `Pitch` / `Volume` back to `1.0` / desired mix if the fallback had pitch tuning).

---

## 1. Direct Public `dosetapped/assets` IDs (Already Exact Match — No Upload Needed)

| `SoundRegistry` Key | Active Public ID | Matching `dosetapped/assets` File |
| :--- | :--- | :--- |
| `UI_Hover` | `rbxassetid://10066936758` | `UI_Notifications/RBLX UI Hover 02 (SFX)_10066936758.ogg` |
| `UI_Click` | `rbxassetid://10128760939` | `UI_Notifications/RBLX UI Select 01 (SFX)_10128760939.ogg` |
| `UI_Tab` | `rbxassetid://9117027976` | `UI_Notifications/Moviola Toggle Switch Single Clicks Sharp 1 (SFX)_9117027976.ogg` |
| `UI_ToggleOn` | `rbxassetid://9119720940` | `UI_Notifications/Switches Clicks Buttons Various Versions 7 (SFX)_9119720940.ogg` |
| `UI_ToggleOff` | `rbxassetid://9119720940` | `UI_Notifications/Switches Clicks Buttons Various Versions 7 (SFX)_9119720940.ogg` |
| `UI_InputFocus` | `rbxassetid://10066936758` | `UI_Notifications/RBLX UI Hover 02 (SFX)_10066936758.ogg` |
| `Phone_Open` | `rbxassetid://10128766965` | `UI_Notifications/RBLX UI Swipe (SFX)_10128766965.ogg` |
| `Phone_Close` | `rbxassetid://10128766965` | `UI_Notifications/RBLX UI Swipe (SFX)_10128766965.ogg` |
| `App_Open` | `rbxassetid://9119668788` | `UI_Notifications/Suction Pop 1 (SFX)_9119668788.ogg` |
| `App_Close` | `rbxassetid://9119668788` | `UI_Notifications/Suction Pop 1 (SFX)_9119668788.ogg` |
| `Market_Refresh` | `rbxassetid://9120742716` | `UI_Notifications/Whoosh Thick Quick Multiple Variations 2 (SFX)_9120742716.ogg` |
| `Chat_Send` | `rbxassetid://9113263454` | `UI_Notifications/Balloon Pop 1 (SFX)_9113263454.ogg` |
| `Chat_PatienceLow` | `rbxassetid://9119144736` | `UI_Notifications/Single Tone Single High Pitch Beep Tones 3 (SFX)_9119144736.ogg` |
| `Chat_Ghosted` | `rbxassetid://9125925576` | `UI_Notifications/Servo Shut Off Giant Machine Mechanical Quic (SFX)_9125925576.ogg` |
| `Teleport_Whoosh` | `rbxassetid://9125626602` | `UI_Notifications/Light Cone Suck Synth And Reverse Cymbal Bui (SFX)_9125626602.ogg` |
| `Workbench_Open` | `rbxassetid://9125610263` | `Movement_Vehicles/Hydraulic Hatch Vehicle Rear Open Click Whoo (SFX)_9125610263.ogg` |
| `Workbench_Close` | `rbxassetid://9125610263` | `Movement_Vehicles/Hydraulic Hatch Vehicle Rear Open Click Whoo (SFX)_9125610263.ogg` |
| `Workbench_SelectRig` | `rbxassetid://9116908179` | `Combat_Impacts/Metal Whomps Deep Pounding Impacts 10 (SFX)_9116908179.ogg` |
| `Repair_ScanStart` | `rbxassetid://9114279576` | `SciFi_Magic_Abilities/Electronic Beeps Alien Birds Chirps 5 (SFX)_9114279576.ogg` |
| `Repair_ScanComplete` | `rbxassetid://9119540621` | `UI_Notifications/Squelch Beep Futuristic Synth Beep 5 (SFX)_9119540621.ogg` |
| `Repair_InstallRGB` | `rbxassetid://9125980459` | `SciFi_Magic_Abilities/Spaceship Pre Blast Electric Charge Up Buzzy (SFX)_9125980459.ogg` |

---

## 2. Public Fallback IDs Awaiting Custom Upload to `dosetap Studios`

These roles currently run on tuned verified public Roblox audio IDs because the matching file in `dosetapped/assets` either has no Roblox asset ID (`assets/sounds/music.ogg`) or references a private/third-party ID that cannot load without re-upload to the group.

| `SoundRegistry` Key | Current Verified Fallback ID | Target `dosetapped/assets` Source File | Status |
| :--- | :--- | :--- | :--- |
| `UI_Back` | `rbxassetid://85269525701599` | `UI_Notifications/Menu Close_6698737249.ogg` | `[ ]` Upload if desired |
| `UI_SliderTick` | `rbxassetid://10066936758` | `UI_Notifications/defaulttick (1)_140038336899239.ogg` | `[ ]` Upload if desired |
| `UI_Error` | `rbxassetid://9113085764` | `UI_Notifications/error_1388726556.ogg` | `[ ]` Upload if desired |
| `UI_Toast` | `rbxassetid://105394025391340` | `UI_Notifications/notification_6044781309.ogg` | `[ ]` Upload if desired |
| `Market_OrderPlaced` | `rbxassetid://105394025391340` | `UI_Notifications/confirm_76817312724578.ogg` | `[ ]` Upload if desired |
| `Market_ListedForSale` | `rbxassetid://111664801112913` | `UI_Notifications/Task Completed 1_135426918846633.ogg` | `[ ]` Upload if desired |
| `Chat_Receive` | `rbxassetid://127898526237925` | `UI_Notifications/pop_4676738150.ogg` | `[ ]` Upload if desired |
| `Offer_Received` | `rbxassetid://87197772183227` | `UI_Notifications/popup notification_71450094482101.ogg` | `[ ]` Upload if desired |
| `Offer_Declined` | `rbxassetid://10128766965` | `UI_Notifications/ui_dissapear_137957059235157.ogg` | `[ ]` Upload if desired |
| `Sale_KaChing` | `rbxassetid://134810204798705` | `UI_Notifications/Collecting-Money_7437419566.ogg` | `[ ]` Upload if desired |
| `Sale_Shimmer` | `rbxassetid://9116421550` | `UI_Notifications/pickup_collect_4612375802.ogg` | `[ ]` Upload if desired |
| `Cash_Tick` | `rbxassetid://10066936758` | `UI_Notifications/Time Tick_4621722813.ogg` | `[ ]` Upload if desired |
| `Level_Up` | `rbxassetid://93219962075549` | `Music_Stingers/Victory_83643468144269.ogg` | `[ ]` Upload if desired |
| `Delivery_Doorbell` | `rbxassetid://1840084286` | `UI_Notifications/BBN-UI_cooldown-done_SFX_96231734520561.ogg` | `[ ]` Upload if desired |
| `Delivery_BoxDrop` | `rbxassetid://9113722147` | `Combat_Impacts/Thud Sound Effect_3626698892.ogg` | `[ ]` Upload if desired |
| `Box_Pickup` | `rbxassetid://9113577920` | `UI_Notifications/MGSV Box Equip_5989298194.ogg` | `[ ]` Upload if desired |
| `Box_Unpack` | `rbxassetid://9113826024` | `Combat_Impacts/Thud Sound Effect_3626698892.ogg` | `[ ]` Upload if desired |
| `Repair_Unscrew` | `rbxassetid://9119004165` | `Ambience_Background/Drill Loop_199754867.ogg` | `[ ]` Upload if desired |
| `Jackpot_Reveal` | `rbxassetid://73774648241042` | `UI_Notifications/Audio_BIGWINS_17338158649.ogg` | `[ ]` Upload if desired |
| `Repair_BlowDust` | `rbxassetid://9113046025` | `Combat_Impacts/Nail Gun Large Pneumatic Air Bursts 3 (SFX)_9117049383.ogg` | `[ ]` Upload if desired |
| `Repair_ThermalPaste` | `rbxassetid://9120626244` | `UI_Notifications/Suction Pop 1 (SFX)_9119668788.ogg` | `[ ]` Upload if desired |
| `Repair_ReseatCable` | `rbxassetid://9119314420` | `UI_Notifications/Poppy Playtime plug cable 2_77515099019542.ogg` | `[ ]` Upload if desired |
| `Repair_SwapPart` | `rbxassetid://75351185811385` | `UI_Notifications/equipment sound_1334782302.ogg` | `[ ]` Upload if desired |
| `Store_Open` | `rbxassetid://109459976848278` | `UI_Notifications/ui_appear_115916891254154.ogg` | `[ ]` Upload if desired |
| `Store_BuyPart` | `rbxassetid://9119144736` | `UI_Notifications/inside_menu_purchase_104198313490477.ogg` | `[ ]` Upload if desired |
| `Store_BuyTool` | `rbxassetid://87197772183227` | `SciFi_Magic_Abilities/power up sfx_9065783664.ogg` | `[ ]` Upload if desired |
| `Music_Background` | `rbxassetid://1843057480` | `assets/sounds/music.ogg` | `[ ]` Upload custom track |
