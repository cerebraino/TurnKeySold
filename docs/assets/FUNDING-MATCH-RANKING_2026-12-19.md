# FUNDING-MATCH RANKING — >$30M recent rounds × TurnKeySold domain portfolio
**Date:** 2026-12-19 · **Owner directive:** deep search for tech companies with RECENTLY ANNOUNCED funding > $30M, matched to the portfolio's segments, ranked by outreach fit.
**SEND FREEZE intact.** Research only — no outreach copy authored, nothing sends.
**Companion CSV:** `docs/assets/funding-match_2026-12-19.csv` (one row per company-domain match).

---

## Window, threshold, method (what was actually used)
- **Window actually used:** PRIMARY = announced **2026-08-20 → 2026-12-19** (≈120 days). Rounds before 2026-08-20 are not ranked here.
- **Threshold:** strictly **> $30,000,000**. Rounds at exactly $30M (Vesta, Roger Healthcare, Allara, Tolan, Natural) were **excluded** as not strictly greater. Sub-$30M rounds (Palomma $14M, Firmly $15M, Vocay $20M, Confido $12.5M, Rosie $7M, Bean $15M, Voyage Labs $12M, YGO €8M, HyperGuest $25M) were noted and excluded.
- **Currency:** EUR/GBP rounds converted at the rate stated in the source where given, otherwise marked "≈$X at source rate".
- **Method:** TechCrunch category pages (fintech, startups, venture, fundraising, health, healthtech, transportation, artificial-intelligence, enterprise, commerce, real-estate, legal-tech, security, climate, crypto, space — 817 unique 2026 articles scraped 2026-12-19) + Google News RSS segment queries (35 queries, `when:120d`, fetched 2026-12-19) + publisher site searches where the publisher is fetchable (siliconangle.com, finovate.com). 0.5s pacing, 20s timeouts.
- **Walls hit (documented, never bypassed):** eu-startups.com 403 · finsmes.com 403 · eu-startups 403 · siliconcanals 403 · sifted.eu 403 · axios.com 403 · reuters.com 401 · theblock.co 403 · fiercehealthcare.com 403 · phocuswire.com 403 · prnewswire.com 403 · businesswire.com no response · DuckDuckGo HTML 202 challenge · Brave 429. **Google News article links are JS-redirect only** — the publisher URL could not be resolved from them without a browser, so those rows carry the Google News RSS link and are marked **HEADLINE-ONLY**.
- **PROVENANCE STATUS (read this before quoting a number):**
  - `PAGE-FETCHED` = the announcement page was fetched 2026-12-19 and the amount is on it (TechCrunch URLs from the category scrape).
  - `HEADLINE-ONLY` = the amount + round + date come from the **Google News RSS headline** fetched 2026-12-19 (publisher named in the row). The publisher page itself was not fetched (wall or JS redirect). **Treat as provisional until the publisher page is opened.**

> **Honest caveat:** "domain they could need" is a **fit hypothesis**, not a valuation. There is no comparable-sales backing for any row. No comp work was done in this wave.

---

## RANKED TABLE (outreach fit, most significant first)

