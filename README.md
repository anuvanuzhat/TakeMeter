# TakeMeter — Evaluation Report

## Overview
TakeMeter is a fine-tuned text classifier that evaluates discourse quality in the
Messi vs Ronaldo GOAT debate community on r/football and YouTube. Posts are classified
into three categories: analysis, hot_take, and reaction.

---

## Dataset

- **Source:** r/football (Reddit) and YouTube comments on Messi/Ronaldo highlight videos
- **Total examples:** 200
- **Label distribution:**
  - hot_take: 90 (45%)
  - reaction: 74 (37%)
  - analysis: 36 (18%)
- **Split:** 140 train / 30 validation / 30 test (stratified)

**Labeling process:** Each example was labeled manually using definitions from planning.md.
Some examples were pre-labeled using Claude and reviewed before being accepted. All
pre-labeled examples were verified and overridden where necessary. A `pre_labeled`
column in the CSV tracks which examples received AI assistance.

**Three genuinely difficult examples:**

1. *"Messi is possibly the greatest to have ever played the game... Better than Pelé,
   better than Maradona, period."* — Long, historically aware, references specific
   tournaments. Labeled `hot_take` because the reasoning serves the conclusion rather
   than producing it.

2. *"Messi has more Ballon d'Ors. GOAT conversation over."* — Cites a real stat but
   drops it as a trump card with no reasoning. Labeled `hot_take` not `analysis`.

3. *"Messi also seems like more of a natural talent... Ronaldo has a lot of natural
   talent too but also is an absolute perfectionist."* — Calm, balanced tone reads like
   analysis but every claim is impression-based with no verifiable evidence. Labeled
   `hot_take`.

---

## Model

- **Base model:** distilbert-base-uncased
- **Fine-tuning approach:** Sequence classification head added, trained on 140 examples
- **Hyperparameters:** 5 epochs, learning rate 2e-5, batch size 16, weight decay 0.01,
  warmup steps 50
- **Key hyperparameter decision:** Increased epochs from the default 3 to 5 after the
  first training run showed validation accuracy still improving at epoch 3. This did not
  meaningfully improve results, suggesting the bottleneck was data quantity and label
  imbalance rather than training duration.

---

## Results

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | 70.0% |
| Fine-tuned DistilBERT | 56.7% |
| Difference | -13.3% (regression) |

### Per-Class Metrics — Baseline

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.56 | 0.83 | 0.67 | 6 |
| hot_take | 0.64 | 0.69 | 0.67 | 13 |
| reaction | 1.00 | 0.64 | 0.78 | 11 |
| **accuracy** | | | **0.70** | 30 |

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.00 | 0.00 | 0.00 | 6 |
| hot_take | 0.50 | 1.00 | 0.67 | 13 |
| reaction | 1.00 | 0.36 | 0.53 | 11 |
| **accuracy** | | | **0.57** | 30 |

### Confusion Matrix — Fine-Tuned Model

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 0 | 6 | 0 |
| **True: hot_take** | 0 | 13 | 0 |
| **True: reaction** | 0 | 7 | 4 |

---

## Error Analysis

### Dominant Pattern: Majority Class Collapse

Every single wrong prediction in the test set was predicted as `hot_take`. The model
predicted `hot_take` for all 30 test examples, achieving 100% recall on that class while
completely failing on `analysis` (F1: 0.00) and partially failing on `reaction`
(F1: 0.53). This is majority class collapse — with 90 `hot_take` examples out of 200
total (45%), the model learned that `hot_take` is always the safe prediction.

### Three Specific Wrong Predictions

**Wrong prediction #1:**
> "Bruh I think the stats for Messi are wrong, Im getting: 29 games, 10 goals,
> 18 assists"
- True label: `analysis` | Predicted: `hot_take` | Confidence: 0.42
- **Why it failed:** This post corrects a stat in a thread — it's fact-checking with
  specific numbers, which is exactly what analysis looks like. But the model never
  learned to recognize analysis because it collapsed to always predicting hot_take.
  The short length and confrontational phrasing ("Bruh") may have pushed it toward
  hot_take even if the model had learned any boundary at all.

**Wrong prediction #2:**
> "Massively better at being above their xG. Cristiano is at -0.8 np:G-xG (fbref)
> or +4.54 (understat). Messi is at +35.6/+33.11 (fbref/understat)."
- True label: `analysis` | Predicted: `hot_take` | Confidence: 0.42
- **Why it failed:** This is one of the clearest analysis examples in the dataset —
  specific metrics, named sources, direct numerical comparison. The model predicted
  hot_take anyway. This confirms the failure is not about ambiguous content but about
  the model never learning the analysis boundary at all due to class imbalance.

