# apuesto.ad — Owner-Supplied Buyer Contacts: Integration (2026-12-18)

**Task:** owner directive — "integrate attached information in prospecting information for different domains" (queued task `apuesto-ad-integration-20261218`, branch off main `616a3fa`).
**Source:** owner-supplied `apuesto.ad_Domain_Sale_—_Contacts_Spreadsheet-Genspark_AI_Sheets-20261104_1727.xlsx` (17,169 B, md5 `951a6a63897412a21943683dc5df6a4c`) — verbatim copy in `01-research/sources/` (+ md5 ledger).
**Skipped:** `Domains Target Buyers.xlsx` (md5 `697962de028bf14cf9b9afae274d2ff5`) — byte-identical to the workbook already integrated 2026-11-03 (PR #104); nothing re-imported.
**SEND FREEZE intact — nothing sent, no campaign staged beyond drafts; the 3 ES templates are HOLD-bannered.**

---

## §1 What the source contains (full-field, positional decode from raw XML — openpyxl not installed)

- **Sheet `Priority Contacts`** — row 1 = merged title `apuesto.ad — Target Buyer Contacts`; row 2 = the 13-col header; **rows 3–12 = 10 contacts × 13 cols across 8 companies** (the brief's "row 1: JOCS S.A." is data row 3 — the title and header sit above it). No column shift, no blank leading rows, no merged data cells. `Outreach Status` is **blank on all 10 rows**. Priority Rank runs 1–10 without gaps.
- **Sheet `Outreach Email Templates (Spanish)`** — row 1 title, row 2 header (`Category · Subject Line · Email Body`), rows 3–5 = **3 Spanish drafts** (Gaming & Casino / Fashion & Luxury / Marketing & Advertising), each ending `[Su nombre]`. Copied verbatim, HOLD-bannered, to `02-outreach/APUESTO-AD-ANDORRA-EMAIL-TEMPLATES_ES_2026-12-18.md`.
- **Sheet `Domain Value Summary`** — 15 rows (title row 1; 13 labelled rows; blank rows 2 and 15; footer row 16). Footer verbatim: *"Prepared: July 2026 · All contact data verified from public sources · Contact and negotiate directly for best results"* — no per-row source URLs are given anywhere in the workbook.
- **The note that was truncated in the brief's peek, read in full:** `Top priority. Also contact Iván Armengod (ex-Director General). Backed by Grupo Orenes.`
- **Three contacts have NO name in the source** — the Contact Person cell reads `(Director / Owner)` (Gallery Andorra), `(Owner / Manager)` (Executive Man Andorra), `(Director / Founder)` (WOW Comunicació). Never-invent: carried as unnamed.

---

## §2 Buyer map + canonical leads CSV

**`DOMAINS/apuesto.ad/01-research/leads_apuesto.ad.csv` — 10 rows × 20 cols** (family schema `domain … notes`, one row per contact; join key = xlsx `Priority Contacts` row number, carried in `provenance`). P-tier mapping: source Priority Rank 1–3 → P1, 4–7 → P2, 8–10 → P3.

| # | Rank | Company | Contact (title) | Email route | Gate |
|---|---|---|---|---|---|
| 1 | 1 | JOCS S.A. / UNNIC Andorra | Marc Martos Boher (CEO, Jocs S.A.) | info@unnicandorra.com | **FIREABLE** (verified literal 2026-12-18, generic inbox) |
| 2 | 2 | JOCS S.A. / UNNIC Andorra | Iván Armengod Martínez (Former Director General) | info@unnicandorra.com + LinkedIn as given | **FIREABLE via company inbox only** (not personal; role = FORMER per source) |
| 3 | 3 | Grup Pollyanna / KÚU Man | Meritxell Julià Fibla (CEO, Pollyanna Andorra) | pollyanna@pollyanna.ad | **FIREABLE** (verified literal 2026-12-18, generic inbox) |
| 4 | 4 | Grup Pollyanna / KÚU Man | Erik Mils (General Manager) | pollyanna@pollyanna.ad | **FIREABLE** (verified literal 2026-12-18, generic inbox) |
| 5 | 5 | Gallery Andorra (Fastmoda S.L.) | (Director / Owner — unnamed) | gallery@fastmoda.ad / contact@fastmoda.ad | **FIREABLE-SOURCE-ONLY** (vendor sheet only) |
| 6 | 6 | Pyrénées Andorra (Dan John partner) | Josep Maria Charques (Director Retail) + Feliu Camprubi (Marketing Manager, named in notes) | none — source cell: `(via pyrenees.ad)` | **GATED-ROUTE** (website/contact only) |
| 7 | 7 | Executive Man Andorra | (Owner / Manager — unnamed) | executive.and@gmail.com | **FIREABLE-SOURCE-ONLY** (vendor sheet only; free Gmail mailbox) |
| 8 | 8 | Altitud Digital | Martí Mercadé Cuartero (Founder & CEO) | info@altitudigital.com | **FIREABLE** (verified literal 2026-12-18, generic inbox) |
| 9 | 9 | Daimatics Agency | David Nogués Yepes (Founder & Director) | hola@daimatics.agency | **FIREABLE** (verified literal 2026-12-18, generic inbox) |
| 10 | 10 | WOW Comunicació | (Director / Founder — unnamed) | hola@wearewow.com | **FIREABLE-SOURCE-ONLY** (vendor sheet only; email domain ≠ source website) |

**Gate totals:** 6 rows FIREABLE / **4 unique addresses independently verified literal on the company's own site 2026-12-18** · 3 rows FIREABLE-SOURCE-ONLY (literal in the owner-supplied sheet only) · 1 row GATED-ROUTE · 0 invented addresses, 0 invented names.
**Generic-inbox flag: all 8 unique addresses are generic inboxes** (`info@`, `hola@`, `pollyanna@`, `gallery@`/`contact@`, a free Gmail mailbox) — **no personal address exists in the source**, so every "fireable" row is a company-inbox route, not a route to the named executive.

**Email literal-check, 2026-12-18 (browser-UA curl, https, redirects; no wall crossed):**
- ✅ `info@unnicandorra.com` — on unnicandorra.com (HTTP 200)
- ✅ `pollyanna@pollyanna.ad` — on pollyanna.ad (HTTP 200)
- ✅ `info@altitudigital.com` — on altitudigital.com (HTTP 200)
- ✅ `hola@daimatics.agency` — on daimatics.agency (HTTP 200, `mailto:`)
- ✖ gallery.ad HTTP 200 — no email seen; **fastmoda.ad HTTP 000 (unreachable)** → gallery@/contact@fastmoda.ad unconfirmed
- ✖ pyrenees.ad HTTP 200 — no email seen (source itself gives none)
- ✖ executive-man.com HTTP 200 — `executive.and@gmail.com` not seen
- ✖ wowcomunicacio.com HTTP 200 — no email seen; the address sits on **wearewow.com**, a different domain, **not fetched**
- Not fetched: the five LinkedIn URLs as given (`ad.linkedin.com/in/…`), the two other contact pages.

**Phones, addresses, websites, LinkedIn URLs** are recorded as given in the source (`notes` / `source_urls`); none were re-verified. The three unnamed contacts keep the source's parenthetical in `contact_1_name`.

---

## §3 Package-vs-domain read (apuesto.ad is LIVE — read 2026-12-18)

**What the live site is:** apuesto.ad (HTTP 200; sweep #114 = LIVE, `PORTFOLIO-SALE-PAGE`) serves **"Apuesto Domains — Premium Spanish Gambling Domain Package for Sale"** — the owner's own portfolio sale page (rendered via browser 2026-12-18; curl returns only the title). It advertises **7 domains as one bundle**: `apuesto.ad · apuesto.ai · apuesto.casino · apuesto.xyz · teapuesto.bet · teapuesto.casino · teapuesto.xyz`, each card marked **FOR SALE**. The offer block reads *"All domains available as one strategic package"*, *"USD pricing only"*, *"Make an Offer"* — **no price is shown on the page**. Contact on the page: **Juan Aguirre, info@cerebrado.com**.

**⚠️ Package conflict — 3 of the 7 advertised domains have lapsed (annotated, not resolved):**
| Advertised domain | Register v2 (2026-12-14) | Owner disposition 2026-11-03 |
|---|---|---|
| apuesto.ad | Active, exp Nov 05 2027 | owner-renewed 2026-11-03 ($35.98) |
| apuesto.ai | Active, exp Nov 02 2027, renew ON | kept |
| apuesto.xyz | Active, exp Nov 02 2027 | owner-renewed 2026-11-03 ($21.48, recovered from expiry) |
| teapuesto.bet | Active, exp Nov 05 2027, renew ON | kept |
| apuesto.casino | **NOT in register — lapsed** | LET-GO (expired 2026-11-02) |
| teapuesto.casino | **NOT in register — lapsed** | LET-GO (exp 2026-11-03) |
| teapuesto.xyz | **NOT in register — lapsed** | LET-GO (exp 2026-11-03) |

→ the live page **overstates the package**: only **4 of the 7** advertised domains are owned today. Nothing in this PR touches the site; flagged for the owner to refresh the page. **Do not offer the 7-domain bundle as listed** in any outreach until the owner confirms what is actually for sale.

**Read for outreach (the two sources disagree on what apuesto.ad IS):**
- The Genspark contacts and all 10 "Why They Want It" cells were written for **apuesto.ad standalone** (e.g. *"apuesto.ad is ideal sister brand for men's line"*, *".ad = advertisement"*, *"'Apuesto' = 'I bet' … perfect brand for their online gaming expansion"*), and the Value Summary prices it standalone.
- The owner's own sale page positions apuesto.ad as **item 4 of 7 — "Complementary domain for comprehensive brand protection across extensions"** — while **apuesto.ai is "The flagship"**. So the page's own positioning puts apuesto.ad as a defensive/complementary asset, not the lead.
- The buyer set is **Andorran local businesses** (1 casino operator, 4 fashion/luxury retailers, 3 agencies). Only JOCS S.A. / UNNIC is a gambling buyer; the other 7 companies are the fashion sense of *apuesto* ("handsome/stylish") — a 7-domain Spanish gambling package is not a natural fit for them. **Package angle belongs to the UNNIC conversation at most; everyone else is an apuesto.ad-standalone conversation.**
- The page's own "Comparable Sales" block (`Betting.online $400,000 (2023)`, `Casino.bet $200,000 (October 2024)`, `Casino.online $200,000 (2017)`, `Juegos.com — "Reportedly sold for six figures"`, `Casino.es, Apuestas.net: $25K–$100K+`) carries **no URL and no fetched-on date** → under the price-provenance rule these are **not quotable**; none of them is a `.ad` sale.

**Disposition note:** sweep #114 proposed `DEVELOPED — NOT FOR SALE (owner confirm)` for apuesto.ad because it is a live page. The page is a **for-sale listing** (the package), so that label and the page disagree in spirit — apuesto.ad sits on the 13-domain hold list (old campaign folder); **owner confirmation still pending**. No register edit made.

---

## §4 Budgets and valuation — EXTERNAL-UNVERIFIED, conflicts annotated

**Per-contact "Estimated Budget" column (source; no basis, no citation given in the workbook → EXTERNAL-UNVERIFIED, recorded per row in `notes`):**
JOCS S.A./UNNIC (rows 1–2) €100,000 – €500,000+ · Gallery Andorra €25,000 – €100,000 · Grup Pollyanna (rows 3–4) €20,000 – €80,000 · Pyrénées Andorra €20,000 – €70,000 · Executive Man €5,000 – €25,000 · Altitud Digital €5,000 – €20,000 · Daimatics €5,000 – €15,000 · WOW Comunicació €3,000 – €12,000.

**`Domain Value Summary` (source, verbatim figures, EXTERNAL-UNVERIFIED):**
| Item | Source value |
|---|---|
| Suggested Floor Price | **€15,000** |
| Suggested Strategic Price | **€50,000 – €100,000** |
| Top Strategic Buyer Price | **€100,000 – €500,000+** |
| Meaning | `"I bet" (gaming) + "Handsome / Dashing" (fashion) in Spanish` |
| TLD | `.ad — Andorra's official ccTLD, newly globally open (Oct 2024)` |
| Length | `7 characters` |
| Spanish speakers in Andorra | `~44.6% of population (the MOST spoken language)` |
| Spanish speakers globally | `500 million+ native speakers worldwide` |
| Best listing platforms | `Sedo · Afternic · Dan.com` |
| Recommended strategy | `Direct outreach to JOCS S.A. first (highest budget & fit), then Pollyanna / Gallery (fashion), then agencies (Altitud, Daimatics, WOW). List simultaneously on Sedo/Afternic/Dan.com.` |

**⚠️ Conflict — three internal figures vs the vendor ladder (annotated, NOT resolved; owner ruling):**
| Source | Figure for apuesto.ad |
|---|---|
| `DOMAINS/CSV/TurnKeySold_Full_Portfolio_Ranked.csv` row 99 | **$3,000 (anchor)** |
| `DOMAINS/apuesto.ad/01-research/apuesto-family-bundle.md` §"apuesto.ad — Betting Ad Network" | **$1K–$5K** |
| `DOMAINS/apuesto.ad/02-outreach/email-pack_apuesto.ad.md` header | Anchor **$3K** |
| Owner-supplied Genspark value summary (this file) | floor **€15,000** · strategic **€50,000–€100,000** · top **€100,000–€500,000+** |

The vendor ladder is ~5× the internal anchor at its floor and up to ~150× at its top. Two observations on it: (1) **no basis is stated** for any figure — the workbook's only provenance line is the footer "All contact data verified from public sources"; (2) the "Top Strategic Buyer Price €100,000–€500,000+" is **the same range as the sheet's own unsourced budget guess for one buyer** (JOCS S.A./UNNIC, row 3) — i.e. the top of the ladder is the vendor's guess at a single buyer's budget, not a market observation. The ranked CSV row 99 `Conflict / provenance note` now carries this annotation (value untouched). **No figure resolved; the $3,000 anchor stands until the owner rules.**

**Prior file that already adopted the vendor ladder:** `DOMAINS/apuesto.ad/02-outreach/brief-apuesto-ad-andorra.md` (earlier Andorra pass) states *"Pricing: Floor €15K | Strategic €50K–€100K | Top Buyer €100K–€500K+"* and its negotiation table opens UNNIC at €100K. Left untouched in this pass — flagged so the two internal positions are visible side by side.

---

## §5 Overlap vs the existing apuesto.ad folder (10/10 contacts already present, 0 new)

`DOMAINS/apuesto.ad/01-research/apuesto-ad-andorra-contacts.csv` (prior 10-col file) already lists **the same 10 contacts / 8 companies** — this workbook is its source. Deltas found in that pass, now superseded by the canonical CSV:

| Item | Prior 10-col CSV | This workbook (authority) |
|---|---|---|
| Emails | 5 of 10 rows filled; **blank for Iván (row 2), Erik (row 4), Executive Man (row 7)**, Pyrénées (row 6); Gallery has `gallery@fastmoda.ad` only | all 10 rows filled: `info@unnicandorra.com` ×2, `pollyanna@pollyanna.ad` ×2, `gallery@fastmoda.ad / contact@fastmoda.ad`, `(via pyrenees.ad)`, `executive.and@gmail.com`, `info@altitudigital.com`, `hola@daimatics.agency`, `hola@wearewow.com` |
| Budgets, addresses, websites, LinkedIn, source notes, "Why They Want It" verbatim | not carried | carried (canonical CSV `notes` / `motivation` / `source_urls`) |
| DMPS scores + Spanish micro-messages | internal additions (DMPS 78–95) | not in the vendor source — **not** re-asserted here |
| Pricing in micro-messages | **contains "Desde €15K"** in first-touch micro-messages (rows 1, 3, 5, 6, 8, 9) | conflicts with the standing **no-pricing-in-first-touch** rule → flagged, not edited; the 3 vendor templates carry no price |

The prior CSV is **not deleted or edited**; the canonical 20-col `leads_apuesto.ad.csv` is the file to consume. Also already in the folder from earlier passes (untouched): `leads_apuesto.ad.md`, `contact-sheet_apuesto.ad.md`, `brief-apuesto-ad-andorra.md`, `brief_apuesto.ad.md`, `email-pack_apuesto.ad.md`, `micro-messages_apuesto.ad.md`, `apuesto-family-bundle.md`, `apuesto-portfolio-buyers.md`, `apuesto-portfolio-contacts.md`, `apuesto-missing-contact-priority.md`.

---

## §6 Other vendor claims — recorded, not verified in session

- `"Only CRAJ-licensed casino in Andorra"` and `"Backed by Grupo Orenes"` (JOCS S.A./UNNIC rows) — vendor statements, not checked.
- `.ad "newly globally open (Oct 2024)"` / `"recientemente abierta al público mundial"` — vendor statement, not checked.
- `~44.6% Spanish speakers in Andorra`, `500 million+ native speakers worldwide` — vendor figures, no source cited in the sheet.
- `"Apuesto" = "handsome/dashing"` / `"elegante, distinguido, bien vestido"` — dictionary sense used throughout the vendor copy; not re-verified here.
- Template flags (unverifiable guarantee, manufactured urgency, exclusivity, availability) are listed at the top of `02-outreach/APUESTO-AD-ANDORRA-EMAIL-TEMPLATES_ES_2026-12-18.md` — the templates are **drafts, not approved copy**.

---

## §7 Open items for the lead / owner

1. **Valuation ruling:** $3,000 internal anchor vs the vendor ladder (€15K floor / €50–100K strategic / €100–500K+ top, EXTERNAL-UNVERIFIED). Annotated in the ranked CSV; unresolved.
2. **Package:** owner to confirm what is actually for sale (apuesto.ad standalone, or the **4 owned** domains of the Apuesto package) and to refresh the live page — it still lists 3 lapsed domains as FOR SALE.
3. **Re-verify the 3 SOURCE-ONLY addresses** (`gallery@fastmoda.ad` / `contact@fastmoda.ad`, `executive.and@gmail.com`, `hola@wearewow.com`) before any send; the 4 verified addresses are all generic company inboxes.
4. **Templates:** delete the flagged lines (guarantee, urgency, exclusivity), confirm sender identity (`[Su nombre]`); no pricing in first-touch stands.
5. **Freeze lift + per-send instruction** — nothing fires from this PR; HOLD banners and the freeze line are intact.
6. **Hold list:** apuesto.ad is one of the 13 LIVE domains with an old campaign folder — not sellable until the owner confirms (sweep #114 §4.5).
