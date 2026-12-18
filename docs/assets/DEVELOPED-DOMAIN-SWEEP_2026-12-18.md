# Developed-Domain Sweep — 2026-12-18

**Task:** queued plan item — *live-check the whole register to separate PARKED inventory from LIVE / DEVELOPED owner builds*, so (a) the register can carry a **DEVELOPED** disposition on owner-built domains and (b) no future outreach ever stages against a live product.

**Status:** sweep COMPLETE over all **178 rows** of the live register. **No register CSV edit in this PR** — the lead merges the DEVELOPED disposition after the owner confirms the LIVE list. **SEND FREEZE intact** — no email tool touched, nothing staged, nothing sent.

**Source register:** `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` — 178 rows, md5 `135bc61160e40393a3d45ffecc4f3ba2`.

---

## 1. Method

- **When:** 2026-12-18 (UTC afternoon window). One sweep, one point in time.
- **HTTP:** for every one of the 178 domains — `GET https://<domain>/` (browser User-Agent, 10 s timeout, redirects followed, response read up to 200 KB); only if https gave no response/content, `GET http://<domain>/`. At least 0.5 s pause between requests to a host; up to 8 distinct domains in flight at once (one request per host at a time, never repeated hammering).
- **DNS corroboration (dig):** A · NS · CNAME for every domain — used to identify bot-walled landers (a hostname delegated to a marketplace/parking nameserver is a for-sale/parking lander even when its page refuses automated clients).
- **No bot wall was crossed:** Cloudflare's `Just a moment...` JS challenge (HTTP 403) was recorded as-is, never answered, never retried, never retried through a proxy or alternate address. No captcha or 'verify you are human' check was touched.
- **Classification (final verdict per domain):**

| Verdict | Definition |
|---|---|
| **LIVE** | A non-parking page is served on the hostname: title and body text present (owner product, brand/agency, content site, or portfolio sale page). |
| **PARKED** | Parking / for-sale / registrar shell: page text says parked, for sale, recently registered, or registration expired; or registrar parking shell. No live product. |
| **PARKED-MARKETPLACE** | Bot-walled marketplace for-sale lander: the domain is delegated to **Atom.com** (77) or **BrandBucket** (1) nameservers and returns HTTP 403 Cloudflare `Just a moment...`. Verdict rests on the nameservers, not on the unreadable page body. |
| **INACTIVE** | No usable site served: DNS NXDOMAIN, connection timeout/reset, HTTP 404 root, empty body, or an origin/DNS error page. |
| **ERROR** | Unresolved bot wall / refusal. **0 domains** after the DNS corroboration (78 raw Cloudflare 403s were all delegated to Atom.com / BrandBucket). |

The 200-char evidence string in the results table is either the page `<title>`, or the first bytes of visible page text, or the shell marker quoted verbatim.

## 2. Calibration — the 8 known starting points (8/8 matched)

| Domain | Expected | Sweep verdict | Evidence |
|---|---|---|---|
| proofie.org | LIVE | LIVE ✅ | Proofie — Photos that back you up. Proof in a single link. — Proofie — Photos that back you up. Proof in a single link. |
| fotoneta.app | LIVE | LIVE ✅ | FotoNeta — Fotos que prueban. La neta en un solo link. — FotoNeta — Fotos que prueban. La neta en un solo link. Cómo fun |
| akivi.app | LIVE | LIVE ✅ | FotoNeta — Captura — FotoNeta — Captura Fo t o Neta 0 Mis FotoNetas Fotos que prueban. La neta en un solo link. Cámara e |
| fotobitacora.com | LIVE | LIVE ✅ | Fotobitácora de Campo — Fotobitácora de Campo |
| fotobrujo.com | LIVE | LIVE ✅ | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, |
| fotoprueba.com | PARKED | PARKED ✅ | Spaceship "Parking Page" shell — "Is this your domain? Get it online…" |
| fotocertificada.com | PARKED | PARKED ✅ | Namecheap parking shell — "has been recently registered with namecheap.com…" |
| fototestigo.com | PARKED | PARKED ✅ | Namecheap parking shell — "has been recently registered with namecheap.com…" |

Classifier calibrated on these before the full run; all 8 match.

## 3. Results — all 178 register rows

