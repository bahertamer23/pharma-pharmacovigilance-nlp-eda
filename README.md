# Patient Drug-Review Text Mining & EDA

*A pharmacovigilance-oriented exploratory data analysis (EDA) and text-mining project on 161K+ real patient drug reviews from the UCI / Drugs.com dataset.*

## Project Overview
This project explores **161,297 raw patient reviews** (**159,498** after cleaning) from the [UCI Machine Learning Repository — Drug Review Dataset (Drugs.com)](https://archive.ics.uci.edu/ml/machine-learning-databases/00462/drugsCom_raw.zip) to analyze condition concentration, rating polarization, negation-aware side-effect mentions, **recurring patient-reported complaint themes**, and small-sample bias in condition-level drug rankings.

## Key Numbers (Executed Notebook)
- **Dataset Size:** **161,297** raw training reviews → **159,498** clean reviews (removed **899** null `condition` rows and HTML-corrupted comment strings; fixed truncated labels `Bipolar Disorde` and `ibromyalgia`).
- **Rating & Metadata Summary:**
  - `rating`: mean **7.00 / 10**, median **8.00**, std **3.27** (`75%` = **10.00**).
  - `usefulCount`: mean **28.19**, median **16.00**, std **36.51**, max **1,291**.
  - `word_count`: mean **84.75**, median **84.00**, max **1,894** (median by bucket: **90.0** Mid, **85.0** High, **79.0** Low).
- **Rating-Bucket Distribution:**
  - **High Rating (8–10):** **60.45%**
  - **Low Rating (1–4):** **24.82%**
  - **Mid Rating (5–7):** **14.73%**
- **Dataset Dominance (`Birth Control`):** **28,788 reviews (18.05% of clean rows)** belong to `Birth Control` — over **3×** the second-largest condition (`Depression`, 9,069 reviews). These **birth-control (hormonal contraceptive) reviews** span both oral pills and long-acting devices (e.g., `Nexplanon`, `Mirena`).
- **Review Volume Trend:** Annual review count rose sharply after 2014, peaking in **2016 (~34.6K reviews)**.

## Negation-Aware Side-Effect Mentions (Condition-Excluded, per 100 Eligible Reviews)
For each term, reviews whose treated `condition` matches the symptom (e.g., `Anxiety` / `Panic` for `anxiety`, `Insomnia` for `insomnia`) and simple negated mentions (`no`, `not`, `without`, `never`) were excluded before normalizing per 100 eligible reviews:

| Side Effect | Eligible Reviews | Low Rating (1–4) / 100 | High Rating (8–10) / 100 | Overall / 100 |
|---|---:|---:|---:|---:|
| `headache` | 155,739 | **9.65** | 5.24 | 6.90 |
| `anxiety` | 148,721 | **7.75** | 5.50 | 6.20 |
| `nausea` | 158,499 | **7.33** | 5.15 | 6.11 |
| `weight gain` | 152,321 | **4.05** | 3.41 | 3.96 |
| `fatigue` | 159,410 | **2.33** | 1.49 | 1.83 |
| `insomnia` | 155,798 | **2.20** | 1.67 | 1.89 |

- **Overall `has_side_effect_clean` check:** Reviews mentioning at least one tracked non-negated side effect (`n = 42,359`) averaged **6.74** vs. **7.09** for reviews without (`n = 117,139`) — a **−0.35 point** gap, reflecting that satisfied patients also report mild/manageable side effects.

## Recurring Complaint Themes (Bigrams, `rating <= 4`)
Using a custom stop-word list that **preserves negation terms and `"side"`** while removing conversational filler:
- **All low-rating reviews:** `side effects` (~8.2K) leads, followed by `mood swings` (~2.7K), `weight gain` (~1.9K), and `sex drive` (~1.8K), along with actionable negation phrases (`not recommend`, `not worth`, `not work`, `does not`).
- **Excluding `Birth Control`:** `side effects` (~6.2K) stays #1, while `mood swings` drops sharply from **#2 (~2,700) to #12 (~540)**, `sex drive` and `gained pounds` leave the top 15, and `weight gain` falls from **#3 (~1,900) to #8 (~630)** — confirming how strongly `Birth Control` skews unstratified text counts. Cross-therapy phrases include `blood pressure`, `not work`, `not worth`, `not recommend`, `panic attacks`, `yeast infection`, and `dry mouth`.
- **Discontinuation language (`stop(ped) taking` per 100 low-rating reviews, top 10 conditions):** Highest in `Bipolar Disorder` (**8.69%**, n=944), `Depression` (**7.52%**, n=2,007), and `Weight Loss` (**7.50%**, n=480); lower in `Birth Control` (**4.49%**, n=10,077), `Pain` (**3.46%**), and `Insomnia` (**3.30%**).

## Condition Spotlight: Depression (`drugs with ≥ 50 reviews`)
Global mean across **9,069** `Depression` reviews: **7.10 / 10**. Comparing raw mean vs. **95% CI** and **Bayesian-adjusted rating (`m = 100`)**:

| Drug | Reviews (`n`) | Raw Mean | 95% CI | Bayesian (`m=100`) |
|---|---:|---:|---:|---:|
| Tramadol | 52 | 9.29 | 8.94–9.63 | 7.85 |
| Alprazolam | 61 | 9.08 | 8.60–9.56 | 7.85 |
| Wellbutrin XL | 149 | 7.80 | 7.36–8.24 | 7.52 |
| Escitalopram | 380 | 7.61 | 7.34–7.89 | 7.51 |
| L-methylfolate | 66 | 8.06 | 7.35–8.77 | 7.48 |
| Citalopram | 388 | 7.57 | 7.30–7.84 | 7.47 |
| Remeron | 77 | 7.96 | 7.45–8.48 | 7.47 |
| Lamotrigine | 57 | 8.11 | 7.34–8.87 | 7.46 |

> **Clinical context note:** `Tramadol` (an opioid analgesic) and `Alprazolam` (a benzodiazepine anxiolytic) are **not** first-line antidepressants. Even after Bayesian smoothing pulls their scores down sharply (**9.29 → 7.85** and **9.08 → 7.85**), their small samples (`n=52`, `n=61`) likely reflect comorbid pain/anxiety relief, off-label use, or user-tagging inconsistencies rather than superior depression efficacy. Higher-volume antidepressants such as `Escitalopram` (`n=380`, CI **7.34–7.89**) and `Citalopram` (`n=388`, CI **7.30–7.84**) show much narrower uncertainty intervals.

## Limitations
- **Self-reported data & selection bias:** Reviews are unverified patient accounts that over-represent extreme experiences (`1` and `10` ratings).
- **No causality or formal signal detection:** Frequent co-mentions describe **recurring patient-reported complaint themes**, not causal drug–event proof or formal pharmacovigilance signals (which require disproportionality metrics such as PRR / ROR / EBGM).
- **Rating ≠ efficacy:** A 1–10 score blends perceived relief, side-effect tolerability, convenience, cost, and expectations.
- **Simple rule-based negation:** Regex lookbehinds catch immediately adjacent negations (`"no nausea"`), but miss multi-word patterns (e.g., `"did not experience any nausea"`).
- **Condition overlap in open bigrams:** Bigrams such as `blood pressure` or `panic attacks` can reflect the underlying condition rather than an adverse effect.
- **Holdout split untouched:** Only `drugsComTrain_raw.tsv` is analyzed; `drugsComTest_raw.tsv` is reserved for future modeling.

## Next Steps
1. Add **PRR / ROR** disproportionality scoring to test true drug–event association strength beyond raw frequencies.
2. Upgrade negation handling using dependency/scope NLP (`spaCy` + `negspacy`) and standardize drug names via **RxNorm / WHO ATC**.
3. Use the held-out `drugsComTest_raw.tsv` split for supervised classification benchmarking.

## Repository Structure
```text
pharma-pharmacovigilance-nlp-eda/
├── pharma_pharmacovigilance_nlp_eda.ipynb
├── LICENSE
└── [invalid URL]