| # | Company | Location | Sector | Announced funding | Domain they could need | Rationale | Source URL | Highlights |
|---|---|---|---|---|---|---|---|---|
| 1 | **Harvey** | San Francisco, US | Legal AI | **$550M** new round · 2026-09-09 · HEADLINE-ONLY | **knowlaw.ai** | Legal AI for law firms at $15.5B valuation — "KnowLaw" literally names the category they sell. Largest legal-AI budget in the window. | Google News RSS item (source: Bloomberg / Reuters / Harvey newsroom) — fetched 2026-12-19 | $15.5B valuation · acquired Guardrails AI (4th 2026 acquisition) · biggest legal-AI round |
| 2 | **Legora** | Stockholm, SE | Legal AI | **$550M Series E** · 2026-10-21 · **PAGE-FETCHED** | **knowlaw.ai** | Second $550M legal-AI round in the same window at $8.8B — a live second bidder makes the knowlaw.ai conversation competitive. | https://techcrunch.com/2026/10/21/legal-ai-startup-legora-raises-550m-series-e-at-8-8b-valuation/ | $8.8B valuation · Series E · direct Harvey competitor |
| 3 | **Coast** | New York, US | Fintech — fleet & expense payments | **$35M** · 2026-10-22 · HEADLINE-ONLY | **payauto.ai** | Builds expense management **and fleet payments** for the physical economy — payauto.ai names the auto/fleet payments category. Payments-family anchor (paydeal.ai rides the same conversation). | Google News RSS (Fortune / PYMNTS / citybiz) — fetched 2026-12-19 | Fleet payments named in coverage · physical-economy spend platform · payments-family leverage |
| 4 | **Coinflow** | US | Fintech — stablecoin payouts | **$42M Series B** · 2026-12-16 · HEADLINE-ONLY | **payquick.ai** | Raised to **speed up payouts** for AI-agent shopping — payquick.ai is the instant/same-day pay brand. Newest round in the list. | Google News RSS (Fortune / Dealroom / Payments Dive) — fetched 2026-12-19 | Announced 3 days before this list · payout speed is the product · AI-agent commerce |
| 5 | **Kernel** | US | Fintech — AI agent payments | **$60M Series B** at $600M · 2026-12-01 · HEADLINE-ONLY | **paybud.ai** | "Helps AI agents make payments" — paybud.ai is the agent-budget/spend brand. | Google News RSS (PYMNTS / The Next Web) — fetched 2026-12-19 | $600M valuation · Lightspeed led · agent-payment rails |
| 6 | **Otter AI** | San Francisco, US | AI productivity | **$320M** growth · 2026-10-20 · **PAGE-FETCHED** | **rushify.ai** | Meeting/productivity AI with a fresh $320M — rushify.ai (speed + productivity) fits a productivity brand extension; paretobuddy.com is the companion. | https://techcrunch.com/2026/10/20/otter-ai-raises-320m-from-general-catalysts-growth-fund-for-its-meeting-tool/ | $320M General Catalyst growth fund · productivity suite · paretobuddy companion |
| 7 | **General Medicine** | US | Healthcare front door | **$120M** · 2026-10-06 · HEADLINE-ONLY | **mypatientprep.com** | Building the "healthcare storefront" (a16z, Eli Lilly, Mercy Health) — patient intake/prep is the front door of that storefront. | Google News RSS (PR Newswire / Fierce Healthcare) — fetched 2026-12-19 | a16z + Eli Lilly + Mercy Health · healthcare storefront · patient front-door category |
| 8 | **AIUC** | US | AI reliability / certification | **$40M seed** · 2026-09-15 · HEADLINE-ONLY | **nofail.ai** | Certifies and audits frontier AI agents — nofail.ai is the reliability/QA promise in two syllables. | Google News RSS (SiliconANGLE) — fetched 2026-12-19 | AI agent certification · auditing frontier models · $40M seed |
| 9 | **Goodfire** | San Francisco, US | AI safety / evals | **$200M** at $2.1B · 2026-12-15 · HEADLINE-ONLY | **nofail.ai** | One of OpenAI's safety auditors (interpretability/evals) — nofail.ai is the reliability brand for the same job. | Google News RSS (TechCrunch) — fetched 2026-12-19 | $2.1B valuation · safety auditor · fresh (Dec 15) |
| 10 | **Ro** | New York, US | GLP-1 telehealth | **$2B** financing commitment (General Catalyst) · 2026-12-09 · HEADLINE-ONLY | **buyslimmeds.com** | $2B commitment to grow its GLP-1 program — buyslimmeds.com is the literal category brand; bestslimmeds.com / cheapslimmeds.com ride the same family. | Google News RSS (Fierce Healthcare / Yahoo Finance) — fetched 2026-12-19 | $2B commitment · GLP-1 program expansion · weight-family anchor |
| 11 | **Numa** | US | Automotive AI (dealerships) | **$45M** · 2026-11-16 · HEADLINE-ONLY | **lavoiture.ai** | AI for car dealerships to drop the paperwork — lavoiture.ai ("the car") is the automotive-AI brand. | Google News RSS (Fortune) — fetched 2026-12-19 | $45M · car-dealership AI · paperwork elimination |
| 12 | **Payhawk** | Sofia, BG / London | Fintech — spend management | **€255.14M** (≈$280M at source rate) Series C at €1.82B · 2026-11-18 · HEADLINE-ONLY | **paydeal.ai** | Bulgaria's first unicorn; spend management at €1.82B. paydeal.ai covers the checkout/deals side of the payments family. | Google News RSS (EU-Startups / TechCrunch) — fetched 2026-12-19 | €1.82B valuation · Goldman Sachs led · largest European fintech round in window |
| 13 | **PhotonPay** | Hong Kong | Fintech — stablecoin financial OS | **$40M Series C** · 2026-10-29 · HEADLINE-ONLY | **payquick.ai** | Stablecoin-centric financial OS; cross-border payout speed is the core promise. | Google News RSS (MetroWest Daily News) — fetched 2026-12-19 | Series C · stablecoin financial OS · cross-border payouts |
| 14 | **Pliant** | Berlin, DE | Fintech — B2B payments | **$80M Series C** · 2026-11-05 · HEADLINE-ONLY | **paydeal.ai** | B2B payments / card issuing platform scaling into the US — payments-family buyer with fresh $80M. | Google News RSS (FinTech Magazine) — fetched 2026-12-19 | $80M Series C · B2B payments · US expansion |
| 15 | **Latitude** | US | Fintech — stablecoin payments infra | **$35M Series A** · 2026-09-09 · HEADLINE-ONLY | **payquick.ai** | Connects stablecoin payments to local rails worldwide — payout speed is the product. | Google News RSS (citybiz / Financial IT) — fetched 2026-12-19 | Series A · local rails worldwide · stablecoin payouts |
| 16 | **Helcim** | Calgary, CA | Fintech — embedded payments | **$53M Series C** · 2026-08-27 · HEADLINE-ONLY | **paydeal.ai** | Embedded payments for SMBs, at the edge of the 120-day window. | Google News RSS (Business Wire) — fetched 2026-12-19 | $53M Series C · embedded payments · Curql Fund |
| 17 | **Tabby** | Dubai, AE | Fintech — BNPL | **$230M Series F** · 2026-09-15 · HEADLINE-ONLY | **paydeal.ai** | $6.5B valuation; expanding beyond BNPL in MENA into checkout/deals — paydeal.ai names the deal side. | Google News RSS (Reuters / PYMNTS) — fetched 2026-12-19 | $6.5B valuation · Series F · MENA expansion |
| 18 | **Split Pay** | Miami, US | Fintech — rent & bill payments | **$125M** · 2026-09-08 · HEADLINE-ONLY | **pagatucasa.com** | Rent and mortgage lending / bill payment — pagatucasa.com ("pay your house") is the ES-language rent-payment brand; pagacasa.com also fits. | Google News RSS (Axios / FinTech Futures) — fetched 2026-12-19 | $125M · rent & mortgage lending · paycheck-timed bill pay |
| 19 | **Karta** | US / UK | Fintech — cross-border cards | **$50M Series B** · 2026-12-09 · **PAGE-FETCHED** | **payquick.ai** | Credit cards for wealthy foreigners using US cards — cross-border card payments, fresh round. | https://techcrunch.com/2026/12/09/karta-raises-50m-series-b-to-help-rich-foreigners-use-american-credit-cards/ | Series B · cross-border card use · fresh (Dec 9) |
| 20 | **Numa** (same buyer, second domain) | US | Automotive AI | **$45M** · 2026-11-16 · HEADLINE-ONLY | **paycar.ai** | Same buyer as row 11: dealership finance is the car-payment layer — paycar.ai. | Google News RSS (Fortune) — fetched 2026-12-19 | same buyer as lavoiture.ai · dealer-finance adjacency |

