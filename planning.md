# COMMUNITY
For my community I chose the age old debate of Messi vs Ronaldo. I specifically looked at posts from Reddit (r/football). This matters because this is a highly polarized debate and so it's important to look at statistical evidence to make up your mind.

# LABELS
analysis: The post makes a structured argument using specific, verifiable evidence — stats, match data, historical comparisons, tactical observations. The reasoning would hold up even if you stripped out the opinion framing.

Example 1: "Messi's progressive carries per 90 in the 2011 CL campaign were nearly double Ronaldo's that same year. In high-pressing systems, that separation only grows."

Example 2: "Ronaldo's goal-to-game ratio in knockout stage CL matches is 0.91 — higher than any other player in the competition's history."
__
hot_take

A bold, confident claim stated without meaningful supporting evidence. The opinion may be defensible, but the post asserts rather than argues. Evidence, if present, is vague or cherry-picked for effect.

Example 1: "Ronaldo would never survive a season at Barca. He needs a team built around him."

Example 2: "Messi disappeared in every big final before 2021. Just facts."
--

reaction

An immediate emotional response to a specific event, clip, or other post. Little to no argument — the post is expressing a feeling, not making a case.

Example 1: "That free kick just now 🐐🐐🐐 nobody is touching him"

Example 2: "Can't believe people are still defending him after that performance lmaooo"

# HARD EDGE CASES
The hardest anticipated ambiguity is between **hot_take** and **analysis** — specifically the "one-stat post":

> "Messi has more Ballon d'Ors. GOAT conversation over."

This cites a real, verifiable number but makes no argument with it — the stat is dropped as a trump card rather than used as reasoning. 

**Decision rule:** If a post cites evidence but does zero reasoning with it (no comparison, no context, no logical chain), label it `hot_take`. Evidence must be *used* to support a claim, not merely stated. Analysis requires at least one step of reasoning beyond the fact itself.

A second edge case is **hot_take** vs **reaction**. Some posts are emotional but also make a claim:

> "Unbelievable performance tonight, Ronaldo is just built different at this level."

This feels like a reaction but asserts something about Ronaldo's general quality.

**Decision rule:** If the post is anchored to a specific moment or event (a match, a clip, a goal) and the claim is a feeling rather than an argument, label it `reaction`. If the post makes a general claim about a player that stands independently of any triggering event, label it `hot_take`.

---

# DATA COLLECTION PLAN

**Source:** Comments from r/football threads on Reddit, collected by searching
terms like "Messi vs Ronaldo", "GOAT debate", and browsing comment sections on posts about either player. 
- analysis: ~55 examples (27.5%)
- hot_take: ~80 examples (40%)
- reaction: ~65 examples (32.5%)

If `analysis` posts are hard to find, I will specifically seek out longer top-level comments in high-quality threads (e.g., posts tagged "Discussion" or "Tactics") rather than just top-level debate threads.

---

# EVALUATION METRICS

**Overall accuracy** — useful as a quick summary but not sufficient on its own because the label distribution is uneven. A model that always predicts `hot_take` would achieve ~40% accuracy without learning anything.

**Per-class F1 score** — the primary metric. F1 balances precision and recall for each label, which matters here because the cost of errors is not symmetric. Mislabeling an `analysis` post as a `hot_take` is a more meaningful failure than confusing two low-effort categories.

**Confusion matrix** — to understand which specific label pairs the model struggles to
distinguish. I expect the most confusion to be between `hot_take` and `analysis`, which is also the most meaningful error in this task.

**Why accuracy alone isn't enough:** With three unevenly distributed classes, a naive majority classifier would appear decent by accuracy while being useless. F1 per class exposes whether the model has actually learned to distinguish `analysis` from `hot_take`, which is the core challenge of this task.

---

# DEFINITION OF SUCCESS

**Genuinely useful threshold:** A classifier deployed in a real community tool (e.g., a bot that flags low-effort takes or surfaces high-quality analysis) would need:
- Overall accuracy ≥ 75% on the test set
- Confusion between `hot_take` and `reaction` is acceptable; confusion between `analysis` and either other class is a more serious failure