**Wrong prediction #3:**
> "So much weight off his shoulders by winning the Worldcup. Now he is playing freely"
- True label: `reaction` | Predicted: `hot_take` | Confidence: 0.41
- **Why it failed:** This is a pure emotional reaction to a specific event (the World
  Cup win). The model missed it because it predicted hot_take for everything. The low
  confidence of 0.41 — barely above random (0.33) — shows the model has learned
  almost nothing meaningful about any boundary.

---

## Sample Classifications

The following examples were run through the fine-tuned model with confidence scores.
Note: because the model collapsed to always predicting hot_take, all samples below
are predicted as hot_take regardless of content.

| Post | True Label | Predicted | Confidence |
|---|---|---|---|
| "Ronaldo would never survive a season at Barca. He needs a team built around him." | hot_take | hot_take | 0.51 |
| "Messi scored 46 goals and got 12 assists in 28 starts in 12/13. Goal contributions per 90: Messi 1.76, Ronaldo 1.35." | analysis | hot_take | 0.43 |
| "That free kick just now 🐐🐐🐐 nobody is touching him" | reaction | hot_take | 0.44 |

The one correct prediction worth noting: *"Ronaldo would never survive a season at
Barca"* is correctly labeled `hot_take`. This prediction is reasonable — the post
makes a bold claim with no evidence, which is the definition of hot_take. However,
since the model predicted hot_take for everything, this correct prediction does not
demonstrate that the model learned anything meaningful.

---

## Reflection: What the Model Captured vs. What I Intended

I intended the model to learn three distinct argument structures: evidence-based
reasoning (analysis), assertion without evidence (hot_take), and emotional response
to events (reaction). What the model actually learned was much simpler: predict
hot_take always.

The model did not capture the hot_take/analysis boundary at all. This boundary —
the most important distinction in my taxonomy — requires understanding whether
evidence is being used to reason or merely asserted. That is a semantic distinction
that DistilBERT could not learn from only 36 analysis examples against 90 hot_take
examples.

The model also failed to distinguish reaction from hot_take in 7 of 11 reaction
cases. Reaction posts in this community are often short, opinionated, and written
in the same register as hot_takes — the difference is whether they're anchored to
a specific event, which is a contextual signal rather than a linguistic one.

What would fix this: at minimum, doubling the analysis examples to ~70 and capping
hot_take at ~70 as well would give the model a more balanced signal. A stronger
fix would be adding an event-anchor feature for reaction detection, or using a
larger model with more world knowledge about football context.

---

## Spec Reflection

**Where the spec helped:** The requirement to define edge cases and decision rules
before annotating was essential. Writing the hot_take/analysis decision rule
("evidence must be used to reason, not just stated") forced me to make a distinction
that was easy to apply consistently during labeling. Without it, I would have
labeled similar posts differently across 200 examples.

**Where my implementation diverged:** The spec suggested aiming for at least 20%
per label. My analysis class ended up at 18% (36/200) despite targeted collection
efforts. Analysis posts are genuinely rare in this community — most discourse is
assertion or reaction — and fabricating examples to hit the target would have
compromised the dataset's validity. I documented this honestly instead.

---

## AI Usage

**Instance 1 — Annotation assistance:** I used Claude to pre-label batches of
20-30 examples at a time by providing the label definitions and decision rules in
the prompt. Claude would suggest a label and one-sentence rationale for each post.
I reviewed every suggestion and overrode approximately 15-20% of them, particularly
on hot_take/analysis borderline cases where Claude tended to over-predict analysis
for long posts. All pre-labeled examples are tracked in the `pre_labeled` column
of the CSV.

**Instance 2 — Failure pattern analysis:** After generating my wrong predictions
list, I pasted all 13 into Claude and asked it to identify systematic patterns.
Claude identified the majority class collapse pattern immediately and noted that
every wrong prediction was labeled hot_take. I verified this myself by checking
each prediction and confirmed it was accurate. Claude also suggested the class
imbalance as the primary cause, which I verified against my label distribution
numbers (45% hot_take in training data).

---

## Community

