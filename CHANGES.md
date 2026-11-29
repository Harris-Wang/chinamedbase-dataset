# Dataset change log

## v2026-11-29 — 2026-11-29

First published snapshot.

- 127 hospital rows, one per hospital in the catalogue at the snapshot date.
- Columns: identity (id, English and Chinese name, city, administrative grade); international-department finding with the check date and the source page; the hospital's own website and international contact details where published; counts of catalogued departments and clinicians; record completeness; verification state.
- `record_completeness_not_clinical_quality` measures how much we have recorded. It is **not** a clinical quality score, and it must not be cited as one.
- An empty international-department source means either that no source was recorded for the finding or that the finding itself could not be verified. The `international_department` column carries the distinction: `yes`, `no`, `unverified`.
- No clinical outcomes, no prices and no quality rankings are in this file. Those live on their own pages with their own sources.

Suggested citation: ChinaMedBase hospital dataset: Grade III-A and JCI-accredited hospitals in China (v2026-11-29). ChinaMedBase, 2026-11-29. https://chinamedbase.com/data (accessed YYYY-MM-DD).

Machine-readable citation: https://chinamedbase.com/datasets/CITATION.cff
Repository: https://github.com/Harris-Wang/chinamedbase-dataset
