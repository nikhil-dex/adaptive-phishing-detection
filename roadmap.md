# Adaptive Phishing Detection — Project Roadmap

## 1. Goal and scope

Build an email classifier that dynamically decides whether a cheap machine learning model is sufficient or a more expensive transformer should provide a second opinion. This is an ML internship portfolio project, not a production email gateway. Prioritize learning, reproducibility and evidence over UI development.

**Research question:** At an equal transformer invocation budget (initially 20% of emails), can a learned selector outperform uncertainty-based routing in phishing recall at a comparable false-positive rate?

**Hypothesis:** A selector using confidence and inexpensive email features may identify cases where a transformer is more useful than confidence alone. This is not a guaranteed improvement or a claim of research novelty.

## 2. Architecture

```mermaid
flowchart TD
    A[Email subject and body] --> B[TF-IDF and Logistic Regression]
    B --> C[Selector: confidence and cheap features]
    C -->|Keep| D[Fast model prediction]
    C -->|Escalate| E[Fine-tuned DistilBERT]
    D --> F[Final classification]
    E --> F
```

The selector must not require transformer inference to make its routing decision. Train both classifiers independently before training the selector.

## 3. Data sources

Start with the Phishing Email Curated Datasets collection on Zenodo: https://zenodo.org/search?q=Phishing%20Email%20Curated%20Datasets

- CEAS_08.csv: initial candidate for baseline experiments.
- Enron.csv and Nazario.csv: candidate additional sources for robustness tests.
- Verify exact download records, schema, licenses, provenance, class definitions and checksums before use. These have not yet been independently verified.
- If positive labels combine spam and phishing, call the task spam/phishing detection rather than claiming phishing-specific performance. Prefer verified phishing versus legitimate labels for the final study.
- Do not assume every source contains both classes or that source-specific artifacts generalize.
- Never open embedded links or execute attachments. Treat email text as untrusted data. Avoid publishing raw personal information or restricted datasets.

## 4. Stack and prerequisites

Python, Jupyter/Colab, pandas, NumPy, scikit-learn, PyTorch, Hugging Face Transformers, matplotlib and optionally seaborn. Optional Streamlit demo or FastAPI endpoint only after experiments.

Learn train/validation/test splits, class imbalance, precision/recall, confusion matrices, TF-IDF, logistic regression, probability calibration, tokenization, transformer fine-tuning, data leakage, and inference benchmarking.

## 5. Implementation roadmap

### Phase 1 — Data and EDA (2–4 days; difficulty 3/10)
- [ ] Download and document source, license, label mapping and dataset version.
- [ ] Inspect columns, missing values, label counts, lengths, duplicate messages and templates.
- [ ] Combine subject and body consistently; preserve meaningful URL and punctuation signals without visiting links.
- [ ] Group exact and near-duplicate emails before splitting; inspect source and time leakage.
- [ ] Create reproducible group-aware splits, e.g. 60% base training, 15% router training, 10% validation, 15% locked test. Adjust for class/group availability.
- [ ] Save split IDs, random seed and EDA plots.

Deliverable: data card and EDA notebook. Fit all learned preprocessing only on the appropriate training split.

### Phase 2 — Fast baseline (2–4 days; difficulty 3/10)
- [ ] Build scikit-learn Pipeline with TF-IDF and LogisticRegression.
- [ ] Compare word and character n-grams; tune regularization and class weights using grouped cross-validation within base training.
- [ ] Include majority-class baseline.
- [ ] Measure precision, recall, F1, PR-AUC, false-positive rate and latency.
- [ ] Inspect false positives and false negatives.
- [ ] Save fitted pipeline and configuration.

Deliverable: reproducible baseline training script and metrics.

### Phase 3 — Transformer (4–7 days; difficulty 6/10)
- [ ] Learn Hugging Face tokenization and fine-tuning.
- [ ] Start with distilbert-base-uncased and a binary classification head.
- [ ] Train on the same base training examples; use internal validation for checkpoint selection.
- [ ] Record max token length, truncation rate, batch size, learning rate, epochs and seed.
- [ ] Evaluate on the same held-out router-training examples as the fast model.
- [ ] Save model/tokenizer and record compute requirements.

Decision gate: count cases where DistilBERT fixes a fast-model error and cases where it breaks a correct prediction. If complementary gains are negligible, document that finding before investing further in routing.

### Phase 4 — Confidence cascade (2–3 days; difficulty 4/10)
- [ ] Calculate uncertainty as 1 - max predicted class probability (or distance from the decision threshold).
- [ ] Route the most uncertain examples to DistilBERT.
- [ ] Compare 0%, 5%, 10%, 20%, 50% and 100% escalation budgets.
- [ ] Tune deployable routing thresholds on validation only; report realized test escalation rates.
- [ ] For offline equal-budget comparison, rank each held-out batch by routing score without using its labels.

### Phase 5 — Learned selector (4–7 days; difficulty 8/10)
Run frozen base models on the separate router-training split. For each email, construct a routing target from true label and both predictions:

| Fast correct | Transformer correct | Net benefit of escalation |
| --- | --- | --- |
| Yes | Yes | 0 |
| No | Yes | +1 |
| Yes | No | -1 |
| No | No | 0 |

