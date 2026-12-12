# Marketplace Loop

Design scope for sourcing rigs, reading sketchy listings, negotiating with NPCs, and reselling refurbished builds.

---

## Week 1 — MVP Scope (Vertical Slice)
- **Seeded Listings:** `MarketplaceService` serves 4–6 deterministic/seeded listings per session via `GetListings` (sanitized per [[01-Architecture/CONTRACTS|CONTRACTS.md]]).
- **Direct Purchase:** `BuyListing(listingId)` validates player `Cash >= AskingPrice`, debits via `SessionStore.SpendCash`, grants the `RigData` via `SessionStore.AddRig`, and removes the listing from active stock.
- **Direct Resale:** `ListRigForSale(rigId, askingPrice)` validates rig ownership, prices the sale against `RigData.EstimatedValue`, removes the rig, and credits `Cash`.

---

## Week 2 — Core Marketplace Depth
- **Procedural Listing RNG:** Generate listings dynamically across `Junk`, `Budget`, `MidRange`, and `HighEnd` part mixes and `Desktop` / `Laptop` form factors.
- **Sketchy Descriptions:** Template-driven listing copy with subtle clues:
  - *"Fan sounds like a jet engine"* -> hints `Dusty` or `DryThermalPaste`.
  - *"Won't boot, probably a wire"* -> hints `LooseCable` or `DeadPart`.
  - *"Uncle's old editing box, heavy"* -> small chance of `HiddenJackpot` (e.g., high-tier GPU/NVMe hidden inside a cheap shell).
- **NPC Haggling State Machine (`NegotiateOffer`):**
  - Each listing tracks `Patience` (starts 2–4) and `MinAcceptablePrice`.
  - **Offer >= `AskingPrice`:** Immediate `Accepted`.
  - **Offer >= `MinAcceptablePrice`:** `Accepted` (or `Countered` once if far below asking), purchases rig at agreed price.
  - **Offer < `MinAcceptablePrice`:** Decrements `Patience` by 1–2 depending on lowball severity. If `Patience <= 0`, returns `WalkedAway` and locks listing for that player; otherwise returns `Countered` with a midpoint `CounterPrice`.

---

## Stretch Scope (Post-Week 4 / Live-Ops)
- Seller archetypes (impatient flipper, clueless parent, hardware hoarder).
- Timed marketplace refresh countdown & flash-deal notifications.
- Market demand trends (e.g., +15% GPU demand spikes).
