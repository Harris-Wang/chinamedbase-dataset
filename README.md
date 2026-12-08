# ChinaMedBase hospital dataset

A versioned, hospital-level dataset behind [ChinaMedBase](https://chinamedbase.com/data): one row per hospital in the catalogue, with the international-department finding, the official page it was read from, the date it was checked, and the contact details the hospital publishes.

This repository exists so that a figure quoted in 2026 can still be checked in 2028. The site's `/data` page is live and its counts are recomputed at build time; the files here are frozen under a version number.

## Current version

- **v2026-12-08** — snapped 2026-12-08, 128 hospitals.
- Data: [`chinamedbase-hospitals-v2026-12-08.csv`](chinamedbase-hospitals-v2026-12-08.csv)
- Machine-readable citation: [`CITATION.cff`](CITATION.cff)
- What changed: [`CHANGES.md`](CHANGES.md)

The previous snapshot, [`chinamedbase-hospitals-v2026-11-29.csv`](chinamedbase-hospitals-v2026-11-29.csv) (127 hospitals), is kept unchanged and remains citable under its own version number.

## What each row contains

| Column group | Columns |
|---|---|
| Identity | `hospital_id`, `name_en`, `name_zh`, `city_en`, `city_zh`, `grade`, `grade_label` |
| International department | `international_department` (`yes` / `no` / `unverified`), `international_department_checked_at`, `international_department_source_url` |
| Links home | `hospital_page_url`, `official_website`, `english_website`, `international_email`, `international_phone` |
| Catalogued detail | `departments_catalogued`, `clinicians_catalogued` |
| Provenance | `record_completeness_not_clinical_quality`, `record_verified`, `record_verified_at`, `dataset_version`, `snapshot_date` |

`international_department` distinguishes three states that the usual yes/no flag collapses: a named unit found on an official page; the hospital's own department index read with no such unit named; and the page could not be read from here. Do not treat `no` and `unverified` as the same finding.

`record_completeness_not_clinical_quality` measures how much ChinaMedBase has recorded about a hospital. **It is not a clinical quality score** and must not be cited as one. The dataset holds no clinical outcomes, no quality rankings and no international-department price lists.

The counts reproduce publicly published information. Facts are not licensed by ChinaMedBase; attribution is requested so that a reader can check the source, not as a permission fee.

## How to cite

> ChinaMedBase. "ChinaMedBase hospital dataset: Grade III-A and JCI-accredited hospitals in China (v2026-12-08)." https://chinamedbase.com/data (accessed YYYY-MM-DD).

GitHub reads `CITATION.cff`, so the **Cite this repository** button produces the same citation.

## How this is kept current

The site generator writes the CSV, `CITATION.cff` and `CHANGES.md` from the same SQLite catalogue that renders the hospital pages. `npm run check:dataset` in the site repository fails if the published files differ from what the database says. A new snapshot gets a new versioned filename; existing files are never rewritten.

Questions and corrections: <privacy@chinamedbase.com>. Corrections are published on the [site's corrections list](https://chinamedbase.com/about#corrections).
