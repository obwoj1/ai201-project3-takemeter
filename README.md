# TakeMeter — r/nba Discourse Classifier
**AI201 Project 3 | Student: obaw**

A fine-tuned text classifier that evaluates discourse quality in r/nba by labeling posts as `analysis`, `hot_take`, or `reaction`.

📓 **Notebook:** [ai201_project3_takemeter.ipynb](ai201_project3_takemeter.ipynb)

**VID** https://drive.google.com/file/d/1kqlwyQ3G98poqPX-dumRQewAsGuVCO6T/view?usp=sharing

---

## Community Choice

I chose **r/nba** because the discourse quality varies wildly in ways the community itself recognizes and talks about. On any given thread you'll find someone citing advanced stats next to someone who just typed "he's overrated" with no backing. The labels I designed — analysis, hot_take, reaction — map directly onto distinctions regulars in the community already make ("show the receipts," "that's a hot take," "you're just reacting"). The posts are also short enough that 139 examples was practical to label.

---

## Label Taxonomy

| Label | Definition |
|---|---|
| `analysis` | A post making a structured argument backed by specific, verifiable evidence — statistics, historical comparisons, or tactical reasoning. The claim is supported, not just stated. |
| `hot_take` | A bold, confident opinion stated without meaningful supporting evidence. The claim might be true, but the post asserts rather than argues. |
| `reaction` | An immediate emotional response to a specific in-game or news event. Little to no argument — the post is expressing a feeling in the moment. |

**Example — analysis:**
> "Naz is going to want way more than $15M. I'm anticipating 5/$140M or thereabouts. If those assumptions are true the Wolves are a couple of million over the second apron without re-signing NAW."

**Example — hot_take:**
> "I'm gonna die on the hill that Jamal Murray is overrated."

**Example — reaction:**
> "LETS GO LAKERS"

---

## Data Collection

**Source:** r/nba on Reddit via pullpush.io (public posts and comments only, May 2025 playoff threads).

**Labeling process:** Posts were collected in batches using keyword searches ("statistically", "overrated", "Game Thread"). Claude pre-labeled each batch using my label definitions; I reviewed and corrected every single pre-assigned label. I did not skim — I read each post.

**Final label distribution:**

| Label | Count |
|---|---|
| `hot_take` | 66 |
| `analysis` | 39 |
| `reaction` | 34 |
| **Total** | **139** |

Note: `hot_take` is overrepresented at 47% of the dataset. This imbalance became the primary failure mode of the fine-tuned model (see Evaluation Report).

**3 difficult-to-label examples:**

1. *"Statistically OKC foul a lot so of course Denver are going to have more FTs, pretending that it is an injustice completely misses the point."* — Could be `hot_take` (dismissive tone) or `analysis` (uses a team tendency to explain an outcome). Labeled `analysis` because the stat is structural to the argument, not decorative.

2. *"I do think people were heavily overrating Russ earlier this year. Jokic makes it very easy for everyone he plays with but Russ is still Russ, a harebrained inefficient all-action guard."* — Could be `hot_take` (opinionated framing) or `analysis` (references a specific January hype cycle and known statistical tendencies). Labeled `analysis` because it identifies a causal mechanism.

3. *"Just say MPJ is overrated bro its ok"* — Could be `hot_take` (makes a claim about a player) or `reaction` (responding to a specific person in a thread). Labeled `reaction` because the post is meaningless outside that specific conversational exchange.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace)

**Training setup:**
- Dataset split: 70% train (97 examples) / 15% validation (21) / 15% test (21)
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16
- Hardware: Google Colab T4 GPU (~22 seconds)

**Key hyperparameter decision:** I kept the default learning rate of 2e-5, which is the standard starting point for fine-tuning BERT-family models. Given the small dataset size (97 training examples), I chose not to increase epochs beyond 3 to avoid overfitting — the validation accuracy plateaued at epoch 2 (52.4%) and did not improve in epoch 3.

---

## Baseline Description

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot, no task-specific training)

**Prompt approach:** I provided the model with all three label definitions, one example post per label, and instructed it to output only the label name. Temperature was set to 0 for deterministic output.

**How results were collected:** The notebook's `classify_with_groq()` function sent each of the 21 test examples to the Groq API with the system prompt, parsed the response, and matched it against the label map. All 21 responses were parseable.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq) | **0.667** |
| Fine-tuned DistilBERT | **0.429** |
| Difference | -0.238 (regression) |

Fine-tuning made the model worse. See analysis below.

### Per-Class Metrics — Baseline (Groq)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.50 | 1.00 | 0.67 | 6 |
| hot_take | 0.83 | 0.50 | 0.62 | 10 |
| reaction | 1.00 | 0.60 | 0.75 | 5 |
| **accuracy** | | | **0.67** | 21 |

### Per-Class Metrics — Fine-Tuned DistilBERT

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.00 | 0.00 | 0.00 | 6 |
| hot_take | 0.43 | 1.00 | 0.60 | 10 |
| reaction | 1.00 | 0.20 | 0.33 | 5 |
| **accuracy** | | | **0.43** | 21 |

### Confusion Matrix — Fine-Tuned Model

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 0 | 6 | 0 |
| **True: hot_take** | 2 | 8 | 0 |
| **True: reaction** | 0 | 4 | 1 |

### 3 Wrong Predictions — Analysis

