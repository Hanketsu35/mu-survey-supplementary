# PRISMA 2020 checklist

Item numbers follow PRISMA 2020 (Page et al., BMJ 2021;372:n71). Item wording is shortened here;
the full items are in the PRISMA 2020 statement. "Location" gives the section, paragraph, table or
figure of the paper. Page numbers are left out because the journal and preprint layouts differ.
"N/A" means the item does not apply to this review, and the reason is given.

| # | Item (short) | Location / how reported |
|---|---|---|
| 1 | Title identifies the report as a systematic review | Title ("A Systematic Survey") |
| 2 | Structured abstract (PRISMA 2020 for Abstracts) | Abstract: sources, dates, number of works, appraisal, main results, limitations of the evidence |
| 3 | Rationale | Sec. 1 Introduction; Table 1 (prior surveys and the gap) |
| 4 | Objectives / questions | Sec. 2, "Research questions" (RQ1–RQ6) |
| 5 | Eligibility criteria; grouping for syntheses | Sec. 2, "Eligibility" (inclusion criteria and EC0–EC7); grouping by area, Table 2 (areas) |
| 6 | Information sources and dates | Sec. 2, "Sources and query"; Appendix A (all searched 13 Nov 2026, Google Scholar 14 Nov 2026) |
| 7 | Full search strategies | Appendix A; supplementary `queries.md` |
| 8 | Selection process: reviewers per record, independence, automation tools | Sec. 2, first paragraph and "Screening and coding" (one model reviewer per record, a second model for undecided records, an automation rule for EC1, independent re-screening of samples by a model and by an author); "Author check of the cited works"; "Role of language-model assistance" |
| 9 | Data collection process | Sec. 2, "Quality appraisal" and "Data extraction" (models used, independence, author checks); supplementary `data_extraction_guide.md` |
| 10a | Outcomes sought | Sec. 2, "Data extraction" (seven items); Sec. 9.7, benchmark metrics (TOFU forget quality and model utility, WMDP-Bio accuracy and MMLU) |
| 10b | Other variables | Sec. 2, "Screening and coding" (area, type, keywords, mechanism family); "Data extraction" |
| 11 | Risk of bias assessment of studies | Sec. 2, "Quality appraisal": an eight-item reporting checklist of our own, not an established risk-of-bias tool (stated in the text); supplementary `quality_appraisal_checklist.md` |
| 12 | Effect measures | N/A: no meta-analysis. Benchmark numbers are reported as the studies report them (Sec. 9.7) |
| 13a | Which studies were eligible for each synthesis | Sec. 2, "Works selected for synthesis"; Sec. 9.7 (benchmark eligibility rule and random sample); supplementary `benchmark_selection.csv` |
| 13b | Data preparation for synthesis | Sec. 9.7 (method labels harmonised, studies that copy baselines flagged); `benchmark_results.csv` |
| 13c | Tabulation and display | Tables of Secs. 4–9; Fig. 1 (mechanism map); Fig. 2 (structure of the survey); Fig. 4 (years); Tables in Sec. 9 |
| 13d | Synthesis methods and rationale | Narrative synthesis by area with tabulation; no meta-analysis, because metrics, models and splits differ between studies (Sec. 9.7, "What can and cannot be compared") |
| 13e | Exploring heterogeneity | Narrative, by model class and setting (Sec. 9.7; Sec. 9.11) |
| 13f | Sensitivity analyses | Benchmark tables: the scripts also produce an all-studies run (`tools/benchmark_synth.py`, `ALL=1`, audit archive); appraisal: TOFU/MUSE retraining item re-audited (Sec. 2, "Quality appraisal") |
| 14 | Reporting bias assessment | Not assessed formally; preprint share and author-run comparisons discussed in Sec. 2, "Threats to validity" (Evidence) and Sec. 9.8 |
| 15 | Certainty assessment | Sec. 9.11, "Certainty of the main conclusions" (scheme adapted from GRADE) |
| 16a | Results of search and selection | Fig. 3 (PRISMA flow, with exclusion reasons per source) |
| 16b | Studies that seemed eligible but were excluded | Sec. 2, "Author check of the cited works" (7 works, with reasons); supplementary `audit_trail.zip`, `02_screening/excluded_fulltext.csv` |
| 17 | Study characteristics | Supplementary `included_works.csv` and `data_extraction.csv`; area tables in Secs. 4–8 |
| 18 | Risk of bias in studies | Sec. 9.8, "Reporting quality of the appraised studies"; supplementary `quality_appraisal.csv` |
| 19 | Results of individual studies | Tables of Secs. 4–8 (per work); Tables in Sec. 9.7; supplementary `benchmark_results.csv` |
| 20a | Characteristics and risk of bias of contributing studies, per synthesis | Sec. 9.8 and Sec. 9.11 (appraisal by area) |
| 20b | Results of statistical syntheses | N/A: no meta-analysis. Proportions with 95% Wilson intervals are given for the abstract's figures (Sec. 2) |
| 20c | Results of investigations of heterogeneity | Sec. 9.7 (differences by model, split and metric implementation) |
| 20d | Results of sensitivity analyses | Sec. 2, "Quality appraisal" (retraining re-audit) |
| 21 | Reporting biases | Not assessed formally (see item 14) |
| 22 | Certainty of evidence | Sec. 9.11, certainty table |
| 23a | Interpretation of results | Secs. 4–10; Sec. 13, "Answers to the research questions" |
| 23b | Limitations of the evidence | Secs. 9.8–9.12; Sec. 2, "Threats to validity" (Evidence) |
| 23c | Limitations of the review process | Sec. 2, "Threats to validity" (Selection, Screening and coding, Synthesis); Sec. 2, screening and author-check paragraphs |
| 23d | Implications | Sec. 9.10 (recommendations for reporting); Sec. 12 (open problems) |
| 24a | Registration | Sec. 2, first paragraph: not registered |
| 24b | Access to the protocol | Supplementary `PROTOCOL.md`, and `PROTOCOL_2026-11-13_original.md` (unchanged dated text with SHA-256) |
| 24c | Amendments to the protocol | Appendix B, Table of deviations; edit log at the end of `PROTOCOL.md` |
| 25 | Support | Funding statement (back matter) |
| 26 | Competing interests | Declaration of competing interest (back matter) |
| 27 | Availability of data, code and materials | Data availability (back matter); supplementary material and `audit_trail.zip` |
