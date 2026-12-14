# COLD-START GUIDE — read this first (2026-12-14)

**Audience:** any LLM or person who just landed on this repo with no context. Read this file top to bottom
(~5 minutes), then open `REPO_INDEX.md` only for the parts you actually need. Nothing here replaces
`REPO_INDEX.md` — this is the short door into it.

---

## 1. What this business is

**TurnKeySold** is an agentic sales company. Its first vertical is **premium domain names**: we find the
specific end-user buyer for a domain the owner already holds, research them properly, and run personalised
outreach — instead of waiting for a marketplace listing to sell it. Revenue model: **20% success-fee
commission on a closed sale; no upfront fee.**

`cerebraino/TurnKeySold` is the operating repo for that vertical: the domain inventory, the buyer research,
the staged outreach copy, and the methodology that governs all of it.

**Scale:** **178 domains** live in the master register (160 Namecheap · 9 Dynadot · 8 Spaceship · 1 Sav.com),
plus **153 domain folders** under `DOMAINS/` (152 domains + the `coldbeerportfolio` bundle, and a `CSV/` meta
dir). Not every registered domain has a research folder yet, and a few research folders belong to domains
since dropped — that is expected, not an error.

---

## 2. ⏸️ SEND FREEZE — the first rule, before anything else

**Owner directive, 2026-09-04: NO emails of any kind, ever, without an explicit per-send instruction from
the owner for that specific message.** No first-touches, no follow-ups, no replies to inbound, no LinkedIn
notes, no "just one test". Lifetime sends to date: **3** (2026-09-03, pre-freeze), **0 replies**.

Research, verification, data work and copy *drafting* are all fine and encouraged. **Sending is not.**
Every pack in this repo carries a HOLD banner for this reason. If a task seems to require a send, stop and
say so — the owner lifts the freeze per message, never in bulk.

---

## 3. AUTHORITATIVE vs HISTORY — what to trust