**Wrong prediction #1:**
> "It isn't debated because statistically among the 4 major sports Denver sport teams have the best home court advantage when comparing their home and away records. They just haven't had good rosters before."
- True label: `analysis` | Predicted: `hot_take` | Confidence: 0.37
- Why it failed: The model likely keyed in on the assertive phrasing ("isn't debated") and ignored the cross-sport statistical comparison. With only 27 analysis examples in training, the model never learned to recognize this structure reliably. Low confidence (0.37) shows the model was uncertain — it essentially guessed.

**Wrong prediction #2:**
> "I'm devastated in a non narrative way. This was the greatest singular playoff game we've had for a long time. Two obviously balanced teams completely healthy with 2 MVP candidates going into a game 7."
- True label: `reaction` | Predicted: `hot_take` | Confidence: 0.36
- Why it failed: The post contains an evaluative claim ("greatest singular playoff game") which looks like a hot take structurally. The emotional framing ("I'm devastated") and the specific event context (Game 7) are what make it a reaction — but the model had too few reaction examples (24 in training) to learn that distinction.

**Wrong prediction #3:**
> "Tom Haberstroh said on his latest podcast that statistically speaking Draymond is four times more likely to be thrown out of a game that Steph isn't playing."
- True label: `analysis` | Predicted: `hot_take` | Confidence: 0.37
- Why it failed: This is a clean analysis post — cites a specific named source (Tom Haberstroh) and a specific stat (4x more likely). The model predicted `hot_take` despite strong evidence. This reveals the model never learned the `analysis` boundary at all: its F1 for analysis is 0.00, meaning it never correctly predicted a single analysis post on the test set.

### Sample Classifications

| Post (truncated) | Predicted Label | Confidence | Correct? |
|---|---|---|---|
| "Murray is overrated as hell" | hot_take | 0.71 | ✅ |
| "Jokic absolutely should be the winner. Practically every regular and advanced stat goes to Jokic. Win shares, EPM, LEBRON — all favor him." | hot_take | 0.38 | ❌ (true: analysis) |
| "LETS GO LAKERS" | hot_take | 0.40 | ❌ (true: reaction) |
| "I'm gonna die on the hill that Jamal Murray is overrated" | hot_take | 0.68 | ✅ |
| "He loves OKC and we love him. He's definitely not the player he used to be but he deserves a shot at a ring." | hot_take | 0.36 | ❌ (true: reaction) |

The one correct prediction that makes sense: "Murray is overrated as hell" — a one-liner with bold opinion and no evidence. This is exactly what `hot_take` is. The model got it right because it looks nothing like analysis or reaction. The confidence of 0.71 is the highest in this sample, suggesting the model is most confident when the post is unambiguous.

---

## Reflection: What the Model Learned vs. What I Intended

I intended to build a 3-class classifier. What I actually built was a majority-class predictor that says `hot_take` almost every time.

The confusion matrix makes this explicit: 0 out of 6 analysis posts were correctly classified, and 4 out of 5 reactions were misclassified as hot_takes. The model's decision boundary is essentially "everything is a hot_take unless it's extremely obviously a reaction."

Why? The training set had 66 hot_takes, 27 analyses, and 24 reactions. With only 97 total training examples, DistilBERT didn't have enough signal to learn the subtler boundaries. The `hot_take` vs `analysis` boundary is linguistically close — both are opinion-containing text about basketball. Distinguishing them requires understanding whether evidence is structural or decorative, which is a hard semantic task that needs hundreds of examples per class to learn reliably.

The zero-shot Groq baseline actually handled all three labels better (F1: analysis 0.67, hot_take 0.62, reaction 0.75) because it came with deep language understanding from pretraining and just needed the label definitions. Fine-tuning on 97 imbalanced examples made things worse, not better.

To fix this, I would need at least 200 examples per label (600 total), better label balance, and likely more epochs with a lower learning rate to prevent the model from collapsing to the majority class.

---

## Spec Reflection

**One way the spec helped:** The requirement to write `planning.md` before collecting any data forced me to define my label boundaries before I saw the full dataset. This meant I had explicit decision rules (like "if removing the stat leaves the opinion intact, it's a hot_take") before I hit ambiguous cases, which made annotation faster and more consistent.

**One way implementation diverged:** The spec suggested aiming for 200+ examples. I ended up with 139 after running out of clean, usable posts from the keyword searches. The label imbalance (66/39/34) that resulted became the central failure mode of my model — something I would have caught earlier if I had hit the 200 target with better balance.

---

## AI Usage

1. **Label design stress-testing:** I asked Claude to generate 10 boundary posts between `hot_take` and `analysis` before I started annotating. It produced posts like "LeBron's win rate against top seeds is below .500 — he's overrated in the playoffs" which I couldn't cleanly classify. This forced me to write the "stat as decoration vs. stat as structure" decision rule before touching any real data.

2. **Batch pre-labeling:** I pasted raw posts from pullpush.io into Claude in batches of 20–30 along with my label definitions and asked it to assign one label per post with a reason. I then read every single post myself and corrected labels I disagreed with. About 15–20% of Claude's labels were overridden — mostly cases where it labeled short emotional posts as `hot_take` when the context made them clearly `reaction`.

3. **Failure pattern analysis:** After fine-tuning, I pasted all 12 wrong predictions into Claude and asked it to identify common patterns. Claude identified that the model was defaulting to `hot_take` across the board and that low confidence scores (all under 0.40) suggested the model was essentially guessing. I verified this against the confusion matrix — the pattern held exactly.
