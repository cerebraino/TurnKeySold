# MuyGuay.com — Owner-Supplied Files: Integration & Reconciliation (2026-12-18)

**Task:** owner supplied two files to improve the MuyGuay campaign. **Sources are the authority** (full-field assimilation, nothing edited).
**Sources (verbatim, locked):** `DOMAINS/muyguay.com/01-research/sources/MuyGuay_Strategy.txt` (md5 `c3f779b47f19f962fbf2a29e5920a42c`, 19,444 B) + `sources/muyguay_contactos.xlsx` (md5 `e6ff60afba2354c66468649b5eed57ed`, 20,637 B) — ledger: `sources/SOURCES-MD5-LEDGER_2026-12-18.md`.
**Status:** ✅ integrated · ⏸️ **SEND FREEZE INTACT — nothing staged is sent, HOLD banners stay.**

---

## 0. The headline finding: the owner re-supplied the SAME two files we already hold

- `MuyGuay_Strategy.txt` md5 `c3f779b4…` = the repo-root original `MuyGuay_Strategy.txt` = `MUYGUAY-OWNER-STRATEGY-ES_2026-10-19.md` — **byte-identical**.
- `muyguay_contactos.xlsx` md5 `e6ff60af…` = the repo-root original — **byte-identical**; and its `Contactos` sheet (61 rows × 12 cols, rows 2–62) is **field-for-field identical** to the existing `muyguay_owner_contact_map_61.csv` (0 differences over 61 × 12 cells, whitespace-normalised).
- **Consequence:** the re-supply changes **no contact fact**. What this pass adds is (1) verbatim locked copies + md5 ledger in `01-research/sources/`, (2) the **canonical 20-col leads CSV** in the family schema, (3) this reconciliation, (4) the valuation ruling applied to the internal ranked CSV, (5) a dated provenance line on the staged pack.
- The brief's note "first rows blank — data starts lower" does **not** apply to this copy: row 1 is the header, row 2 is Óscar García Maceiras (61 data rows, 62 rows total). `openpyxl` is not installed in this environment — the workbook was decoded positionally from the raw sheet XML (`xl/worksheets/sheet1.xml`), anchored on cell content.

---

## 1. Overlap & deltas vs the existing wave-1 staged ×17 pack

**Pack:** `DOMAINS/muyguay.com/02-outreach/MUYGUAY-WAVE1-PACK_2026-10-20.md` — 17 ES-first messages (MG1–MG17), one per company, L1→L3, built from this same 61-row map and the 2026-10-19/20 fireable-gate verification.

| Pack msg | Company | Rows in 61-map | Fireable route in pack |
|---|---|---|---|
| MG1 | Wallapop | 10–13 | `info@wallapop.com` |
| MG2 | Inditex — Bershka / Pull&Bear | 1–4 | route-only |
| MG3 | Chupa Chups | 5–9 | route-only (official phone +34 936 905 687) |
| MG4 | Bimba y Lola | 14–19 | route-only |
| MG5 | Team Heretics | 20–23 | route-only |
| MG6 | Movistar KOI | 24–28 | route-only |
| MG7 | LOS40 — Prisa Media | 29–32 (row 29 excluded, STALE) | route-only |
| MG8 | Digi España | 33–35 | route-only |
| MG9 | Enforex / don Quijote | 36–38 | route-only |
| MG10 | Dreaming Spanish | 39–40 | route-only |
| MG11 | Primor | 41–42 | `info@primor.eu` (SWAP) |
| MG12 | Heineken España — Cruzcampo | 43–46 | route-only |
| MG13 | Hijos de Rivera — Estrella Galicia | 47–48 | route-only (switchboard verified) |
| MG14 | Desigual | 49–52 | route-only |
| MG15 | Mango — Mango Teen | 53–55 | route-only |
| MG16 | Primavera Sound | 56–59 | `support@primaverasound.com` (SWAP) |
| MG17 | Mayoral | 60–61 | route-only |

**Overlap:** 17/17 companies covered by the pack; 61/61 contacts appear in the pack's status table; 3/3 fireable addresses and all corrections are already in the pack. **Deltas: NONE** in contact facts (source byte-identical). The only pack change made in this pass is a one-line dated provenance note in the header — **no message body, subject, greeting, route or flag was touched** (deliverable e: "refreshed only where old contact facts changed" → nothing changed).

