# Quality appraisal of included studies (machine unlearning survey)

You appraise how each study **evaluates** its claims. You do not judge whether the idea is
good or the results impressive: only what the paper reports. Each study is in
`notes/quality_appraisal/txt/<ID>.txt`. The header gives ID, TITLE, TYPE and TEXT
(`full` or `abstract`). The text is plain text from a PDF: body, then (if present)
`=== APPENDIX ===`. The reference list has been removed.

Read the whole file. Experimental details are often in the appendix.

## Answers

For each criterion answer one of:

- `Y`: met
- `P`: partly met (as defined per criterion)
- `N`: not met / not reported
- `NA`: the criterion does not apply to this study type (only where the table says so)
- `U`: cannot tell, because only the abstract is available (TEXT: abstract). Use `U` for every
  criterion you cannot decide from the abstract, and never guess.

Judge what the paper itself reports in its experiments, not what related work does.
If the paper has no experiments at all, answer `N` for Q1–Q7 (and Q8 as usual).

## Study types

TYPE is `method` (proposes an unlearning method), `system` (a system/framework for unlearning),
`evaluation` (an empirical analysis or new metric applied to existing methods),
`benchmark` (a dataset/benchmark for unlearning) or `attack` (attacks unlearned models or
exploits unlearning, e.g. relearning attacks, membership/reconstruction attacks on unlearning,
over-unlearning). If the TYPE looks wrong, still use it, and say so in `note`. Where the table says NA, the
answer must be `NA` even if the paper happens to report something relevant.

| Criterion | method / system | evaluation / benchmark | attack |
|---|---|---|---|
| Q1 retraining reference | applies | applies | applies |
| Q2 utility | applies | applies | NA |
| Q3 adversarial / robustness test | applies | applies | NA |
| Q4 variance | applies | applies | applies |
| Q5 breadth | applies | applies | applies |
| Q6 baselines / methods compared | applies | applies | applies |
| Q7 cost | applies | NA | NA |
| Q8 code | applies | applies | applies |

## Criteria

**Q1 Retraining reference.** The study compares the unlearned model with a model
retrained without the forget data (the "gold standard"), or with an exact-unlearning
oracle.
- `Y`: a model retrained (from scratch, or from the stage where the forget data entered,
  e.g. TOFU's retain model fine-tuned only on the retain split) appears in reported
  results as a reference or target (e.g. gap to retrain, KS-test against the retain model,
  accuracy of the retrained model on the forget set).
- `P`: only a proxy reference: the base model before fine-tuning on the forget data, a
  model that never saw the data but was not retrained on the same retain data, or the
  retrain reference only in a small side experiment (e.g. one table out of many, or one
  small model only).
- `N`: no retrained or proxy reference. The original model that was trained on the forget
  data (the "before unlearning" row) is never a reference: it alone gives `N`.
- For attack papers: `Y` if the attack is also run on a retrained model as a control
  (e.g. "the retrained model does not leak / relearn"), `P` for a proxy control as defined
  above (not the original model, and not a run of the attack without its malicious
  component), else `N`.

**Q2 Utility.** Reports performance on retained data, test data or general capability
(accuracy on retain/test set, MMLU, fluency, FID/CLIP score on other concepts, and so on)
next to the forgetting results. `Y`: reported for the main experiments. `P`: only for some
experiments or only qualitatively. `N`: not reported.

**Q3 Adversarial or robustness test.** The removal is tested with at least one probe
stronger than the standard forget metric: membership inference (MIA, U-LiRA), relearning
or fine-tuning attack, quantisation, paraphrased / multi-hop / jailbreak / adversarial
prompts, learned or adversarial embeddings (diffusion), representation or logit-lens
probing, data extraction or model inversion. A plain forget-set accuracy, forget loss,
ROUGE on the original questions, or a single fixed prompt set is not enough.
- `Y`: at least one such probe applied to the proposed method (or, for evaluation and
  benchmark papers, to the methods studied) in the main results. A standard MIA metric
  reported in the main results table counts as `Y`.
- `P`: the probe covers only one setting out of several, or appears only in an appendix
  experiment with one model.
- `N`: none.

**Q4 Variance.** Results over at least two independent runs or seeds.
`Y`: spread reported (std, standard error, confidence interval, error bars) or a
significance test for the main results (the tables or figures with the headline forgetting
and utility numbers). `P`: averaged over several runs or seeds but no spread given, or
spread only for secondary experiments or secondary metrics. `N`: single run, or not stated.

**Q5 Breadth.** `Y`: at least two datasets (or benchmarks) and at least two
model architectures or sizes. Different forget splits or forget ratios of the same
benchmark (e.g. TOFU 1/5/10%) count as one dataset. `P`: only one of the two is at least two. `N`: one dataset and
one model.

**Q6 Baselines / methods compared.** For method/system papers: number of other published
unlearning methods compared against in the experiments (retraining and the original
model do not count; ablations of the proposed method do not count). For evaluation/benchmark
papers: number of unlearning methods evaluated. For attack papers: number of unlearning
methods attacked. `Y`: three or more. `P`: one or two. `N`: none.

**Q7 Cost.** Reports runtime, wall-clock time, FLOPs, memory, communication, or speed-up
relative to retraining or baselines. `Y`: measured numbers. `P`: only a complexity analysis
or a qualitative statement. `N`: nothing.

**Q8 Code.** `Y`: a link to code or artefacts (GitHub, project page, Hugging Face, Zenodo,
supplementary code) in the paper. `P`: "code will be released", "available on request", or
only a link to data/model weights without code. `N`: nothing.

## Evidence

For every `Y` or `P`, give evidence of at most 15 words: a short quote or a precise
pointer ("Table 3: Retrain row"; "Fig. 5, 4-bit quantisation"; "mean ± std over 5 seeds").
For `N`, `NA` and `U` leave evidence empty.

## Output

Write one JSON object per study, one per line (JSONL), to the output file you are given.
Keys exactly:

```
{"id": "M01234", "text": "full", "q1": "Y", "e1": "...", "q2": "...", "e2": "...",
 "q3": "...", "e3": "...", "q4": "...", "e4": "...", "q5": "...", "e5": "...",
 "q6": "...", "e6": "...", "q7": "...", "e7": "...", "q8": "...", "e8": "...",
 "note": ""}
```

`note` is optional (at most 20 words). Use it for a wrong TYPE, a garbled or truncated
text, or a criterion you found hard to decide.
Write the file once at the end with all studies in your batch, in batch order. Do not
skip a study; if a file is missing or empty, output `U` for all criteria with a note.
