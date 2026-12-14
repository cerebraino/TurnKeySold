# AGENTS.md — for LLM agents working in this repo

> **Read in this order:** 1) `docs/COLD-START-GUIDE_2026-12-14.md` (the short door — business, rules,
> authoritative vs history, file map, known conflicts) → 2) `REPO_INDEX.md` (the long-form map, §9 LLM
> playbook, §9.7 verification vocabulary, §10 wave log) → 3) only then the files for your task.

## ⏸️ SEND FREEZE — the rule that comes before everything

**Owner directive 2026-09-04: NO emails of any kind — no first-touches, no follow-ups, no LinkedIn notes,
no replies to inbound — without an explicit per-send instruction from the owner for that specific message.**
Lifetime sends: 3 (2026-09-03, pre-freeze), 0 replies. Research, verification, data work and copy *drafting*
are free; **sending is not**. Every outreach pack in this repo is HOLD-bannered for this reason.

## What is live and what is history

- **Inventory truth:** `docs/assets/DOMAIN-MASTER-REGISTER_v2_2026-12-14.csv` — **178 domains**, 11 cols,
  days-to-expiry vs 2026-12-14 (160 Namecheap · 9 Dynadot · 8 Spaceship · 1 Sav.com).
- **`docs/assets/DOMAIN-MASTER-REGISTER.csv` (v1, 188 rows) = HISTORY ONLY**, superseded 2026-12-14. Same for
  `docs/assets/INVENTORY-RECONCILIATION_2026-10-25.md` (SUPERSEDED header added) and the 2026-10-25 Namecheap
  export reconciliation. Never cite them as current.
- **Strategy:** the business plan (owner-ratified Rev 1, 2026-06-24; later revisions are the team's working
  updates, not owner-endorsed).
- **A dated file is a snapshot of its date.** Newer file wins for facts; the owner wins for decisions;
  disagreements get annotated at both ends, never silently overwritten.

## Quick orientation

- **Domains:** `DOMAINS/<domain>/` → `01-research/` (leads, contact sheets, dated research) +
  `02-outreach/` (briefs, email packs, micro-messages, staged packs). Domain names are lowercase with TLD
  (`topsex.ai`). 153 folders today; not every registered domain has one yet.
- **Coverage tracker:** `ASSET_AUDIT_2026-08-14.md` (per-asset A1–B3; last verified 2026-08-27 — a snapshot,
  not the inventory).
- **Contact gaps:** `docs/MISSING-CONTACT_2026-08-20.md`. **Never invent a contact.**
- **Recent work:** the WePutt.com dossier is complete (`DOMAINS/weputt.com/01-research/WEPUTT-APPRAISAL_2026-12-14.md`
  + `WEPUTT-BUYER-RESEARCH_2026-12-14.md` + `leads_weputt.com.csv`); the `.si` five-domain wave is researched
  and its 11 angles staged; the owner buyer-workbook integration is complete with per-row verdicts.

## Outreach rules (non-negotiable)

Pricing-free in first-touch · no "I own" · no links in first-touch · email bodies <100 words · no invented
emails · **only literally-published contacts are FIREABLE** (URL recorded) · every quoted price carries its
source URL **and** fetched-on date · **no WAF/anti-bot evasion** — a blocked page is documented, never
circumvented (**NameBio is IP-blocked from this machine: leave it blocked and use DNJournal**) ·
multi-threading at the same company is fine.

## Git discipline

- Branch fresh from `origin/main`; **never push to `main`**. Members open PRs; **merging is lead-only**.
- **Commit only the files you touched** — stray-add risk has bitten this repo before (PR #92).
- Check `git branch --show-current` before committing (agents share a clone).
- **Every wave updates `REPO_INDEX.md` in the same PR**: a Quick Reference row + a §10 wave-log line.
- If `git push` prompts for a username, the token expired: commit locally, refresh credentials, retry from a
  fresh terminal session, and tell the lead.