| Verdict | Rows | Share |
|---|---|---|
| LIVE | 27 | 15.2% |
| PARKED | 48 | 27.0% |
| PARKED-MARKETPLACE | 78 | 43.8% |
| INACTIVE | 25 | 14.0% |
| ERROR | 0 | 0.0% |
| **Total** | **178** | **100%** |

**PARKED breakdown:** 78 marketplace landers (77 Atom.com NS + 1 BrandBucket NS, all Cloudflare-walled) · 19 registrar expired shells (NS `lander.d.parity.domains`) · 27 Namecheap parking shells · 1 Spaceship `Parking Page` (fotoprueba.com) · 1 Dynadot lander (chiut.com) = **126**.

**INACTIVE breakdown:** 6 DNS NXDOMAIN · 12 no response (https timeout / http connection closed) · 2 HTTP 404 · 2 empty/placeholder (acoholfree.com empty body, putasexo.com 'Page cannot be displayed') · 1 Cloudflare Error 1001 (congoogle.com) · 1 Vercel 404 root (turnkeysold.com) · 1 HTTP 404+timeout (losangeleshispanic.com) = **25**. See §6.

## 4. LIVE domains — proposed disposition (owner confirm)

All **27 LIVE** domains are proposed **DEVELOPED — NOT FOR SALE** until the owner says otherwise: a working page is served on each hostname, and the owner already confirmed three of them (proofie.org, fotoneta.app, akivi.app) as his own products. No outreach is staged against them in this PR; 13 of the 27 already carry a `DOMAINS/` campaign folder and are flagged as a hold list in §4.4.

### 4.1 Owner product / brand sites — 16 (proposed: DEVELOPED)

| # | Domain | What is served | Evidence seen (2026-12-18) |
|---|---|---|---|
| 1 | agentickillswitch.org | Owner site — serves AIKillSwitch.org (same site as aikillswitch.org) | AIKillSwitch.org — The AI kill switch, explained and tracked — AIKillSwitch.org — The AI kill switch, explained and tracked Current page: / |
| 2 | aikillswitch.org | Owner site — AIKillSwitch.org (AI kill-switch reference tracker) | AIKillSwitch.org — The AI kill switch, explained and tracked — AIKillSwitch.org — The AI kill switch, explained and tracked Current page: / |
| 3 | akivi.app | Owner product — FotoNeta capture page (camera + GPS + voice) | FotoNeta — Captura — FotoNeta — Captura Fo t o Neta 0 Mis FotoNetas Fotos que prueban. La neta en un solo link. Cámara en vivo, hora y ubica |
| 4 | cerebrado.com | Owner agency site — CereBrado (AI solutions agency; named in the proofie.org footer) | CereBrado - From Data to Decisions / AI Solutions Agency — CereBrado - From Data to Decisions / AI Solutions Agency |
| 5 | fieldphotolog.com | Owner product — Fotobitácora de Campo (same page as fotobitacora.com) | Fotobitácora de Campo — Fotobitácora de Campo |
| 6 | fierotumodo.com | Owner content site — FieroTuModo & AhBurro (Chiapas Spanish dictionary) | FieroTuModo &amp; AhBurro: diccionario chiapaneco — FieroTuModo &amp; AhBurro: diccionario chiapaneco FieroTuModo &amp; AhBurro ¡Fiero tu mo |
| 7 | fotobitacora.com | Owner product — Fotobitácora de Campo (field photo log) | Fotobitácora de Campo — Fotobitácora de Campo |
| 8 | fotobrujo.com | Owner product — FotoBrujo AI photo restoration (ES/EN) | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz qu |
| 9 | fotoneta.app | Owner product — Photo proof (ES face, FotoNeta) | FotoNeta — Fotos que prueban. La neta en un solo link. — FotoNeta — Fotos que prueban. La neta en un solo link. Cómo funciona Demos Verifica |
| 10 | juanlauro.com | Owner personal site — Juan Lauro Aguirre (founder) | Juan Lauro Aguirre / Data &amp; AI Business Solutions Builder — Juan Lauro Aguirre / Data &amp; AI Business Solutions Builder Juan Lauro Agu |
| 11 | oyenota.com | Owner product — OyeNota (audio/voice-note → text tool) | OyeNota — Graba o sube tu audio y conviértelo en texto — OyeNota — Graba o sube tu audio y conviértelo en texto Ir al contenido OyeNota Mis |
| 12 | photologbook.com | Owner product — Fotobitácora de Campo (same page as fotobitacora.com) | Fotobitácora de Campo — Fotobitácora de Campo |
| 13 | photosorcerer.com | Owner product — serves the FotoBrujo page (same page as fotobrujo.com) | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz qu |
| 14 | poweraiready.com | Owner product — PowerAIready (Power BI tooling suite) | PowerAIready — Make Power BI Readable and Editable by AI — PowerAIready — Make Power BI Readable and Editable by AI PowerAIready — Make Your |
| 15 | proofie.org | Owner product — Photo proof (EN face of Proofie/FotoNeta family; app at app.proofie.org) | Proofie — Photos that back you up. Proof in a single link. — Proofie — Photos that back you up. Proof in a single link. How it works Demos V |
| 16 | viejanueva.com | Owner product — serves the FotoBrujo page (same page as fotobrujo.com) | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz qu |