**Canonical CSV (new):** `DOMAINS/muyguay.com/01-research/leads_muyguay.com.csv` — 61 rows × 20 cols (family schema: `domain … notes`), one row per contact (join key = xlsx `Contactos` row number, carried in `provenance`). Gate summary: **8 FIREABLE rows / 3 unique literally-published addresses** (`info@wallapop.com` rows 10–12 · `info@primor.eu` rows 41–42 · `support@primaverasound.com` rows 56, 58, 59) · **52 GATED-ROUTE** (LinkedIn-only / switchboard / official form — flagged, no email asserted) · **1 STALE-EXCLUDED** (row 29). Never-invent: the only addresses in the file are the three fireable ones; the map's four emails that failed the gate (`pedidos@primor.eu`, `info@primaverasound.com`, `alberto@primaverasound.com`, and `webconsumer@` which appears in no row) are recorded as NOT-FIREABLE in `notes`, never as routes. P-tier = owner layer (L1→P1 28 rows · L2→P2 20 · L3→P3 13).

---

## 2. Deltas vs our prior MuyGuay research (2026-07)

**Prior files:** `leads_MuyGuay.com.md` (2026-07-22) · `muyguay-buyer-expansion.md` (2026-07-23) · `contact-sheet_muyguay.com.md` · `brief_MuyGuay.com.md` / `email-pack` / `micro-messages` (old-format July work).

| Item | July 2026 build | Owner-vendor source (Oct-19 / re-supplied Dec-18) | Disposition |
|---|---|---|---|
| Buyer geography | LatAm-media-heavy (Vogue México, Mitú, Remezcla, E! Latino, BuzzFeed Español, GQ México) + Zara, Mango | Spain-corporate, 17 companies, 3 layers | **Complementary, not conflicting** — July LatAm-media leads are not in the vendor map and are retained as a secondary universe; the vendor map governs for the Spain Gen Z play |
| Overlapping companies | Zara (Inditex), Mango | Inditex — Bershka / Pull&Bear; Mango — Mango Teen | 2 of 8 July companies overlap; the vendor rows are deeper and current (61 named contacts) |
| Named execs | e.g. "Pablo del Bado CEO Pull&Bear", "Carlos Mato CEO Bershka" | Antonio Flórez de la Fuente = Director general de Bershka (Modaes, comité de dirección); García Maceiras CEO Inditex; Ortega presidenta | **Vendor map + Oct-19 verification govern**; July exec names are stale/unverified — do not use |
| Valuation | $500–$2,000, anchor **$1,800**; comps table MuyCool ~$2,500 / Guay.com ~$5,000 / SuperGuay ~$1,500 / MuyBien ~$3,000 (no URLs) | **€8–15K central (~€12K most probable) · €20–30K competing · €5K floor · €25K anchor**; vendor warns **no verifiable "guay" domain comp exists** (checked NameBio) | **Owner ladder GOVERNS** (§4). July comps lack URL + fetched-on → never quote them |
| Trademark | "No active trademark found for 'Muy Guay' … (OEPM) or EU (EUIPO)" — unsourced | Vendor: **EUIPO/OEPM NOT verified** (strategy §4 + sheet2 row 14) | **Conflict annotated, not resolved** (§3) |
| Contacts / gate | 8 company-level leads, no emails | 61 contacts, 4 map emails (1 fireable as written; 2 swaps found) | Vendor map + 2026-10-19/20 verification govern |

---

## 3. ⚠️ EUIPO conflict — annotated, NOT resolved

- **What we claimed:** "EUIPO clear" (business plan; wave-1 pack; Oct-20 follow-up). Basis = **our own** EUIPO eSearch pass of 2026-10-20 (`MUYGUAY-CONTACT-VERIFICATION_2026-10-19.md` §8.1): query "muy guay" → 3 EUTMs (018856275 MUY GUAY CON MY WAY, cl. 39, JUMBO TOURS; 019129794 MUY GUAY, cl. 33, REFUSED; 019158344 Muy guay figurative, cl. 33, NIEPOORT) — **none in classes 35/41/42**; query "guay" → 72 marks (incl. `001676360 guay.com`). **OEPM (national ES) blocked from our environment (HTTP 000) → owner-side query still required.**
- **What the vendor says:** they did **NOT** verify. Strategy §4: *"revisa los registros de 'GUAY'/'MUY GUAY' en EUIPO y OEPM (no pude verificar registros específicos en esta sesión; los buscadores solo devolvieron páginas genéricas de ambos organismos)"*. Sheet `Guía y metodología` row 14: *"registros de marca 'GUAY' en EUIPO/OEPM (no verificados en esta sesión)"*.
- **Annotation (not resolved):** the "EUIPO clear" statement is **our** 2026-10-20 finding and must be attributed to our eSearch pass — **it is not a vendor finding**. The vendor's diligence instruction stands as an open gate item: **OEPM national query remains owner-side before any contact**. Neither claim is deleted; both are recorded here. Do not present "EUIPO clear" as vendor-confirmed.

---

## 4. Valuation — the owner-supplied ladder now GOVERNS