**"Good enough" for this project:** I will consider the model a meaningful success if it
outperforms the zero-shot Groq baseline by at least 10 percentage points in overall accuracy

# AI TOOL PLAN
## Label Stress-Testing
Before annotating any examples, I will give Claude my three label definitions (analysis,
hot_take, reaction) and my two edge case descriptions, and ask it to generate 10 posts that sit at the boundary between hot_take and analysis — the hardest pair. If Claude produces posts I cannot cleanly classify using my current decision rules, I will treat that as a signal to tighten the definitions.

## Annotation Assistance
I will not use Claude to pre-label batches. I will manually do it.

## Failure Analysis
After evaluation, I will collect all wrong predictions from the test set and paste them into Claude with the prompt: "Here are posts my classifier got wrong, along with the true label and predicted label. Identify any systematic patterns in the errors." I will specifically look for: whether the model confuses short hot_takes for reactions, whether it over-predicts hot_take, and whether any writing style (e.g., sarcasm, all-caps, emojis) is consistently mishandled. I will verify any pattern Claude identifies by manually checking that
at least 3 examples in the wrong-prediction list actually match the pattern before including it in my evaluation report.

# HARD EDGE CASES (Additional Examples from Annotation)

## Edge Case 1: The Long Passionate Post (hot_take, not analysis)
Post: "Messi is possibly the greatest to have ever played the game... At this point, even if
they lose in the final Messi should be regarded as the greatest of all time, period. Better
than Pelé, better than Maradona..."

Why it was hard: Long, historically aware, references specific tournaments (2014 vs 2022
Messi). Looks like analysis because of length and detail.

Decision: hot_take. The reasoning serves the conclusion rather than producing it. The
emotional escalation ("period," "Undisputed") signals assertion, not argument. Rule: if a
post builds toward a declaration rather than a measured conclusion, it's hot_take regardless
of length.

## Edge Case 2: The One-Stat Post (hot_take, not analysis)
Post: "Messi has more Ballon d'Ors. GOAT conversation over."

Why it was hard: Cites a real, verifiable statistic. Looks like evidence-based reasoning.

Decision: hot_take. Evidence must be used to reason, not just dropped as a trump card.
A single stat with no comparison, no context, and no logical chain is assertion dressed
as fact. Rule: if you remove the stat and the post collapses entirely, it wasn't analysis.

## Edge Case 3: The Thoughtful But Evidenceless Post (hot_take, not analysis)
Post: "Messi is possibly the better of the 2 greats. Messi also seems like more of a
natural talent... Ronaldo has a lot of natural talent too but also is an absolute
perfectionist always trying to be a little better."

Why it was hard: Calm, balanced tone, makes a distinction between natural talent and
work ethic. Reads like a reasoned take.

Decision: hot_take. The reasoning is impression-based ("seems like," "makes everything look natural") with no verifiable evidence. Thoughtfulness of tone is not the same as analytical structure. Rule: if every claim in the post could be prefaced with "I feel like," it's hot_take.

# BASELINE RESULTS

Overall accuracy: 70% (30/30 parseable responses, 0 unparseable)

Per-class F1:
- analysis: 0.67 (precision 0.56, recall 0.83)
- hot_take: 0.67 (precision 0.64, recall 0.69)
- reaction: 0.78 (precision 1.00, recall 0.64)

## Where the baseline struggled

The baseline over-predicts analysis — precision of 0.56 means nearly half of its
analysis predictions were wrong, likely hot_take posts it mistook for analysis. This
matches the hardest edge case in my taxonomy: long, passionate posts that sound
reasoned but are actually asserting rather than arguing.

Reaction had perfect precision but missed 36% of actual reactions, probably because
short emotional YouTube comments without obvious event anchors got labeled hot_take
instead.

hot_take was the weakest class overall (F1 0.67), which makes sense — it sits between
the other two and shares surface features with both.

## Hypothesis for fine-tuned model

The fine-tuned model should improve hot_take F1 and analysis precision most, because
those are the boundaries my 209 annotated examples were specifically designed to
capture. If fine-tuning doesn't improve analysis precision above 0.56, it suggests the
hot_take/analysis boundary is too subtle for DistilBERT to learn from 30-35 examples.