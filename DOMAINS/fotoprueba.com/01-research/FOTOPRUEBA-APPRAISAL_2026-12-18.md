# fotoprueba.com — Appraisal with Provenance

> **Task:** owner directive 2026-12-14 (new-domain dossier #3 of 3, value order) · **Wave date:** 2026-12-18 · **Author:** domain-researcher · **Comp source:** DNJournal (`domain-comps-dnjournal` skill) · **NameBio: NOT touched** (standing IP-level WAF block — never attempted)
> **SEND FREEZE intact** — research only. No copy authored, nothing sends, no pricing in any buyer-facing text (there is no buyer-facing text).
> **Subject of the ranking:** `docs/assets/NEW-DOMAIN-RANKING_2026-12-14.md` Rank 4 — ask **$2,500**, "realistic band" $1,500–$4,000, `EXTERNAL-UNVERIFIED`, "no direct comp". §5 tests that figure against the archive comps found this wave.
> **Context update (2026-12-14 owner confirmation):** `proofie.org` + `fotoneta.app` + `akivi.app` are **live owner-built products** (FotoNeta / Proofie photo-proof family, built by cerebrado.com) — **NOT for sale**. `fotoprueba.com` is **verified parked** (this wave, §0.1): it is **standard sell inventory**.

---

## 0. Asset facts (RDAP-verified this wave, 2026-12-18)

| Field | Value | Source |
|---|---|---|
| Domain | fotoprueba.com | — |
| Registrar | **Spaceship, Inc.** (IANA Registrar ID 3862) | RDAP `https://rdap.verisign.com/com/v1/domain/fotoprueba.com`, fetched 2026-12-18 |
| Created | **2026-11-30 19:45:35Z** | same |
| Expires | **2027-11-30 19:45:35Z** | same |
| Last changed | 2026-11-30 19:45:35Z | same |
| Status | `clientTransferProhibited` | same |
| Nameservers | `LAUNCH1.SPACESHIP.NET`, `LAUNCH2.SPACESHIP.NET` | same |
| DNSSEC | **signed** — `delegationSigned: true`, DS keyTag 10493, alg 13, digestType 2 | same |
| Register row | `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` — Active, expires Nov 30 2027, **351 days**, **auto-renew ON**, registrar Spaceship; notes flag it as absent from the v1 register and "not among the owner-named additions — discrepancy flagged" (resolved 2026-12-14: owner confirmed the additions) | register v2 |

**Renewal pressure: none.** ~12 months to expiry, transfer-locked at the registry, auto-renew ON per the register export. No disposition decision is forced by this domain in 2026.

### 0.1 Live state — PARKED (verified this wave, 2026-12-18)

| Check | Result |
|---|---|
| `http://fotoprueba.com/` | **HTTP 200**, 38,811 bytes, `<title>Parking Page</title>`, `<h1>Parking Page</h1>` — the **Spaceship registrar parking page** (assets served from `parking.spaceship-cdn.com`; copy: "Registered at … Get it online with cloud-based Shared Hosting …", a placeholder string "yourwebsite.com" is printed in the template) |
| `https://fotoprueba.com/` | **TLS failure** (curl exit code 000, no HTTP response) — no certificate is served for HTTPS; matches the lead's 2026-12-14 check ("HTTP 200 Parking Page, TLS broken") |
| `fotocertificada.com` | HTTP **302** → `http://www.fotocertificada.com/`; HTTPS 000 — registrar parking shell |
| `fototestigo.com` | HTTP **302** → `http://www.fototestigo.com/`; HTTPS 000 — registrar parking shell |

**Conclusion:** `fotoprueba.com` carries **no product and no content** — a parked Spaceship name. This dossier is therefore a standard sell-dossier, as briefed.

### 0.2 Cluster adjacency — what sits next door (and what is NOT for sale)

The register holds a whole **"foto-" Spanish family**. Live state checked 2026-12-18 (HTTP, `curl`):

| Domain | Registrar / expiry (register v2) | Observed 2026-12-18 | Disposition |
|---|---|---|---|
| **fotoprueba.com** | Spaceship · Nov 30 2027 · ON | HTTP 200 "Parking Page" | **SELLABLE — this dossier** |
| **fotocertificada.com** | Namecheap · Dec 09 2027 · ON | 302 → www, parking shell | **SELLABLE sibling** (Spanish "certified photo") |
| **fototestigo.com** | Namecheap · Dec 09 2027 · ON | 302 → www, parking shell | **SELLABLE sibling** (Spanish "photo witness") |
| fotoneta.app | Namecheap · Dec 09 2027 · ON | HTTP 200 — "FotoNeta — Fotos que prueban. La neta en un solo link." | **live owner product — NOT for sale** (owner-confirmed 2026-12-14) |
| akivi.app | Namecheap · Nov 28 2027 · ON | HTTP 200 — "FotoNeta — Captura" | **live owner product — NOT for sale** |
| proofie.org | Spaceship · Nov 30 2027 · ON | HTTP 200 — "Proofie — Photos that back you up. Proof in a single link." | **live owner product — NOT for sale** (owner-confirmed) |
| fotobitacora.com | Namecheap · Oct 22 2027 · ON | HTTP 200 — `<title>Fotobitácora de Campo</title>` (2,715 bytes) | ⚠️ **live page observed this wave — disposition not ruled; NOT offered in this dossier** |
| fotobrujo.com | Namecheap · Sep 09 2027 · ON | HTTP 200 — "FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis" (ES/EN, AI photo restoration, published `hola@fotobrujo.com`) | ⚠️ **live product observed this wave — disposition not ruled; NOT offered in this dossier** |

**The package angle (owner decision pending on cluster marketing).** Three coherent, sellable Spanish "photo-proof" `.com`s sit in one family: **fotoprueba** (photo proof / photo test) + **fotocertificada** (certified photo) + **fototestigo** (photo witness). A single buyer building a Spanish photo-evidence / photo-verification product could want all three as a product line (the three names read like one brand family). A trio anchor sits in §4. **Exclusion rule for any package offer: the live product family (proofie.org, fotoneta.app, akivi.app) is NOT for sale and must never be bundled.** Two further live pages were found this wave (fotobitacora.com, fotobrujo.com) — the owner should rule whether those are products or inventory before any cluster offer is built; they are **not** part of this dossier's ask.

---

## 1. What the name actually is (established before any prospecting)

| # | Check | Result |
|---|---|---|
| R1 | Structure | **Two common Spanish nouns compounded**: `foto` (clipping of *fotografía*, "photo") + `prueba` ("test", "proof", "trial", "evidence"). 10 letters, one word, no hyphen, no numeral, no accent — perfectly typeable |
| R2 | Reading in Spanish | **"photo proof" / "photo test"** — a plain, immediately intelligible compound: *una foto que prueba algo* — a photo that proves something. Both components are everyday Spanish words; the compound needs no explanation to an ES reader |
| R3 | Pronunciation | **Unambiguous in Spanish**: fo-to-PRUE-ba. No stress, vowel or syllable question (contrast the `chiut.com` dossier's main liability) |
| R4 | Is `fotoprueba` itself a lexicon entry? | **Not verified this wave** — no dictionary lookup was run for the compound; it is presented as a compound of two ordinary Spanish words, not as a dictionary headword |
| R5 | Legal / evidence reading | Spanish legal usage says *"prueba fotográfica"* for photographic evidence — the compound reads naturally as "photo evidence", which is the exact semantic space of a photo-proof / photo-verification product |
| R6 | English reading | Non-Spanish speakers read it as "photo prueba" — it is **not** an English word and will not be parsed by an English-only buyer; the name is Spanish-market-first |

**What it is NOT:** not a brandable coinage (contrast chiut), not a single-word category noun (contrast Lavanderia.com / Coches.es in §2c), not an English keyword. Its value rests on **reading cleanly to a Spanish speaker in exactly the photo-proof/photo-test space**.

**Core liabilities, stated plainly:**
- **Two-word compound** — DNJournal's compound class prices far below single words (§2b vs §2c): the whole honest band is four figures.
- **No exact-match company or brand was verified using the exact string `fotoprueba`** this wave. No search-engine query was run (prior dossiers recorded DuckDuckGo bot-challenge and Mojeek 403 — not retried); absence of evidence, not evidence of absence.
- **The word *prueba* is generic** in Spanish — it is how a Spanish product says "test" or "proof", so it is a descriptor more than a brandable; a company can adopt it, but it does not block anyone else.
- **The "photo verification" category in Spain is thin and its players are large firms** already on their own `.com`/`.es` brands (Facephi, Veridas, Tinsa …) — see the buyer research's honest-fit flag.

---

## 2. Comparable sales — every row with its source

All rows read from **DNJournal** (free, plain HTML, no WAF), **fetched 2026-12-18**. Coverage this wave: **84 report pages** —

- **24** bi-weekly reports from 2026 (index at `https://www.dnjournal.com/archive/domainsales-archive.htm`, from `2026/0121.htm` to `2026/1216.htm`);
- **50** bi-weekly reports from 2024–2025, URLs found by date-probing `https://www.dnjournal.com/archive/domainsales/YYYY/MMDD.htm` (the 2024 and 2025 archive **index** pages returned **HTTP 500**; only the 50 URL patterns that returned HTTP 200 were fetched — missing weeks are **not accessed**, never "no sales");
- **10** annual Top-100 charts, 2016–2025 (`/archive/domainsales/YYYY/YYYY-top-100-sales-charts.htm`).

Extraction: flatten HTML → regex `domain  $price` → dedupe on (domain, price) → **14,692 distinct reported sales** (12,986 of them from the 2024–2026 bi-weekly reports). Every row below carries its report URL; the pattern is `https://www.dnjournal.com/archive/domainsales/<page>`.

### 2a. The direct structural class: "foto-" `.com` compounds (4 sales located)

| # | Comparable | Price (USD) | DNJournal page (URL suffix after `/archive/domainsales/`) | Note |
|---|---|---|---|---|
| C1 | **fotograf.com** | **$10,000** | `2025/0205.htm` | 8-letter word-like form ("photographer" in German/Swedish) — **ceiling marker**, not a compound |
| C2 | **luxfoto.com** | **$3,599** | `2026/0218.htm` | 3+3 compound "lux" + "foto" — the cleanest foto-compound comp |
| C3 | **fotolist.com** | **$3,500** | `2026/1021.htm` | "foto" + "list" — foto-prefix compound |
| C4 | **cc-foto.com** | **$2,900** | `2026/0610.htm` | hyphenated brand+ "foto" |

**No `prueba`, `testigo`, `certificad` or `verific` `.com` sale appears anywhere in the 14,692-sale extraction** — recorded as **NOT LOCATED** in coverage, never as "never sold". The ranking's statement that no "foto-" sale appeared on the chart it fetched (2026-12-14) was true of **that single live chart**; the archive scan this wave finds four.

### 2b. The structural class: two-word Spanish compounds in `.com` (manually vetted, 12 sales)

| # | Comparable | Price (USD) | DNJournal page |
|---|---|---|---|
| C5 | casagrande.com | $15,032 | `2025/0625.htm` |
| C6 | casavolta.com | $5,320 | `2026/1021.htm` |
| C7 | promoregalo.com | $5,276 | `2024/0320.htm` |
| C8 | musicaandina.com | $4,000 | `2026/0429.htm` |
| C9 | creditotal.com | $3,885 | `2024/0911.htm` |
| C10 | delalibro.com | $3,800 | `2024/1211.htm` |
| C11 | casavel.com | $3,499 | `2026/1021.htm` |
| C12 | motopartes.com | $3,000 | `2025/0219.htm` |
| C13 | restaurantelua.com | $2,272 | `2026/1007.htm` |
| C14 | cocinahermanas.com | $2,250 | `2026/1007.htm` |
| C15 | energiasrenovaveis.com | $2,160 | `2026/1216.htm` (Portuguese, not Spanish — flagged) |
| C16 | casacara.com | $2,000 | `2024/0403.htm` |

Vetting note: this list was assembled by matching a Spanish-word token list as a prefix or suffix of the base name, then hand-removing English/geo false positives (Florida-*, *automation*, etc.). C5 (casagrande) is Spanish/Italian/Portuguese — kept and flagged; C15 is Portuguese — kept and flagged; both are **only** class context. Names like `afropa.com` ($5,500) and `sexymoda.com` ($4,256) were **excluded** as not cleanly Spanish compounds.

**Class statistics (n=12):** range **$2,000–$15,032**; **median $3,650**; excluding the $15,032 outlier **median $3,499** (n=11, range $2,000–$5,320); **10 of the 12 sit between $2,000 and $5,320**.

### 2c. Ceiling markers — Spanish single-word / category sales and Spanish-language premiums (NOT comparable)

| Comparable | Price as published | Venue | DNJournal page |
|---|---|---|---|
| HechoEnMexico.com ("Made in Mexico" in Spanish) | $150,000 | Afternic | `2025/0430.htm` |
| Coches.es ("cars" in Spanish) | €120,000 = **$130,800** | Sedo | `2025/0402.htm` |
| Viajes.es ("travel" in Spanish) | €147,000 = **$166,110** | Nidoma/Sedo | `2019/2019-top-100-sales-charts.htm` |
| Apuestas.es ("bets" in Spanish) | €111,625 = **$122,788** | Sedo | `2020/2020-top-100-sales-charts.htm` |
| Hoteles.es ("hotels" in Spanish) | €80,000 = **$90,400** | Backorders | `2018/2018-top-100-sales-charts.htm` |
| Lampara.es ("lamp" in Spanish) | €36,000 = **$38,520** | Sedo | `2016/2016-top-100-sales-charts.htm` |
| Lavanderia.com ("laundry" in Spanish) | €18,500 = **$21,275** | Sedo | `2026/0401.htm` |
| Arriba.com ("above" in Spanish) | $200,000 | DomainSource/Sedo | `2021/2021-top-100-sales-charts.htm` |

These prove a **Spanish-language end market exists at premium levels** — for **single words and big verticals**. They price nothing about a two-word compound and must never be quoted as `fotoprueba.com` anchors.

### 2d. Photo / verification keyword comps, other TLDs (ceiling markers only)

| Comparable | Price (USD) | DNJournal page |
|---|---|---|
| truescan.ai | $120,000 | `2026/0909.htm` |
| pics.ai | $50,000 | `2023/2023-top-100-sales-charts.htm` |
| witness.ai | $35,000 | `2024/0306.htm` |
| astrophotography.com | $28,750 | `2024/0221.htm` |
| verifiable.ai | $10,999 | `2026/0923.htm` |
| familyphotos.com | $9,999 | `2024/0814.htm` |
| proofvision.com | $5,900 | `2025/0806.htm` |
| photofilm.com | $3,995 | `2026/0304.htm` |
| thephotobook.com | $3,988 | `2026/0204.htm` |
| verifynow.com | $2,800 | `2025/0827.htm` |
| photoshared.com | $2,746 | `2026/1118.htm` |

**Read:** the *proof/verify* keyword carries real money in `.ai` ($10,999–$35,000) and the *photo* keyword in `.com` clusters **$2,700–$10,000** for compounds. Neither reaches the `fotoprueba` class price band; the closest structural neighbour is **proofvision.com $5,900** (an English compound, 2025).

### 2e. The `.es` market reference (43 `.es` sales in coverage)

`.es` stats: n=43, min $1,069, **p25 $2,436, median $2,925, p75 $3,932, p90 $8,800**, max $65,000 (normal.es). Recent examples: pagos.es **$2,995** (`2026/0708.htm`), elcoche.es **$3,420** (`2026/0722.htm`), casarural.es **$2,850** (`2026/0722.htm`), furgoneta.es **$3,510** (`2026/0513.htm`), peptidos.es **$3,944** (`2026/0909.htm`), joyland.es **$5,600** (`2026/1104.htm`), koreanbeauty.es **$5,500** (`2024/0515.htm`). Spanish-market buyers pay a **median under $3,000** for `.es` names — a fair reference for what this buyer pool spends.

---

## 3. What the comps say

1. **The foto- `.com` compound class is $2,900–$3,599** (C2–C4) — three sales, tight. C1 fotograf.com ($10,000) is a word-form outlier and marks the top of the shape, not the centre.
2. **The two-word Spanish compound `.com` class has a median of $3,650** (n=12; $3,499 excluding the $15,032 outlier) with 10/12 between $2,000 and $5,320. That is **the class `fotoprueba.com` actually belongs to**, and it is the cleanest evidence this wave.
3. **The `.es` market median is $2,925** — the Spanish buyer pool's spending centre is under $3,000.
4. **`fotoprueba.com` sits mid-pack inside its class**: same shape as luxfoto ($3,599) / fotolist ($3,500) / casavolta ($5,320) / motopartes ($3,000); a bit longer (10 letters) than most but fully readable, and the only one in the class whose meaning is *proof/evidence* — a semantic match to a real, if small, category.
5. **Nothing supports a five-figure price for a compound.** The single-word Spanish sales and the `.ai` proof-keyword sales are different markets.

---

## 4. Honest bands for fotoprueba.com

Options-only discipline: **defensible market-value estimates, not guaranteed sale prices**; no offer, listing or inquiry data exists for this domain.

| Band | Range (USD) | What it represents | Peer evidence |
|---|---|---|---|
| **Liquidation floor** | **$800 – $1,500** | Reseller / expired-auction outcome. Below DNJournal's reporting threshold — **judgement, not a comp** | class minimum C16 casacara.com $2,000 |
| **Expected sale** (retail, 6–18 months) | **$2,000 – $4,000**, centre ≈ **$3,000** | The realistic negotiated outcome with a Spanish-market buyer or a brandable buyer | C2–C4 $2,900–$3,599; §2b median $3,650 (≈$3,499 ex-outlier); `.es` median $2,925 |
| **Strong strategic outcome** | **$5,000 – $7,500** | Requires **one buyer with a specific reason** — e.g. a Spanish photo-verification product wanting the exact compound, or a buyer who wants the trio | C6 casavolta $5,320; C7 promoregalo $5,276; C1 fotograf $10,000 (word form); proofvision.com $5,900 |
| **Ask / anchor** | **$2,500** (the ranking's figure) | **Defensible but low**: at/below the class median, so it is an ask that should move. The class supports a listing anchor of **$4,000–$5,000** (judgement) | C2–C4; §2b median |

**Package (trio) reference — fotoprueba + fotocertificada + fototestigo (all three sellable):** anchoring the trio at **$8,000–$10,000** (~$2,700–$3,300 per name, at the class centre) is supportable by the same comps — **judgement, `EXTERNAL-UNVERIFIED`**, and **subject to the owner's cluster-marketing ruling**. The live product family (proofie.org, fotoneta.app, akivi.app) is **not for sale** and must be excluded from any package.

**Explicitly not supported:** any anchor above **~$10,000 for a single name** (the only class sale above $10,000 is C5 casagrande at $15,032, a different, very short, pan-Latin word), and any use of the single-word Spanish or `.ai` proof-keyword comps (§2c, §2d) as anchors.

---

## 5. Reconciliation with the merged ranking (PR #108 / ranking doc, Rank 4)

The ranking: **ask $2,500**, "realistic band $1,500–$4,000 — `EXTERNAL-UNVERIFIED` (no direct comp)", provenance = "no Spanish compound `.com` and no 'foto-' sale appears in the DNJournal chart fetched 2026-12-14 … built by class, not by comp".

**On the evidence in §2–§4:**

- **Now it *does* have comps.** The archive scan (84 DNJournal pages, 14,692 sales) finds **4 foto- `.com` sales** and **12 vetted Spanish compound `.com` sales**; the ranking's "no comp" statement was true only of the single live chart it fetched.
- **The direction of the ranking's number is right; it is if anything conservative.** $2,500 sits **at or below the class median** ($3,650; $3,499 ex-outlier) and below the foto- `.com` cluster (C2–C4 $2,900–$3,599). Expected sale is **$2,000–$4,000** — so the ranking's "$1,500–$4,000" band is **confirmed**, with its centre near **$3,000** (higher than the band's midpoint $2,750).
- **As an ask, $2,500 is a placeholder, not an anchor.** On this evidence the class supports an anchor of **$4,000–$5,000** for the single name; $2,500 is the number that *should* transact quickly rather than a number that leaves negotiating room.
- **The ranking's other ES compounds** (fotobitacora, fotobrujo, fotocertificada, fototestigo, fotoneta.app) remain **unpriced**; this wave found the first two **live** (see §0.2) — owner ruling needed before they enter any cluster offer.
- **Ranking order ($18K > $8K > $4K > $2.5K) is not disturbed** — these are asks and the same compression applies to all four.

**Verdict: LOW-value, low-four-figure asset — the *cheapest and cleanest* of the four, with a now-real comp base.** Honest exit band **$2,000–$4,000** (centre ≈ $3,000), strategic ceiling **$5,000–$7,500** with a specific buyer, floor **$800–$1,500**, ranking ask **$2,500** (defensible-low). Because the sale price is small, the 20% success fee is ~$400–$800 — this is a **listing asset, not a campaign asset**.

---

## 6. What this wave does NOT assert

- **No NameBio figure.** Never attempted, per the standing IP-level WAF block.
- **No offer, listing or inquiry data.** Afternic/Sedo/Dan listing status was **not retrieved**; nothing claimed.
- **No auto-renew or registrar-account state** beyond the register-v2 export (RDAP does not expose it).
- **No trademark clearance.** `fotoprueba` / `fotoprueba.com` was **not** searched in EUIPO, OEPM, USPTO or UKIPO this wave; the buyer's diligence.
- **No dictionary lookup** for the compound `fotoprueba` (R4); `foto`/`prueba` are cited as ordinary Spanish usage, not as a fetched dictionary entry.
- **No claim that no company uses the string** — no search-engine query was run this wave (prior dossiers recorded DDG bot-challenge / Mojeek 403, not retried).
- **No pricing asserted to any buyer** — no buyer-facing text exists.
- **No assertion that fotobitacora.com or fotobrujo.com are owner products** — only that they are in the owner's register and served live pages on 2026-12-18.

---

## 7. Provenance ledger

| Item | Provenance | Status |
|---|---|---|
| Registrar / created / expires / status / NS / DNSSEC | Verisign RDAP, fetched 2026-12-18 | **VERIFIED** |
| Register-v2 row (Active, expiry, auto-renew ON, Spaceship) | `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` | **VERIFIED (register)** |
| Parked state ("Parking Page" HTTP 200, Spaceship parking assets, HTTPS TLS failure) | curl, 2026-12-18 | **VERIFIED** |
| Sibling states (fotocertificada/fototestigo 302→www; fotoneta.app / akivi.app / proofie.org live; fotobitacora / fotobrujo live) | curl HTTP 200/302 + `<title>`, 2026-12-18 | **VERIFIED (as observed)** |
| C1–C16 and §2c–§2d comps | DNJournal report pages (per-row URL suffix), fetched 2026-12-18 | **VERIFIED (as published by DNJournal)** — market context, not our valuation |
| 14,692-sale extraction; class medians and `.es` percentiles | Script over the 84 fetched DNJournal pages; reproducible from the URLs in §2 | **VERIFIED (derived)** |
| 2024/2025 archive index pages → HTTP 500 | curl, 2026-12-18 | **NOT ACCESSED** via index; 50 bi-weekly URLs reached by date-probe |
| §2b Spanish-compound vetting | Token prefix/suffix match + manual removal of English/geo false positives | **PARTIAL** — manual classification; C5/C15 flagged as non-Spanish-only |
| §1 readings R1–R6 | Spanish-language common usage + team judgement; no dictionary fetch | **EXTERNAL-UNVERIFIED** |
| §4 bands, trio reference | Team judgement over C1–C16 | **EXTERNAL-UNVERIFIED estimate** — options only, no offer data |

---

*Comp method: `domain-comps-dnjournal` skill. Chart-rollover warning: `https://www.dnjournal.com/domainsales.htm` always serves the current fortnight; the archive URLs cited above are stable, but each row's price is quoted here for the record.*
