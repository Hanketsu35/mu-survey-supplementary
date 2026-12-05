# Queries as run (one Boolean query, adapted to each source)

Window: publication year 2014 to the search date. Record here any change a
source forced (term limits, wildcard limits), with the reason.

## OpenAlex (filter `title_and_abstract.search`, from 2014-01-01) — tools/retrieve.py

See `OA_QUERY` in `tools/retrieve.py`.

## arXiv API (ti/abs) — tools/retrieve.py

`ARXIV_TERMS` in `tools/retrieve.py`, joined by OR.

## Semantic Scholar bulk search — tools/retrieve.py

`S2_QUERY` in `tools/retrieve.py`, year 2014-.

## Web of Science Core Collection (Advanced search)

```
TS=("machine unlearning" OR "certified removal" OR "concept erasure" OR "federated unlearning" OR "graph unlearning" OR (unlearning AND (neural OR "deep learning" OR "machine learning" OR "language model*" OR LLM* OR diffusion OR classifier* OR federated OR graph* OR "trained model*" OR "forget set" OR "retain set" OR transformer* OR recommend* OR "data removal" OR privacy)) OR ("selective forgetting" AND (neural OR network* OR "deep learning")) OR (("erasing concept*" OR "concept removal" OR "erase concept*") AND (diffusion OR generative OR "text-to-image")) OR ("right to be forgotten" AND ("machine learning" OR "neural network*" OR "deep learning"))) AND PY=(2014-2026)
```

## Scopus (Advanced search)

```
TITLE-ABS-KEY("machine unlearning" OR "certified removal" OR "concept erasure" OR "federated unlearning" OR "graph unlearning" OR (unlearning AND (neural OR "deep learning" OR "machine learning" OR "language model*" OR llm* OR diffusion OR classifier* OR federated OR graph* OR "trained model*" OR "forget set" OR "retain set" OR transformer* OR recommend* OR "data removal" OR privacy)) OR ("selective forgetting" AND (neural OR network* OR "deep learning")) OR (("erasing concept*" OR "concept removal" OR "erase concept*") AND (diffusion OR generative OR "text-to-image")) OR ("right to be forgotten" AND ("machine learning" OR "neural network*" OR "deep learning"))) AND PUBYEAR > 2013
```

## IEEE Xplore (Command search, All Metadata)

Same logic. The full single query was refused by IEEE ("Limit the total number of
wildcards to 10"; the full query has 11 wildcard terms). Smallest change: split
into two OR-parts (the union equals the full query), run each, export each.
Year range applied with the result-page year filter 2014-2026 (URL parameter
`ranges=2014_2026_Year`). Date run: 2026-11-13.

Part A (826 hits, 2014-2026):
```
("All Metadata":"machine unlearning" OR "All Metadata":"certified removal" OR "All Metadata":"concept erasure" OR "All Metadata":"federated unlearning" OR "All Metadata":"graph unlearning" OR ("All Metadata":unlearning AND ("All Metadata":neural OR "All Metadata":"deep learning" OR "All Metadata":"machine learning" OR "All Metadata":"language model*" OR "All Metadata":LLM* OR "All Metadata":diffusion OR "All Metadata":classifier* OR "All Metadata":federated OR "All Metadata":graph* OR "All Metadata":"trained model*" OR "All Metadata":"forget set" OR "All Metadata":"retain set" OR "All Metadata":transformer* OR "All Metadata":recommend* OR "All Metadata":"data removal" OR "All Metadata":privacy)) OR ("All Metadata":"selective forgetting" AND ("All Metadata":neural OR "All Metadata":network* OR "All Metadata":"deep learning")) OR (("All Metadata":"erasing concept*" OR "All Metadata":"concept removal" OR "All Metadata":"erase concept*") AND ("All Metadata":diffusion OR "All Metadata":generative OR "All Metadata":"text-to-image")))
```

Part B (112 hits, 2014-2026):
```
("All Metadata":"right to be forgotten" AND ("All Metadata":"machine learning" OR "All Metadata":"neural network*" OR "All Metadata":"deep learning"))
```

The two parts overlap (papers matching both); deduplicate when merging.

## ACM Guide to Computing Literature (Advanced search, Title + Abstract + Keywords)

Run 2026-11-13 in the ACM Guide to Computing Literature, "Anywhere" box, as one
string (ACM has no single Title+Abstract+Keywords field, so the same Boolean Q
is repeated per field; Q below). Run via the doSearch URL (field1=AllField).

```
Title:(Q) OR Abstract:(Q) OR Keyword:(Q)
Q = "machine unlearning" OR "certified removal" OR "concept erasure" OR "federated unlearning" OR "graph unlearning" OR (unlearning AND (neural OR "deep learning" OR "machine learning" OR "language model*" OR LLM* OR diffusion OR classifier* OR federated OR graph* OR "trained model*" OR "forget set" OR "retain set" OR transformer* OR recommend* OR "data removal" OR privacy)) OR ("selective forgetting" AND (neural OR network* OR "deep learning")) OR (("erasing concept*" OR "concept removal" OR "erase concept*") AND (diffusion OR generative OR "text-to-image")) OR ("right to be forgotten" AND ("machine learning" OR "neural network*" OR "deep learning"))
```

Result: 828 hits without a date filter, 793 with the page year filter 2014-2026
(`AfterYear=2014&BeforeYear=2026`; the filter is on e-publication date). The
export was taken WITHOUT the year filter (828 hits, 824 distinct records, 789
with year >= 2014), so filter by year when merging.
