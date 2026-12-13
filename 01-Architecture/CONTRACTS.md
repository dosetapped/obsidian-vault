# Contracts — Flip My PC!

Canonical reference matching `ReplicatedStorage.Shared.Contracts` and `ReplicatedStorage.Shared.PartCatalog`.

---

## 1. Remotes (`ReplicatedStorage/Remotes` — 19 Total)

All Remote names are exported on `Contracts.Remotes`.

### `RemoteFunction`s (14)
| Name | Parameters | Return (`ActionResult`) |
| :--- | :--- | :--- |
| `GetInitialState` | `()` | `Data: PlayerState` |
| `GetListings` | `(forceRefresh: boolean?)` | `Data: { ListingData }` |
| `NegotiateOffer` | `(listingId: string, offerAmount: number)` | `Data: { Listing: ListingData, Accepted: boolean }` |
| `BuyListing` | `(listingId: string)` | `Data: RigData` (also spawns `DeliveryBox` at `DeliveryDropZone`) |
| `DeliverBoxToWorkbench` | `(rigId: string?)` | `Data: RigData` (consumes `CarryBox`, adds rig, renders on `RigAnchor`) |
| `SelectWorkbenchRig` | `(rigId: string?)` | `Data: RigData?` |
| `RunDiagnostic` | `(rigId: string?)` | `Data: RigData` (triggers `"Jackpot"` toast if hidden jackpot exists) |
| `PerformRepairAction` | `(rigId: string?, action: RepairAction)` (also accepts `(action)`) | `Data: RigData` |
| `SwapPart` | `(rigId: string?, category: PartCategory?, sparePartId: string)` | `Data: RigData` |
| `InstallRGB` | `(rigId: string?)` | `Data: RigData` |
| `BuyShopItem` | `(itemType: "Part" \| "Tool"?, itemId: string)` | `Data: PartInstance \| { ToolId: string, Level: number }` |
| `ListRigForSale` | `(rigId: string?, askingPrice: number?)` | `Data: ActiveSale` |
| `RespondToBuyerOffer` | `(saleId: string, decision: "Accept" \| "Decline" \| "Counter", counterPrice: number?)` | `Data: { SoldPrice: number, Profit: number, RepGained: number, FirstFlipBonus: number }?` |
| `SkipOnboarding` | `()` | Marks `OnboardingSkipped = true`, `OnboardingCompleted = true`, `OnboardingStep = 8` |

### `RemoteEvent`s (5)
| Name | Direction | Payload |
| :--- | :--- | :--- |
| `PlayerStateUpdated` | Server -> Client | `PlayerState` |
| `BuyerOfferReceived` | Server -> Client | `{ SaleId: string, RigId: string, RigName: string, Offer: BuyerOffer }` |
| `NotificationEvent` | Server -> Client | `{ Type: "Info" \| "Success" \| "Warning" \| "Error" \| "Jackpot", Title: string, Message: string }` |
| `PlaySoundEvent` | Server -> Client | `SoundEventPayload` (`{ Key: string, Position: Vector3?, Range: number?, Overrides: { Volume: number?, Pitch: number? }? }`) |
| `ReportOnboardingClientStep` | Client -> Server | `stepKey: "OpenPhone" \| "OpenMarketplace"` (strictly server-validated for Step 1 only) |

---

## 2. Locked Schemas (`ReplicatedStorage.Shared.Contracts`)

```luau
export type FormFactor = "Desktop" | "Laptop"
export type PartCategory = "CPU" | "GPU" | "RAM" | "Storage" | "PSU" | "Motherboard" | "Cooling"
export type PartTier = "Junk" | "Budget" | "MidRange" | "HighEnd" | "Mythic"
export type RepairAction = "UnscrewPanel" | "BlowDust" | "ApplyThermalPaste" | "ReseatCable"
export type DefectType = "PanelSealed" | "HeavyDust" | "DryThermalPaste" | "LooseCable" | "DeadPart"
export type SellerArchetype = "CluelessParent" | "FirmScalper" | "DesperateGamer" | "OfficeLiquidator"
export type StoreCategory = "GPU" | "CoreParts" | "StoragePSU" | "ToolsRGB" | "All"
```

- `PartInstance`: `{ Id, CatalogId, Name, Category, Tier, BaseValue, IsBroken, IsJackpot }`
- `RigData`: `{ Id, Name, FormFactor, Condition, IsDiagnosed, PanelOpen, DustLevel, HasThermalPaste, HasRGB, Parts, Defects, PurchasePrice, EstimatedValue, ListedForSale }`
- `ListingData`: `{ Id, SellerName, Archetype, Title, Description, FormFactor, AskingPrice, CurrentOfferPrice, Patience, MaxPatience, IsGhosted, RiskHint, RigPreviewColor, IsStarterListing? }`
- `BuyerOffer`: `{ OfferId, BuyerName, Message, OfferPrice, IsLowball }`
- `ActiveSale`: `{ SaleId, RigId, RigName, AskingPrice, EstimatedValue, PendingOffer }`
- `PlayerState`: `{ Cash, Reputation, Level, FlipsCompleted, TotalProfit, PlotIndex?, PendingDeliveries?, OwnedRigs, ActiveWorkbenchRigId?, SpareParts, OwnedTools, ActiveSales, OnboardingStep, OnboardingCompleted, OnboardingSkipped }`
- `ActionResult`: `{ Success, Message, Data? }`
- `SoundEventPayload`: `{ Key, Position?, Range?, Overrides?: { Volume?, Pitch? } }`

### Onboarding Funnel Steps (`Contracts.OnboardingSteps`)
1. `OpenPhone` — Open Smartphone (`[P]` or Hotbar slot)
2. `BuyFirstPC` — Buy a PC on Bloxbook Marketplace (curated `$65` `"Neighbor's Dusty Starter PC"` injected at top)
3. `PickupBox` — Pick up the delivery box outside your garage door (3D client Waypoint Beam)
4. `UnpackAtBench` — Carry box to Workbench to unpack (3D client Waypoint Beam)
5. `RepairRig` — Unscrew panel, run diagnostic scan & repair all defects on the bench
6. `ListRig` — Open Phone → Marketplace → Selling & publish repaired PC
7. `AcceptOffer` — Open Messages & accept guaranteed fast (4–6s) profitable buyer offer (`+$50` First Flip Bonus)
8. Completed (`OnboardingCompleted = true`, `OnboardingStep = 8`; returning players with `FlipsCompleted > 0` auto-marked completed)

---

## 3. `PartCatalog` Summary
- **37 Parody Parts** across `CPU` (6), `GPU` (6), `RAM` (5), `Storage` (5), `PSU` (5), `Motherboard` (5), `Cooling` (5) and tiers `Junk`, `Budget`, `MidRange`, `HighEnd`, `Mythic`.
- **4 Upgradeable Tools** (`ElectricScrewdriver`, `AirCompressor`, `ProScanner`, `RGBKit`), Levels 1–3.
