# CHANGELOG

All notable changes to PylonLease are documented here.

---

## [2.4.1] - 2026-05-09

- Hotfix for escalation clause parser crashing on leases with non-standard CPI index references — was blowing up on a handful of Sprint legacy agreements that use a regional CPI variant instead of the national index (#1337)
- Fixed counter-offer PDF generation dropping the signature block on pages longer than 4 sections
- Minor fixes

---

## [2.4.0] - 2026-04-14

- Overhauled the comps matching engine to weight tower height bands more aggressively when the market radius is under 15 miles — was pulling in too many irrelevant rural comps for suburban sites and making the demand letters look sloppy (#892)
- Carrier asset manager portal now supports threaded responses per negotiation round, which honestly should have been there from the start
- Added escalation tracking for fixed-rate annual bumps vs. CPI-linked clauses so they show up differently in the dashboard summary; landowners kept confusing them
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched an issue where below-market rate detection was using stale comp data if a lease was ingested within the same session as a comps DB refresh (#441) — edge case but a bad one
- Tightened up the renegotiation demand letter templates for municipalities specifically; the old language was too aggressive for public-entity counterparties and a few users flagged pushback from carrier legal teams

---

## [2.2.0] - 2025-08-19

- Initial release of the structured negotiation workflow — tracks offer/counteroffer rounds, deadlines, and carrier asset manager contact threads all in one place instead of scattered across email
- Ingestion pipeline now handles multi-tower master lease agreements; previously only processed single-site agreements and anything with a schedule exhibit would just partially parse
- Added support for AT&T, T-Mobile, and Crown Castle standard lease formats out of the box; SBA and Tillman are on the list