### 4.2 Owner content mini-sites — 7 (proposed: DEVELOPED)

| # | Domain | What is served | Evidence seen (2026-12-18) |
|---|---|---|---|
| 1 | amoketo.com | Owner content/guide mini-site — AmoKeto (keto diet guide) | AmoKeto - Pierde Peso Sin Hambre con la Dieta Keto — AmoKeto - Pierde Peso Sin Hambre con la Dieta Keto |
| 2 | fightrenthike.com | Owner content/guide mini-site — FightRentHike (rent-increase negotiation guide) | FightRentHike — Negotiate Your Rent Increase Down in 7 Days — FightRentHike — Negotiate Your Rent Increase Down in 7 Days |
| 3 | ganalana.com | Owner content/guide mini-site — GanaLana (business opportunities with Pato Madrazo) | GanaLana.com — Oportunidades de Negocio con Pato Madrazo — GanaLana.com — Oportunidades de Negocio con Pato Madrazo |
| 4 | iapolitica.com | Owner content/guide mini-site — IAPolitica (AI applied to public policy, Iberoamerica) | IAPolitica.com / IA aplicada a Política y Políticas Públicas en Iberoamérica — IAPolitica.com / IA aplicada a Política y Políticas Públicas |
| 5 | lahispanic.com | Owner content/guide mini-site — LA Hispanic community directory | LA Hispanic - Los Angeles Latino Community Directory — LA Hispanic - Los Angeles Latino Community Directory |
| 6 | oneguy.org | Owner content/guide mini-site — OneGuy.org (solopreneur resources) | OneGuy.org - Solopreneur Resources, Tools & Playbooks / Build a One-Person Business — OneGuy.org - Solopreneur Resources, Tools & Playbooks |
| 7 | sandbagai.com | Owner content/guide mini-site — AI Sandbagging safety guide | AI Sandbagging: When AI Systems Deceive Safety Tests / AI Safety Guide — AI Sandbagging: When AI Systems Deceive Safety Tests / AI Safety Gu |

### 4.3 Portfolio sale pages — 4 (proposed: DEVELOPED — live sale-marketing pages, not products)

| # | Domain | What is served | Evidence seen (2026-12-18) |
|---|---|---|---|
| 1 | apuesto.ad | Portfolio sale page — 'Apuesto Domains — Premium Spanish Gambling Domain Package for Sale' | Apuesto Domains - Premium Spanish Gambling Domain Package for Sale — Apuesto Domains - Premium Spanish Gambling Domain Package for Sale |
| 2 | coldbeerportfolio.com | Portfolio acquisition page — 'ColdBeerPortfolio.com — Premium LATAM Domain Acquisition' | ColdBeerPortfolio.com — Premium LATAM Domain Acquisition — ColdBeerPortfolio.com — Premium LATAM Domain Acquisition Edit with |
| 3 | hipotecahispana.com | Portfolio sale page — 'Hispanic Mortgage Domain Portfolio / PagaTuCasa.com' | Hispanic Mortgage Domain Portfolio / PagaTuCasa.com — Hispanic Mortgage Domain Portfolio / PagaTuCasa.com |
| 4 | whorehouse.ai | Portfolio sale page — 'Premium AI Domain Portfolio / Strategic Digital Assets' (AION portfolio) | Premium AI Domain Portfolio / Strategic Digital Assets — Premium AI Domain Portfolio / Strategic Digital Assets AION Portfolio Flagships Por |

