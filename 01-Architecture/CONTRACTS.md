# Contracts — Flip My PC!

Canonical locked API, Remote, and Schema reference matching `ReplicatedStorage.Shared.Contracts` and `ReplicatedStorage.Shared.PartCatalog`.

---

## 1. Remotes (`ReplicatedStorage/Remotes`)

All Remote names are exported on `Contracts.Remotes`.

### `RemoteFunction`s (12)
| Name | Parameters | Return (`ActionResult`) |
| :--- | :--- | :--- |
| `GetInitialState` | `()` | `Data: PlayerState` |
| `GetListings` | `(forceRefresh: boolean?)` | `Data: { ListingData }` |
| `NegotiateOffer` | `(listingId: string, offerAmount: number)` | `Data: { Listing: ListingData, Accepted: boolean }` |
| `BuyListing` | `(listingId: string)` | `Data: RigData` |
| `SelectWorkbenchRig` | `(rigId: string?)` | `Data: RigData?` |
| `RunDiagnostic` | `(rigId: string?)` | `Data: RigData` |
| `PerformRepairAction` | `(rigId: string?, action: RepairAction)` (also accepts `(action)`) | `Data: RigData` |
| `SwapPart` | `(rigId: string?, category: PartCategory?, sparePartId: string)` (also accepts `(category, sparePartId)`) | `Data: RigData` |
| `InstallRGB` | `(rigId: string?)` | `Data: RigData` |
| `BuyShopItem` | `(itemType: "Part" \| "Tool"?, itemId: string)` (also accepts `(itemId)`) | `Data: PartInstance \| { ToolId: string, Level: number }` |
| `ListRigForSale` | `(rigId: string?, askingPrice: number?)` | `Data: ActiveSale` |
| `RespondToBuyerOffer` | `(saleId: string, decision: "Accept" \| "Decline" \| "Counter", counterPrice: number?)` | `Data: { SoldPrice: number, Profit: number, RepGained: number }?` |

### `RemoteEvent`s (3)
| Name | Direction | Payload |
| :--- | :--- | :--- |
| `PlayerStateUpdated` | Server -> Client | `PlayerState` |
| `BuyerOfferReceived` | Server -> Client | `{ SaleId: string, RigId: string, RigName: string, Offer: BuyerOffer }` |
| `NotificationEvent` | Server -> Client | `{ Type: "Info" \| "Success" \| "Warning" \| "Error" \| "Jackpot", Title: string, Message: string }` |

---

## 2. Locked Schemas (`ReplicatedStorage.Shared.Contracts`)

```luau
export type FormFactor = "Desktop" | "Laptop"
export type PartCategory = "CPU" | "GPU" | "RAM" | "Storage" | "PSU" | "Motherboard" | "Cooling"
export type PartTier = "Junk" | "Budget" | "MidRange" | "HighEnd" | "Mythic"
export type RepairAction = "UnscrewPanel" | "BlowDust" | "ApplyThermalPaste" | "ReseatCable"
export type DefectType = "PanelSealed" | "HeavyDust" | "DryThermalPaste" | "LooseCable" | "DeadPart"
export type SellerArchetype = "CluelessParent" | "FirmScalper" | "DesperateGamer" | "OfficeLiquidator"

export type PartInstance = {
	Id: string,
	CatalogId: string,
	Name: string,
	Category: PartCategory,
	Tier: PartTier,
	BaseValue: number,
	IsBroken: boolean,
	IsJackpot: boolean,
}

export type RigData = {
	Id: string,
	Name: string,
	FormFactor: "Desktop" | "Laptop",
	Condition: number,
	IsDiagnosed: boolean,
	PanelOpen: boolean,
	DustLevel: number,
	HasThermalPaste: boolean,
	HasRGB: boolean,
	Parts: { [PartCategory]: PartInstance },
	Defects: { DefectType },
	PurchasePrice: number,
	EstimatedValue: number,
	ListedForSale: boolean,
}

export type ListingData = {
	Id: string,
	SellerName: string,
	Archetype: SellerArchetype,
	Title: string,
	Description: string,
	FormFactor: "Desktop" | "Laptop",
	AskingPrice: number,
	CurrentOfferPrice: number,
	Patience: number,
	MaxPatience: number,
	IsGhosted: boolean,
	RiskHint: string,
	RigPreviewColor: Color3,
}

export type BuyerOffer = {
	OfferId: string,
	BuyerName: string,
	Message: string,
	OfferPrice: number,
	IsLowball: boolean,
}

export type ActiveSale = {
	SaleId: string,
	RigId: string,
	RigName: string,
	AskingPrice: number,
	EstimatedValue: number,
	PendingOffer: BuyerOffer?,
}

export type PlayerState = {
	Cash: number,
	Reputation: number,
	Level: number,
	FlipsCompleted: number,
	TotalProfit: number,
	OwnedRigs: { RigData },
	ActiveWorkbenchRigId: string?,
	SpareParts: { PartInstance },
	OwnedTools: { [string]: number },
	ActiveSales: { ActiveSale },
}

export type ActionResult = {
	Success: boolean,
	Message: string,
	Data: any?,
}
```

---

## 3. `PartCatalog` Summary
- **37 Parts** across all 7 categories (`CPU`, `GPU`, `RAM`, `Storage`, `PSU`, `Motherboard`, `Cooling`) and all 5 tiers (`Junk`, `Budget`, `MidRange`, `HighEnd`, `Mythic`).
- **4 Tool Upgrades** (`ElectricScrewdriver`, `AirCompressor`, `ProScanner`, `RGBKit`), Levels 1–3 with price, speed multiplier, and bonus stats.
- Helpers: `GetPartById`, `GetAllParts`, `GetPartsByCategory`, `GetPartsByTier`, `GetPartsByCategoryAndTier`, `GetRandomPart`, `GetToolById`, `GetAllTools`, `GetTierColor`, `CreatePartInstance`.
