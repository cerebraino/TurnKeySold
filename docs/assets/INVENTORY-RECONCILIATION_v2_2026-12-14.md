# INVENTORY RECONCILIATION v2 — 2026-12-14

**Trigger:** owner directive 2026-12-14 (tasks #1–#4). Rebuild the master register from three
authoritative registrar exports, reconcile against the v1 register (188 rows), execute the discard
list, and flag high-value-at-risk holdings.

**Live register:** `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` — **178 rows** (11-col schema unchanged).
**History (untouched):** `docs/assets/DOMAIN-MASTER-REGISTER.csv` (188 rows, built 2026-10-25, updated through PR #107).

Data-only wave. **SEND FREEZE intact** — nothing was sent, no email tool touched.

---

## 1. Source files (authoritative, full-field)

| Source | Path | Rows | Status mix |
|---|---|---|---|
| Namecheap | `shared/uploads/Namecheap_Domain_List.csv` | 160 | 114 Active · 27 Alert · 19 Grace |
| Dynadot | `shared/uploads/Dynadot_accountDomainPrint-2026-12-13.csv` | 9 | 7 future-dated · 2 past-dated (both RDAP-renewed, §5) |
| Spaceship | `shared/uploads/Spaceship_domainlist-2026-12-14T02-20-31-845Z.csv` | 8 | 8 active |
| Sav.com | owner-declared + lead RDAP 2026-12-14 | 1 | weputt.com, expires 2028-07-24 |
| **Total under registrar management** | | **178** | 129 Active · 27 Alert · 11 Grace · 10 renewed-per-RDAP · 1 RDAP-404 |

`days-to-expiry` recomputed against **2026-12-14**. Portfolio family + campaign link carried from v1
for every retained domain; prior dispositions carried only where still true.

---

## 2. Dropped — v1 rows absent from all three exports (18)

### 2a. Confirmed gone — expired and left to lapse (9)
Each was already in Grace/Expired at v1 and is absent from every 2026-12 export. No action needed.

| Domain | v1 status | v1 expiry | v1 disposition |
|---|---|---|---|
| apuesto.casino | Expired | Nov 02 2026 | LET-GO (owner directive 2026-11-03) |
| teapuesto.xyz | Expired | Nov 03 2026 | LET-GO (owner directive 2026-11-03) |
| teapuesto.casino | Expired | Nov 03 2026 | LET-GO (owner directive 2026-11-03) |
| puticlub.online | Grace | Oct 08 2026 | OWNER-LET-GO |
| putero.online | Grace | Oct 13 2026 | OWNER-LET-GO |
| aseguranza.online | Grace | Oct 14 2026 | OWNER-LET-GO |
| dalai.co | Grace | Oct 18 2026 | — |
| dalai.fit | Grace | Oct 18 2026 | — |
| mobileworklog.com | Grace | Oct 22 2026 | — |

### 2b. Dropped without a prior disposition — flag (4)
These were **Alert** at v1 and are **absent from the Namecheap export entirely** — they are no longer
in the account. No let-go instruction was recorded for them, so they lapsed on their own (all had
auto-renew OFF at v1). Recorded here so the loss is explicit rather than silent.

| Domain | v1 status | v1 expiry | auto-renew | note |
|---|---|---|---|---|
| cdmx.bet | Alert | Nov 05 2026 | OFF | lapsed, not in any export |
| cdmx.casino | Alert | Nov 05 2026 | OFF | lapsed, not in any export |
| cdmx.games | Alert | Nov 05 2026 | OFF | lapsed, not in any export |
| pontebuena.com | Alert | Nov 12 2026 | OFF | lapsed, not in any export |

### 2c. Carried forward — owned, but at registrars that supplied no export (5)
**Not dropped, and not in the 178.** These five are still the owner's (four owner-confirmed
2026-11-03) but sit outside the three exports, so the v2 register cannot represent them. They are
carried here with their v1 data until an Unstoppable / Network Solutions export arrives.

| Domain | Registrar | Expiry (v1) | Status |
|---|---|---|---|
| dalai.com | Network Solutions | Mar 27 2029 | OWNER-CONFIRMED 2026-11-03 |
| vivamucho.com | Unstoppable Domains | Jan 16 2027 | OWNER-CONFIRMED 2026-11-03 |
| nychispano.com | Unstoppable Domains | Jan 16 2027 | OWNER-CONFIRMED 2026-11-03 |
| veraroi.com | Unstoppable Domains | Jan 16 2027 | OWNER-CONFIRMED 2026-11-03 |
| paretobuddy.app | TBD (owner) | unknown | registrar unresolved since 2026-10-25 |

**Owner decision needed:** the Unstoppable trio expires **2027-01-16 (33 days)** and v1 records
auto-renew as *unknown*. Either add those registrars to the export set, or set auto-renew by hand.

---

## 3. Registrar moves — 6 domains moved Namecheap → Spaceship

All six appear at **Spaceship** (registered 2025-12, expiring 2027-12, auto-renew **On**, transfer
locked, privacy private) with **`ns1.atom.com` / `ns2.atom.com` nameservers = parked at Atom.com**.
v1 listed them as Namecheap. This is a real registrar move, not a second copy — they are absent from
the Namecheap export.

| Domain | Registered | Expires | Family (carried) |
|---|---|---|---|
| autopaga.com | 2025-12-07 | 2027-12-07 | payments-family |
| pagacasa.com | 2025-12-07 | 2027-12-07 | payments-family (ES/PT casa pool) |
| pagatucasa.com | 2025-12-07 | 2027-12-07 | payments-family (ES/PT casa pool) |
| bestslimmeds.com | 2025-12-01 | 2027-12-01 | weight-loss |
| buyslimmeds.com | 2025-12-01 | 2027-12-01 | weight-loss |
| cheapslimmeds.com | 2025-12-01 | 2027-12-01 | weight-loss |

Consequence worth noting: all six are paid-up to Dec 2027, so the payments-family and weight-loss
anchors that v1 showed as Namecheap renewals due 2026 are **not** at risk this cycle.

---

## 4. New — 8 domains absent from v1 (owner said 4 — discrepancy flagged)

### 4a. The four the task named
| Domain | Registrar | Registered | Expires | Notes |
|---|---|---|---|---|
| weputt.com | Sav.com (owner-reported + RDAP-verified) | — | 2028-07-24 | client transfer prohibited; auto-renew not in any export |
| chiut.com | Dynadot | 2026-12-01 | 2027-12-01 | manual renew, `dyna-ns` nameservers |
| fotoprueba.com | Spaceship | 2026-11-30 | 2027-11-30 | Spaceship launch NS |
| proofie.org | Spaceship | 2026-11-30 | 2027-11-30 | Spaceship launch NS |

### 4b. Four more the exports surfaced — untracked holdings
Absent from the v1 register, absent from the older `PORTFOLIO/MASTER-DOMAIN-INVENTORY_2026-09-06.csv`,
and never named by the owner. All four are **Active at Namecheap**. Recorded as NEW; owner should
confirm they are intentional.

| Domain | Registrar | Status | Reg date |
|---|---|---|---|
| akivi.app | Namecheap | Active | not in NC export |
| fotoneta.app | Namecheap | Active | not in NC export |
| fotocertificada.com | Namecheap | Active | not in NC export |
| fototestigo.com | Namecheap | Active | not in NC export |

**Discrepancy for the owner:** the directive said only *weputt.com* was additional; the exports show
**8** domains not in v1. All 8 are in the v2 register (4 ranked in
`NEW-DOMAIN-RANKING_2026-12-14.md`, the other 4 listed there as untracked/low-confidence).

---

## 5. Discard executed — 11 domains (of the 19 NC Grace)

Owner directive 2026-12-14: *"Discard expired domains (It means I am no longer renewing)."* Applied as
`EXPIRED-DISCARD (owner-ratified 2026-12-14)` in the v2 register.

**Discarded (11)** — Grace, expired, auto-renew **OFF** at export, no recovery observed:

| Domain | Expired | Anchor (internal ranked CSV) |
|---|---|---|
| paycarai.com | Dec 03 2026 | $17,000 — see §6, already let-go 2026-10-25 |
| gastropub.casino | Nov 20 2026 | $7,000 |
| gastropub.games | Nov 20 2026 | $4,500 |
| gastropub.bet | Nov 20 2026 | $4,000 |
| aitoptravel.com | Dec 03 2026 | $4,500 |
| aitoptrips.com | Dec 03 2026 | $4,500 |
| aitopshelf.com | Dec 03 2026 | $3,000 |
| aitopshops.com | Dec 03 2026 | $3,000 |
| aiappbet.com | Nov 26 2026 | $3,000 |
| appai.bet | Nov 26 2026 | $2,500 |
| appaibet.com | Nov 26 2026 | $2,000 |

**NOT discarded — 8 Grace domains had auto-renew ON and were renewed at the registry before the
directive could apply.** Verified one-by-one by RDAP on 2026-12-14 (`rdap.verisign.com`, ≥30 s
spacing), not asserted from the export:

| Domain | Export said | RDAP 2026-12-14 says | Registrar status |
|---|---|---|---|
| nobreakai.com | Grace, exp Nov 18 2026, AR ON | **renewed → 2027-11-18** | clientTransferProhibited |
| aitopdeals.com | Grace, exp Nov 26 2026, AR ON | **renewed → 2027-11-26** | clientTransferProhibited |
| aitopstuff.com | Grace, exp Dec 03 2026, AR ON | **renewed → 2027-12-03** | clientTransferProhibited |
| paguecasa.com | Grace, exp Dec 10 2026, AR ON | **renewed → 2027-12-10** | clientTransferProhibited |
| paguesuacasa.com | Grace, exp Dec 10 2026, AR ON | **renewed → 2027-12-10** | clientTransferProhibited |
| cervezahelada.com | Grace, exp Dec 10 2026, AR ON | **renewed → 2027-12-10** | clientTransferProhibited |
| chelafria.com | Grace, exp Dec 10 2026, AR ON | **renewed → 2027-12-10** | clientTransferProhibited |
| chevefria.com | Grace, exp Dec 10 2026, AR ON | **renewed → 2027-12-10** | clientTransferProhibited |

**Owner decision:** these 8 are alive and were **auto-billed** (charge amounts unverified — owner
dashboard). The discard directive cannot be executed on them as written. If they should go, turn
auto-renew **OFF** at Namecheap and let them lapse at the 2027 dates.

The task named three of these (aitopdeals, aitopstuff, nobreakai); the same check was run on the
other five Grace-with-auto-renew-ON domains found in the export, because marking a live domain
"discarded" would have been a false record.

---

## 6. Two Dynadot domains — export said expired, registry says renewed

The Dynadot print (2026-12-13) shows both as past their expiry with **manual renew**. Lead RDAP on
2026-12-14 shows both renewed. Recorded as `RENEWED-PER-RDAP 2026-12-14 (Dynadot)`, **not discarded**:

| Domain | Dynadot print | RDAP 2026-12-14 | Note |
|---|---|---|---|
| putasexo.com | exp 2026-12-09 | **exp 2027-12-10** | $18,000 internal anchor — preserved |
| acoholfree.com | exp 2026-12-03 | **exp 2027-12-03** | $4,000 internal anchor |

Renewal charge unverified for both — **owner dashboard check** (they were manual-renew, so somebody
paid them; confirm who and how much).

## 7. congogle.com — RDAP says not found (recorded, not resolved)

Dynadot print 2026-12-13: `auto renew`, expires **2026-12-20**. Registry RDAP
(`rdap.verisign.com/com/v1/domain/congoogle.com`) returned **HTTP 404 twice** on 2026-12-14, with a
30 s gap and again after the first pass — i.e. the .com registry has no record of the name. The two
facts do not agree, and neither is invented here: the v2 row keeps the export's expiry and auto-renew
with status `Unverified — RDAP 404`. **Owner dashboard check** — if it is still in the Dynadot
account, the print is right and the registry view is stale; if it is gone, the domain dropped early.

## 8. Reverse check — NC export domains not in v1

Exactly four, and they are the untracked holdings in §4b: `akivi.app`, `fotoneta.app`,
`fotocertificada.com`, `fototestigo.com`. No other not-yet-tracked Namecheap holdings.

## 9. Count reconciliation

| Line | Count |
|---|---|
| v1 register (2026-11-03) | 188 |
| − dropped, lapsed (§2a) | −9 |
| − dropped, Alert lapse (§2b) | −4 |
| − carried forward, not in exports (§2c) | −5 |
| + new domains (§4) | +8 |
| **= v2 register (2026-12-14)** | **178** |

By registrar: Namecheap 160 · Dynadot 9 · Spaceship 8 · Sav.com 1 = 178.
By status: Active 129 · Alert 27 · Grace 11 · Active (renewed per RDAP) 10 · Unverified (RDAP 404) 1.

---

## 10. Rows needing owner action

1. **halfpricednames.com** — $9,000 anchor, expires **2026-12-18 (4 days)**, auto-renew **OFF**. Single most urgent line in this rebuild.
2. **8 auto-renewed Grace domains** (§5) — confirm the charges and decide keep vs let-lapse.
3. **Unstoppable trio** (§2c) — expires 2027-01-16, auto-renew unknown, no export.
4. **congogle.com** (§7) — dashboard check against the RDAP 404.
5. **putasexo.com / acoholfree.com** (§6) — confirm the renewal charges.
6. **4 untracked Namecheap holdings** (§4b) — confirm they are ours and intentional.
