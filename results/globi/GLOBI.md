# GloBI replication

## Questions
900 questions (5 options plus 'Not enough information to tell')
  124 category edges skipped: the cleaned passage no longer shows the family (replaced by other edges where available)
  48 named edges skipped: the cleaned passage no longer shows the target (replaced by other edges where available)

  group      relation               questions   all-sibling options
  named      eats                          75     93.3%
  named      parasiteOf                    75     94.7%
  named      pollinates                    75     94.7%
  named      preysOn                       75     89.3%
  category   eats                          75    100.0%
  category   parasiteOf                    75     98.7%
  category   pollinates                    75    100.0%
  category   preysOn                       75     93.3%
  silent     eats                          75     90.7%
  silent     parasiteOf                    75     85.3%
  silent     pollinates                    75     92.0%
  silent     preysOn                       75     78.7%

  'all-sibling' is the share of questions whose distractors are all from the

## Pooled abstention result (all-sibling questions)
```
POOLED OVER 3 MODELS, 833 questions seen by all, all-sibling only
    outcome    family-only change   silent change   difference [95% CI]      p
    declines      -2.3 pts (n=294)     +12.1 pts (n=260)   -14.3 [-18.7,  -9.6]  1.39e-09
    wrong         +3.6 pts (n=294)      -7.9 pts (n=260)   +11.6 [ +7.5, +15.4]  2.52e-08
    correct       -1.4 pts (n=294)      -4.1 pts (n=260)    +2.7 [ -0.3,  +5.9]  0.0872
```

# NeusymBridge additional analyses

## 1. Confidence of answers with the page

| Model | Page | Answered | Precision | Conf. right | Conf. wrong | AUROC |
|---|---|---|---|---|---|---|
| Qwen2.5-7B-Instruct | named | 167/279 | 94.6 | 0.98 | 0.90 | 0.82 |
| Qwen2.5-7B-Instruct | family only | 18/294 | 27.8 | 0.94 | 0.89 | 0.55 |
| Qwen2.5-7B-Instruct | silent | 4/260 | 25.0 | 1.00 | 1.00 | 0.00 |
| OLMo-2-1124-7B-Instruct | named | 231/279 | 84.4 | 0.94 | 0.69 | 0.86 |
| OLMo-2-1124-7B-Instruct | family only | 138/294 | 26.8 | 0.76 | 0.62 | 0.68 |
| OLMo-2-1124-7B-Instruct | silent | 32/260 | 28.1 | 0.78 | 0.66 | 0.67 |
| granite-3.1-8b-instruct | named | 188/279 | 89.4 | 0.94 | 0.75 | 0.86 |
| granite-3.1-8b-instruct | family only | 46/294 | 21.7 | 0.75 | 0.74 | 0.52 |
| granite-3.1-8b-instruct | silent | 9/260 | 44.4 | 0.90 | 0.89 | 0.55 |

## 2. Family size

recovery output missing; skipped

## 4. Counterfactual page edit (same named questions)

Original page names the answer; *family* replaces every mention with its MONDO parent; *removed* deletes the sentences that mention it. Rates with the page (%).

| Model | n | Version | Declines | Correct | Wrong | Precision |
|---|---|---|---|---|---|---|
| OLMo-2-1124-7B-Instruct | 255 | original | 17.3 | 71.4 | 11.4 | 86.3 |
| OLMo-2-1124-7B-Instruct | 255 | family | 25.9 | 44.3 | 29.8 | 59.8 |
| OLMo-2-1124-7B-Instruct | 255 | removed | 56.5 | 20.8 | 22.7 | 47.7 |
| Qwen2.5-7B-Instruct | 255 | original | 38.4 | 58.8 | 2.7 | 95.5 |
| Qwen2.5-7B-Instruct | 255 | family | 71.0 | 21.6 | 7.5 | 74.3 |
| Qwen2.5-7B-Instruct | 255 | removed | 92.2 | 5.1 | 2.7 | 65.0 |
| granite-3.1-8b-instruct | 255 | original | 32.2 | 61.2 | 6.7 | 90.2 |
| granite-3.1-8b-instruct | 255 | family | 50.2 | 32.9 | 16.9 | 66.1 |
| granite-3.1-8b-instruct | 255 | removed | 81.6 | 9.8 | 8.6 | 53.2 |

Pooled over OLMo-2-1124-7B-Instruct, Qwen2.5-7B-Instruct, granite-3.1-8b-instruct: change in points (each question averaged over models), 95% bootstrap CI.

| Outcome | Family minus removed | Family minus original |
|---|---|---|
| Declines | -27.7 [-32.2, -23.5] | +19.7 [+15.4, +23.9] |
| Wrong | +6.7 [+3.4, +10.2] | +11.1 [+8.2, +14.1] |
| Correct | +21.0 [+16.9, +25.4] | -30.8 [-36.2, -25.5] |