These four are the owner's own portfolio-sale pages (they advertise domain packages *including other register domains* — read them before selling anything they mention: apuesto.ad advertises the Apuesto package, hipotecahispana.com the PagaTuCasa.com mortgage portfolio, whorehouse.ai the adult AI portfolio, coldbeerportfolio.com the ColdBeer portfolio).

### 4.4 ⚠️ LIVE domains that already have a `DOMAINS/` campaign folder — hold for review (13)

These LIVE domains already carry `01-research/` + `02-outreach/` files. They must not be treated as sellable inventory until the owner confirms. SEND FREEZE means nothing fires regardless; this list is the hold list:

| Domain | Verdict sub-type | Campaign folder | Files |
|---|---|---|---|
| aikillswitch.org | PRODUCT/BRAND | `DOMAINS/aikillswitch.org/` | 6 |
| amoketo.com | CONTENT | `DOMAINS/amoketo.com/` | 6 |
| apuesto.ad | PORTFOLIO-SALE-PAGE | `DOMAINS/apuesto.ad/` | 11 |
| cerebrado.com | PRODUCT/BRAND | `DOMAINS/cerebrado.com/` | 5 |
| fightrenthike.com | CONTENT | `DOMAINS/fightrenthike.com/` | 5 |
| ganalana.com | CONTENT | `DOMAINS/ganalana.com/` | 5 |
| hipotecahispana.com | PORTFOLIO-SALE-PAGE | `DOMAINS/hipotecahispana.com/` | 10 |
| lahispanic.com | CONTENT | `DOMAINS/lahispanic.com/` | 5 |
| oneguy.org | CONTENT | `DOMAINS/oneguy.org/` | 8 |
| poweraiready.com | PRODUCT/BRAND | `DOMAINS/poweraiready.com/` | 6 |
| proofie.org | PRODUCT/BRAND | `DOMAINS/proofie.org/` | 3 |
| sandbagai.com | CONTENT | `DOMAINS/sandbagai.com/` | 6 |
| whorehouse.ai | PORTFOLIO-SALE-PAGE | `DOMAINS/whorehouse.ai/` | 6 |

Also note `agentickillswitch.org` is LIVE and serves the identical AIKillSwitch site as `aikillswitch.org` (which has the campaign folder) — hold both together.

### 4.5 Proposed register disposition values (lead merges after owner confirms)

| Verdict group | Rows | Proposed `disposition` value |
|---|---|---|
| LIVE | 27 | `DEVELOPED — NOT FOR SALE (owner-confirm 2026-12-18)` |
| PARKED / PARKED-MARKETPLACE | 126 | leave unchanged (blank = sellable inventory) |
| INACTIVE | 25 | leave unchanged |

Only the 27 LIVE rows need a new disposition. No disposition text is written into the CSV in this PR.

## 5. Full results table — all 178 rows (register order)

