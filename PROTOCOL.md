# Machine unlearning survey: search and review protocol (dated 2026-11-13; not externally registered)

Deliverable: a survey paper in LaTeX (`paper/`). Scope agreed with the authors on
2026-11-13: **all of machine unlearning, with LLM unlearning in depth**.
The method follows the minimal-generator survey (CENG643, `results/litsearch/`):
one Boolean query on several databases, scripted merge and deduplication,
title/abstract screening, full-text reading for the core corpus, PRISMA flow.

## Research questions

- RQ1. How are the unlearning problem and its guarantees defined (exact,
  approximate, certified, verifiable), and how do the definitions relate?
- RQ2. Which method families exist for each model class and setting
  (discriminative models, federated, graph, recommender, generative and
  diffusion models, LLMs and multimodal models)?
- RQ3. How is unlearning evaluated (benchmarks, metrics, membership inference,
  efficiency), and how robust are the results (relearning, quantization,
  jailbreaks, extraction attacks)?
- RQ4. For LLMs: which objectives, parameter scopes (localization) and
  benchmarks are used, and where do evaluations disagree?
- RQ5. Which threats arise from unlearning itself (privacy leakage,
  malicious requests), and which legal drivers (GDPR art. 17, copyright)
  shape the problem?
- RQ6. Open problems.

## Sources and query

Time window: 2014-01-01 to the search date (Cao & Yang 2015 is the usual
starting point; one year earlier as margin). Language: English.

| source | how | field |
|---|---|---|
| OpenAlex | API, `tools/retrieve.py` | title and abstract |
| arXiv | API, `tools/retrieve.py` | title and abstract |
| Semantic Scholar | bulk search API, `tools/retrieve.py` (if not rate-limited) | title and abstract |
| Web of Science Core Collection | browser, institutional access | `TS=` |
| Scopus | browser, institutional access | `TITLE-ABS-KEY` |
| IEEE Xplore | browser | All Metadata |
| ACM Guide to Computing Literature | browser | Title, Abstract, Keywords |
| Google Scholar | supplement only (citation chasing of the core corpus) | |

Boolean query (adapted to each source's syntax; recorded verbatim in
`litsearch/queries.md`):

```
"machine unlearning" OR "certified removal" OR "concept erasure"
OR "federated unlearning" OR "graph unlearning"
OR (unlearning AND (neural OR "deep learning" OR "machine learning"
    OR "language model*" OR LLM* OR diffusion OR classifier OR federated
    OR graph OR "trained model" OR "forget set" OR "retain set" OR transformer
    OR recommend* OR "data removal" OR privacy))
OR ("selective forgetting" AND (neural OR network OR "deep learning"))
OR (("erasing concepts" OR "concept removal" OR "erase concepts")
    AND (diffusion OR generative OR "text-to-image"))
OR ("right to be forgotten" AND ("machine learning" OR "neural network" OR "deep learning"))
```

## Inclusion criteria (IC)

- IC1. The work studies removing the influence of specified training data,
  classes, concepts, knowledge or behaviours from a trained ML model, or
  evaluating, attacking, verifying or regulating such removal. Concept
  erasure in generative models and knowledge unlearning in LLMs count.
- IC2. A research contribution: method, benchmark, evaluation/analysis,
  attack, theory, system, survey or position paper.
- IC3. Peer reviewed, **or** an arXiv preprint. Preprints are kept because the
  field publishes there first; they are flagged (`venue_type=preprint`) and
  the paper reports both counts.

## Exclusion criteria (EC)

- EC1. "Unlearning" in another sense: organisational, psychological,
  educational or clinical unlearning; motor unlearning in neuroscience.
- EC2. Catastrophic forgetting or continual learning, unless the forgetting
  is targeted and requested (selective forgetting counts).
- EC3. Deletion from databases or storage with no learned model.
- EC4. Model editing that inserts or changes knowledge without a removal
  objective (kept as related work, not counted).
