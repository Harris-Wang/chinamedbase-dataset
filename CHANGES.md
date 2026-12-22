# Dataset change log

## v2026-12-22 — 2026-12-22

- 138 hospital rows. No hospital was added or removed in this revision.
- Third batch of the flagship content upgrade: five Guangzhou and Shenzhen hospitals had their profiles rebuilt from their own pages — Guangdong Provincial People's Hospital, the Third Affiliated Hospital of Sun Yat-sen University, Shenzhen Second People's Hospital, Shenzhen People's Hospital and Peking University Shenzhen Hospital.
- `departments_catalogued` moves for all five: Guangdong Provincial People's Hospital 2 → 16, Third Affiliated Hospital of Sun Yat-sen University 4 → 20, Shenzhen Second People's Hospital 2 → 14, Shenzhen People's Hospital 2 → 14, Peking University Shenzhen Hospital 2 → 14. The site-wide department total moves 3,227 → 3,293.
- The `international_department` finding moves for one hospital: Third Affiliated Hospital of Sun Yat-sen University (`no` → `yes`; a hospital news article of 2 November 2026 and a public price notice of 26 October 2026 name its 国际医疗中心 and its bilingual online consultation service). Guangdong Provincial People's Hospital stays `yes` with its department page for 协和高级医疗中心 (Concord Medical Centre) now cited. The finding set moves from 59 yes / 53 no / 26 unverified to 60 yes / 52 no / 26 unverified.
- No other column changes: identity, grade, accreditation claim, clinician counts and record completeness are the same as v2026-12-20b.
- Every earlier file keeps its name and its contents. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read.

## v2026-12-20b — 2026-12-20

- 138 hospital rows. No hospital was added or removed in this revision.
- Second batch of the flagship content upgrade: five Shanghai hospitals had their profiles rebuilt from their own pages — Changhai Hospital (Naval Medical University First Affiliated Hospital), Shanghai Sixth People's Hospital, Xinhua Hospital, Shanghai General Hospital and Fudan University Shanghai Cancer Center.
- `departments_catalogued` moves for four of the five: Shanghai Sixth People's Hospital 1 → 12, Xinhua Hospital 1 → 11, Shanghai General Hospital 3 → 14, Fudan University Shanghai Cancer Center 2 → 13. Changhai Hospital stays at 43 (11 key departments rewritten from placeholder text). The site-wide department total moves 3,184 → 3,227.
- The `international_department` finding moves for two hospitals, both to `yes`: Shanghai General Hospital (`unverified` → `yes`; its 国际医疗保健中心 IMCC has its own page on the hospital's site) and Shanghai Sixth People's Hospital (`no` → `yes`; the hospital's out-patient building floor directory names IMC国际医疗部（含特需门诊）). The finding set moves from 57 yes / 54 no / 27 unverified to 59 yes / 53 no / 26 unverified.
- No other column changes: identity, grade, accreditation claim, clinician counts and record completeness are the same as v2026-12-20.
- Every earlier file keeps its name and its contents. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read.

## v2026-12-20 — 2026-12-20

- 138 hospital rows. No hospital was added or removed in this revision.
- First batch of the flagship content upgrade: four Beijing teaching hospitals had their profiles rebuilt from their own pages — Beijing Tiantan, Beijing Jishuitan, Fuwai and Peking University First Hospital.
- `departments_catalogued` moves for three of them: Beijing Tiantan 3 → 21, Beijing Jishuitan 4 → 16, Peking University First Hospital 1 → 10. Fuwai is unchanged at 3. The site-wide department total moves 3,145 → 3,184.
- No other column changes: identity, grade, international-department finding, accreditation claim, clinician counts and record completeness are the same as v2026-12-16.
- Every earlier file keeps its name and its contents. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read.

## v2026-12-16 — 2026-12-16

- 138 hospital rows. No hospital was added or removed in this revision.
- The `clinicians_catalogued` column for Xi'an Jiaotong University First Affiliated Hospital moves from 0 to 896: its named-clinician roster was read in full from the hospital's own 专家介绍 index and checked against the published account of each doctor. No other hospital's clinician count changes, and no other column changes.
- The site-wide clinician total on the accompanying `/data` page moves with it (6,463 → 7,359). The hospital-level facts this CSV is cited for — identity, grade, international-department finding, accreditation claim, sources and dates — are unchanged.
- Every earlier file keeps its name and its contents. A frozen snapshot is not rewritten when the catalogue grows: cite the version you read.

## v2026-12-14 — 2026-12-14

Same-day revision of v2026-12-12. The earlier file keeps its name and contents.

- **Four accreditation columns added**: `accreditation_body`, `accreditation_status`, `accreditation_basis_url`, `accreditation_checked_at`.
- `accreditation_status` has four values, and they are not interchangeable. `registry-listed`: an accreditation registry lists the hospital today (no mainland China hospital currently qualifies — JCI's directory has no mainland entry). `claim-only`: the hospital states the accreditation on its own page, the registry does not list it. `no-claim-found`: we read the hospital's pages and found no such statement. `not-checked`: we have not read the basis — the value for every hospital we have not checked, and never a statement that the hospital lacks accreditation.
- Three hospitals carry a record today, all `claim-only` JCI: Beijing United Family, Shanghai United Family, Jiahui International. Each row carries the hospital's own page and the date it was read.
- `DATASET_SNAPSHOT_DATE` corrected to 2026-12-14. The previous version string read v2026-12-12 while the snapshot date still said 2026-12-08; a version and a date that disagree cannot be cited.
- 138 hospital rows. No hospital was added or removed in this revision.

## v2026-12-12 — 2026-12-08

- 138 hospital rows, one per hospital in the catalogue at the snapshot date.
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

Suggested citation: ChinaMedBase hospital dataset: Grade III-A and JCI-accredited hospitals in China (v2026-12-22). ChinaMedBase, 2026-12-22. https://chinamedbase.com/data (accessed YYYY-MM-DD).

Machine-readable citation: https://chinamedbase.com/datasets/CITATION.cff
Repository: https://github.com/Harris-Wang/chinamedbase-dataset