---

## SECONDARY (verified candidates, lower fit — not ranked into the top 20)
- **LangChain** — $300M at $3B, 2026-11-12 (TechCrunch, PAGE-FETCHED) → nofail.ai (agent tooling/observability, indirect).
- **Trajectory** — $45M, 2026-11-02 (TechCrunch, PAGE-FETCHED) → nofail.ai (model training/evals adjacency).
- **Irregular** — $200M at $1.5B, 2026-12-15 (CTech) → nofail.ai.
- **Sentra** — $150M, 2026-11-04 (WSJ) → nofail.ai ("police autonomous agents").
- **Traversal** — $120M at $1B, 2026-11-03 (SiliconANGLE) → rushify.ai (autonomous SRE).
- **Serval** — $150M at $3B, 2026-10-29 (Forbes) → rushify.ai (IT/HR task automation).
- **Charta Health** — $55M Series B, 2026-11-10 → mypatientprep.com (healthcare billing accuracy).
- **SuperDial** — $38.5M, 2026-12-17 → mypatientprep.com (revenue-cycle AI).
- **Abby Care** — $82M, 2026-10-15 (Fortune) → infancia.ai (paid family caregivers).
- **Enveda** — $311M, 2026-09-23 → buyslimmeds.com (obesity drug discovery; pharma not telehealth).
- **Stability AI** — $76M, 2026-08-25 (TechCrunch) → cantar.ai (music-labelled AI).
- **Titan OS** — $46M / €40M, 2026-11-04 (TechCrunch) → none (TV OS, no segment fit).
- **iPronics** — $125M, 2026-09-02 → none (photonics).
- **Kalshi** — $1B Series G at $40B, 2026-10-30 → apuesto.xyz (prediction market; US-regulated, not "apuestas" brand).
- **Polymarket** — $300M, 2026-08-31 (TechCrunch) → apuesto.xyz.
- **Novig** — valuation $2B, 2026-10-01 → apuesto.xyz (sports betting exchange).
- **Yonder** — £38.6M, 2026-12-17 (PhocusWire) → aitoptrips.com / aitoptravel.com (travel rewards card).
- **Wabi** — $55M at $1.25B, 2026-10-29 (Bloomberg) → aitoptrips.com (AI assistant; travel fit unconfirmed).
- **ID Finance / Plazo** — €545M facility, 2026-10-13 → pagacasa.com / autopaga.com (Spanish BNPL).
- **Clara** — $105M, 2026-11-13 → pagacasa.com (LatAm corporate spend).
- **Imprint** — $130M, 2026-11-11 → paydeal.ai (co-branded cards).
- **Jeeves** — $110M, 2026-09-29 → paydeal.ai (LatAm/Mexico).
- **Casap** — $56M, 2026-10-28 → payquick.ai (bank fraud).
- **Setpoint** — $330M from Hg, 2026-12-09 → paydeal.ai (fintech infrastructure).
- **Collective** — $100M, 2026-10-29 → autopaga.com (solopreneur finances).
- **Félix Pago** — $200M, 2026-09-01 → pagatucasa.com (US→LatAm remittances).
- **Tandem Health** — €100M, 2026-09-14 (El Español) → latinomedico.com (AI for clinicians, Sweden).
- **Bay** — $50M, 2026-11-10 (Axios) → nofail.ai (agentic security).
- **TypeSafe AI** — $40M seed at $200M, 2026-09-15 (Forbes) → nofail.ai.
- **Exa** — $500M Series D, 2026-12-09 (Fortune) → topproducts.ai (search for agents).
- **Profound** — $180M Series D, 2026-09-15 → topproducts.ai (answer-engine optimization).
- **EliseAI** — $4B valuation, 2026-09-29 (Reuters) → mypatientprep.com.
- **Charta Health / Vocca / Confido** — sub-threshold or excluded (see threshold note).

