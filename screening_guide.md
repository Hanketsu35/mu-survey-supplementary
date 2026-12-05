# Title/abstract screening guide (machine unlearning survey)

You screen records against the criteria below and code the included ones.
Decide from the title and abstract only. Be consistent; when the abstract is
missing and the title is ambiguous, use UNSURE.

## Decision

- **INCLUDE** if the work studies removing the influence of specified training
  data, classes, concepts, knowledge or behaviours from a trained ML model, or
  evaluates, attacks, verifies or regulates such removal (IC1), and it is a
  research contribution (method, benchmark, evaluation, attack, theory,
  system, survey, position) (IC2). Concept erasure / concept removal in
  diffusion or text-to-image models counts. "Knowledge unlearning", "LLM
  unlearning", "forgetting" requested for privacy/safety/copyright counts.
  Works whose main topic is something else but that propose or evaluate an
  unlearning method as a substantial part also count (e.g. backdoor removal
  by unlearning, model-modification methods evaluated on unlearning tasks).
  "Selective amnesia", "knowledge/capability removal", "erasure" count even
  without the word unlearning.
- **EXCLUDE** with one code:
  - EC1: "unlearning" in another sense (organisational, psychological,
    educational, clinical, motor/neuroscience, Hopfield-network "unlearning"
    of spurious memories in physics is EC1 unless framed as data removal).
  - EC2: catastrophic forgetting / continual learning, with no targeted,
    requested forgetting.
  - EC3: deletion from databases/storage with no learned model; legal or
    policy texts on the right to be forgotten that do not discuss ML models.
  - EC4: model editing that inserts/changes knowledge with no removal goal;
    safety alignment / refusal training with no unlearning framing.
  - EC5: not a research work (editorial, proceedings front matter, erratum,
    call for papers, news item, podcast), or not in English (EC5 takes
    precedence for non-English records).
  - EC6: closely related but not unlearning: "unlearnable examples" /
    availability poisoning (protecting data before training); adversarial
    or "feature unlearning" used during training only for invariance or
    debiasing, with no removal from an already trained model; data
    valuation or memorization studies that do not remove anything. These are
    kept as related work, so use EC6 rather than EC0.
  - EC0: ML-unrelated hit for any other reason, or an ML paper where
    unlearning is only mentioned (e.g. as a baseline, a word in passing, or
    one line in a broader survey).
- **UNSURE**: cannot decide; say why in `note`.

## Coding of INCLUDE records

`area` (one primary code):

| code | area |
|---|---|
| F | Foundations: definitions, exact vs approximate, certified / DP-based, theory, verification, auditing, legal drivers |
| C | Discriminative models (classification etc.): SISA/retraining, influence/Newton, gradient/fine-tuning, teacher-student, saliency/pruning, class/instance unlearning, linear/convex/tree/k-means/SVM unlearning |
| FL | Federated unlearning |
| G | Graph unlearning (GNNs, knowledge graphs embeddings) |
| R | Recommender-system unlearning |
| D | Generative models: diffusion / text-to-image concept erasure, GANs, VAEs |
| L | LLM unlearning methods (GA, GradDiff, NPO family, RMU, preference/IDK, task vectors, in-context, editing-based, localized/parameter-selective, LoRA) |
| LB | LLM unlearning benchmarks and evaluation metrics (TOFU, WMDP, MUSE, RWKU, ...) |
| LR | LLM unlearning robustness and attacks (relearning, quantization, jailbreaks, extraction, "obfuscation not removal") |
| MM | Multimodal / vision-language model unlearning (CLIP, VLM, MLLM) |
| A | Attacks on / privacy risks of unlearning in general (MIA on unlearned models, malicious unlearning requests, unlearning-based backdoors) |
| S | Surveys, SoK, position papers, tutorials |
| X | Applications not covered above (fairness, bias, backdoor removal, medical, speech, RL, other domains) |

When two codes fit, pick the one a reader of a survey would look under
first (e.g. an LLM benchmark → LB, not L; federated LLM unlearning → FL).

`type`: method | benchmark | evaluation | attack | theory | system | survey | position | application

`tags`: 1–5 short keywords separated by `;` (e.g. `NPO;TOFU;LoRA`,
`SISA;sharding`, `influence;Newton`, `ESD;Stable Diffusion`, `MIA`).

## Output format

Write a CSV with header exactly:

```
id,decision,ec,area,type,tags,note
```

One row per input record, in input order, every input id exactly once.
`ec` only for EXCLUDE; `area,type,tags` only for INCLUDE; `note` short (≤15
words), optional except for UNSURE and EC0. Quote fields containing commas.
