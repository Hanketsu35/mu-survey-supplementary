# PRISMA-S checklist (reporting of the literature search)

Item numbers follow PRISMA-S (Rethlefsen et al., Systematic Reviews 2021;10:39). Item wording is
shortened here; the full items are in the PRISMA-S statement. "Location" refers to the paper and to
the supplementary material.

| # | Item (short) | Location / how reported |
|---|---|---|
| 1 | Name of each database and platform | Sec. 2, "Sources and query"; Appendix A: Web of Science (Clarivate), Scopus (Elsevier), IEEE Xplore, ACM Guide to Computing Literature (ACM Digital Library), OpenAlex (API), Semantic Scholar (bulk search API), arXiv (API) |
| 2 | Multi-database searching on one platform | Each source was searched on its own interface or API; no multi-database platform search |
| 3 | Study registries | N/A: no study registries exist for this field |
| 4 | Online resources and browsing | Google Scholar, via Publish or Perish, used only as a recall check (Sec. 2; Appendix A, six queries, result caps stated) |
| 5 | Citation searching | Backward citation chasing from the 20 most-cited included surveys, run once; forward citation chasing from nine foundational works via Semantic Scholar (Sec. 2; Fig. 3) |
| 6 | Contacts | None: no authors or experts were contacted for studies |
| 7 | Other methods | None beyond items 4 and 5. Works the authors knew were used only to select works for the synthesis, not to add records |
| 8 | Full search strategies | Appendix A (all strings per source); supplementary `queries.md`; raw exports and API logs in `audit_trail.zip`, `01_search/` |
| 9 | Limits and restrictions | Publication years 2014–2026; title, abstract and keyword fields; no language limit in the query (non-English records excluded at screening, EC5) (Sec. 2; Appendix A) |
| 10 | Search filters | No published search filters were used |
| 11 | Prior work | The query was written by the authors for this review; it was not adapted from a previous review's search |
| 12 | Updates | None: a single search; forward citation chasing counted citing works up to the search date |
| 13 | Dates of searches | 13 November 2026 (all databases); 14 November 2026 (Google Scholar) (Appendix A) |
| 14 | Peer review of the search | Not done: the strategy was not peer reviewed (e.g. with PRESS) before it was run. Its recall was checked afterwards against Google Scholar (96.1%) and forward citation chasing (97.3%) (Sec. 2) |
| 15 | Total records per source | Fig. 3 (records per database before deduplication; new records from each supplementary method) |
| 16 | Deduplication | Sec. 2, "Screening and coding": by DOI, arXiv identifier and normalised title (`tools/merge.py`, archive `09_code/`); version duplicates found later were merged by hand (`litsearch/manual_dups.csv`, archive `01_search/`) |