- [ ] Start with a logistic regression selector predicting whether the transformer fixes a fast-model mistake.
- [ ] Improve by predicting both correction and regression probabilities; rank by their difference, or use a regression model predicting net benefit.
- [ ] Optional cost-sensitive benefit: weight missed phishing and false alarms differently using a predeclared cost function.
- [ ] Features: fast-model probability, margin, subject/body length, URL count, digit ratio, punctuation counts and other inexpensive text statistics.
- [ ] Never use true labels, transformer predictions, dataset source shortcuts or future information as inference features.
- [ ] Compare logistic regression and random forest; calibrate if useful.
- [ ] Select features and thresholds on validation, then freeze all decisions.
- [ ] Optional advanced approach: grouped out-of-fold base predictions to create more router-training examples. Do not train the router on in-sample base predictions.

### Phase 6 — Final experiments (3–5 days; difficulty 7/10)
- [ ] Evaluate all frozen approaches on the same locked test set.
- [ ] Compare majority baseline, fast-only, transformer-only, random routing, confidence routing and learned routing.
- [ ] Add an oracle routing upper bound using true labels for analysis only, never deployment.
- [ ] Compare phishing recall at matched or comparable false-positive rates and equal transformer budgets.
- [ ] Report precision, recall, F1, PR-AUC where meaningful, confusion matrices, escalation rate, corrections and regressions.
- [ ] Measure end-to-end p50/p95 latency, throughput and memory on identical hardware; include tokenization and selector overhead, warm-up and batch settings.
- [ ] Plot recall/F1 versus escalation rate and latency; use grouped bootstrap confidence intervals where feasible.
- [ ] Test source-held-out or temporal generalization if metadata and label compatibility permit.
- [ ] Perform feature ablation and error analysis. Report negative results honestly.

### Phase 7 — Documentation and optional demo (2–4 days)
- [ ] Write README with motivation, setup, architecture, data instructions, commands, results and limitations.
- [ ] Pin dependencies and record seeds, dataset versions and hardware.
- [ ] Add tests for preprocessing, routing and inference; avoid committing large models or raw data.
- [ ] Optional: Streamlit text input displaying label, confidence and chosen route, or FastAPI POST /predict.
- [ ] Do not add authentication, databases or a complex frontend unless a later goal requires them.

Estimated total: 3–5 weeks of part-time learning, depending on GPU access and debugging. Estimates are not deadlines.

## 6. Approaches and comparison plan

| Approach | Routing policy | Purpose |
| --- | --- | --- |
| A | Fast model only | Cheap baseline |
| B | DistilBERT only | Expensive baseline |
| C | Random routing | Budget-matched control |
| D | Confidence-based routing | Strong simple cascade |
| E | Learned selector | Main research experiment |
| F | Oracle | Diagnostic upper bound only |

For a budget of 20%, exactly 20 out of 100 emails can be escalated in an offline batch comparison. A streaming threshold may not achieve exactly 20%; report the observed rate rather than hiding the difference.

Expected latency approximately equals fast-model latency + selector overhead + escalation rate × transformer latency, but measure actual latency rather than relying on this approximation.

Success means a defensible comparison, not necessarily a win for the learned selector. If the confidence rule wins, explain why and prefer the simpler design.

## 7. Proposed repository structure

```text
adaptive-phishing-detection/
  roadmap.md
  README.md
  requirements.txt
  .gitignore
  data/README.md
  notebooks/
    01_eda.ipynb
    02_baseline.ipynb
    03_transformer.ipynb
    04_routing.ipynb
  src/
    preprocess.py
    train_baseline.py
    train_transformer.py
    train_selector.py
    evaluate.py
    predict.py
  configs/
  tests/
  reports/
  models/           # ignored; store artifacts externally
  app/              # optional
```

This is a proposed structure, not files that already exist.

## 8. Learning references

- scikit-learn text feature extraction: https://scikit-learn.org/stable/modules/feature_extraction.html
- scikit-learn model evaluation: https://scikit-learn.org/stable/modules/model_evaluation.html
- Hugging Face text classification: https://huggingface.co/docs/transformers/tasks/sequence_classification
- DistilBERT paper: https://arxiv.org/abs/1910.01108
- PyTorch tutorials: https://pytorch.org/tutorials/

Related work to verify: the earlier project discussion mentioned a paper titled *Classical-First Selective Cascades for Resource-Constrained Phishing Email Detection*. Its bibliographic details and findings have not been verified; do not cite it as established evidence until confirmed. Search for selective classification, classifier cascades, learning to defer and phishing email detection.

## 9. Interview preparation

Be ready to explain why TF-IDF is a strong baseline, how DistilBERT differs, why accuracy alone is insufficient, how selector labels are created, how leakage is prevented, how equal-budget comparisons work, and what the error analysis revealed. Explain why a simpler confidence cascade may be preferable.

For an ML internship, notebooks, reproducible training code and a clear experimental report are sufficient. If presenting an end-to-end demo, explain that the API receives email text, runs the fast classifier, routes when beneficial and returns the final prediction.

Potential resume bullet (fill in measured results only after completion): Built and evaluated an adaptive phishing email classification cascade using TF-IDF, logistic regression and DistilBERT; compared learned and confidence-based routing under matched inference budgets.

## 10. Start here

Complete Phase 1 before implementing the transformer or selector. The first concrete task is to verify and download the CEAS_08 dataset, inspect its label definitions and build the EDA notebook. Learn each phase rather than copying a finished implementation.
