# Contracts — Flip My PC!

Canonical API, Remote, and Schema reference matching `ReplicatedStorage.Shared.Contracts` and `ReplicatedStorage.Shared.PartCatalog`. See [[AGENTS|AGENTS.md]] for the contract-first rule.

---

## 1. Remotes (`ReplicatedStorage/Remotes`)

All Remote names are exported on `Contracts.Remotes`.

| Constant Key | Instance Name | Class | Direction | Request Signature | Response / Payload |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GetListings` | `GetListings` | `RemoteFunction` | Client -> Server | `()` | `ActionResult<{ ListingData }>` (redacted) |
| `BuyListing` | `BuyListing` | `RemoteFunction` | Client -> Server | `(listingId: string)` | `ActionResult<RigData>` |
| `NegotiateOffer` | `NegotiateOffer` | `RemoteFunction` | Client -> Server | `(listingId: string, offerPrice: number)` | `ActionResult<{ Status: NegotiateStatus, CounterPrice: number?, Patience: number, Rig: RigData? }>` |
| `RepairPart` | `RepairPart` | `RemoteFunction` | Client -> Server | `(rigId: string, targetCategory: PartCategory?, defectType: DefectType)` | `ActionResult<RigData>` |
| `SwapPart` | `SwapPart` | `RemoteFunction` | Client -> Server | `(rigId: string, category: PartCategory, newPartId: string)` | `ActionResult<RigData>` |
| `ListRigForSale` | `ListRigForSale` | `RemoteFunction` | Client -> Server | `(rigId: string, askingPrice: number)` | `ActionResult<{ SoldPrice: number, Profit: number }>` |
| `PlayerStateUpdated` | `PlayerStateUpdated` | `RemoteEvent` | Server -> Client | *(push)* | `PlayerStateSnapshot` |

### Redaction Rule on `GetListings`
Server handlers **must** sanitize `ListingData` before returning it over `GetListings`:
- Set `MinAcceptablePrice = 0` (or omit server secret value) so clients cannot read the seller's floor.
- Set `RigData.HiddenDefects = {}` until the rig is purchased and diagnosed on the workbench.

---

## 2. Enums & Type Definitions (`Contracts`)

### Core Unions
- `FormFactor`: `"Desktop" | "Laptop"`
- `PartFormFactor`: `"Desktop" | "Laptop" | "Universal"`
- `PartCategory`: `"CPU" | "GPU" | "RAM" | "Storage" | "PSU" | "Motherboard" | "Cooling"`
- `PartTier`: `"Junk" | "Budget" | "MidRange" | "HighEnd"`
- `DefectType`: `"Dusty" | "DryThermalPaste" | "DeadPart" | "LooseCable" | "HiddenJackpot"`
- `NegotiateStatus`: `"Accepted" | "Countered" | "WalkedAway"`

### `PartSpec`
```luau
export type PartSpec = {
	Id: string,
	Name: string,
	Category: PartCategory,
	Tier: PartTier,
	FormFactor: PartFormFactor,
	BaseValue: number,
	PowerDrawWatts: number,
	PerformanceScore: number,
}
```

### `RigData`
```luau
export type InstalledPartsMap = { [PartCategory]: string }

export type RigData = {
	Id: string,
	FormFactor: FormFactor,
	Condition: number, -- clamped 0..1
	InstalledParts: InstalledPartsMap,
	HiddenDefects: { DefectType },
	PurchasePrice: number,
	EstimatedValue: number,
}
```

### `ListingData`
```luau
export type ListingData = {
	Id: string,
	SellerName: string,
	Title: string,
	Description: string,
	AskingPrice: number,
	MinAcceptablePrice: number,
	Patience: number,
	RigData: RigData,
}
```

### `PlayerStateSnapshot` & `ActionResult<T>`
```luau
export type PlayerStateSnapshot = {
	Cash: number,
	OwnedRigs: { RigData },
	SpareParts: { [string]: number },
}

export type ActionResult<T> = {
	Success: boolean,
	Error: string?,
	Data: T?,
}
```

---

## 3. Starter `PartCatalog` (14 Parts)

| Id | Name | Category | Tier | FormFactor | BaseValue | PowerDrawWatts | PerformanceScore |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `cpu_junk_dual` | DualCore C200 | `CPU` | `Junk` | `Universal` | 25 | 35 | 15 |
| `cpu_mid_hexa` | RyzenBook 6600H | `CPU` | `MidRange` | `Laptop` | 190 | 45 | 72 |
| `cpu_high_octa` | CoreX 9800X | `CPU` | `HighEnd` | `Desktop` | 420 | 125 | 96 |
| `gpu_junk_legacy` | GeForce GT 610 | `GPU` | `Junk` | `Desktop` | 20 | 30 | 10 |
| `gpu_budget_1650` | GTX 1650 Ventus | `GPU` | `Budget` | `Desktop` | 140 | 75 | 48 |
| `gpu_high_4080` | RTX 4080 Super | `GPU` | `HighEnd` | `Desktop` | 680 | 320 | 98 |
| `ram_junk_4gb` | Generic 4GB DDR3 | `RAM` | `Junk` | `Universal` | 15 | 5 | 15 |
| `ram_mid_16gb` | Viper 16GB DDR5 | `RAM` | `MidRange` | `Universal` | 70 | 8 | 68 |
| `storage_budget_ssd` | SATA 256GB SSD | `Storage` | `Budget` | `Universal` | 45 | 4 | 50 |
| `storage_high_nvme` | Gen4 2TB NVMe | `Storage` | `HighEnd` | `Universal` | 165 | 7 | 94 |
| `psu_budget_500w` | Bronze 500W PSU | `PSU` | `Budget` | `Desktop` | 55 | 0 | 55 |
| `mobo_budget_laptop` | UniBook B-Series Board | `Motherboard` | `Budget` | `Laptop` | 95 | 25 | 48 |
| `mobo_mid_b550` | B550 Pro ATX | `Motherboard` | `MidRange` | `Desktop` | 130 | 35 | 70 |
| `cooling_mid_tower` | FrostTower 120mm | `Cooling` | `MidRange` | `Universal` | 60 | 6 | 72 |
