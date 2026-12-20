# Contacts-research merge — never-invent gate on the owner's 144-row research file (2026-12-20)

**Source:** `/home/team/shared/uploads/business_contacts_research.csv` — 144 data rows (owner's LLM contact research), 26 company labels. **Upload not modified.**
**Output:** `docs/assets/CONTACTS-RESEARCH-MERGE_2026-12-20.csv` — one row per input row, same order, 11 columns.
**Method:** every row with a cited `email_source_url` was re-fetched on 2026-12-20 (single plain `curl` with a normal browser User-Agent — no captcha, login, proxy or alternate-address workaround). Email strings were searched literally in the rendered text AND in the raw HTML (these pages embed addresses in JSON/data blocks). SEC.gov answered 403 to a browser User-Agent and 200 once the request carried the declared User-Agent the SEC's own access policy asks for (`TurnKeySold Research research@turnkeysold.com`); that is the sole retry method used and it fetched the same URLs the LLM cited.
**Status:** RESEARCH ONLY — SEND FREEZE intact. Nothing authored, nothing sent. **0 emails invented.** Missing/unreadable pages were recorded as UNVERIFIED or DEAD-SOURCE, never as "not published".

## 1. Gate counts (one per input row, 144 total)

| gate_status | rows | what it means |
|---|---|---|
| VERIFIED-VERBATIM | 6 | claimed address appears literally on the cited page and is a personal/named or direct address |
| VERIFIED-GENERIC | 38 | claimed generic inbox appears literally on the cited page (or on the same company page fetched this pass where the LLM cited no URL) |
| UNVERIFIED | 36 | could not be confirmed: no URL cited, page did not show the string, or the re-fetch was walled (403/400/404) |
| PATTERN-INFERRED | 10 | patterns, masked addresses and role-guesses — carried as-is, flagged, never fired on |
| DEMOTED | 4 | page WAS fetched and contradicts the claim |
| DEAD-SOURCE | 1 | cited source domain is gone |
| NOT-FOUND | 49 | LLM found no email; carried as-is |

**Caveats inside the counts (no double-counting):** VERIFIED-GENERIC includes **6 phone-number rows** (not emails): Ramp main support line, Payhawk 7 office lines, Henry Meds, LifeMD, KetoCo, PronoKal UK. VERIFIED-VERBATIM includes **1 postal-address row** (PronoKal, LLM status "—"). Excluding those: **37 verified email rows** — 5 VERIFIED-VERBATIM personal, 32 VERIFIED-GENERIC inboxes.

## 2. The gold rows — companies with a VERIFIED-VERBATIM personal email

| company | person | email | where it was literally found (fetched 2026-12-20) |
|---|---|---|---|
| Harvey | Winston Weinberg | winstonweinberg@gmail.com | https://globallegalleaders.com/consultant/272/winston-weinberg.html |
| Legora | Max Junestrand | max@junestrand.com | https://globallegalleaders.com/consultant/271/max-junestrand.html |
| Karta | Freddy Juez | freddy@conkarta.com | https://app.conkarta.com/public/TermsAndConditions.html |
| LifeMD | Justin Schreiber | justin@lifemd.com | https://www.sec.gov/Archives/edgar/data/948320/000149315223022145/ex10-1.htm |
| LifeMD | Eric H. Yecies | eric@lifemd.com or legal@lifemd.com | https://www.sec.gov/Archives/edgar/data/948320/000149315223022145/ex10-1.htm (LLM cited no URL; found here 2026-12-20) |

**4 companies carry ≥1 VERIFIED-VERBATIM personal email: LifeMD (2 rows: justin@lifemd.com; eric@lifemd.com / legal@lifemd.com) · Harvey · Legora · Karta.** Provenance matters: only LifeMD's are on the company's own filing (SEC 8-K exhibit 10-1); Karta's is on Karta's own public Terms & Conditions page; Harvey's and Legora's are on a third-party directory (globallegalleaders.com), and Harvey's is a personal Gmail address, not a harvey.ai address.

A further **32 VERIFIED-GENERIC email rows** across 18 companies survive the gate: Payhawk also has a named-person address published verbatim in a press release — **georgi.ivanov@payhawk.com** (natlawreview.com) — which the LLM had filed as GENERIC-INBOX; treat it as a named contact, not a mailbox.

## 3. What did NOT survive — every failed claim, named
### 3a. DEMOTED — page fetched, claim contradicted (4)

- **Henry Meds** — `nathaniel.armer@henrymeds.com` — Cited URL contactout.com/Nathaniel-Armer returns HTTP 404 (page does not exist) on 2026-12-20 — no email displayed. LLM itself said 'per aggregator' + 'search result snippet'.
- **Henry Meds** — `npsf3001@gmail.com` — Cited URL contactout.com/Nathaniel-Armer returns HTTP 404 (page does not exist) on 2026-12-20 — no email displayed.
- **Henry Meds** — `nathanielandco@hotmail.co.uk` — Cited URL contactout.com/Nathaniel-Armer returns HTTP 404 (page does not exist) on 2026-12-20 — no email displayed.
- **LifeMD** — `justin@lifemd.com (also confirmed in 2026 DEF 14A)` — Cited page (LifeMD 2026 DEF 14A on sec.gov, fetched 2026-12-20 HTTP 200) contains NO @lifemd.com email address — only the website ir.lifemd.com. 'Also confirmed in 2026 DEF 14A' is not supported by the page. The address itself IS verified on the 8-K exhibit ex10-1.htm (merge row 114).

### 3b. DEAD-SOURCE (1)

- **Harvey** — `inquiries@gabepereyra.com` — Fetched 2026-12-20 HTTP 200: gabepereyra.com now serves 'This site is unavailable — This site has been removed and is no longer available.' Email not present on the page.

### 3c. UNVERIFIED (36) — claim not confirmed (walled, not on page, or no URL cited)

_Row = data-row number in the input CSV (1 = first owner row, header excluded)._

| Row | company | email claimed | LLM status | why it did not verify |
|---|---|---|---|---|
| 11 | Hims & Hers | investors@forhims.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on investors.hims.com (bot wall) — claim neither confirmed nor disproved. Wall, not 'not published'. |
| 13 | Hims & Hers | directors@forhims.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on investors.hims.com (bot wall) — claim neither confirmed nor disproved. |
| 15 | Hims & Hers | press@forhims.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on businesswire.com (bot wall) — claim neither confirmed nor disproved. |
| 20 | Noom | geoff.cook@noom.com | PUBLISHED-VERBATIM | Re-fetch failed 2026-12-20: HTTP 403 on elliott.org (bot wall) — claim neither confirmed nor disproved. Claim comes from a third-party consumer-advice page, not noom.com. |
| 26 | Noom | saeju@noom.com | PUBLISHED-VERBATIM | Re-fetch failed 2026-12-20: HTTP 403 on contactout.com (aggregator wall) — claim neither confirmed nor disproved. Aggregator source, not noom.com. |
| 28 | Noom | support@noom.com | GENERIC-INBOX | Fetched 2026-12-20 HTTP 200 (noom.com/support/contact-support/) — 'support@noom.com' does NOT appear; the only @noom.com address on that page is 'partnersupport@noom.com'. Claim not confirmed. |
| 42 | WeightWatchers | WeightWatchers@icrinc.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on corporate.ww.com (bot wall) — claim neither confirmed nor disproved. |
| 46 | Mochi Health | hello@joinmochi.com | GENERIC-INBOX (low confidence) | No source URL cited by the LLM — nothing to re-fetch. Not found on joinmochi.com/contact-us fetched this pass (that page lists info@, hr@, press@, pharmacy@). Claim remains unverified. |
| 56 | Naturhouse | info@naturhouse.com | GENERIC-INBOX | Fetched 2026-12-20 HTTP 200 (naturhouse.com/en/contactos/) — 'info@naturhouse.com' does NOT appear; the page shows only 'accionista@naturhouse.es' plus a contact form. Claim not confirmed. |
| 57 | Naturhouse | usa@naturhouse.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 58 | Naturhouse | contact@naturhouse.fr | GENERIC-INBOX | Fetched 2026-12-20 HTTP 200 (naturhouse.fr/mentions-legales) — no email address of any kind on the page. Claim not confirmed. |
| 61 | Ramp | press@ramp.com | GENERIC-INBOX (medium confidence) | No source URL cited by the LLM (medium confidence) — nothing to re-fetch. ramp.com/press, fetched this pass HTTP 200, contains no email address at all. Claim remains unverified. |
| 62 | Ramp | communications@ramp.com | GENERIC-INBOX (system email) | No source URL cited by the LLM — nothing to re-fetch. ramp.com/press, fetched this pass HTTP 200, contains no email address at all. Claim remains unverified. |
| 64 | Harvey | winston@harvey.ai | PUBLISHED-VERBATIM (per aggregator) | Re-fetch failed 2026-12-20: HTTP 403 on contactout.com (aggregator wall) — claim neither confirmed nor disproved. Aggregator source, not harvey.ai. |
| 68 | Harvey | support@harvey.ai | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 69 | Harvey | press@harvey.ai | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 77 | Payhawk | hristo@payhawk.com | PUBLISHED-VERBATIM (per aggregator) | Re-fetch failed 2026-12-20: HTTP 403 on contactout.com (aggregator wall) — claim neither confirmed nor disproved. Aggregator source, not payhawk.com. |
| 78 | Payhawk | raxevsky@gmail.com | PUBLISHED-VERBATIM (per aggregator) | Re-fetch failed 2026-12-20: HTTP 403 on contactout.com (aggregator wall) — claim neither confirmed nor disproved. Aggregator source, personal Gmail address. |
| 83 | Payhawk | security@payhawk.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Payhawk's contact page fetched this pass lists support@, sales@, partners@ only. Claim remains unverified. |
| 84 | Payhawk | dpo@payhawk.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 91 | Fragment | press@fragment.dev | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on businesswire.com (bot wall) — claim neither confirmed nor disproved. |
| 97 | Karta | support@conkarta.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. conkarta.com/security/ fetched this pass lists security@ only. Claim remains unverified. |
| 99 | Karta | WhatsApp: +1 (786) 746-7873 | GENERIC-INBOX | Fetched 2026-12-20 HTTP 200 (conkarta.com/sitemap) — the page is a bare sitemap and carries no WhatsApp number or phone. Claim not confirmed. |
| 105 | Calibrate | press@joincalibrate.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 106 | Calibrate | legal@joincalibrate.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 107 | Calibrate | Phone: (888) 513-8882 | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on crunchbase.com (bot wall) — phone claim neither confirmed nor disproved. LLM itself cited only a 'search result snippet'. |
| 116 | LifeMD | marc@lifemd.com | PUBLISHED-VERBATIM (per search snippet) | LLM cited no URL ('per search snippet') — snippet is not a page, nothing to re-fetch. Not verified. |
| 118 | LifeMD | press@lifemd.com | GENERIC-INBOX (per search snippet) | LLM cited no URL ('per search snippet') — snippet is not a page, nothing to re-fetch. Not verified. |
| 119 | LifeMD | info@lifemd.com | GENERIC-INBOX | Fetched 2026-12-20 HTTP 200 (lifemd.com/contact) — page carries no email address at all (web form only). Claim not confirmed. |
| 121 | LifeMD | press@lifemd.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. lifemd.com/contact fetched this pass carries no email address. Claim remains unverified. |
| 125 | Kiss My Keto | kissmyketo@jobs.workablemail.com | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 126 | Kiss My Keto | Phone: (310) 765-1553 | GENERIC-INBOX (unverified) | No source URL cited by the LLM — nothing to re-fetch. Claim remains unverified. |
| 133 | Keto Coach (thecoachketo.com) | info@thecoachketo.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: HTTP 403 on thecoachketo.com/contact (bot wall) — claim neither confirmed nor disproved. |
| 134 | Keto Coach (nataliejgrasso.com) | natalie@nataliejgrasso.com | PUBLISHED-VERBATIM (per search snippet) | LLM cited no URL ('per search snippet') — snippet is not a page, nothing to re-fetch. Not verified. |
| 135 | BiManán | info@bimanan.com | GENERIC-INBOX | Re-fetch failed 2026-12-20: facebook.com/biManan/ returns HTTP 400 and a login wall — claim neither confirmed nor disproved. |
| 136 | BiManán | Phone: 902 242 245 | GENERIC-INBOX | Re-fetch failed 2026-12-20: facebook.com/biManan/ returns HTTP 400 and a login wall — phone claim neither confirmed nor disproved. |

### 3d. PATTERN-INFERRED (10) — carried as-is, flagged, not counted as verified

- **Hims & Hers** — `compliance@forhims.com (partial)` (PATTERN-INFERRED (low confidence))
- **Perfect Keto** — `alex@perfectketo.com` (PATTERN-INFERRED (low confidence)
- **Harvey** — `g***@harvey.ai` (PATTERN-INFERRED (partial)
- **Legora** — `{first}@legora.com` (PATTERN-INFERRED (low confidence))
- **Fragment** — `om****@co****.io` (PATTERN-INFERRED (partial)
- **Fragment** — `v•••••@fragment.dev` (PATTERN-INFERRED (partial)
- **Fragment** — `varun@FRAGMENT.dev` (PATTERN-INFERRED (careers contact)
- **Karta** — `f***@conkarta.com` (PATTERN-INFERRED (partial)
- **Kiss My Keto** — `a******@kissmyketo.com` (PATTERN-INFERRED (partial)
- **PronoKal** — `t******@pronokalgroup.com` (PATTERN-INFERRED (partial)

**Headline for the owner:** of the 17 rows the LLM labelled PUBLISHED-VERBATIM, **6 survived as VERIFIED-VERBATIM** (5 personal emails + 1 postal address), **1 is DEAD-SOURCE**, **4 are DEMOTED** (3 Henry Meds addresses whose contactout.com URL is a 404; LifeMD's "2026 DEF 14A" claim, where that filing holds no lifemd.com email), and **6 are UNVERIFIED** (5 contactout/elliott.org pages returned 403; marc@lifemd.com and natalie@nataliejgrasso.com were cited with no URL at all).

### 3e. Companies where every claimed contact failed or remains unverified

- **Kiss My Keto** — 3 claims, all pattern/walled (no URL cited for the phone or the workable address; no site response). Nothing verified.
- **BiManán** — 2 claims (info@bimanan.com, phone), both blocked behind Facebook's login (HTTP 400). Nothing verified.
- **Ramp** — no email verified; the only verified item is the support phone on ramp.com/press. press@ramp.com and communications@ramp.com were cited with no URL and ramp.com/press carries no email address.
- **Henry Meds** — all three Nathaniel Armer addresses failed (contactout 404). Only the generic ask@henrymeds.com and the phone verified.
- **Keto Coach (thecoachketo.com)** — single claim, 403 wall. **Keto Coach (nataliejgrasso.com)** — single claim, no URL cited. **Keto Coach (keto-coach.net)** — LLM found nothing.

## 4. Per company — weight-family section (19 company labels, 102 rows)

| company | rows | VERIFIED-VERBATIM | VERIFIED-GENERIC | UNVERIFIED | PATTERN | DEMOTED/DEAD | NOT-FOUND |
|---|---|---|---|---|---|---|---|
| Ro | 4 | 0 | 2 | 0 | 0 | 0 | 2 |
| Hims & Hers | 15 | 0 | 1 | 3 | 1 | 0 | 10 |
| Noom | 10 | 0 | 2 | 3 | 0 | 0 | 5 |
| Form Health | 6 | 0 | 1 | 0 | 0 | 0 | 5 |
| WeightWatchers | 8 | 0 | 2 | 1 | 0 | 0 | 5 |
| Mochi Health | 4 | 0 | 2 | 1 | 0 | 0 | 1 |
| Perfect Keto | 3 | 0 | 1 | 0 | 1 | 0 | 1 |
| Naturhouse | 8 | 0 | 1 | 3 | 0 | 0 | 4 |
| Calibrate | 7 | 0 | 2 | 3 | 0 | 0 | 2 |
| Henry Meds | 6 | 0 | 2 | 0 | 0 | 3 | 1 |
| LifeMD | 8 | 2 | 1 | 4 | 0 | 1 | 0 |
| Kiss My Keto | 5 | 0 | 0 | 2 | 1 | 0 | 2 |
| KetoCo | 4 | 0 | 3 | 0 | 0 | 0 | 1 |
| Keto Coach (ketocoachbre.com) | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| Keto Coach (keto-coach.net) | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| Keto Coach (thecoachketo.com) | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| Keto Coach (nataliejgrasso.com) | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| BiManán | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| PronoKal | 8 | 1 | 4 | 0 | 1 | 0 | 2 |

## 5. Per company — top-15 / funding-match section (6 company labels present in the file, 42 rows)

| company | rows | VERIFIED-VERBATIM | VERIFIED-GENERIC | UNVERIFIED | PATTERN | DEMOTED/DEAD | NOT-FOUND |
|---|---|---|---|---|---|---|---|
| Ramp | 5 | 0 | 1 | 2 | 0 | 0 | 2 |
| Harvey | 6 | 1 | 0 | 3 | 1 | 1 | 0 |
| Legora | 7 | 1 | 4 | 0 | 1 | 0 | 1 |
| Payhawk | 9 | 0 | 3 | 4 | 0 | 0 | 2 |
| Fragment | 8 | 0 | 3 | 1 | 3 | 0 | 1 |
| Karta | 7 | 1 | 2 | 2 | 1 | 0 | 1 |

_(Section split assumption: the 6 non-weight companies in the file — Ramp, Harvey, Legora, Payhawk, Fragment, Karta — are the funding-match/top-15 set; the other 19 labels are the weight-family set.)_

## 6. Walls hit (re-fetch failed — never bypassed, never retried)

| host | what it returned | rows affected |
|---|---|---|
| investors.hims.com | HTTP 403 (bot wall) | Hims & Hers: investors@forhims.com, directors@forhims.com |
| businesswire.com | HTTP 403 (bot wall) | Hims & Hers press@forhims.com; Fragment press@fragment.dev |
| elliott.org | HTTP 403 (bot wall) | Noom: geoff.cook@noom.com |
| contactout.com | HTTP 403 (bot wall) on profile pages; HTTP 404 on contactout.com/Nathaniel-Armer | Noom saeju@; Harvey winston@; Payhawk hristo@ + raxevsky@; Henry Meds ×3 (404) |
| corporate.ww.com | HTTP 403 (bot wall) | WeightWatchers: WeightWatchers@icrinc.com |
| crunchbase.com | HTTP 403 (bot wall) | Calibrate phone row |
| thecoachketo.com | HTTP 403 (empty body) | Keto Coach (thecoachketo.com) info@ |
| facebook.com/biManan | HTTP 400 → login wall | BiManán info@ + phone |
| sec.gov | HTTP 403 to a browser User-Agent; **200 with the SEC-required declared User-Agent** | Hims legal@; WW legalproxy@; LifeMD justin@ (verified), LifeMD 2026 DEF 14A (no email present) |

No captcha was attempted, no login used, no proxy or alternate address tried. NameBio untouched.

## 7. Notes for the lead / owner

- **Still frozen.** This merge only grades the LLM's claims; nothing is fireable under the SEND FREEZE, and even after the freeze lifts, only the 37 verified email rows (5 personal + 32 generic) should be eligible, plus the 6 verified phone rows as fallback routes.
- **Do not carry forward as "published": the 3 Henry Meds personal addresses (contactout 404) · the 4 aggregator addresses walled behind contactout 403 (Noom saeju@noom.com, Harvey winston@harvey.ai, Payhawk hristo@payhawk.com + raxevsky@gmail.com) · the 2 snippet-only addresses with no URL (marc@lifemd.com, natalie@nataliejgrasso.com) · geoff.cook@noom.com (elliott.org 403) · gabepereyra.com (site gone).**
- **The "per aggregator" / "per search snippet" labels in the original file were accurate warnings**: all 7 PUBLISHED-VERBATIM rows whose cited source was an aggregator page (contactout.com) returned 403 or 404 and none verified; all 4 snippet-only rows carried no URL at all — one of them, eric@lifemd.com / legal@lifemd.com, was nevertheless confirmed on LifeMD's SEC 8-K exhibit fetched for another row.
- **Health-vertical companies dominate the file (19 of 26 labels).** 49 rows are NOT FOUND — these are people-level titles/LinkedIn routes the LLM could not tie to an address; that is consistent with the 2026-12-20 weight-family brief, which also found no personal emails published.

