# apuesto.ad — Owner-Supplied Source: MD5 Ledger (2026-12-18)

**Task:** owner directive — "integrate attached information in prospecting information for different domains" (received 2026-12-18, `/home/team/shared/uploads/`).
**Rule:** the source file is the authority (full-field assimilation). Verbatim copy locked in this folder; nothing edited.

| File | Bytes | MD5 | Upload path | Repo verbatim copy | Match |
|---|---|---|---|---|---|
| `apuesto.ad_Domain_Sale_—_Contacts_Spreadsheet-Genspark_AI_Sheets-20261104_1727.xlsx` | 17,169 | `951a6a63897412a21943683dc5df6a4c` | `/home/team/shared/uploads/apuesto.ad_Domain_Sale_—_Contacts_Spreadsheet-Genspark_AI_Sheets-20261104_1727.xlsx` | `DOMAINS/apuesto.ad/01-research/sources/apuesto.ad_Domain_Sale_—_Contacts_Spreadsheet-Genspark_AI_Sheets-20261104_1727.xlsx` | ✅ byte-identical |
| shared copy (root) | 17,169 | `951a6a63897412a21943683dc5df6a4c` | — | `/home/team/shared/apuesto.ad_Domain_Sale_—_Contacts_Spreadsheet-Genspark_AI_Sheets-20261104_1727.xlsx` | ✅ |
| shared copy (domain tree) | 17,169 | `951a6a63897412a21943683dc5df6a4c` | — | `/home/team/shared/DOMAINS/apuesto.ad/01-research/sources/…` | ✅ |

**Checked 2026-12-18:** `md5sum` run on the upload and the repo copy — both `951a6a63897412a21943683dc5df6a4c`.

**Second upload in the same batch — SKIPPED:** `Domains Target Buyers.xlsx` (29,003 B, md5 `697962de028bf14cf9b9afae274d2ff5`) is byte-identical to the workbook already integrated 2026-11-03 (PR #104, `docs/assets/owner-research/Domains-Target-Buyers_2026-11-03.xlsx`). Nothing re-imported.

## What the xlsx contains (decoded positionally from the raw XML; openpyxl not installed)
- Sheet 1 `Priority Contacts` — row 1 = merged title `apuesto.ad — Target Buyer Contacts`; row 2 = 13-col header (`Priority Rank · Company Name · Contact Person · Title / Role · Category · Phone · Email · Website · Address (Andorra) · Why They Want It · Estimated Budget · Outreach Status · Notes`); rows 3–12 = **10 contacts × 13 cols** across 8 companies. No column shift, no blank leading rows, no merged data cells. `Outreach Status` is blank on all 10 rows. The "row 1: JOCS S.A. …" peek in the brief was data row 3 (title+header sit above it).
- Sheet 2 `Outreach Email Templates (Spanish)` — row 1 = merged title; row 2 = header (`Category · Subject Line · Email Body`); rows 3–5 = **3 Spanish draft templates** (Gaming & Casino / Fashion & Luxury / Marketing & Advertising), each ending with the placeholder `[Su nombre]`.
- Sheet 3 `Domain Value Summary` — 15 rows (1 title row + 13 labelled value rows + 1 footer row; rows 2 and 15 blank). Footer verbatim: *"Prepared: July 2026 · All contact data verified from public sources · Contact and negotiate directly for best results"*.
- **Read in full:** the Notes cell that was truncated in the brief's peek reads `Top priority. Also contact Iván Armengod (ex-Director General). Backed by Grupo Orenes.`

## Related derived files (this PR, not sources)
- `DOMAINS/apuesto.ad/01-research/leads_apuesto.ad.csv` — canonical 20-col leads CSV (10 rows, one per contact).
- `DOMAINS/apuesto.ad/01-research/APUESTO-AD-OWNER-CONTACTS-INTEGRATION_2026-12-18.md` — integration doc (buyer map, budgets, package-vs-domain read, conflicts).
- `DOMAINS/apuesto.ad/02-outreach/APUESTO-AD-ANDORRA-EMAIL-TEMPLATES_ES_2026-12-18.md` — the 3 Spanish templates, verbatim, HOLD-bannered.