Source: `MuyGuay_Strategy.txt` lines 459–479 + sheet `Guía y metodología` row 20. **The owner-supplied ladder now governs** (no longer "pending an owner ruling").

| Level | Figure (verbatim from source) |
|---|---|
| Central close, end company | **€8,000–15,000** · **~€12,000 most probable** |
| Two interested buyers / campaign running | **€20,000–30,000** |
| Floor (first response) | **~€5,000** — "por debajo de 5.000 € no deberías venderlo" |
| Negotiation anchor, direct outreach | **€25,000** |
| Buy-now on Afternic/Sedo | **€12,500–14,900** (sheet2: 9,900–19,900 €) |
| Liquidation / marketplace band | **$3,500–12,000** |
| Layer bands | L1 €10–30K · L2 €5–15K · L3 €3–8K |
| Single uninterested buyer, no urgency | realistic close falls to **€4,000–8,000** |

**Vendor's own honest caveat (carried verbatim):** *"No existe un comparable público de ventas de dominios 'guay' (lo verifiqué en NameBio y búsquedas específicas): este rango sale de las normas del mercado, no de una venta idéntica pasada."* → the ladder is **norms-based**, not comp-backed. Payment plan offered instead of price cuts: 4 × €3,000.

**Internal ranked CSV annotated (value NOT deleted):** `DOMAINS/CSV/TurnKeySold_Full_Portfolio_Ranked.csv` row 132 (`muyguay.com`, `$1,800 (anchor)`) — the `Conflict / provenance note` column now reads **SUPERSEDED-BY-OWNER-SOURCE**: the $1,800 internal anchor is retained for the record but the owner-supplied ladder (€8–15K central ≈€12K most probable · €5K floor · €20–30K competing · €25K anchor; vendor caveat: no verifiable "guay" comp, norms-based) **governs**. The price value in column 2 is untouched.

**Still open (owner ruling):** the vendor's plan puts the **€25,000 anchor inside the outreach letters** (strategy lines 473–479). That conflicts with the standing owner rule **no pricing in first-touch copy**. Pack stays **pricing-free** until the owner rules (override or keep the rule); the anchor is addable to bodies (not subjects) post-ruling.

---

## 5. Contact-fact flags carried from the 2026-10-19/20 verification (unchanged, restated)

- **Role in transition:** Wallapop CMO Edurne Oteiza "en funciones" (row 11) · Desigual cúpula post-CEO relevo (row 49) · KOI Adamou = CEO **interino** (row 24, title corrected) · **row 29 Carlos Núñez Murias STALE** (left Prisa Media for Mediapro — EXCLUDED) · row 57 Alberto Guijarro title corrected to **codirector** (not Cofundador); his `alberto@` email is NOT-FIREABLE.
- **Phone mismatch:** Chupa Chups map number +34 937 739 200 vs official chupachups.es +34 936 905 687 (use the official). Only Hijos de Rivera (+34 981 901 906) and Primavera Sound (+34 933 010 090) switchboards were verified; Inditex, Wallapop, Primor switchboards not verified in session.
- **Name correction:** row 49 Alberto Ojinaga (not Carlos).
- **Team-level rows:** 4 (Bershka marketing team — TheOrg route) and 38 (don Quijote academic direction — team page, no names).
- **Verdict totals (matrix, 61 rows):** VERIFIED 27 (26 + 1 "VERIFIED público") · CORRECTED 3 (row 24 interino · row 49 name · row 57 codirector) · PARTIAL 15 · NOT-VERIFIED 13 (11 + 2 NOT-VERIFIED-IN-SESSION) · TEAM-LEVEL 2 · STALE 1. Email gate: route-only 52 (51 + 1 no email in map) · FIREABLE 3 · NOT-FIREABLE 6 (pedidos@ ×2, info@ PS ×3, alberto@ ×1). Per-row verdicts are in `leads_muyguay.com.csv` (`verification_status`) and `MUYGUAY-VERIFICATION-MATRIX_2026-10-19.csv`.

---

## 6. Open items for the lead

1. **Pricing-in-first-touch ruling** (€25K anchor in letters vs the no-pricing rule) — blocks any priced copy; pack is pricing-free today.
2. **OEPM national trademark query** — owner-side (env-blocked); EUIPO pass is ours, not the vendor's (§3).
3. **Freeze lift + per-send instruction + sender identity** — nothing fires from this PR; HOLD banners and the freeze line are intact.
4. Stale language elsewhere: `docs/COLD-START-GUIDE_2026-12-14.md` §7 / `docs/assets/HIGH-VALUE-AT-RISK_2026-12-14.md` still describe the muyguay valuation as "pending an owner ruling" — the ranked CSV row is now annotated SUPERSEDED-BY-OWNER-SOURCE; those two docs were left untouched in this pass (lead to decide whether to refresh).