- EC5. Not a research work (editorial, book front matter, thesis duplicate
  of an included paper), or no English full text.
- EC6. Duplicate or earlier version of an included work (versions are merged;
  the peer-reviewed version is the record of reference).

## Screening and coding

1. Scripted merge and deduplication (`tools/merge.py`): DOI, arXiv id, then
   normalised title.
2. Title/abstract screening by batched reviewer agents against IC/EC; each
   decision is INCLUDE, EXCLUDE (with EC code) or UNSURE. UNSURE goes to a
   second reviewer. A random 5% of decisions is re-screened to report
   agreement.
3. Coding of every included record (`litsearch/screening/*.csv`):
   - `area`: one primary code from the taxonomy below;
   - `type`: method / benchmark / evaluation / attack / theory / system /
     survey / position / application;
   - `tags`: free keywords (e.g. NPO, SISA, influence, LoRA, MIA).
4. Core corpus for full-text reading: per area, the most cited works, every
   benchmark, every survey, and the 2025–2026 works with the most citations
   per year; plus works the authors name. Synthesis notes go to `notes/`.

## Taxonomy (coding scheme, may be refined after the pilot batch)

| code | area |
|---|---|
| F | Foundations: definitions, exact vs approximate, certified / DP-based, theory, verification and auditing, legal drivers |
| C | Discriminative models: retraining-based (SISA), influence / Newton, gradient and fine-tuning based, teacher-student, saliency/pruning, class and instance unlearning, linear/convex/trees/k-means |
| FL | Federated unlearning |
| G | Graph unlearning |
| R | Recommender-system unlearning |
| D | Generative models: diffusion and text-to-image concept erasure, GANs, VAEs |
| L | LLM unlearning: methods (GA, GradDiff, NPO family, RMU, preference/IDK, task vectors, in-context, editing-based, localized) |
| LB | LLM unlearning benchmarks and evaluation metrics (TOFU, WMDP, MUSE, RWKU, ...) |
| LR | LLM unlearning robustness and attacks (relearning, quantization, jailbreaks, extraction, "obfuscation not removal") |
| MM | Multimodal / vision-language model unlearning |
| A | Attacks on and privacy risks of unlearning in general (MIA on unlearned models, malicious unlearning requests, backdoors via unlearning) |
| S | Surveys, position papers, SoK |
| X | Applications (fairness, bias, copyright, safety, backdoor removal, medical) not covered above |

## Records

- `litsearch/raw/`: raw exports, one file per source and date.
- `litsearch/merged.csv`: merged and deduplicated records.
- `litsearch/screening/`: batch inputs and decisions.
- `litsearch/PRISMA.md`: counts at every stage.
- `notes/`: per-area synthesis written from the core corpus.

---
Path note (added 2026-12-04, not part of the dated protocol): the paths named above refer to the working
repository. In `audit_trail.zip`, scripts under `tools/` are in `09_code/`, search exports and merged records
under `litsearch/` are in `01_search/`, screening files in `02_screening/`, and coding, appraisal and extraction
notes in `06_coding/`, `07_appraisal/` and `08_extraction/`.

---
Edit log (not part of the dated protocol). The protocol was written on 2026-11-13 (file time 01:56 UTC+3), before
screening; that text is released unchanged as `PROTOCOL_2026-11-13_original.md` (SHA-256 193d01fa9be05a72529a251c3f277fe41cbe62ad6d9993bfffbaa778ff1eb2fa).
It differs from this file in two places only:
1. Header, 2026-12-03: "(registered 2026-11-13)" was replaced by "(dated 2026-11-13; not externally registered)".
   The protocol was an internal dated document and was never deposited in an external registry, so "registered"
   was inaccurate.
2. Path note above, 2026-12-04.
All other differences between this protocol and the review as conducted are listed in the deviations table of the
paper (Appendix, "Deviations from the Protocol"); the protocol text itself was not changed for them.
