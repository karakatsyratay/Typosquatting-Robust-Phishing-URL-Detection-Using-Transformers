# Typosquatting-Robust Phishing URL Detection Using Transformers

## Goal

This project designs and evaluates a compact Transformer that detects phishing URLs using only the raw URL string. We test whether it stays accurate on domains not seen during training and on typosquatting URLs (e.g., `paypa1.com`, `g00gle.com`), compared with a TF-IDF baseline and a character-level CNN, using PR-AUC, F1, Recall and FPR under a leakage-free split.

## Datasets

1. **PhiUSIIL Phishing URL Dataset**: about 235K labeled legitimate and phishing URLs (main dataset).
2. **Typosquatting test set**: synthetic URLs generated from PhiUSIIL by character substitutions (e.g., `o` → `0`, `l` → `1`), used for robustness evaluation.

## Team

- Karakat Syratay
- Malika Zeinolla
