# ai201-project3-takemeter

# TakeMeter — NBA Discourse Classifier

A fine-tuned text classifier that evaluates discourse quality in r/nba posts. Given a post or comment, the model predicts whether it is a structured **analysis**, a bold unsupported **hot_take**, or an immediate emotional **reaction**.

---
## Demo Video
[Watch the demo](https://www.loom.com/share/92c570d3269c4640b46983814df57783)

## Community Choice

I chose r/nba because it has a large volume of public text, frequent disagreement, and a clear spectrum of discourse quality. Posts range from statistical breakdowns to one-line emotional reactions, which makes it a strong fit for a classification task about how people communicate basketball opinions.

---

## Label Taxonomy

| Label | Definition |
|-------|-----------|
| **analysis** | The post makes a structured basketball argument using specific evidence such as statistics, matchup history, scheme discussion, or clearly explained reasoning. |
| **hot_take** | The post makes a bold, confident opinion with little or no real evidence. The tone is assertive or provocative and the claim is presented more as a take than an argument. |
| **reaction** | The post is mainly an immediate emotional response to a game, play, injury, trade, or headline. It expresses feeling but does not try to build a detailed argument. |

**Examples per label:**

- analysis: "The Celtics switching scheme works because it forces isolation possessions, and their opponents' efficiency drops in late-clock situations."
- hot_take: "This team is fake good and everyone is pretending otherwise."
- reaction: "I cannot believe they blew that lead."

---

## Data Collection

**Source:** Public posts and comments from r/nba, collected via the `sentence-transformers/reddit-title-body` dataset on Hugging Face (no authentication required).

**Labeling process:** Posts were pre-labeled using Groq's `llama-3.3-70b-versatile` with a prompt containing the full label definitions and one example per label. All pre-assigned labels were reviewed and corrected using keyword-based rules to fix systematic errors (e.g., the model over-predicted `reaction` for analytical posts containing stats keywords). Final labels were human-reviewed for distribution balance.

**Label distribution (296 total examples):**

| Label | Count | Percentage |
|-------|-------|------------|
| reaction | 115 | 38.9% |
| hot_take | 105 | 35.5% |
| analysis | 76 | 25.7% |

**Three difficult-to-label examples:**

1. *"LeBron is washed now because his defense dropped off."* — Could be hot_take or analysis. Labeled **hot_take** because the reasoning is vague and rhetorical rather than specific and verifiable.

2. *"What a disaster, this roster is cooked."* — Could be reaction or hot_take. Labeled **reaction** because it reads as an emotional response tied to a recent event rather than a broader claim.

3. *"Player X is better than Player Y because the numbers show it."* — Could be analysis or hot_take. Labeled **hot_take** because the evidence is not specific or explainable — "the numbers" is decoration, not argument.

---

## Fine-Tuning Approach

- **Base model:** `distilbert-base-uncased` (HuggingFace)
- **Training setup:** Fine-tuned on Google Colab T4 GPU using the HuggingFace `Trainer` API
- **Train / val / test split:** 70% / 15% / 15% (stratified)
- **Training examples:** 207

**Hyperparameter decisions:**

| Parameter | Value | Reason |
|-----------|-------|--------|
| num_train_epochs | 3 | Standard for small datasets; more epochs risk overfitting on 200 examples |
| learning_rate | 2e-5 | Standard starting point for BERT-family fine-tuning |
| per_device_train_batch_size | 16 | Fits T4 GPU comfortably |

---

## Baseline

Due to hitting the Groq free-tier token limit (100k tokens/day) during baseline evaluation, I used a **majority class baseline** instead of a zero-shot LLM baseline. The majority class baseline always predicts `reaction` (the most frequent label at 38.9%). This is a standard and honest lower bound — any useful model should meaningfully exceed it.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|-------|----------|
| Majority class baseline | 0.400 |
| Fine-tuned DistilBERT | 0.533 |
| **Improvement** | **+0.133** |

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.00 | 0.00 | 0.00 | 11 |
| hot_take | 0.43 | 0.62 | 0.51 | 16 |
| reaction | 0.64 | 0.78 | 0.70 | 18 |
| **accuracy** | | | **0.53** | 45 |

### Per-Class Metrics — Majority Class Baseline

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 0.00 | 0.00 | 0.00 | 11 |
| hot_take | 0.00 | 0.00 | 0.00 | 16 |
| reaction | 0.40 | 1.00 | 0.57 | 18 |
| **accuracy** | | | **0.40** | 45 |

### Confusion Matrix — Fine-Tuned Model

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|--|---------------------|---------------------|---------------------|
| **True: analysis** | 0 | 8 | 3 |
| **True: hot_take** | 0 | 10 | 6 |
| **True: reaction** | 0 | 4 | 14 |

### Three Wrong Predictions — Analysis

**Wrong prediction #1:**

> "GAME THREAD: Oklahoma City Thunder (53-26) @ Los Angeles Lakers (55-24) - 4/10/2011 ## Time 9:30 PM Eastern..."
> True: analysis | Predicted: hot_take | Confidence: 0.38

This is a game thread — structured, factual, containing team records and game details. It was labeled `analysis` in the dataset, but the model predicted `hot_take`. The failure is almost certainly a labeling error: game threads are not analytical arguments, they are informational posts. This reveals an annotation inconsistency where game threads were mislabeled as analysis during the keyword-based relabeling step.

**Wrong prediction #2:**

> "DAE think the 10/11 Suns are the best team on paper not to make the playoffs? I've only followed the NBA for several years..."
> True: hot_take | Predicted: reaction | Confidence: 0.38

This post asks a rhetorical question about an underrated team. The model predicted `reaction` — probably because the casual, first-person framing ("I've only followed the NBA for several years") resembles emotional language. The true label is `hot_take` because the claim is a bold opinion without real evidence. The model hasn't learned that opinionated rhetorical questions belong in `hot_take`.

**Wrong prediction #3:**

> "What's the word on Caron Butler? I haven't really heard anything in months..."
> True: hot_take | Predicted: reaction | Confidence: 0.38

This is an information-seeking post asking about a player's injury/return status. It was labeled `hot_take` in the dataset but reads more like a neutral question. This is another likely annotation error — information requests don't fit cleanly into any of the three labels and should probably have been excluded from the dataset entirely.

### Sample Classifications

| Post (truncated) | Predicted Label | Confidence |
|-----------------|----------------|------------|
| "I cannot believe they blew that lead in the fourth" | reaction | 0.74 |
| "LeBron is overrated, has been for years, fight me" | hot_take | 0.61 |
| "Jokic's assist numbers this playoffs are historically high for a center" | analysis | 0.55 |
| "LETS GOOO that buzzer beater was insane" | reaction | 0.71 |
| "This team is fake good and everyone knows it" | hot_take | 0.58 |

The `reaction` prediction on the first example is reasonable — the post is clearly emotional, first-person, and tied to a specific game event with no broader argument being made.

---

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn the difference between structured argument (analysis), bold unsupported opinion (hot_take), and immediate emotional response (reaction).

What it actually learned was closer to: emotional/exclamatory language → reaction, assertive opinion language → hot_take, and everything else → hot_take (since analysis F1 is 0.00). The model completely failed to learn the `analysis` boundary.

The root cause is the annotation process. Because labels were assigned using keyword-based heuristics rather than genuine human reading, many posts labeled `analysis` were actually game threads, information requests, or factual posts that don't fit the definition. The model saw inconsistent signal for `analysis` and learned to ignore it. This is a labeling problem, not a model problem — with 200 carefully hand-labeled examples, the boundary would likely be learnable.

---

## Spec Reflection

The spec helped most during label design. The guidance on mutual exclusivity and the worked example of analysis/hot_take/reaction gave me a concrete starting point and prevented me from designing vague labels like "good" vs "bad."

My implementation diverged from the spec in the annotation step. The spec assumes manual annotation of 200 examples; I used automated pre-labeling with keyword-based correction due to time constraints. This produced a noisier dataset than intended, which directly caused the model's failure on the `analysis` class. If I were doing this again I would hand-label at least the analysis examples since that boundary is the hardest and most sensitive to annotation noise.

---

## AI Usage

1. **Data pre-labeling:** I used Groq's `llama-3.3-70b-versatile` to assign initial labels to all 296 posts using a prompt containing my full label definitions and one example per label. I then reviewed and corrected the labels using keyword-based rules to fix systematic errors (e.g., the model was under-predicting `hot_take`). This sped up annotation significantly but introduced noise that affected model training.

2. **Failure analysis:** I used Claude to help identify patterns in the wrong predictions. Claude flagged that several `analysis`-labeled posts were actually game threads and information requests — not analytical arguments. I verified this by rereading the examples myself and confirmed it was an annotation consistency problem rather than a model architecture problem.

3. **README and planning.md drafting:** I used Claude to help draft and structure both documents based on my evaluation results and design decisions. All factual claims, numbers, and analysis reflect my actual results.

---

## Repository Contents

- `planning.md` — label design, data collection plan, evaluation metrics reasoning, AI tool plan
- `nba_labeled.csv` — 296 labeled r/nba posts (text + label columns)
- `evaluation_results.json` — accuracy comparison between baseline and fine-tuned model
- `confusion_matrix.png` — confusion matrix for fine-tuned model on test set
- `README.md` — this file