| # | Domain | Verdict | HTTP | Evidence (title / first bytes / DNS) | Proposed disposition |
|---|---|---|---|---|---|
| 1 | acoholfree.com | INACTIVE | 200 | HTTP 200 empty body (NS abovedomains / parking, no page) | no live site (unchanged) |
| 2 | adelgazacomiendograsa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 3 | agentbucks.si | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 4 | agentickillswitch.org | LIVE | 200 | AIKillSwitch.org — The AI kill switch, explained and tracked — AIKillSwitch.org — The AI kill switch, explained and tracked Current page: / News Incidents Media | DEVELOPED — not for sale (owner confirm) |
| 5 | agisunrise.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 6 | agizent.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 7 | ahburro.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 8 | aiapp.bet | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 9 | aiappbet.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 10 | aikillswitch.org | LIVE | 200 | AIKillSwitch.org — The AI kill switch, explained and tracked — AIKillSwitch.org — The AI kill switch, explained and tracked Current page: / News Incidents Media | DEVELOPED — not for sale (owner confirm) |
| 11 | airedbutton.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 12 | aisexshops.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 13 | aistopbutton.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 14 | aitopdeals.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 15 | aitopshelf.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 16 | aitopshops.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 17 | aitopstuff.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 18 | aitoptravel.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 19 | aitoptrips.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 20 | aivrfun.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 21 | akivi.app | LIVE | 200 | FotoNeta — Captura — FotoNeta — Captura Fo t o Neta 0 Mis FotoNetas Fotos que prueban. La neta en un solo link. Cámara en vivo, hora y ubicac | DEVELOPED — not for sale (owner confirm) |
| 22 | amoketo.com | LIVE | 200 | AmoKeto - Pierde Peso Sin Hambre con la Dieta Keto — AmoKeto - Pierde Peso Sin Hambre con la Dieta Keto | DEVELOPED — not for sale (owner confirm) |
| 23 | amomota.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 24 | appai.bet | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 25 | appaibet.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 26 | apuesto.ad | LIVE | 200 | Apuesto Domains - Premium Spanish Gambling Domain Package for Sale — Apuesto Domains - Premium Spanish Gambling Domain Package for Sale | DEVELOPED — not for sale (owner confirm) |
| 27 | apuesto.ai | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 28 | apuesto.xyz | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 29 | aquexa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 30 | aseguranza.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 31 | automoveis.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 32 | automovel.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 33 | automovil.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 34 | automoviles.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 35 | automoviles.si | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 36 | autopaga.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 37 | bailar.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 38 | bajapanza.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 39 | bajaturenta.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 40 | bestslimmeds.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 41 | birrafria.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 42 | buentino.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 43 | burdel.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 44 | buyslimmeds.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 45 | cancelarsuscripciones.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 46 | cantar.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 47 | carboingratos.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 48 | cardbot.si | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 49 | cavort.ai | PARKED-MARKETPLACE | 403 | BrandBucket for-sale lander — NS ns1/ns2.brandbucket.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 50 | cerebrado.com | LIVE | 200 | CereBrado - From Data to Decisions / AI Solutions Agency — CereBrado - From Data to Decisions / AI Solutions Agency | DEVELOPED — not for sale (owner confirm) |
| 51 | cervefria.com | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 52 | cervezahelada.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 53 | cheapslimmeds.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 54 | chelafria.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 55 | chevefria.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 56 | chiefaiadviser.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 57 | chiut.com | PARKED | 404 | Dynadot "Domain registered / Dynadot" lander (HTTP 404) | sellable — parked (unchanged) |
| 58 | coldbeerportfolio.com | LIVE | 200 | ColdBeerPortfolio.com — Premium LATAM Domain Acquisition — ColdBeerPortfolio.com — Premium LATAM Domain Acquisition Edit with | DEVELOPED — not for sale (owner confirm) |
| 59 | comeplantas.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 60 | comodejardebeber.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 61 | comprarcasita.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 62 | congoogle.com | INACTIVE | 409 | Cloudflare Error 1001 'DNS resolution error' (origin DNS unresolved) | no live site (unchanged) |
| 63 | curebyketo.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 64 | desmadrito.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 65 | divorcereadykit.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 66 | exaroi.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 67 | fieldlogbook.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 68 | fieldphotolog.com | LIVE | 200 | Fotobitácora de Campo — Fotobitácora de Campo | DEVELOPED — not for sale (owner confirm) |
| 69 | fieldworkorder.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 70 | fierotumodo.com | LIVE | 200 | FieroTuModo &amp; AhBurro: diccionario chiapaneco — FieroTuModo &amp; AhBurro: diccionario chiapaneco FieroTuModo &amp; AhBurro ¡Fiero tu modo! ¡Ah burro! Dicci | DEVELOPED — not for sale (owner confirm) |
| 71 | fightrenthike.com | LIVE | 200 | FightRentHike — Negotiate Your Rent Increase Down in 7 Days — FightRentHike — Negotiate Your Rent Increase Down in 7 Days | DEVELOPED — not for sale (owner confirm) |
| 72 | fotobitacora.com | LIVE | 200 | Fotobitácora de Campo — Fotobitácora de Campo | DEVELOPED — not for sale (owner confirm) |
| 73 | fotobrujo.com | LIVE | 200 | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz que tus fotos viejas v | DEVELOPED — not for sale (owner confirm) |
| 74 | fotocertificada.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 75 | fotoneta.app | LIVE | 200 | FotoNeta — Fotos que prueban. La neta en un solo link. — FotoNeta — Fotos que prueban. La neta en un solo link. Cómo funciona Demos Verificar foto Contacto es e | DEVELOPED — not for sale (owner confirm) |
| 76 | fotoprueba.com | PARKED | 200 | Spaceship "Parking Page" shell — "Is this your domain? Get it online…" | sellable — parked (unchanged) |
| 77 | fototestigo.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 78 | fusebot.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 79 | fuxiaballerinas-qro.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 80 | ganalana.com | LIVE | 200 | GanaLana.com — Oportunidades de Negocio con Pato Madrazo — GanaLana.com — Oportunidades de Negocio con Pato Madrazo | DEVELOPED — not for sale (owner confirm) |
| 81 | gastropub.bet | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 82 | gastropub.bid | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 83 | gastropub.casino | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 84 | gastropub.games | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 85 | gosexai.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 86 | halfpricednames.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 87 | haymota.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 88 | hipotecahispana.com | LIVE | 200 | Hispanic Mortgage Domain Portfolio / PagaTuCasa.com — Hispanic Mortgage Domain Portfolio / PagaTuCasa.com | DEVELOPED — not for sale (owner confirm) |
| 89 | hispanoabogado.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 90 | humanoreal.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 91 | humanoscomoservicio.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 92 | iapolitica.com | LIVE | 200 | IAPolitica.com / IA aplicada a Política y Políticas Públicas en Iberoamérica — IAPolitica.com / IA aplicada a Política y Políticas Públicas en Iberoamérica | DEVELOPED — not for sale (owner confirm) |
| 93 | iatuya.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 94 | infancia.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 95 | jogpay.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 96 | juanlauro.com | LIVE | 200 | Juan Lauro Aguirre / Data &amp; AI Business Solutions Builder — Juan Lauro Aguirre / Data &amp; AI Business Solutions Builder Juan Lauro Aguirre About Skills Fo | DEVELOPED — not for sale (owner confirm) |
| 97 | knowlaw.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 98 | lahispanic.com | LIVE | 200 | LA Hispanic - Los Angeles Latino Community Directory — LA Hispanic - Los Angeles Latino Community Directory | DEVELOPED — not for sale (owner confirm) |
| 99 | lahispano.net | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 100 | lahispano.org | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 101 | latinoabogado.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 102 | latinomedico.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 103 | lavoiture.ai | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 104 | laxhispanic.com | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 105 | losangeleshispanic.com | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 106 | mexicannabico.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 107 | mexmota.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 108 | miniterapia.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 109 | muyguay.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 110 | muyloca.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 111 | muysabrosa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 112 | mypatientprep.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 113 | nobreak.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 114 | nobreakai.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 115 | nofail.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 116 | nofailai.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 117 | nomoreagi.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 118 | onegal.net | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 119 | oneguy.org | LIVE | 200 | OneGuy.org - Solopreneur Resources, Tools & Playbooks / Build a One-Person Business — OneGuy.org - Solopreneur Resources, Tools & Playbooks / Build a One-Person | DEVELOPED — not for sale (owner confirm) |
| 120 | ordendetrabajo.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 121 | oyenota.com | LIVE | 200 | OyeNota — Graba o sube tu audio y conviértelo en texto — OyeNota — Graba o sube tu audio y conviértelo en texto Ir al contenido OyeNota Mis notas es en Grábalo | DEVELOPED — not for sale (owner confirm) |
| 122 | pagacasa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 123 | pagatucasa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 124 | paguecasa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 125 | paguesuacasa.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 126 | paguesucasa.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 127 | parardebeber.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 128 | paretobuddy.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 129 | payauto.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 130 | paybet.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 131 | paybud.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 132 | paybud.si | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 133 | paycar.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 134 | paycarai.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 135 | paydeal.ai | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 136 | payquick.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 137 | photologbook.com | LIVE | 200 | Fotobitácora de Campo — Fotobitácora de Campo | DEVELOPED — not for sale (owner confirm) |
| 138 | photosorcerer.com | LIVE | 200 | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz que tus fotos viejas v | DEVELOPED — not for sale (owner confirm) |
| 139 | platicar.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 140 | pootle.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 141 | possibleagi.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 142 | poweraiready.com | LIVE | 200 | PowerAIready — Make Power BI Readable and Editable by AI — PowerAIready — Make Power BI Readable and Editable by AI PowerAIready — Make Your Power BI® Files AI | DEVELOPED — not for sale (owner confirm) |
| 143 | proofie.org | LIVE | 200 | Proofie — Photos that back you up. Proof in a single link. — Proofie — Photos that back you up. Proof in a single link. How it works Demos Verify a photo Contac | DEVELOPED — not for sale (owner confirm) |
| 144 | pruebadehumanidad.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 145 | putasexo.com | INACTIVE | 200 | Namecheap placeholder error page — "Page cannot be displayed" | no live site (unchanged) |
| 146 | putero.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 147 | puticlub.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 148 | puttey.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 149 | quieromota.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 150 | quitesuacasa.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 151 | racita.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 152 | reir.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 153 | rentahumanos.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 154 | rentapersona.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 155 | roiexa.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 156 | rushify.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 157 | sandbagai.com | LIVE | 200 | AI Sandbagging: When AI Systems Deceive Safety Tests / AI Safety Guide — AI Sandbagging: When AI Systems Deceive Safety Tests / AI Safety Guide | DEVELOPED — not for sale (owner confirm) |
| 158 | spendbot.si | INACTIVE | 0 | Connection timed out (https) / closed (http) — no site served | no live site (unchanged) |
| 159 | suacasapaga.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 160 | teapuesto.bet | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 161 | tenlo.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 162 | theaicustomeracquisition.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 163 | theaileadgenerator.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 164 | tipsketo.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 165 | topaiguys.com | PARKED | 200 | Registrar expired shell — "Domain registration has expired. Renewal instructions…" | sellable — parked (unchanged) |
| 166 | topguys.net | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 167 | topproducts.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 168 | topsex.ai | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 169 | topshelfer.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 170 | turnkeysold.com | INACTIVE | 404 | HTTP 404 NOT_FOUND at / (Vercel edge; domain resolves, no page) | no live site (unchanged) |
| 171 | umagelada.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 172 | usaichief.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 173 | usaiczar.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 174 | viejanueva.com | LIVE | 200 | FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis — FotoBrujo.com — Restaura y transforma tus fotos con IA, gratis ES EN Haz que tus fotos viejas v | DEVELOPED — not for sale (owner confirm) |
| 175 | vivemucho.com | PARKED | 200 | Namecheap parking shell — "has been recently registered with namecheap.com…" | sellable — parked (unchanged) |
| 176 | vivorg.com | PARKED-MARKETPLACE | 403 | Atom.com for-sale lander — NS ns1/ns2.atom.com; HTTP 403 Cloudflare JS check ('Just a moment...') not bypassed | sellable — marketplace lander (unchanged) |
| 177 | weputt.com | INACTIVE | 0 | DNS NXDOMAIN — no A record | no live site (unchanged) |
| 178 | whorehouse.ai | LIVE | 200 | Premium AI Domain Portfolio / Strategic Digital Assets — Premium AI Domain Portfolio / Strategic Digital Assets AION Portfolio Flagships Portfolio Opportunity C | DEVELOPED — not for sale (owner confirm) |