| Question | Authoritative file | Status of the older thing |
|---|---|---|
| **What do we own, when does it expire, what do we do with it?** | `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` (**178 rows**, 11 cols, days-to-expiry vs 2026-12-14) | `docs/assets/DOMAIN-MASTER-REGISTER.csv` (v1, 188 rows, built 2026-10-25) = **HISTORY ONLY — superseded 2026-12-14** |
| **Why does this business exist, what is the strategy?** | The business plan (owner-ratified **Rev 1**, 2026-06-24; revisions 2+ are the team's own working updates, not owner-endorsed) | — |
| **How is the repo organised; what happened in which wave?** | `REPO_INDEX.md` (navigation + §10 wave log) | older index snapshots live only in git history |
| **What did the 2026-12-14 rebuild change?** | `docs/assets/INVENTORY-RECONCILIATION_v2_2026-12-14.md` | `docs/assets/INVENTORY-RECONCILIATION_2026-10-25.md` = historical context |
| **Which holdings are exposed / worth the most?** | `docs/assets/HIGH-VALUE-AT-RISK_2026-12-14.md` + `docs/assets/NEW-DOMAIN-RANKING_2026-12-14.md` | — |
| **What is our verification vocabulary (VERIFIED / PARTIAL / KILL …)?** | `REPO_INDEX.md` §9.7 | — |

**Rule of thumb:** a dated file is a snapshot of its date, not a live view. When two files disagree, the
**newer file wins for facts, the owner wins for decisions**, and the disagreement gets *annotated*, never
silently overwritten (§7).

---

## 4. Standing rules an LLM must never violate

1. **SEND FREEZE** (§2) — nothing sends, ever, without a per-message owner instruction.
2. **Never invent.** Every factual claim needs a published source with a URL recorded. No guessed contacts,
   no guessed emails, no guessed figures. "Not located" is a legitimate answer; a fabricated one is not.
3. **Only literally-published contacts are fireable.** An address is usable only if it appears verbatim on
   an official channel, with the URL recorded. Plausible = NOT-FIREABLE.
4. **No pricing in first-touch copy.** Prices, anchors and ladders stay internal until the owner rules on
   pricing for that domain.
5. **Price-provenance rule.** Every quoted price carries its source URL **and** the date it was fetched.
   A number without provenance is not used in anything the owner reads.
6. **No WAF / anti-bot evasion.** If a page blocks us (403, Cloudflare challenge, "verify you are human",
   IP ban), that is a **documented wall**, not an obstacle to route around. No proxies, no alternate egress,
   no archived copies used to fake a fetch. **NameBio is IP-blocked from this machine — leave it blocked;
   use DNJournal instead** (skill: `domain-comps-dnjournal`).
7. **Multi-threading at the same company is fine.** Two contacts at one company are parallel targets, not
   a conflict — verify each person's role independently.
8. **Merging is lead-only.** Members work on a feature branch and open a PR; only the lead merges. Commit
   only the files you touched. Every wave updates `REPO_INDEX.md` **in the same PR** (Quick Reference row +
   §10 wave-log line).

---

## 5. File map — the ~15 things you will actually need

**Inventory & dispositions**
- `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` — **the live register**: domain · status · expiry ·
  days-to-expiry · auto-renew · renewal price + provenance · registrar · disposition · portfolio family ·
  campaign link · notes. 178 rows.
- `docs/assets/INVENTORY-RECONCILIATION_v2_2026-12-14.md` — how v2 was rebuilt from the three registrar
  exports + RDAP, what lapsed, what was discarded, what moved registrar.
- `docs/assets/HIGH-VALUE-AT-RISK_2026-12-14.md` — expiry exposure ranked by ask (> $8K bar).
- `docs/assets/NEW-DOMAIN-RANKING_2026-12-14.md` — the four newest domains, ranked, DNJournal comps.
- `Domain_List.csv` (repo root) — the 2026-10-25 Namecheap export, **as received**; the v2 register is the
  live view of it.

**Strategy & method**
- `REPO_INDEX.md` — navigation, coverage tracker, §9 LLM playbook, §9.7 verification vocabulary, §10 wave log.
- `COMPANY/` — `research-framework.md` (the format every per-domain asset follows), `campaign-playbook.md`, `brand-identity.md`, `seller-onboarding.md`.
- `docs/domain-outbound-lead-researcher.md` — the owner-supplied buyer-identification methodology.
- `docs/methodology/three-line-outreach-framework.md` — the copy doctrine (their world → their stakes →
  the name that fits; no pricing, no links).

**Per-domain work**
- `DOMAINS/<domain>/01-research/` — `leads_<domain>.md` (appraisal · buyer categories · DMPS-scored leads),
  `contact-sheet_<domain>.md`, and any dated research/verification docs.
- `DOMAINS/<domain>/02-outreach/` — `brief_<domain>.md`, `email-pack_<domain>.md`,
  `micro-messages_<domain>.md`, and staged campaign packs.

**Staged packs waiting on the owner (all HOLD — nothing fires)**
- `DOMAINS/payauto.ai/02-outreach/PAYAUTO-WAVE1-FIRST-TOUCH_2026-09-21.md` (7 messages)
- `DOMAINS/payquick.ai/02-outreach/PAYQUICK-WAVE1-FIRST-TOUCH_2026-09-21.md` (6)
- `DOMAINS/muyguay.com/02-outreach/MUYGUAY-WAVE1-PACK_2026-10-20.md` (17, ES-first)
- `DOMAINS/{spendbot,cardbot,agentbucks,paybud,automoviles}.si/02-outreach/SI-POSITIONING-ANGLES_2026-11-03.md`
  (11 angles) + `docs/SI-SUPERINTELLIGENCE-TREND-EXPLAINER_2026-11-03.md`
- `docs/outreach/WAVE1-FIRING-CHECKLIST_2026-10-19.md` — the gate that must be satisfied before any send.
- `docs/outreach-pack_{curebyketo.com,fusebot.ai,weputt.com,paretobuddy.com}.md` + 20 LinkedIn notes in
  `docs/outreach/` + 10 Montreal FR-first messages in `DOMAINS/lavoiture.ai/02-outreach/`.

**Evidence ledgers**
- `docs/assets/owner-research/` — the owner's 53-finding buyer workbook, decoded, plus per-row verification
  verdicts (23 VERIFIED / 6 VERIFIED-EXPIRED / 6 PARTIAL / 4 NOT-VERIFIED / 14 BLOCKED).
- `docs/assets/SI-WAVE-COMP-REGISTER_2026-10-25.csv` — every `.si` comp with URL + fetched-on date.

**Skills used with this repo** (team skill library — not stored in this repo): `domain-outbound-lead-researcher`
(buyer identification), `domain-comps-dnjournal` (comps when NameBio is blocked), `genspark-xlsx-to-leads`
(convert a Genspark AI Sheets xlsx into the repo's leads/briefs format), `domain-buyer-research` (evaluation
methodology).

---

## 6. Where to start, by task type

- **"What do we own / when does it expire?"** → v2 register. Do not read v1, do not trust a research
  package's expiry line if it is older than 2026-12-14.
- **"Who would buy `<domain>`?"** → that domain's `01-research/leads_*.md`, then `contact-sheet_*.md`; follow
  the never-invent and FIREABLE gates. If no research package exists, say so — do not improvise a buyer set.
- **"What is `<domain>` worth?"** → the appraisal in its `leads_*.md` §1, then DNJournal comps
  (`domain-comps-dnjournal`). NameBio is blocked; do not try.
- **"Write outreach copy"** → the pack format in `02-outreach/`, the three-line doctrine, pricing-free,
  <100 words, HOLD banner on top. It is *staged*, never sent.
- **"Update the inventory"** → v2 register only; new disposition values follow the existing vocabulary
  (`EXPIRED-DISCARD`, `RENEWED-PER-RDAP`, `LET-GO`, `RENEW`). Record provenance, never assert an unverified
  price.

---

## 7. Known conflicts — annotated, not resolved

These are real disagreements in the repo. **Do not silently pick one.** Each is annotated at both ends;
the owner decides.

1. **muyguay.com valuation.** `DOMAINS/CSV/TurnKeySold_Full_Portfolio_Ranked.csv` carries **$1,800 (anchor)**;
   the owner's own strategy sets a ladder of **€8–15K central / €20–30K competing / €5K floor / €25K anchor**.
   **The owner ladder governs.** The CSV row is left at $1,800 with a note in its `conflict / provenance note`
   column; it is pending an owner ruling, not a correction. See also `docs/assets/HIGH-VALUE-AT-RISK_2026-12-14.md`,
   which flags the same clash.
2. **Causa Prima funding.** Homepage says "$20 million"; `DOMAINS/payquick.ai/01-research/PAYQUICK-VERIFICATION-RESULTS_2026-09-21.md`
   reconciled **$30M**. Status: **unresolved — cite neither figure.**
3. **Register row count.** v1 register = 188 rows, v2 = 178. Not a conflict: 9 lapsed + 11 expired-discarded
   − 6 registrar moves − … are itemised in `INVENTORY-RECONCILIATION_v2_2026-12-14.md` §2. v1 is history.
4. **weputt.com $18K.** The PR #108 ranking lists $18K as an *anchor*; the dossier
   (`DOMAINS/weputt.com/01-research/WEPUTT-APPRAISAL_2026-12-14.md`) puts the expected sale at
   **$4.5K–$8K** and says the anchor runs ~2–3× that. Both are true of different things — never quote the
   anchor as a valuation.
5. **Old coverage counts.** `ASSET_AUDIT_2026-08-14.md`, `docs/assets/GAP_ANALYSIS_2026-08-12.md` and the
   "146 domains" figure predate the current inventory. They are dated snapshots, not live counts.

---

## 8. What not to do

- Don't send anything (§2). Don't ask the owner for a bulk freeze lift.
- Don't delete or rename a superseded file — mark it and keep it as history.
- Don't rewrite a price because a second file disagrees — annotate and flag.
- Don't "fix" a blocked page by finding another way in (§4.6).
- Don't push to `main`; don't merge your own PR.
- Don't invent a contact, a figure, or a file path. If a path in `REPO_INDEX.md` is wrong, fix the pointer
  and say so in the PR.
