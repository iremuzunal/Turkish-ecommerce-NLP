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

## Limitations
- Duplicate checks cover exact matches only.
- Star ratings are a noisy proxy for sentiment.
