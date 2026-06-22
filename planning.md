# planning.md — TakeMeter (Project 3)
**Student:** obaw  
**Community:** r/nba  
**Project:** AI201 Project 3 — Fine-Tuned Text Classifier

---

## 1. Community

I'm using **r/nba** — one of the most active sports communities on Reddit, with millions of members posting constantly about games, players, trades, and league news.

r/nba is a strong fit for this classification task because the discourse is extremely varied in quality. On any given post thread you'll find someone citing advanced stats and building a real argument right next to someone who just typed "he's overrated" with zero backing. The community itself cares about this distinction — regulars will explicitly call out bad takes, ask for receipts, or praise someone for doing real research. That means the label boundaries I'm designing reflect something people in the community actually recognize and talk about.

The posts are also short enough (most comments are 1–5 sentences) that labeling 200 of them is practical, and the subject matter is consistent enough that I don't need domain expertise to judge whether someone is making an argument or just reacting emotionally.

---

## 2. Label Taxonomy

I'm using **3 labels**: `analysis`, `hot_take`, and `reaction`.

These three capture the full range of discourse quality on r/nba without overlapping, and they map directly onto distinctions the community itself makes (e.g., "show the stats," "that's a hot take," "you're just mad").

---

### `analysis`
**Definition:** A post that makes a structured argument backed by specific, verifiable evidence — statistics, historical comparisons, game film observations, or tactical reasoning. The claim is supported, not just stated.

**Example 1:**
> "People sleep on how good Jokic's passing actually is. He's averaging 9.0 assists this season while posting a 65.8% true shooting percentage — no center in league history has done both in the same year. His ability to play out of pick-and-roll while reading the defense in real time is genuinely unprecedented."

**Example 2:**
> "The reason the Lakers keep losing close games is their late-clock offense. Per Cleaning the Glass, they rank 27th in clutch-time half-court efficiency. They keep running LeBron isolation when the shot clock is under 5 instead of running any kind of structured action — it's not a talent problem, it's a system problem."

---

### `hot_take`
**Definition:** A bold, confident opinion stated without meaningful supporting evidence. The claim might be true, but the post asserts rather than argues. May reference a stat or fact, but uses it as decoration rather than as part of a genuine argument.

**Example 1:**
> "Anthony Edwards is already better than Kobe was at the same age. I said what I said."

**Example 2:**
> "Honestly the Warriors dynasty was the most boring era of basketball ever. Everyone knew they were going to win. No drama, no competition. The league was unwatchable."

---

### `reaction`
**Definition:** An immediate emotional response to a specific in-game or news event. Little to no argument — the post is expressing a feeling (hype, frustration, shock, disappointment) in the moment. Reactions are event-driven and would be irrelevant the next day.

**Example 1:**
> "BROOOOO HE JUST DID THAT ON LEBRON'S HEAD THIS KID IS UNREAL"

**Example 2:**
> "I can't believe they just traded him. What a waste. This team is cooked."

---

## 3. Hard Edge Cases

### The hardest boundary: `hot_take` vs. `analysis`

Some posts cite a single stat or data point but still read as a hot take rather than genuine analysis. The framing matters more than the presence of a number.

**Ambiguous example:**
> "LeBron is overrated in the playoffs — his win rate against top-seeded opponents is below .500."

**Decision rule:** If the post leads with a strong opinion and the data is selected to score a point rather than to reason through a question, label it `hot_take`. If removing the stat leaves the opinion completely intact and just as forceful, it was a hot take all along. If removing the stat collapses the argument, it was analysis.

### The second-hardest boundary: `reaction` vs. `hot_take`

**Decision rule:** Check the thread context. Game threads and post-game threads default toward `reaction`. Standalone posts with no event trigger default toward `hot_take`. If the claim is general ("X is Y") with no specific event anchor, it's more likely `hot_take`.

---

## 4. Data Collection Plan

**Source:** r/nba on Reddit via pullpush.io — public posts and comments only.

**Searches used:**
- Query: "Game Thread" — reactions from in-game threads
- Query: "overrated" — mix of hot takes and reactions
- Query: "statistically" — analysis posts
- Various playoff thread comments from May 2025

**Target:** ~70 per label (210 total). Final dataset: 139 examples (66 hot_take, 39 analysis, 34 reaction).

**If a label is underrepresented:**
- `analysis` → search "breakdown", "per Cleaning the Glass", "film study"
- `hot_take` → search "unpopular opinion", "I said what I said"
- `reaction` → look inside game threads directly on Reddit

---

## 5. Evaluation Metrics

I will report: overall accuracy, per-class precision, recall, and F1, and a confusion matrix.

**Why accuracy alone isn't enough:** If the dataset is imbalanced, a model predicting the majority class every time scores decent accuracy while learning nothing. Per-class F1 reveals whether the model handles each label individually.

**Why F1:** No strong reason to prefer precision over recall for any specific label — F1 as the harmonic mean is the right single-number summary per class.

**Confusion matrix:** Tells me which specific label pairs the model confuses and in which direction — a more actionable failure signal than overall accuracy alone.

---

## 6. Definition of Success

**Minimum viable threshold:** Fine-tuned model accuracy ≥ 0.70 AND per-class F1 ≥ 0.60 for all three labels.

**Meaningful improvement bar:** Fine-tuned model beats zero-shot Groq baseline by at least 10 percentage points.

**Deployment bar:** Overall accuracy ≥ 0.75 and no label with F1 below 0.65 for a real community tool.

---

## 7. AI Tool Plan

### Label stress-testing
Before annotation, I pasted label definitions into Claude and asked it to generate boundary cases between `hot_take` and `analysis`. This stress-tested the definitions before labeling 139 examples.

### Annotation assistance
I used Claude to pre-label batches of 20–30 posts at a time, providing it my label definitions. I then reviewed and corrected every single pre-assigned label myself. Cases where I disagreed with Claude's label became candidates for the hard annotation decisions section.

### Failure analysis
After fine-tuning, I pasted all 12 misclassified examples into Claude and asked it to identify common patterns. Claude identified that the model was defaulting to `hot_take` for almost all predictions. I verified this against the confusion matrix — every `analysis` post was predicted as `hot_take`, and 4 of 5 `reaction` posts were predicted as `hot_take`.

---

## Hard Annotation Decisions (updated during Milestone 3)

| Post (truncated) | Options considered | Decision | Reason |
|---|---|---|---|
| "Statistically OKC foul a lot so of course Denver are going to have more FTs, pretending that it is an injustice completely misses the point." | `analysis` vs `hot_take` | `analysis` | Uses a team tendency stat to explain a specific outcome rather than just asserting it. The stat is structural to the argument. |
| "I do think people were heavily overrating Russ earlier this year. Jokic makes it very easy for everyone he plays with but Russ is still Russ, a harebrained inefficient all-action guard who doesn't shoot well." | `hot_take` vs `analysis` | `analysis` | References the January hype cycle as a specific event, then uses Russ's known statistical tendencies to argue he was always going to regress. Causal structure tips it to analysis. |
| "Just say MPJ is overrated bro its ok" | `reaction` vs `hot_take` | `reaction` | Responding directly to someone in a thread dancing around a point. Context-dependent and meaningless outside that specific exchange — tied to a conversational moment, not a standalone opinion. |
