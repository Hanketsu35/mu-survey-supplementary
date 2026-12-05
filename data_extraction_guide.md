# Data extraction guide (machine unlearning survey)

You extract structured data items from empirical machine-unlearning studies. You record what each study
**does in its own experiments**, not what it says about related work.

## Input

Your batch file lists study IDs, one per line. For each ID:

1. Read `notes/data_extraction/ev/<ID>.txt`. It holds the header (ID, TITLE, TYPE, TEXT), the abstract, and
   evidence sentences picked by keyword from the full text, in text order. Tags in brackets show why a
   sentence was picked. PDF tables come out as runs of numbers; read them with care.
2. If an item stays unclear, search the full text `notes/quality_appraisal/txt/<ID>.txt` with Grep, e.g.
   for a model name, "retrain", "membership", "certif", "Llama", "CIFAR", or "Table". Do this whenever the
   evidence file does not settle an item. Do not read whole full texts unless needed.
3. If TEXT is `abstract`, code only what the abstract states; use `unclear` (or an empty list) for the rest.

## Items (one JSON object per study)

```
{"id": "...",
 "models": ["Llama-2-7B", "ResNet-18"],        # model names used in the experiments (max 6, short names)
 "largest_model": "Llama-2-7B",                # the largest model in the experiments, or "" if none
 "largest_params_M": 7000,                     # its size in millions of parameters, or null
 "params_source": "stated|known|unknown",      # stated in the paper / well-known size of a named model / unknown
 "datasets": ["TOFU", "MMLU"],                 # datasets and benchmarks used in the experiments (max 8)
 "forget_target": ["sample"],                  # see list below; one or more
 "guarantee": "exact|certified|empirical|NA",
 "attacks": ["mia"],                           # see list below; [] if none
 "retain_data": "full|subset|none|unclear|NA",
 "sequential": "Y|N|unclear",
 "note": "short evidence for the less obvious items, e.g. 'Sec 5.3: relearning on 100 forget samples'"}
```

### forget_target (what is removed)
- `sample`: individual training examples or a random subset of records.
- `class`: all examples of one or more classes.
- `concept`: a concept, style, object, identity or NSFW content in a generative model.
- `knowledge`: facts, entities, a fictitious-author profile or a topic in a language model (TOFU, RWKU, entities).
- `hazardous`: hazardous capability (WMDP-style biosecurity/cyber knowledge, harmful behaviour).
- `copyright`: copyrighted text or works to be taken down (Harry Potter, books, news as in MUSE).
- `client`: a federated client's contribution.
- `user`: a user's data or interactions (recommendation, personalisation).
- `graph`: nodes, edges or subgraphs.
- `feature`: a feature, attribute or column.
- `poison`: backdoors, poisoned or mislabelled data (corrective unlearning).
- `task`: a whole task or skill.
- `other`: anything else (say what in `note`).

### guarantee
- `exact`: the method produces a model with the same distribution as retraining without the forget data,
  by construction (sharding/SISA, retraining a sub-model, exact closed-form updates, exact for decision trees).
- `certified`: the paper proves an approximate guarantee: (ε,δ)-unlearning / indistinguishability, or a
  bound on the distance to the retrained model, stated as a theorem for the method it evaluates.
- `empirical`: no formal guarantee; the method is evaluated only empirically. Most fine-tuning methods.
- `NA`: the study does not propose a method (benchmarks, evaluations, attacks).

### attacks (probes applied to unlearned models in the paper's experiments)
- `mia`: membership inference (loss/entropy MIA, LiRA, U-LiRA, Min-K%, MIA AUC as in MUSE PrivLeak).
- `relearning`: relearning or fine-tuning attack (fine-tune on a few forget or related samples and check recovery).
- `quantisation`: quantising or compressing the unlearned model.
- `prompt`: paraphrased, multi-hop, jailbreak, adversarial or translated prompts; adversarial prompt search
  on diffusion models (Ring-A-Bell, UnlearnDiff, P4D).
- `embedding`: learned or adversarial embeddings / soft prompts / textual inversion recovering an erased concept.
- `probing`: linear probes, logit lens or other representation probing.
- `extraction`: data extraction, model inversion or reconstruction of the forget data.
- `poison`: backdoor or poisoning test (e.g. unlearning removes a backdoor; or attacks that exploit unlearning requests).

A plain forget accuracy, forget loss, ROUGE or a fixed prompt set without adversarial intent is not an attack.
For attack papers, record the attacks the paper runs.

### retain_data
Whether the method uses retain data during unlearning: `full` (whole retain set), `subset` (a sample or a
proxy set of retain data), `none` (no retain data: data-free or forget-only), `unclear`, `NA` (no method).

### sequential
`Y` if the experiments include several unlearning requests in sequence (continual / sequential unlearning),
`N` otherwise.

## Output

Write one JSON object per line to `notes/data_extraction/out/<batch>.jsonl` (e.g. `b03.jsonl`), in batch
order, one line for every ID in the batch. Write the file incrementally (append after every 5 studies) so
work is not lost. Use plain ASCII in `note` where possible. Do not edit any other file.

When done, reply with only: the batch name, the number of lines written, and any IDs whose TYPE looked wrong.