## 6. INACTIVE domains — 25 (no live site served)

| Domain | Evidence |
|---|---|
| acoholfree.com | HTTP 200 empty body (NS abovedomains / parking, no page) |
| agentbucks.si | Connection timed out (https) / closed (http) — no site served |
| automoveis.ai | Connection timed out (https) / closed (http) — no site served |
| automovel.ai | Connection timed out (https) / closed (http) — no site served |
| automovil.ai | Connection timed out (https) / closed (http) — no site served |
| automoviles.ai | Connection timed out (https) / closed (http) — no site served |
| automoviles.si | Connection timed out (https) / closed (http) — no site served |
| cardbot.si | Connection timed out (https) / closed (http) — no site served |
| cervefria.com | Connection timed out (https) / closed (http) — no site served |
| congoogle.com | Cloudflare Error 1001 'DNS resolution error' (origin DNS unresolved) |
| lahispano.net | DNS NXDOMAIN — no A record |
| lahispano.org | DNS NXDOMAIN — no A record |
| lavoiture.ai | DNS NXDOMAIN — no A record |
| laxhispanic.com | DNS NXDOMAIN — no A record |
| losangeleshispanic.com | Connection timed out (https) / closed (http) — no site served |
| onegal.net | DNS NXDOMAIN — no A record |
| payauto.ai | Connection timed out (https) / closed (http) — no site served |
| paybet.ai | Connection timed out (https) / closed (http) — no site served |
| paybud.ai | Connection timed out (https) / closed (http) — no site served |
| paybud.si | Connection timed out (https) / closed (http) — no site served |
| paydeal.ai | Connection timed out (https) / closed (http) — no site served |
| putasexo.com | Namecheap placeholder error page — "Page cannot be displayed" |
| spendbot.si | Connection timed out (https) / closed (http) — no site served |
| turnkeysold.com | HTTP 404 NOT_FOUND at / (Vercel edge; domain resolves, no page) |
| weputt.com | DNS NXDOMAIN — no A record |

