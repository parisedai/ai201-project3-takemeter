# TakeMeter Planning Document

## Community Choice
I am studying r/nba because it has a large amount of public text, frequent disagreement, and a clear difference between strong reasoning and low-effort opinion. Posts and comments in this community range from statistical analysis to hot takes and immediate emotional reactions, which makes it a good fit for a classification task about discourse quality.

The goal of this project is to classify NBA community posts by how they communicate a basketball opinion or argument, not by whether the opinion is correct. I want the model to learn the difference between structured analysis, bold unsupported claims, and short emotional reactions.

## Label Taxonomy

### 1. analysis
Definition: The post makes a structured basketball argument using specific evidence such as statistics, matchup history, scheme discussion, film observations, or clearly explained reasoning.

Clear examples:
- “The Celtics switching scheme works because it forces isolation possessions, and their opponents’ efficiency drops in late-clock situations.”
- “This player’s scoring jump is more believable than it looks because his shot profile changed from long twos to rim attempts and corner threes.”

Borderline example:
- “Player X is better than Player Y because the numbers show it.”
This is borderline because it sounds analytical but may be too vague. If the evidence is not specific and explainable, I will not count it as analysis.

### 2. hot_take
Definition: The post makes a bold, confident opinion with little or no real evidence. The tone is assertive, exaggerated, or provocative, and the claim is presented more as a take than as an argument.

Clear examples:
- “This team is fake good and everyone is pretending otherwise.”
- “That all-star is wildly overrated and has been for years.”

Borderline example:
- “LeBron is washed now because his defense dropped off.”
This is borderline because it sounds like a claim with partial reasoning. If the reasoning is weak, vague, or mostly rhetorical, I will label it hot_take.

### 3. reaction
Definition: The post is mainly an immediate emotional response to a game, play, injury, trade, or headline. It may express excitement, frustration, disbelief, or celebration, but it does not try to build a detailed argument.

Clear examples:
- “I cannot believe they blew that lead.”
- “That buzzer beater was insane, I am still screaming.”

Borderline example:
- “What a disaster, this roster is cooked.”
This is borderline because it could be a reaction or a hot take. If the post is mostly emotional and tied to a recent event, I will label it reaction.

## Hard Edge Cases
The hardest boundary is between analysis and hot_take. Some posts include one statistic or one basketball fact just to make a bold opinion sound more credible. My rule will be:

If the post provides specific, verifiable evidence that actually supports the claim in a meaningful way, I will label it analysis.
If the post mainly uses evidence as decoration, exaggeration, or a rhetorical prop, I will label it hot_take.

The second hardest boundary is between reaction and hot_take. My rule will be:

If the post is mainly emotional and tied to a recent event, it is reaction.
If the post makes a broader claim about a player, team, or trend, it is hot_take.

During annotation, I will keep the label definitions strict and apply the same decision rule every time so the dataset stays consistent.

## Data Collection Plan
I will collect public posts and comments from r/nba using manually copied examples from threads, game discussions, and comment sections. I want examples that are text-heavy and varied, not just one-line reactions.

Target dataset size:
- At least 200 total examples
- Aim for roughly balanced label counts
- Try to keep every label above 20 percent of the dataset

If one label becomes underrepresented after 200 examples, I will keep collecting examples until the distribution is closer to balanced. I will not use a catch-all other label. If a post does not fit the taxonomy, I will skip it and find a better example.

## Evaluation Metrics
I will evaluate the model using:
- Overall accuracy
- Per-class precision, recall, and F1
- Confusion matrix

Accuracy alone is not enough because it can hide class imbalance and label confusion. Per-class metrics will show whether the model learns all labels or only the easiest ones. The confusion matrix will help me see which labels the model confuses most often, especially analysis vs hot_take and reaction vs hot_take.

## Definition of Success
A good result would be a fine-tuned model that clearly beats the zero-shot Groq baseline on the same test set and does not collapse on any class. I would consider the model useful if:
- It improves over the baseline by a meaningful margin
- No class has near-zero F1
- The confusion matrix shows a reasonable diagonal instead of random mixing
- The model’s mistakes make sense and reveal a learnable boundary rather than broken labels

My rough success target is at least moderate performance on every class, not just one strong class and two weak ones.

## AI Tool Plan

### Label Stress-Testing
Before finalizing annotation, I will give the label definitions and edge-case rules to an AI tool and ask it to generate borderline NBA examples. I will use those examples to check whether the labels are actually distinct and whether my decision rules are clear enough.

### Annotation Assistance
I may use an AI tool to pre-label a batch of examples, but I will review every pre-labeled example myself before accepting it. If I do this, I will track which rows were pre-labeled in a notes column so I can disclose that in the README.

### Failure Analysis
After training, I will give my wrong predictions to an AI tool and ask it to identify patterns in the errors. I will verify those patterns myself by rereading the examples and checking whether the issue is sarcasm, short text, ambiguous evidence, or a label boundary problem.

## Annotation Notes
As I label examples, I will keep a running log of difficult cases. For each difficult case, I will record:
- The text
- Which labels it could have been
- Which label I chose
- Why I chose it

This will help me write the final evaluation report honestly and consistently.

## Success Criteria for Annotation
Before training, I want:
- At least 200 labeled examples
- No label above 70 percent of the dataset
- Clear one-sentence definitions for all labels
- At least one explicit hard-case rule for ambiguous posts
