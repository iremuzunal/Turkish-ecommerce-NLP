# Turkish E-commerce Review Rating Prediction

Predicting 1-5 star ratings from Turkish e-commerce reviews: a TF-IDF baseline first, then BERTurk, with error analysis.

**Status: In progress**

## Goal
Compare a classical baseline (TF-IDF + Logistic Regression) with a transformer model (BERTurk) on a 5-class rating task, and understand where and why models fail.

## Data
- **MüşteriYorumları** (part of the SentiTurca benchmark): about 104K reviews scraped from Hepsiburada and Trendyol, with 1-5 star labels.
- Splits: 73,920 train / 15,000 validation / 15,000 test (provided by the dataset).
- License: CC-BY-SA-4.0, as stated on the dataset card.
- Paper: "Introducing TrGLUE and SentiTurca" (arXiv 2512.22100).
- Source: https://huggingface.co/datasets/turkish-nlp-suite/MusteriYorumlari
- The raw data is not stored in this repo. The notebooks load it from Hugging Face.

## Data findings (EDA)
- Class distribution is skewed towards high ratings: 4 and 5 stars make up about 59% of reviews, and the three splits have nearly the same distribution.
- Reviews are short: mean 13 words, median 9. 472 training reviews have a single word.
- No exact duplicate reviews inside train, and no exact text overlap between train and validation or test.
- Labels are noisy. For example, some ratings reflect the reviewer's intent rather than the product, and 3-star reviews are often mixed. This limits the best possible score.

## Notes on Turkish text
Python's `lower()` does not handle Turkish `I` and `İ` correctly, so the preprocessing maps them manually before lowercasing.

## Reference
The SentiTurca dataset card reports accuracy 0.66 and F1 0.64 for BERTurk on this task. I use it only as a rough reference point.

## Plan
- [x] Load data and run EDA
- [ ] TF-IDF + Logistic Regression baseline (validation set)
- [ ] Error analysis
- [ ] BERTurk fine-tuning
- [ ] Final evaluation on the test set (once)
- [ ] Results and conclusions

## Baseline results (validation set)
TF-IDF (word 1-2 grams) + Logistic Regression:

| Metric | Value |
|---|---|
| Accuracy | 0.62 |
| Macro F1 | 0.59 |
| MAE | 0.49 |
| QWK | 0.78 |

- About 81% of errors are off by one star.
- The weakest class is 2 stars (F1 0.40), often confused with 1 and 3 stars.
- The test set has not been used yet.

## Error analysis (validation set)
Counts: 181 of 1,905 one-star reviews (9.5%) were predicted as 4-5 stars, and 88 of 4,231 five-star reviews (2.1%) were predicted as 1-2 stars.

I read a small sample of misclassified reviews (the first 8 from each of these two groups, plus 10 random two-star reviews) to see where the baseline struggled. This is qualitative and based on few examples.

- Some reviews started with praise but ended with a negative judgment, like "although high quality, I won't buy again."
- Others praised the product but complained about delivery or packaging.
- I also saw mistakes on reviews with typos, stretched spellings, idioms, or no obvious sentiment words.

A few ratings were hard to reconcile with the text. One five-star review described a broken product. In another review, the author said they took off two stars, which would suggest three stars, but the label is two stars. For some reviews, I found it hard to tell whether one or two stars was the better fit.

## Limitations
- Duplicate checks cover exact matches only.
- Star ratings are a noisy proxy for sentiment.