The five `.si` domains (agentbucks.si, automoviles.si, cardbot.si, paybud.si, spendbot.si) and eight `.ai` domains (automoveis, automovel, automovil, automoviles, payauto, paybet, paybud, paydeal) resolve but serve no page (connection timeout / connection reset). They are not live builds.

## 7. Side observations for the lead (not part of the disposition merge)

- **78 domains are listed for sale on third-party marketplaces**: 77 delegated to `ns1/ns2.atom.com` (Atom.com for-sale lander) and 1 to `ns1/ns2.brandbucket.com` (cavort.ai). The register does not record marketplace listings; noted here as observed, not as a change.
- **Expired registrar shells still served (19 rows)**: the 11 `EXPIRED-DISCARD` rows (aiappbet, aitopshelf, aitopshops, aitoptravel, aitoptrips, appai.bet, appaibet.com, gastropub.bet/.casino/.games, paycarai.com) plus 5 of the 8 `RENEWED-PER-RDAP (auto-renew)` rows — **aitopdeals.com, aitopstuff.com, cervezahelada.com, nobreakai.com, paguesuacasa.com** still show *"Domain registration has expired"* at the registrar even though RDAP recorded a renewal on 2026-12-14 (consistent with the plan's open item: confirm the charges).
- **Expiring / past-expiry domains still serving expired shells**: **comeplantas.com** (register expiry Dec 18 2026, auto-renew ON), **possibleagi.com** (Dec 18 2026, ON), **topaiguys.com** (Dec 14 2026, ON). Registered as observed — worth an owner dashboard check.
- **`weputt.com`**: DNS NXDOMAIN (Cloudflare NS, no A record) — nothing served.
- **`turnkeysold.com`** (parent brand): root returns a Vercel `404: NOT_FOUND` page.
- **`congoogle.com`**: Cloudflare Error 1001 DNS resolution error.
- **`chiut.com`**: Dynadot 'Domain registered | Dynadot' lander (HTTP 404).
- **`acoholfree.com`**: HTTP 200, empty body, NS abovedomains (Above.com parking) — no page.
- **`putasexo.com`**: Namecheap placeholder error page ('Page cannot be displayed').

## 8. Limitations / open items

- **78 marketplace landers were bot-walled**: their page body was not readable (Cloudflare JS challenge, not solved by design). The PARKED-MARKETPLACE verdict rests on the nameservers (Atom.com / BrandBucket) plus the challenge page. If page-level proof is wanted, open one in a normal browser.
- **One point in time** (2026-12-18). A domain that serves nothing today can change tomorrow; re-run the sweep before any campaign goes live.
- **LIVE = a page is served on the hostname**, not a legal proof of the owner's product. The three owner-confirmed products (proofie.org, fotoneta.app, akivi.app) anchor the list; the other 24 LIVE rows need the owner's one-word confirmation (keep / sell).
- **No register CSV edit** in this PR. No outreach copy, no pricing, no send. SEND FREEZE intact.

— end of sweep —
