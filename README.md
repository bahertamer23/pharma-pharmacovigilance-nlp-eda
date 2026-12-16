# Pharmacovigilance & Patient Sentiment EDA 

## Project Overview
Exploratory Data Analysis (EDA) and text mining on **161,297 real patient drug reviews** from the **UCI ML Drug Review Dataset (Drugs.com)** to uncover adverse event signals, sentiment polarization, and drug performance across medical conditions.

---

## Data Cleaning & Feature Engineering (`Python / Pandas`)
- **Dataset:** `drugsComTrain_raw.tsv` (161,297 rows × 7 columns) loaded directly from the UCI ML Repository.
- **Data Hygiene:** Removed 899 rows with missing `condition` values and 900 corrupted HTML `</span>` condition entries (**159,498 clean reviews** retained), and unescaped HTML entities across review text.
- **Feature Engineering:** Extracted `review_year`, `word_count`, and `sentiment_category` (Negative `1–4`, Neutral `5–7`, Positive `8–10`).

---

## Key Analytical Findings
- **Adverse Event Extraction:** Quantified mentions of 6 core side effects (`weight gain`, `nausea`, `headache`, `insomnia`, `anxiety`, `fatigue`) across patient reviews.
- **Automated N-Gram Text Mining (`CountVectorizer`):** Extracted the top 15 recurring 2-word phrases (Bigrams) in negative reviews (`rating <= 4`), automatically uncovering major pharmacovigilance signals (`mood swings`, `sex drive`, `blood pressure`, `panic attacks`) and **treatment discontinuation** (`stopped taking` / `stop taking`), especially concentrated in oral contraceptives (`birth control`).
- **Condition Benchmarking (Depression):** Ranked medications with `>= 50` reviews by average patient rating and review volume to separate statistically reliable top performers from low-sample outliers.

---

## Tech Stack
- **Python:** `Pandas`, `NumPy`, `Scikit-learn` (`CountVectorizer`), `Matplotlib`, `Seaborn`, `html`
- **Environment:** Google Colab / Jupyter Notebook

---

## Repository Structure
- `pharma_pharmacovigilance_nlp_eda.ipynb` — Complete reproducible notebook (downloads the UCI dataset automatically on Run All)

## How to Run
Open `pharma_pharmacovigilance_nlp_eda.ipynb` in Google Colab or Jupyter and click **Run All** — the notebook automatically downloads and extracts the UCI dataset.