## SEGMENTS WITH NO >$30M FIT FOUND IN WINDOW
- **TRAVEL (aitoptrips.com / aitoptravel.com)** — travel-tech funding is at a multiyear low (Crunchbase News sector snapshot, 2026-10-30). No pure travel-AI round >$30M found in the 120-day window. Nearest: Yonder £38.6M (travel rewards card), Wabi $55M (AI assistant, travel fit unconfirmed).
- **ES PROFESSIONAL (hispanoabogado.com / latinoabogado.com / latinomedico.com / nychispano.com / nychispanic.com)** — no Spanish-language legal/health/NYC-Hispanic round >$30M in the window. Nearest Spanish rounds are sub-threshold: Zinco €23.28M, Integral €18M, Alecto €18M, triPica €12.4M, Valeria €5.5M, Wilco €2.5M.
- **GAMBLING (apuesto.ad / apuesto.xyz)** — no Spanish-language sportsbook round >$30M. Nearest: Kalshi $1B, Polymarket $300M, Novig $2B valuation (US prediction markets, not "apuestas" brands).

## RYE × JOLLY RE-CHECK
Could not be re-verified in this session: no Rye/Jolly reference exists in `payments_family_buyers_master.csv` or elsewhere in the repo working tree, and the company-side check was not reachable within the time budget. **Status stays UNCONFIRMED — no payments-family outreach unlocked by this wave.**

## NOV 3 OWNER FINDINGS (23 VERIFIED)
The 23-row "Nov 3 owner findings" file was **not present in `/home/team/shared` or the repo working tree** at the time of this wave (searched 2026-12-19). Nothing from it was reused or re-dated. Harvey, Clay, CoreWeave, Stripe-agentic, Apollo×Hunter, Chime×Stride are therefore **not carried into this ranking** except where re-found independently (Harvey is re-found above from the Sept 2026 round).
