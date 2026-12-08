# Dataset change log

## v2026-12-08 — 2026-12-08

- 128 hospital rows, one per hospital in the catalogue at the snapshot date.
- Added Beijing United Family Hospital (JCI-accredited private international hospital, Jiangtai Road main campus). Its JCI grade is the hospital's own current statement, recorded `verified: false`; no dated certificate for that campus was read.
- The per-hospital international-department finding moved from 54 yes / 54 no / 19 unverified to 55 yes / 54 no / 19 unverified for the same reason.
- The v2026-11-29 file below is kept unchanged. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read. The full column set and the rules below are unchanged from the first snapshot.

## v2026-11-29 — 2026-11-29

First published snapshot.

- 127 hospital rows, one per hospital in the catalogue at the snapshot date.
- Columns: identity (id, English and Chinese name, city, administrative grade); international-department finding with the check date and the source page; the hospital's own website and international contact details where published; counts of catalogued departments and clinicians; record completeness; verification state.
- `record_completeness_not_clinical_quality` measures how much we have recorded. It is **not** a clinical quality score, and it must not be cited as one.
- An empty international-department source means either that no source was recorded for the finding or that the finding itself could not be verified. The `international_department` column carries the distinction: `yes`, `no`, `unverified`.
- No clinical outcomes, no prices and no quality rankings are in this file. Those live on their own pages with their own sources.

Suggested citation: ChinaMedBase hospital dataset: Grade III-A and JCI-accredited hospitals in China (v2026-12-08). ChinaMedBase, 2026-12-08. https://chinamedbase.com/data (accessed YYYY-MM-DD).

Machine-readable citation: https://chinamedbase.com/datasets/CITATION.cff
Repository: https://github.com/Harris-Wang/chinamedbase-dataset
