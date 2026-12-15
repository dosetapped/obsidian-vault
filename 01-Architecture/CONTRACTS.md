# Contracts — Flip My PC!

Canonical reference matching `ReplicatedStorage.Shared.Contracts` and `ReplicatedStorage.Shared.PartCatalog`.

---

## 1. Remotes (`ReplicatedStorage/Remotes` — 34 Total)

All Remote names are exported on `Contracts.Remotes`.

### `RemoteFunction`s (27)
| Name | Parameters | Return (`ActionResult`) |
| :--- | :--- | :--- |
| `GetInitialState` | `()` | `Data: PlayerState` |
| `GetListings` | `(forceRefresh: boolean?)` | `Data: { ListingData }` (includes `XRay` when `XRayScanner` pass is owned) |
| `NegotiateOffer` | `(listingId: string, offerAmount: number)` | `Data: { Listing: ListingData, Accepted: boolean }` |
| `BuyListing` | `(listingId: string)` | `Data: RigData` (spawns `DeliveryBox` or auto-unpacks with `ExpressDelivery`) |
| `DeliverBoxToWorkbench` | `(rigId: string?)` | `Data: RigData` (consumes `CarryBox`, adds rig, renders on `RigAnchor`) |
| `SelectWorkbenchRig` | `(rigId: string?)` | `Data: RigData?` |
| `RunDiagnostic` | `(rigId: string?)` | `Data: RigData` (triggers `"Jackpot"` toast if hidden jackpot exists) |
| `PerformRepairAction` | `(rigId: string?, action: RepairAction)` (also accepts `(action)`) | `Data: RigData` |
| `SwapPart` | `(rigId: string?, category: PartCategory?, sparePartId: string)` | `Data: RigData` |
| `InstallRGB` | `(rigId: string?)` | `Data: RigData` |
| `BuyShopItem` | `(itemType: "Part" \| "Tool"?, itemId: string)` | `Data: PartInstance \| { ToolId: string, Level: number }` (applies Flash Sale + VIP discounts) |
| `ListRigForSale` | `(rigId: string?, askingPrice: number?)` | `Data: ActiveSale` (enforces `GarageTier` + VIP listing slot cap) |
| `RespondToBuyerOffer` | `(saleId: string, decision: "Accept" \| "Decline" \| "Counter", counterPrice: number?)` | `Data: { SoldPrice: number, Profit: number, RepGained: number, FirstFlipBonus: number }?` |
| `SkipOnboarding` | `()` | Marks `OnboardingSkipped = true`, `OnboardingCompleted = true`, `OnboardingStep = 8` |
| `GetAuctionState` | `()` | `Data: AuctionState` |
| `PlaceAuctionBid` | `(amount: number)` | `Data: AuctionState` (escrows bid, refunds outbid player, anti-snipe reset) |
| `TriggerStudioAuction` | `()` | Studio-only trigger to start a live Storage Auction immediately |
| `GetLiveEvents` | `()` | `Data: LiveEventsSnapshot` (`FlashSale` + `MarketDemand`) |
| `GetGamepasses` | `()` | `Data: { Passes, IsStudio }` |
| `PromptGamepassPurchase` | `(passKey: string)` | Opens Roblox `PromptGamePassPurchase` for configured Creator Hub ID |
| `ToggleStudioGamepass` | `(passKey: string)` | Studio-only toggle to test any gamepass perk live |
| `PromptDevProductPurchase` | `(productKey: string)` | Opens Roblox `PromptProductPurchase` for repeatable Dev Products (`ProcessReceipt` backed) |
| `TestStudioDevProduct` | `(productKey: string)` | Studio-only repeatable grant for testing Dev Products without spending Robux |
| `UpgradeGarage` | `()` | Upgrades `GarageTier` (1..4) and refreshes runtime visual upgrades |
| `SetShowcaseRig` | `(rigId: string)` | Sets the 3D rig displayed on the Tier 2+ Showcase Pedestal |
| `GetNeighborPlots` | `()` | `Data: { NeighborPlotInfo }` |
| `LikeNeighborPlot` | `(plotIndex: number)` | Increments neighbor's `GarageLikes` (+5 Rep, 1 like per neighbor per session) |

