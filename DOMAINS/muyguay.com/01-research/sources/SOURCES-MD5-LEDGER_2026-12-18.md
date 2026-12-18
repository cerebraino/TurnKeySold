# MuyGuay.com — Owner-Supplied Sources: MD5 Ledger (2026-12-18 re-supply)

**Task:** owner supplied two files to improve the MuyGuay campaign (received 2026-12-18, `/home/team/shared/uploads/`).
**Rule:** the source files are the authority (full-field assimilation). Verbatim copies locked in this folder; nothing edited.

| File | Bytes | MD5 | Upload path | Repo verbatim copy | Repo root original (2026-10-19) | Match |
|---|---|---|---|---|---|---|
| `MuyGuay_Strategy.txt` | 19,444 | `c3f779b47f19f962fbf2a29e5920a42c` | `/home/team/shared/uploads/MuyGuay_Strategy.txt` | `DOMAINS/muyguay.com/01-research/sources/MuyGuay_Strategy.txt` | `MuyGuay_Strategy.txt` (root) + `MUYGUAY-OWNER-STRATEGY-ES_2026-10-19.md` | ✅ byte-identical (upload = root = Oct-19 canonical) |
| `muyguay_contactos.xlsx` | 20,637 | `e6ff60afba2354c66468649b5eed57ed` | `/home/team/shared/uploads/muyguay_contactos.xlsx` | `DOMAINS/muyguay.com/01-research/sources/muyguay_contactos.xlsx` | `muyguay_contactos.xlsx` (root) | ✅ byte-identical (upload = root) |
| shared copy `MuyGuay_Strategy.txt` | 19,444 | `c3f779b47f19f962fbf2a29e5920a42c` | — | `/home/team/shared/MuyGuay_Strategy.txt` | — | ✅ |
| shared copy `muyguay_contactos.xlsx` | 20,637 | `e6ff60afba2354c66468649b5eed57ed` | — | `/home/team/shared/muyguay_contactos.xlsx` | — | ✅ |

**Checked 2026-12-18:** `md5sum` run on all six paths above — all six hashes identical pairwise (c3f779b4… / e6ff60af…).

## What the xlsx contains (decoded positionally from the raw XML; openpyxl not installed)
- Sheet `Contactos`: header row 1 (`Empresa · Nombre · Cargo · Localidad · Rol táctico · LinkedIn · Email · Teléfono · Motivación para comprar muyguay.com · Mensaje de contacto (borrador) · Notas · Fuente de verificación`), data rows 2–62 = **61 contacts × 12 cols**, 17 companies. No blank leading rows in the uploaded file (the brief's "first rows blank" note does not apply to this copy — row 1 is the header, row 2 is Óscar García Maceiras).
- Sheet `Guía y metodología`: 20 rows (how to use the tactical roles; verification notes — "Emails: solo se listan los públicos (info@, pedidos@, webconsumer@ y alberto@primaverasound.com)… no se ha inventado ningún email personal"; role-transition risks; EUIPO/OEPM "no verificados en esta sesión"; price orientation 9,900–19,900 € buy-now · 15,000–30,000 € direct anchor · ~5,000 € floor).
- **Field-for-field check vs `muyguay_owner_contact_map_61.csv` (existing 61-row CSV): 0 differences** across 61 × 12 cells (whitespace-normalised). The existing CSV is a faithful transcription of this workbook.

## Related derived files (this PR, not sources)
- `DOMAINS/muyguay.com/01-research/leads_muyguay.com.csv` — canonical 20-col leads CSV (61 rows).
- `DOMAINS/muyguay.com/01-research/MUYGUAY-OWNER-INTEGRATION_2026-12-18.md` — integration doc (overlap, deltas, EUIPO conflict, valuation).
