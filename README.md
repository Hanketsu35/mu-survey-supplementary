# Machine Unlearning: A Systematic Survey from Classifiers to Large Language Models — supplementary material

Supplementary material of the survey by Egemen Kaçıkan and Aytuğ Onan (submitted to Computer Science Review).
Search date: 13 November 2026.

| File | Content |
|---|---|
| `PROTOCOL.md` | Review protocol with edit log; `PROTOCOL_2026-11-13_original.md` is the unchanged dated text (SHA-256 in the edit log) |
| `PRISMA_2020_checklist.md`, `PRISMA_S_checklist.md` | Reporting checklists with locations in the paper |
| `queries.md` | Search strings per source |
| `screening_guide.md`, `quality_appraisal_checklist.md`, `data_extraction_guide.md` | Guides given to the language models (used as prompts) |
| `included_works.csv` | All 3,105 included works with venue, identifiers, area, subcategory, type, keywords and merged versions |
| `mechanism_coding.csv` | Mechanism family of the 1,809 method and system works (Fig. 1) |
| `quality_appraisal.csv`, `data_extraction.csv` | Appraisal and extraction of the 374 cited empirical studies |
| `benchmark_selection.csv`, `benchmark_results.csv` | Eligible TOFU/WMDP studies, random sample, and every extracted number |
| `forward_chasing_screened.csv` | Records found by forward citation chasing and their screening decisions |
| `human_validation_*.csv` | Author checks: screening, appraisal, the second-round eligibility, extraction and mechanism checks, and 50 benchmark values compared with the source papers |
| `audit_trail.zip` | Search exports of the open sources, identifiers of every merged record, all model outputs and author overrides, recall checks, agreement runs and scripts (see its `README.md`) |

Exports of the licensed databases (Web of Science, Scopus, IEEE Xplore, ACM) are given as identifiers only.

Licences: see `LICENSE.md` (data CC BY 4.0, code MIT).

## Changes

- v1.2 (2026-12-07): PRISMA 2020 and PRISMA-S checklists updated to the manuscript's new figure numbering (structure tree added as Fig. 2).

- v1.1 (2026-12-05): author check of 50 benchmark values (`human_validation_benchmark.csv`, 46 matched); model labels of one study (M02536) corrected in `benchmark_results.csv` (values unchanged, labels had been read in reverse order); audit archive rebuilt.
