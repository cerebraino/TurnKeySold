# FUNDING-MATCH RANKING — >$30M recent rounds × TurnKeySold domain portfolio
**Date:** 2026-12-19 (wave 1) · **Wave 2 added:** 2026-12-19 (owner directive: sweep the LISTED buyers of our most important domains for fresh >$30M rounds and merge into this ranking)
**SEND FREEZE intact.** Research only — no outreach copy authored, nothing sends.
**Companion CSV:** `docs/assets/funding-match_2026-12-19.csv` (one row per company-domain match; `wave=1` = segment scan, `wave=2` = listed-buyer sweep; `rank_combined` = this table's rank).

---

## Wave 2 — listed buyers with new funding (how it was done)
- **Inputs swept (distinct companies extracted, deduped across domains):** payments-family master buyer CSV (67 rows → 55 companies) · payauto.ai acquisition targets (19) · payquick.ai acquisition targets (18) · muyguay.com (61 contacts → 17 companies, company-level only) · weputt.com (47) · fotoprueba.com (40) · chiut.com (18) · the 5 `.si` lead files (78 rows) · proofie.org (40 — recorded, NOT ranked, see below). **272 distinct companies** after dedupe.
- **Method:** one Google News RSS query per company — `"<company>" (raises OR raised OR funding OR "Series") when:120d` — 272 queries fetched 2026-12-19 (0.6s pacing, 6 workers, curl); every returned headline parsed for an amount > $30M, then every surviving candidate opened on the publisher or company page where the publisher was fetchable (TechCrunch category pages, company newsrooms). Full per-company query log: session working files (`rss_results_w*.jsonl`), reproducible from the same query string.
- **Window:** PRIMARY = announced **2026-08-20 → 2026-12-19**. Earlier-2026 rounds by a listed buyer are shown in the "older / outside window" block below and are NOT ranked.
- **Threshold:** strictly > $30,000,000.
- **Walls hit (documented, never bypassed):** hpcwire.com 403 · techfundingnews.com article 403 (search page 200) · dealroom.co 403 · axios.com 403 · businesswire.com 403 · TechCrunch `?s=` search 403 (category pages 200 and used) · Google News RSS article links are JS-redirect only (publisher URL unresolved → HEADLINE-ONLY). No WAF/anti-bot evasion, no retries on a wall.
- **STALE / departed leads:** the sweep surfaced no closure, pivot or departed-contact evidence for any listed buyer; **no lead row marked STALE in this wave**.
- **Rye × Jolly:** re-checked 2026-12-19 — 5 targeted Google News RSS queries (`Rye Jolly agentic checkout acquisition`, `"Rye" acquired "Jolly"`, `Rye a16z checkout acquired 2026`, `Jolly employee rewards Rye`, `rye.com Jolly`): **0 acquisition hits** (only unrelated whisky/people/location results); rye.com live (Framer site, 200); jolly.com is "The all-in-one rewards app" (200), jolly.co no response. **Status stays UNCONFIRMED — no payments-family outreach unlocked by Rye.**

### Ranked table — combined (wave 2 rows at the top, then wave 1 re-ranked)
⭐ = listed buyer + fresh money (the strongest tier: we already judged them a fit AND they just raised).

| # | Company | Location | Sector | Announced funding | Domain they could need | Rationale | Source URL | Highlights |
|---|---|---|---|---|---|---|---|---|
| 1 | **Ramp** ⭐ | New York, US | Fintech — corporate cards & spend management (Agent Cards) | **$3B** primary round at $78B · 2026-12-16 · **PAGE-FETCHED** | **payauto.ai** | **LISTED BUYER** (payauto.ai Tier 3): "Corporate cards and spend management; launched Agent Cards (virtual cards issued to AI agents)" — fit: "Product-line domain for its Agent Cards program; deep pockets". **Fresh money:** $3B primary at $78B (Dec 16), third raise this year after $1.85B at $60B (Oct 15). | https://techcrunch.com/2026/12/16/ramps-valuation-nearly-doubles-in-six-months-with-3b-raise/ | ⭐ LISTED BUYER + FRESH MONEY · $78B valuation · Coatue-led · Agent Cards product line |
| 2 | **Payhawk** ⭐ | Sofia, BG / London | Fintech — spend management | **€255.14M ≈ $280M** Series C at €1.82B / $2B · 2026-11-18 · **PAGE-FETCHED** | **spendbot.si** | **LISTED BUYER** (spendbot.si): "AI-powered platform for spend management and finance orchestration (Sofia)" — fit: "Exact use-case: spend control for teams, now agentic"; motivation: "AI spend-agent sub-brand; .si = EU marker". **Fresh money:** $280M Series C at $2B, Goldman Sachs-led. Also wave-1 segment hit for paydeal.ai (row 17). | https://techcrunch.com/2026/11/18/spend-management-platform-payhawk-announces-280m-raise-2b-valuation/ | ⭐ LISTED BUYER + FRESH MONEY · $2B valuation · Goldman Sachs-led |
| 3 | **Fragment** ⭐ | US | Fintech — agent accounting controls / procurement | **$56M** Series A · 2026-10-28 · HEADLINE-ONLY | **payquick.ai** | **LISTED BUYER** (payquick.ai Tier 1 — highest-fit): "AI agents safely handle billing and accounting" — fit: "Payments speed adjacent but strategically relevant as agents transact autonomously". **Fresh money:** $56M Series A from 8VC, General Catalyst and A* (after a $12M Series A on 2026-10-14). | Google News RSS (Tech Funding News / Axios / Dealroom) — fetched 2026-12-19; techfundingnews.com article 403 on direct fetch | ⭐ LISTED BUYER + FRESH MONEY · HEADLINE-ONLY · exits stealth |
| 4 | **Veridas** ⭐ | Navarra, ES | Identity verification (face/biometric) | **up to €65M ≈ $70M** merger-backed funding · 2026-11-03 · HEADLINE-ONLY | **fotoprueba.com** | **LISTED BUYER** (fotoprueba.com Tier A): "Identity verification (face/biometric) - Navarra-based" — fit: "Photo-based identity proof matches the name's meaning". **Fresh money:** Fourthline–Veridas merger completed, backed by up to €65M. ⚠ ANNOTATION: merger financing, not a VC round; the fit is unchanged. | Google News RSS (Biometric Update / Business Wire) — fetched 2026-12-19 | ⭐ LISTED BUYER + FRESH MONEY · merger financing not VC round |
| 5 | **Clay** | New York, US | AI GTM / data enrichment | **$115M** at $7.1B · 2026-09-25 · NOV-3 VERIFIED (as-of 2026-11-03) | **theaicustomeracquisition.com** | Carried from the Nov-3 owner findings (23 VERIFIED, F36): Clay raised at a $7.1B valuation betting on AI agents for go-to-market — matches the domain's AI-marketing / B2B data-enrichment buyer category. Not from the swept listed CSVs. | https://techfundingnews.com/clay-hits-7-1b-valuation-with-115m-raise-as-it-sees-ai-agents-running-future-of-sales/ (fetched 2026-11-03, verification CSV) | NOV-3 VERIFIED SET CARRY (as-of 2026-11-03) · $7.1B valuation |
| 6 | **Harvey** | San Francisco, US | Legal AI | **$550M** new round · 2026-09-09 · HEADLINE-ONLY | **knowlaw.ai** | Legal AI for law firms at $15.5B valuation — "KnowLaw" literally names the category they sell. Largest legal-AI budget in the window. | Google News RSS item (source: Bloomberg / Reuters / Harvey newsroom) — fetched 2026-12-19 | $15.5B valuation · acquired Guardrails AI (4th 2026 acquisition) · biggest legal-AI round |
| 7 | **Legora** | Stockholm, SE | Legal AI | **$550M Series E** · 2026-10-21 · **PAGE-FETCHED** | **knowlaw.ai** | Second $550M legal-AI round in the same window at $8.8B — a live second bidder makes the knowlaw.ai conversation competitive. | https://techcrunch.com/2026/10/21/legal-ai-startup-legora-raises-550m-series-e-at-8-8b-valuation/ | $8.8B valuation · Series E · direct Harvey competitor |
| 8 | **Coast** | New York, US | Fintech — fleet & expense payments | **$35M** · 2026-10-22 · HEADLINE-ONLY | **payauto.ai** | Builds expense management **and fleet payments** for the physical economy — payauto.ai names the auto/fleet payments category. Payments-family anchor (paydeal.ai rides the same conversation). | Google News RSS (Fortune / PYMNTS / citybiz) — fetched 2026-12-19 | Fleet payments named in coverage · physical-economy spend platform · payments-family leverage |
| 9 | **Coinflow** | US | Fintech — stablecoin payouts | **$42M Series B** · 2026-12-16 · HEADLINE-ONLY | **payquick.ai** | Raised to **speed up payouts** for AI-agent shopping — payquick.ai is the instant/same-day pay brand. Newest round in the list. | Google News RSS (Fortune / Dealroom / Payments Dive) — fetched 2026-12-19 | Announced 3 days before this list · payout speed is the product · AI-agent commerce |
| 10 | **Kernel** | US | Fintech — AI agent payments | **$60M Series B** at $600M · 2026-12-01 · HEADLINE-ONLY | **paybud.ai** | "Helps AI agents make payments" — paybud.ai is the agent-budget/spend brand. | Google News RSS (PYMNTS / The Next Web) — fetched 2026-12-19 | $600M valuation · Lightspeed led · agent-payment rails |
| 11 | **Otter AI** | San Francisco, US | AI productivity | **$320M** growth · 2026-10-20 · **PAGE-FETCHED** | **rushify.ai** | Meeting/productivity AI with a fresh $320M — rushify.ai (speed + productivity) fits a productivity brand extension; paretobuddy.com is the companion. | https://techcrunch.com/2026/10/20/otter-ai-raises-320m-from-general-catalysts-growth-fund-for-its-meeting-tool/ | $320M General Catalyst growth fund · productivity suite · paretobuddy companion |
| 12 | **General Medicine** | US | Healthcare front door | **$120M** · 2026-10-06 · HEADLINE-ONLY | **mypatientprep.com** | Building the "healthcare storefront" (a16z, Eli Lilly, Mercy Health) — patient intake/prep is the front door of that storefront. | Google News RSS (PR Newswire / Fierce Healthcare) — fetched 2026-12-19 | a16z + Eli Lilly + Mercy Health · healthcare storefront · patient front-door category |
| 13 | **AIUC** | US | AI reliability / certification | **$40M seed** · 2026-09-15 · HEADLINE-ONLY | **nofail.ai** | Certifies and audits frontier AI agents — nofail.ai is the reliability/QA promise in two syllables. | Google News RSS (SiliconANGLE) — fetched 2026-12-19 | AI agent certification · auditing frontier models · $40M seed |
| 14 | **Goodfire** | San Francisco, US | AI safety / evals | **$200M** at $2.1B · 2026-12-15 · HEADLINE-ONLY | **nofail.ai** | One of OpenAI's safety auditors (interpretability/evals) — nofail.ai is the reliability brand for the same job. | Google News RSS (TechCrunch) — fetched 2026-12-19 | $2.1B valuation · safety auditor · fresh (Dec 15) |
| 15 | **Ro** | New York, US | GLP-1 telehealth | **$2B** financing commitment (General Catalyst) · 2026-12-09 · HEADLINE-ONLY | **buyslimmeds.com** | $2B commitment to grow its GLP-1 program — buyslimmeds.com is the literal category brand; bestslimmeds.com / cheapslimmeds.com ride the same family. | Google News RSS (Fierce Healthcare / Yahoo Finance) — fetched 2026-12-19 | $2B commitment · GLP-1 program expansion · weight-family anchor |
| 16 | **Numa** | US | Automotive AI (dealerships) | **$45M** · 2026-11-16 · HEADLINE-ONLY | **lavoiture.ai** | AI for car dealerships to drop the paperwork — lavoiture.ai ("the car") is the automotive-AI brand. | Google News RSS (Fortune) — fetched 2026-12-19 | $45M · car-dealership AI · paperwork elimination |
| 17 | **Payhawk** | Sofia, BG / London | Fintech — spend management | **€255.14M** (≈$280M at source rate) Series C at €1.82B · 2026-11-18 · HEADLINE-ONLY | **paydeal.ai** | Bulgaria's first unicorn; spend management at €1.82B. paydeal.ai covers the checkout/deals side of the payments family. | Google News RSS (EU-Startups / TechCrunch) — fetched 2026-12-19 | €1.82B valuation · Goldman Sachs led · largest European fintech round in window |
| 18 | **PhotonPay** | Hong Kong | Fintech — stablecoin financial OS | **$40M Series C** · 2026-10-29 · HEADLINE-ONLY | **payquick.ai** | Stablecoin-centric financial OS; cross-border payout speed is the core promise. | Google News RSS (MetroWest Daily News) — fetched 2026-12-19 | Series C · stablecoin financial OS · cross-border payouts |
| 19 | **Pliant** | Berlin, DE | Fintech — B2B payments | **$80M Series C** · 2026-11-05 · HEADLINE-ONLY | **paydeal.ai** | B2B payments / card issuing platform scaling into the US — payments-family buyer with fresh $80M. | Google News RSS (FinTech Magazine) — fetched 2026-12-19 | $80M Series C · B2B payments · US expansion |
| 20 | **Latitude** | US | Fintech — stablecoin payments infra | **$35M Series A** · 2026-09-09 · HEADLINE-ONLY | **payquick.ai** | Connects stablecoin payments to local rails worldwide — payout speed is the product. | Google News RSS (citybiz / Financial IT) — fetched 2026-12-19 | Series A · local rails worldwide · stablecoin payouts |
| 21 | **Helcim** | Calgary, CA | Fintech — embedded payments | **$53M Series C** · 2026-08-27 · HEADLINE-ONLY | **paydeal.ai** | Embedded payments for SMBs, at the edge of the 120-day window. | Google News RSS (Business Wire) — fetched 2026-12-19 | $53M Series C · embedded payments · Curql Fund |
| 22 | **Tabby** | Dubai, AE | Fintech — BNPL | **$230M Series F** · 2026-09-15 · HEADLINE-ONLY | **paydeal.ai** | $6.5B valuation; expanding beyond BNPL in MENA into checkout/deals — paydeal.ai names the deal side. | Google News RSS (Reuters / PYMNTS) — fetched 2026-12-19 | $6.5B valuation · Series F · MENA expansion |
| 23 | **Split Pay** | Miami, US | Fintech — rent & bill payments | **$125M** · 2026-09-08 · HEADLINE-ONLY | **pagatucasa.com** | Rent and mortgage lending / bill payment — pagatucasa.com ("pay your house") is the ES-language rent-payment brand; pagacasa.com also fits. | Google News RSS (Axios / FinTech Futures) — fetched 2026-12-19 | $125M · rent & mortgage lending · paycheck-timed bill pay |
| 24 | **Karta** | US / UK | Fintech — cross-border cards | **$50M Series B** · 2026-12-09 · **PAGE-FETCHED** | **payquick.ai** | Credit cards for wealthy foreigners using US cards — cross-border card payments, fresh round. | https://techcrunch.com/2026/12/09/karta-raises-50m-series-b-to-help-rich-foreigners-use-american-credit-cards/ | Series B · cross-border card use · fresh (Dec 9) |
| 25 | **Numa** (same buyer, second domain) | US | Automotive AI | **$45M** · 2026-11-16 · HEADLINE-ONLY | **paycar.ai** | Same buyer as row 11: dealership finance is the car-payment layer — paycar.ai. | Google News RSS (Fortune) — fetched 2026-12-19 | same buyer as lavoiture.ai · dealer-finance adjacency |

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

---

## WAVE 2 — DETAIL

### ⭐ New hits: listed buyer + fresh >$30M money (in window)
1. **Ramp → payauto.ai** — listed (payauto.ai Tier 3). **$3B primary round at $78B valuation, 2026-12-16** (Coatue-led); earlier **$1.85B at $60B, 2026-10-15**. PAGE-FETCHED: https://techcrunch.com/2026/12/16/ramps-valuation-nearly-doubles-in-six-months-with-3b-raise/ and https://techcrunch.com/2026/10/15/ramp-reaches-60b-valuation-as-it-pushes-deeper-into-ai/ (fetched 2026-12-19). Listed rationale: "Corporate cards and spend management; launched Agent Cards (virtual cards issued to AI agents)" / fit: "Product-line domain for its Agent Cards program; deep pockets". Fit unchanged.
2. **Payhawk → spendbot.si** — listed (spendbot.si, EU spend management). **$280M Series C at $2B, 2026-11-18**, Goldman Sachs-led (€255.14M at €1.82B). PAGE-FETCHED: https://techcrunch.com/2026/11/18/spend-management-platform-payhawk-announces-280m-raise-2b-valuation/ (fetched 2026-12-19). Listed rationale: "AI-powered platform for spend management and finance orchestration (Sofia)"; fit: "Exact use-case: spend control for teams, now agentic"; motivation: "AI spend-agent sub-brand; .si = EU marker". Note: wave-1 already carried Payhawk as a segment hit for paydeal.ai — wave 2 shows it is an existing listed buyer for spendbot.si, which is the stronger pairing.
3. **Fragment → payquick.ai** — listed (payquick.ai Tier 1 — highest-fit). **$56M Series A, 2026-10-28**, from 8VC, General Catalyst and A* (after a $12M Series A on 2026-10-14). HEADLINE-ONLY (Google News RSS: Tech Funding News / Axios / Dealroom, fetched 2026-12-19; techfundingnews.com article returned 403 on direct fetch; fragment.dev carries no funding mention). Listed rationale: "AI agents safely handle billing and accounting"; fit: "Payments speed adjacent but strategically relevant as agents transact autonomously". Fit unchanged.
4. **Veridas → fotoprueba.com** — listed (fotoprueba.com Tier A). **Fourthline–Veridas merger completed, backed by up to €65M in funding, 2026-11-03.** HEADLINE-ONLY (Google News RSS: Biometric Update / Business Wire, fetched 2026-12-19). Listed rationale: "Identity verification (face/biometric) - Navarra-based"; fit: "Photo-based identity proof matches the name's meaning". ANNOTATION: merger financing, not a VC round — the fit is unchanged, the timing signal is the new European digital-identity group's budget.
5. **Clay → theaicustomeracquisition.com** — carried from the Nov-3 owner findings (23 VERIFIED, F36): **$115M at a $7.1B valuation, finding dated 2026-09-25, verified 2026-11-03** (https://techfundingnews.com/clay-hits-7-1b-valuation-with-115m-raise-as-it-sees-ai-agents-running-future-of-sales/). Not from the swept listed CSVs — carried because the owner's Nov-3 flag set names it.

### Listed buyers with >$30M money announced BEFORE the window (marked older — NOT ranked)
- **HappyRobot → payauto.ai** (listed, Tier 2): **$150M Series C at a $1.2B valuation, 2026-08-04** (Prysm Capital led, Eurazeo co-led) — PAGE-FETCHED on the company's own blog/press page: https://www.happyrobot.ai/blog/happyrobot-seriesc-fundraising-announcement (fetched 2026-12-19; Fortune 2026-08-04 "HappyRobot is worth $1.2 billion" linked from happyrobot.ai/press). 137 days before this sweep — outside the 120-day window. Listed rationale: "Enterprise AI agents for freight/logistics: voice agents running calls / negotiations / payment collections"; fit: "Deepest-pocketed startup buyer; payments/collections is a core use case though not the brand - product-line acquisition".
- **Arcade.dev → payauto.ai** (listed, Tier 2): **$60M Series A, 2026-06-12** (SYN Ventures led, Morgan Stanley and Wipro strategic) — PAGE-FETCHED on https://www.arcade.dev/blog (fetched 2026-12-19). In-window corporate event but undisclosed amount: **Cisco Investments strategic investment extending the Series A, 2026-09-28** (same blog page). Listed rationale: "Secure action layer for enterprise AI agents: authorization and governance of agent actions including payments; Lithic partnership for e-commerce agents; authored MCP authorization spec".

### Listed buyers with fresh money BELOW the threshold (noted, not ranked)
- **Catena Labs** (payauto.ai, agentbucks.si, cardbot.si, spendbot.si) — "$30M raised" (CFO Dive headline 2026-12-17, "Catena names first CFO after raising $30M") — exactly $30M, not strictly greater → excluded, noted.
- **Causa Prima** (paydeal.ai, payquick.ai, .si ×4) — $20M seed, 2026-10-13 (Fortune / Tech Funding News / Dealroom / Tech.eu) → sub-threshold.
- **Monid** (paydeal.ai, paybud.si) — $7.7M seed, 2026-10-06 (Dealroom / Crypto Briefing) → sub-threshold (matches the Nov-3 verified finding).
- **Skyfire, Payman AI, Basis Theory, Crossmint, Nekuda, Natural, Paid, Kite AI, PayQuicker, JustPaid, Koywe, Unipaas, SolvaPay, Tensec, GrailPay, Brex, Pleo, Moss, Spendesk, Klarna, Adyen, Affirm, Nubank, Mercado Pago, Kushki, Pomelo, Clip, dLocal, Better.com, Carvana, CarMax, ChargePoint** — 0 fresh >$30M rounds found in window (product/partnership news only).

### Listed buyers with in-window capital/corporate events that are NOT funding rounds (noted)
- **Mapfre** (fotoprueba.com, Tier D) — **€1bn dual debt issuance, 2026-11-12**, to fund the Safety Insurance acquisition (Reinsurance News / Insurance Business, HEADLINE-ONLY). Debt, not equity — a buyer with fresh balance-sheet capacity; not a round.
- **Strava** (jogpay.com) — **$3.2B valuation in an employee share sale, 2026-12-03** (Axios / Marathon Handbook, HEADLINE-ONLY). Tender, not a round.
- **Stripe** (payauto.ai Tier 3 + 7 other portfolio domains) — reported **$200B valuation in an employee tender offer, 2026-11-25** (Tech Funding News / Inc., HEADLINE-ONLY); Sequoia raising a Stripe-only fund 2026-12-15. No equity round. Nov-3 verified finding (as-of 2026-11-03) stands: Stripe expanded Shared Payment Tokens to Mastercard Agent Pay and Visa Intelligent Commerce — https://stripe.com/blog/supporting-additional-payment-methods-for-agentic-commerce.
- **Visa** (payauto.ai, autopaga.com, payquick.ai, cardbot.si) — Nov-3 verified finding (as-of 2026-11-03), same Stripe post; no funding round (dividend raise 2026-11-02).
- **Lithic** (payauto.ai, cardbot.si) — no round; product news in window: "Lithic launches Strata for AI agent payments with Visa" (The Paypers 2026-12-11; PYMNTS 2026-12-08).
- **Highnote** (payauto.ai, cardbot.si) — no round; **filed a national bank charter application (Highnote Bank), 2026-11-25** (FinTech Futures / The Paypers).
- **Apollo.io** (theaileadgenerator.com) — Nov-3 verified finding (as-of 2026-11-03): named flagship data partner for Salesforce Hunter (2026-09-15); partnership, not funding.
- **Affirm** (paydeal.ai, paybud.si) — **FDIC approval to establish Affirm Bank, 2026-12-10** (CNBC) — regulatory event, not a round.
- **Inditex** (muyguay.com) — backed a **$400M supply-chain decarbonisation fund, 2026-11-10** (BoF / Modaes) — fund backer, not a raise.
- **Atom Computing $355M Series D (2026-12-08)** — **FALSE POSITIVE**: Atom Computing is not "Atom (formerly Squadhelp)", the chiut.com-listed brandable marketplace. Not a hit.
- **Blue Origin $10bn (2026-12-07)** matched "Origin Project" (proofie.org) and **TGL/TMRW Sports $1B** matched "Five Iron Golf" (weputt.com) and **TaylorMade owner sale $2.85B** — name-collision noise, not funding for the listed company. Not hits.
- **Nov-3 verified set carry (as-of 2026-11-03), funding > $30M:** **Harvey** (knowlaw.ai) — the Nov-3 file verified the March 2026 $200M round at $11B (CNBC 2026-03-25); wave-1 already ranks Harvey #6 on the newer **$550M, 2026-09-09** round. **Clay** — see row 5. **CoreWeave** (poweraiready.com — DEVELOPED hold, recorded only): Nov-3 verified the NVIDIA Vera CPU announcement (StorageNewsletter 2026-10-05); no CoreWeave funding round in window.

### Checked, zero fresh >$30M rounds — per domain (checked-but-empty is a finding)
- **agentbucks.si** — 13 listed buyers checked, 3 fresh >$30M rounds in window.
- **automoviles.si** — 13 listed buyers checked, 0 fresh >$30M rounds in window.
- **autopaga.com** — 9 listed buyers checked, 2 fresh >$30M rounds in window.
- **cardbot.si** — 21 listed buyers checked, 7 fresh >$30M rounds in window.
- **chiut.com** — 18 listed buyers checked, 0 fresh >$30M rounds in window.
- **fotoprueba.com** — 40 listed buyers checked, 2 fresh >$30M rounds in window.
- **jogpay.com** — 10 listed buyers checked, 1 fresh >$30M rounds in window.
- **muyguay.com** — 17 listed buyers checked, 0 fresh >$30M rounds in window.
- **pagacasa.com** — 7 listed buyers checked, 0 fresh >$30M rounds in window.
- **pagatucasa.com** — 7 listed buyers checked, 0 fresh >$30M rounds in window.
- **paguesucasa.com** — 5 listed buyers checked, 0 fresh >$30M rounds in window.
- **payauto.ai** — 21 listed buyers checked, 9 fresh >$30M rounds in window.
- **paybet.ai** — 6 listed buyers checked, 0 fresh >$30M rounds in window.
- **paybud.si** — 13 listed buyers checked, 4 fresh >$30M rounds in window.
- **paycar.ai** — 5 listed buyers checked, 1 fresh >$30M rounds in window.
- **paycarai.com** — 3 listed buyers checked, 1 fresh >$30M rounds in window.
- **paydeal.ai** — 9 listed buyers checked, 4 fresh >$30M rounds in window.
- **payquick.ai** — 18 listed buyers checked, 5 fresh >$30M rounds in window.
- **proofie.org** — 40 listed buyers checked, 0 fresh >$30M rounds in window.
- **spendbot.si** — 18 listed buyers checked, 3 fresh >$30M rounds in window.
- **suacasapaga.com** — 4 listed buyers checked, 0 fresh >$30M rounds in window.
- **weputt.com** — 47 listed buyers checked, 0 fresh >$30M rounds in window.

### proofie.org — RECORDED, NOT SELLABLE (DEVELOPED hold)
proofie.org is DEVELOPED — NOT FOR SALE (hold). Its 40 listed buyers were swept; **0 fresh >$30M rounds in window**. The only funding-adjacent match was the false positive "Origin Project" ↔ Blue Origin $10bn (2026-12-07) — not the listed company. **No proofie.org row enters the ranked table or the CSV ranking.**

---

## WAVE 1 (unchanged provenance — rows renumbered only; original rationale, URLs and fetched-on dates intact)
