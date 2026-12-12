# Economy & Progression

Balance targets, valuation math, upgrades, and persistence plan for **Flip My PC!**.

---

## 1. Starting State & Margins
- **Starting Cash:** `$500` (defined in `SessionStore`).
- **Expected Flip Margins (post-repair):**
  - `Junk` builds: `$60–$140` buy-in, `+25%` to `+45%` net margin after cleaning/paste.
  - `Budget` builds: `$180–$350` buy-in, `+30%` to `+50%` net margin.
  - `MidRange` builds: `$400–$700` buy-in, `+25%` to `+40%` net margin.
  - `HighEnd` builds: `$850+` buy-in, `+20%` to `+35%` net margin, plus high absolute profit.
- **`HiddenJackpot` Windfalls:** Unadvertised high-tier part inside a cheap listing can yield `2x–3x` return once diagnosed and cleaned.

---

## 2. Rig Valuation Formula
```text
BasePartsValue  = PartCatalog.CalculateBasePartsValue(rig.InstalledParts)
ConditionFactor = 0.35 + (0.65 * clamp(rig.Condition, 0, 1))
DefectPenalty   = product of active defect multipliers:
                  Dusty (0.90), DryThermalPaste (0.88), LooseCable (0.80), DeadPart (0.55)
BonusMultiplier = 1.00 (+0.20 if HiddenJackpot revealed; +0.10..0.15 for Week 4 RGB upgrade)

EstimatedValue  = math.round(BasePartsValue * ConditionFactor * DefectPenalty * BonusMultiplier)
```
When selling via `ListRigForSale`, buyers pay near `EstimatedValue` (capped around `1.10x` for high-ask patience checks; unreasonable asks fail or wait).

---

## 3. Progression & Tool Upgrades (Week 4)
- **Electric Air Duster:** Faster `Dusty` clearing on workbench.
- **Pro Thermal Kit:** Higher condition bonus from `DryThermalPaste` repairs.
- **Instant POST Scanner:** Reveals all `HiddenDefects` in one scan.
- **RGB Showcase Mod:** Unlocks optional RGB install for `+10%` to `+15%` `EstimatedValue` boost.

---

## 4. Week 4 DataStore Persistence Plan
`ServerScriptService/Core/SessionStore` will swap its in-memory table backing for `DataStoreService` (or `ProfileStore` backed by `DataStoreService`) while keeping its public Luau API unchanged:
- **Key Format:** `"User_" .. player.UserId` (automated Right-To-Be-Forgotten compliance).
- **RTBF UserIds Tagging:** Pass `{ player.UserId }` to `SetAsync` and return `{ player.UserId }` as the second return value from `UpdateAsync`.
- **Safety:** `pcall` retry wrappers, `game:BindToClose` flush, and schema `Version` field for safe migrations.