### `RemoteEvent`s (7)
| Name | Direction | Payload |
| :--- | :--- | :--- |
| `PlayerStateUpdated` | Server -> Client | `PlayerState` |
| `BuyerOfferReceived` | Server -> Client | `{ SaleId: string, RigId: string, RigName: string, Offer: BuyerOffer }` |
| `NotificationEvent` | Server -> Client | `{ Type: "Info" \| "Success" \| "Warning" \| "Error" \| "Jackpot", Title: string, Message: string }` |
| `PlaySoundEvent` | Server -> Client | `SoundEventPayload` (`{ Key: string, Position: Vector3?, Range: number?, Overrides: { Volume: number?, Pitch: number? }? }`) |
| `ReportOnboardingClientStep` | Client -> Server | `stepKey: "OpenPhone" \| "OpenMarketplace"` (strictly server-validated for Step 1 only) |
| `AuctionStateUpdated` | Server -> Client | `AuctionState` |
| `LiveEventsUpdated` | Server -> Client | `LiveEventsSnapshot` |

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

- `PartInstance`: `{ Id, CatalogId, Name, Category, Tier, BaseValue, IsBroken, IsJackpot, IsNew? }` (`IsNew = true` on ByteCenter & Store Crate/Pack parts grants `1.85x` BaseValue + `+5%` Custom Build bonus per Budget+ part, max `+25%`)
- `RigData`: `{ Id, Name, FormFactor, Condition, IsDiagnosed, PanelOpen, DustLevel, HasThermalPaste, HasRGB, Parts, Defects, PurchasePrice, EstimatedValue, ListedForSale }`
- `ListingData`: `{ Id, SellerName, Archetype, Title, Description, FormFactor, AskingPrice, CurrentOfferPrice, Patience, MaxPatience, IsGhosted, RiskHint, RigPreviewColor, IsStarterListing? }`
- `BuyerOffer`: `{ OfferId, BuyerName, Message, OfferPrice, IsLowball }`
- `ActiveSale`: `{ SaleId, RigId, RigName, AskingPrice, EstimatedValue, PendingOffer }`
- `PlayerState`: `{ Cash, Reputation, Level, FlipsCompleted, TotalProfit, PlotIndex?, PendingDeliveries?, OwnedRigs, ActiveWorkbenchRigId?, SpareParts, OwnedTools, ActiveSales, OnboardingStep, OnboardingCompleted, OnboardingSkipped }`
- `ActionResult`: `{ Success, Message, Data? }`
- `SoundEventPayload`: `{ Key, Position?, Range?, Overrides?: { Volume?, Pitch? } }`

### Onboarding Funnel Steps (`Contracts.OnboardingSteps` — 9 Steps)
1. `OpenPhone` — Open Smartphone (`[P]` or Hotbar slot)
2. `BuyFirstPC` — Buy a PC on Bloxbook Marketplace (curated `$65` `"Neighbor's Dusty Starter PC"` with dead Junk GPU injected at top)
3. `PickupBox` — Pick up the delivery box outside your garage door (3D floor-skimming trail)
4. `UnpackAtBench` — Carry box to Workbench to unpack (3D floor trail)
5. `RepairRig` — Unscrew panel, run diagnostic scan (reveals dead red GPU), blow dust & apply paste
6. `BuyNewPart` — Follow 3D floor trail / Maps to ByteCenter (`NEW = 2x $` pill badge) & buy brand-new GPU (`Nvidya GTX 1650 Twin` shows `New PC value: +$208+`)
7. `InstallNewPart` — Return to Workbench → `Parts` tab & install brand-new GPU (`+$214+!` live preview + animated `+$XXX NEW PART!` Value Jump burst + `1 NEW +5%` pill)
8. `ListRig` — Open Phone → Marketplace → Selling & publish upgraded PC
9. `AcceptOffer` — Open Messages & accept fast (4–5.5s) profitable buyer offer praising the new GPU (`+$50` First Flip Bonus + confetti burst)
10. Completed (`OnboardingCompleted = true`, `OnboardingStep = 10`; returning players with `FlipsCompleted > 0` auto-marked completed)

---

## 3. `PartCatalog` Summary
- **37 Parody Parts** across `CPU` (6), `GPU` (6), `RAM` (5), `Storage` (5), `PSU` (5), `Motherboard` (5), `Cooling` (5) and tiers `Junk`, `Budget`, `MidRange`, `HighEnd`, `Mythic`.
- **4 Upgradeable Tools** (`ElectricScrewdriver`, `AirCompressor`, `ProScanner`, `RGBKit`), Levels 1–3.
