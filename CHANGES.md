# Dataset change log

## v2026-12-12b — 2026-12-12

Same-day revision of v2026-12-12. The earlier file keeps its name and contents.

- **Four accreditation columns added**: `accreditation_body`, `accreditation_status`, `accreditation_basis_url`, `accreditation_checked_at`.
- `accreditation_status` has four values, and they are not interchangeable. `registry-listed`: an accreditation registry lists the hospital today (no mainland China hospital currently qualifies — JCI's directory has no mainland entry). `claim-only`: the hospital states the accreditation on its own page, the registry does not list it. `no-claim-found`: we read the hospital's pages and found no such statement. `not-checked`: we have not read the basis — the value for every hospital we have not checked, and never a statement that the hospital lacks accreditation.
- Three hospitals carry a record today, all `claim-only` JCI: Beijing United Family, Shanghai United Family, Jiahui International. Each row carries the hospital's own page and the date it was read.
- `DATASET_SNAPSHOT_DATE` corrected to 2026-12-12. The previous version string read v2026-12-12 while the snapshot date still said 2026-12-08; a version and a date that disagree cannot be cited.
- 128 hospital rows. No hospital was added or removed in this revision.

## v2026-12-12 — 2026-12-08

- 128 hospital rows, one per hospital in the catalogue at the snapshot date.
- Grade wording corrected on three private hospitals: their JCI status is the hospital's own current statement and is not listed in JCI's directory, which closed its mainland China accreditation business in April 2023. `grade` is unchanged; `grade_label` now says so.
- The per-hospital international-department finding moved from 54 yes / 54 no / 19 unverified to 55 yes / 54 no / 19 unverified for the same reason.
- The v2026-11-29 file below is kept unchanged. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read.

## v2026-11-29 — 2026-11-29

First published snapshot.

- 127 hospital rows, one per hospital in the catalogue at the snapshot date.
- Columns: identity (id, English and Chinese name, city, administrative grade); international-department finding with the check date and the source page; the hospital's own website and international contact details where published; counts of catalogued departments and clinicians; record completeness; verification state.
- `record_completeness_not_clinical_quality` measures how much we have recorded. It is **not** a clinical quality score, and it must not be cited as one.
- An empty international-department source means either that no source was recorded for the finding or that the finding itself could not be verified. The `international_department` column carries the distinction: `yes`, `no`, `unverified`.
- No clinical outcomes, no prices and no quality rankings are in this file. Those live on their own pages with their own sources.

Suggested citation: ChinaMedBase hospital dataset: Grade III-A and JCI-accredited hospitals in China (v2026-12-12b). ChinaMedBase, 2026-12-12. https://chinamedbase.com/data (accessed YYYY-MM-DD).

Machine-readable citation: https://chinamedbase.com/datasets/CITATION.cff
Repository: https://github.com/Harris-Wang/chinamedbase-dataset