The Messi vs Ronaldo GOAT debate is one of the most polarized discussions in sports.
For nearly two decades, fans have argued over which player is the greatest of all time,
generating enormous volumes of online discourse across Reddit, YouTube, and Twitter.
I chose r/football as my primary source because it is a discussion-first community
where post quality varies enormously — some comments are stat-heavy and reasoned,
others are pure assertion, and others are raw emotional reactions to specific moments.

This distinction matters to people who actually participate in the community. Regular
r/football users frequently complain about the low quality of Messi/Ronaldo discourse
— "nobody here actually watches football, it's all just glazing." A classifier that
can distinguish analysis from hot_take from reaction maps directly onto a real
frustration in this community.

---

## Label Taxonomy

Posts were assigned to exactly one of three labels:

**analysis** — The post makes a structured argument using specific, verifiable evidence:
stats, match data, historical comparisons, or tactical observations. The reasoning would
hold up even if you stripped out the opinion framing. Evidence must be used to reason,
not just stated.
> Example: "Messi scored 46 goals and got 12 assists in 28 starts in 12/13. Goal
> contributions per 90: Messi 1.76, Ronaldo 1.35."

**hot_take** — A bold, confident claim stated without meaningful supporting evidence.
The opinion may be defensible, but the post asserts rather than argues. Evidence, if
present, is vague or cherry-picked for effect.
> Example: "Ronaldo would never survive a season at Barca. He needs a team built
> around him."

**reaction** — An immediate emotional response to a specific event, clip, or other
post. Little to no argument — the post is expressing a feeling, not making a case.
> Example: "That free kick just now 🐐🐐🐐 nobody is touching him"

**Key decision rule for the hardest boundary (hot_take vs analysis):** If a post cites
evidence but does zero reasoning with it — dropping a stat as a trump card rather than
using it to build an argument — it is hot_take, not analysis. Evidence must be used to
support a claim through at least one logical step.

---

## Data Collection

**Sources:**
- r/football (Reddit) — primary source for analysis and hot_take examples. Mined from
  discussion threads, debate posts, and comment chains where users directly engaged each
  other's arguments. Threads titled "Why is the gap between Messi and Ronaldo so large"
  and "What are some of Messi's weaknesses" produced the most analysis examples.
- YouTube comments — primary source for reaction examples. Comments on Messi and
  Ronaldo highlight videos are almost entirely emotional responses to specific moments.

**Labeling process:** Each example was labeled manually using the definitions and
decision rules documented in planning.md. A subset of examples was pre-labeled using
Claude as a first pass, then reviewed and overridden where necessary. All pre-labeled
examples are tracked in the `pre_labeled` column of the CSV.

**Label distribution:**

| Label | Count | Percentage |
|---|---|---|
| hot_take | 90 | 45% |
| reaction | 74 | 37% |
| analysis | 36 | 18% |
| **Total** | **200** | **100%** |

Analysis posts were the hardest to find — they are genuinely rare in this community.
Despite targeted collection from stat-heavy threads, analysis only reached 18% of the
dataset, slightly below the 20% target. This imbalance is documented as a known
limitation and contributed directly to the model's failure mode described below.

---

## Model

**Base model:** distilbert-base-uncased (HuggingFace). DistilBERT was chosen because
it is free to download without an account, runs in 5-15 minutes on a free Colab T4 GPU,
and is appropriate for small datasets of 100-500 examples. It is a distilled version
of BERT that retains ~97% of BERT's performance at 60% of the size.

**Fine-tuning approach:** A sequence classification head was added to the base model
and trained on 140 labeled examples using the HuggingFace Trainer API.

**Hyperparameters:**

| Parameter | Value | Notes |
|---|---|---|
| epochs | 5 | Increased from default 3 after first run showed loss still dropping |
| learning rate | 2e-5 | Standard starting point for BERT-family fine-tuning |
| batch size | 16 | Default; fits T4 GPU comfortably |
| weight decay | 0.01 | Default |
| warmup steps | 50 | Default |

**Key hyperparameter decision:** Epochs were increased from 3 to 5 after the first
training run showed validation accuracy of 63.3% at epoch 3 with loss still declining.
This did not meaningfully improve results (final accuracy 56.7%), confirming that the
bottleneck was data quantity and class imbalance rather than training duration.

---

## Baseline

The zero-shot baseline uses Groq's llama-3.3-70b-versatile with no task-specific
training. The model was given a system prompt containing the three label definitions
and one example per label, then asked to classify each test example and output only
the label name. This tests whether a large general-purpose LLM can perform the
classification task without any fine-tuning — a meaningful comparison point for
evaluating whether fine-tuning actually helped.