# Adaptive Phishing Detection — Project Roadmap

## 0. Live project state — read this first

This file is the persistent project handoff and source of truth for the plan. Keep it updated as work progresses, so a new ChatGPT conversation can resume without relying on chat history.

### Instructions for ChatGPT / future contributors

1. At the beginning of each session, fetch the latest roadmap.md from the repository's default branch and inspect relevant actual files, commits and experiment artifacts. Do not assume the roadmap is up to date if repository evidence disagrees.
2. Read the current state, next action, dataset registry, decisions and relevant phase checklist before proposing work.
3. Continue the next unfinished task unless the user requests a different task. Teach the concepts and explain implementation choices; this is a learning-first ML project. Do not implement the entire project at once.
4. Before modifying files, check existing contents and preserve unrelated work. Keep the agreed architecture and stack unless the user approves a material change. Frontend/backend are optional.
5. At the end of each work session, update this file on the same working branch as the work (or the default branch for documentation-only sessions, when authorized). Update the current state, checklist, data registry, implementation inventory, experiments, blockers and next action as applicable. Append a dated session log entry. If work is local or unmerged, label it accordingly; do not claim it is on main.
6. Mark tasks complete only when evidence exists. Distinguish implemented, tested, trained, evaluated and merged. Never invent dataset counts, metrics, tests or results. Record failures and negative results too.
7. If GitHub access is unavailable, ask for the latest roadmap or relevant files and provide a handoff update the user can save. Do not pretend to have read or updated the repository.

### Current checkpoint (2026-12-11)

| Field | Current value |
| --- | --- |
| Active phase | Phase 3 — Transformer preparation |
| Status | First baseline trained, validation error examples reviewed, fitted pipeline saved locally and reload smoke test passed per user report |
| Last completed task | User confirmed saving Logistic Regression pipeline locally |
| Next task | Load base training and validation data in 05_distilbert.ipynb, verify imports, inspect tokenizer outputs and memory; refit Logistic Regression and fine-tune DistilBERT on the same base-training subset |
| Next deliverable | data/README.md and initial EDA notebook |
| Implementation progress | 0 of 7 implementation phases confirmed complete |
| Training / experiments | Baseline trained locally and saved per user report; validation accuracy 97.95%, phishing recall 96.34%; no test evaluation |
| Blockers | Dataset license/version and local saved artifacts not yet verified; original labels accepted as supplied; near-duplicate/campaign leakage not assessed |

### Next session: concrete steps

- [x] Find the authoritative Zenodo dataset record and record its DOI, version and license; record file checksum.
- [ ] Record Kaggle dataset source, version, license and label description in `data/README.md`; treat labels as supplied by the dataset author and state this limitation in the project README.
- [x] Complete initial EDA of the selected Kaggle candidate; preserve the original text and use URL patterns only as exploratory features for now.
- [x] Confirm observed CEAS_08 columns; label semantics still need authoritative confirmation.
- [ ] Choose a local Python environment or Colab with the user; document setup.
- [ ] Record local file path and calculate checksum; user has loaded the CSV locally, but exact path/checksum not supplied.
- [x] Capture full body/subject length summaries.
- [x] Run label-by-URL crosstab and inspect safe, redacted examples from each label.
- [x] Count duplicate excess rows and deduplicate exact text: 563 removed, no conflicting groups.
- [x] Exclude one 17,036,692-character safe record using a practical >1,000,000-character cutoff; parsing origin not verified.
- [ ] Save prepared split files and document `notebooks/03_phishing_dataset_kaggle.ipynb` (local notebook path surfaced by browser tab) and `data/README.md`; record cleaning counts and limitations.
- [ ] Update this checkpoint and Phase 1 checklist with verified findings and the next unfinished action.

After the remaining basic cleaning decisions, proceed to the baseline. Keep the test set held out and avoid duplicate-text leakage. This is a practical resume project: document known limitations instead of spending excessive time trying to create a perfect research corpus.

### Milestone tracker

| Milestone | Status | Evidence |
| --- | --- | --- |
| Repository and planning | Done | roadmap.md; initial commit 9f66544119549bd55a3011d1a1da8b3afab5977a |
| Phase 1: Data and EDA | Local data checks passed; persistence pending | User-reported 17,534 rows and zero exact overlap; see final Phase 1 report |
| Phase 2: Fast baseline | First V1 baseline saved locally | Validation and error review completed; reload verification, optional baseline comparisons and latency pending |
| Phase 3: Transformer | Next | Set up DistilBERT after baseline reload check and independent selector-data plan |
| Phase 4: Confidence cascade | Not started | — |
| Phase 5: Learned selector | Not started | — |
| Phase 6: Final experiments | Not started | — |
| Phase 7: Documentation/demo | Not started | — |

### Dataset registry — actual usage, not just candidates

| Dataset | Role | Status | Record/version/license | Rows / labels / checksum | Local path |
| --- | --- | --- | --- | --- | --- |
| Kaggle `Phishing_Email.csv` | **Primary practical dataset** | Selected by user; EDA in progress | Kaggle dataset `subhajournal/phishingemails`; license/version still to be recorded from dataset page | 18,650 raw rows; 17,534 final rows (10,978 safe, 6,556 phishing); see final report for exclusions | User local path not recorded |
| CEAS_08.csv | Earlier exploratory candidate / backup | EDA performed; not selected as primary | Zenodo record 8339691, v1 (2023-09-13), CC BY 4.0; MD5 published: 1f0d59191eec892a709995d48cd8decb | 39,154 rows; labels 1: 21,842, 0: 17,312; user has not supplied local checksum | Exact path not independently verified |
| Enron.csv | Possible robustness data | Candidate only | Pending | Pending | Pending |
| Nazario.csv | Possible phishing data | Candidate only | Pending | Pending | Pending |

**Datasets explored (user-reported):** CEAS_08.csv and Kaggle `Phishing_Email.csv`. **Selected primary dataset:** Kaggle `Phishing_Email.csv` for a practical resume project. CEAS_08 is retained as an alternative/reference only. No model training yet. When data is used, record exact source URL/DOI, version, license, raw and cleaned counts, class mapping, exclusions, checksum, preprocessing, split manifest and seed. Keep raw data out of Git unless explicitly permitted.

### Initial dataset inspection (user-reported; updated 2026-12-07)

User-reported local notebook output: shape (39154, 7); columns sender, receiver, date, subject, body, label, urls. Missing receiver: 462; subject: 28; all other columns: 0. Label and urls are int64; remaining columns are object. Label 1: 21,842 (55.78%); label 0: 17,312 (44.22%). Label mapping supported by authors' ICMI 2024 Table I: 0 = legitimate (17,312), 1 = scam/phishing (21,842). Authors define `urls` as binary URL presence: 1 = one or more URLs in body; 0 = none. The positive class is the paper's scam/phishing operational class, not necessarily narrowly defined credential-theft phishing in every example. Initial plan: subject and body as text features; exclude sender/receiver from baseline, retain date for leakage analysis. Do not delete duplicates before inspecting groups and conflicting labels. Next run duplicate counts (all columns, body, subject/body), urls value counts and grouped summary, text length summaries and class count plot. User additionally filled 28 missing subject values with empty strings in the local DataFrame (whether this is saved in a notebook/file is not independently verified). Exact duplicate counts reported: full rows 0, body 0, subject+body 0. `urls` values: 1 = 26,232; 0 = 12,922. By label, mean `urls`: label 0 = 0.655210; label 1 = 0.681668. This suggests a binary flag and only a small difference in URL prevalence; verify its definition in source metadata before using it. User created `body_length` and `subject_length`. Full grouped statistics now reported: label 0 body length mean 2542.19, median 1252, Q1 709, Q3 2468, max 143996; subject mean 48.08, median 45, Q1 33, Q3 61, max 268. Label 1 body mean 801.38, median 278, Q1 160.25, Q3 566, max 10782; subject mean 31.61, median 27, Q1 20, Q3 40, max 285. Both groups have 17,312 and 21,842 observations respectively. Label 0 messages are substantially longer in this dataset; label semantics remain unverified, so do not interpret this as a phishing-vs-legitimate behavioral conclusion yet. Long-tail body lengths suggest inspect extreme records and consider truncation/token limits later. No duplicate removal or model training confirmed.

### Implementation and artifact inventory

| Path or artifact | Status | Verification |
| --- | --- | --- |
| roadmap.md | Created and maintained | Initial commit recorded above |
| data/README.md | Planned | Not verified present |
| notebooks/01_eda.ipynb | Initial local inspection reported | User supplied outputs; notebook file/commit not independently verified |
| Training scripts, models, splits, reports and demo | Planned | No implementation confirmed |

Update with actual file paths, purpose, commands to reproduce, artifact locations, test status and commit/PR references. The proposed repository structure below is not evidence of implementation.

### EDA follow-up results (user-reported)

- Exact duplicate full rows: 0; duplicate body: 0; duplicate subject+body: 0.
- Missing subject values: filled with empty strings in the user's working DataFrame (28 records originally).
- `urls`: 1 = 26,232; 0 = 12,922. Mean by label: label 0 = 0.655210; label 1 = 0.681668. User-reported row-normalized crosstab: label 0 no URL 34.48%, URL 65.52%; label 1 no URL 31.83%, URL 68.17%. Difference in URL prevalence is only 2.65 percentage points. Treat as a binary indicator provisionally; authoritative definition pending.
- Body/subject length columns created locally. Label 0: body mean 2542.19, median 1252, Q1 709, Q3 2468, max 143996; subject mean 48.08, median 45, Q1 33, Q3 61, max 268. Label 1: body mean 801.38, median 278, Q1 160.25, Q3 566, max 10782; subject mean 31.61, median 27, Q1 20, Q3 40, max 285. Label 0 messages are markedly longer in this dataset. Labels are authors-defined legitimate vs scam/phishing; this difference is descriptive of this curated corpus, not a universal property of phishing.

- User inspected three examples per class. Label 0 examples included SquirrelMail/Python/Perl mailing-list messages; label 1 examples included commercial promotions and a CNN Daily Top 10 newsletter. This raises a possible noisy-label / spam-versus-phishing distinction; examples alone do not establish label semantics. Do not relabel based on intuition; verify source annotations and document any label-quality audit.

The user-provided examples include a CNN Daily Top 10 newsletter in label 1 and technical mailing-list messages in label 0. This warrants an audit but does not prove a labeling error. The Zenodo record and its cited 2024 papers are the dataset provenance references. Although reported class counts match the user's CSV, do not assume this alone proves the exact numeric label mapping or that every positive example is narrowly phishing. Verify the paper's full methodology/codebook and inspect source annotations. A newsletter that the user considers unimportant is not automatically phishing; do not silently relabel it. Sources: https://doi.org/10.1109/ICMI60790.2024.10585821 and https://zenodo.org/records/8339691.



### Second dataset candidate EDA — Kaggle Phishing Email Dataset (2026-12-08)

User-reported inspection of `Phishing_Email.csv`: shape 18,650 x 3; columns `Unnamed: 0`, `Email Text`, `Email Type`; 16 missing email texts; 0 missing labels. Counts: Safe Email 11,322 (60.71%), Phishing Email 7,328 (39.29%). Full-row duplicates 0; duplicate email-text rows reported 1,112. A group-level check found **1 conflicting duplicate-text group** (at least one identical text occurs with multiple labels); exact rows/text and count of affected records not yet inspected. Do not deduplicate until this conflict is reviewed.

User-reported length stats: phishing email text count 7,312, mean 1,613.92 chars, median 732, max 129,635; safe count 11,322, mean 3,493.01 chars, median 994.5, max 17,036,692. Word-count mean: phishing 301.85, safe 685.87; maxima 11,625 and 3,527,576 respectively. Extreme maxima require inspection for malformed/concatenated data and parsing artifacts before tokenization.

URL regex findings (heuristic, not exhaustive): URL-present proportion phishing 11.16%, safe 29.70%; average regex URL count phishing 0.2893, safe 1.0148. Pattern prevalence by class: HTTP phishing 10.78%, safe 27.50%; HTTPS phishing 2.12%, safe 5.31%; WWW phishing 6.21%, safe 19.13%; IP-based URL phishing 1.36%, safe 0.03%. Pattern counts can overlap. The regex does not prove a URL is clickable or malicious and may miss bare/obfuscated/HTML-encoded forms. Unexpectedly higher ordinary URL prevalence in safe emails is plausible for newsletters and mailing lists; IP URL prevalence is higher in phishing, but absolute prevalence is low. No causal or standalone predictive claim.

**Decision:** The user selected this Kaggle dataset as the primary dataset for the practical resume project. Its Kaggle provenance/license and precise label-generation details still need to be recorded where readily available; accept the supplied two labels for the project and disclose limitations. Do not delay implementation for exhaustive dataset research. Keep CEAS_08 as a backup/reference and do not combine datasets at this stage.



### Second candidate EDA follow-up — duplicate-group and long-record inspection (user-reported; 2026-12-08)

The user confirmed: 533 literal `empty` strings (not empty strings), 16 NaN values, and 0 actual empty strings. The 533 placeholder rows split into 335 Phishing Email and 198 Safe Email. The user created `df_clean` by excluding these 533 literal `empty` rows and 16 NaN-text rows, preserving raw `df`; user-reported cleaned shape is (18,101, 12), where 12 columns include derived EDA features. After filtering, there are 474 exact duplicate-text groups and 0 groups with conflicting labels. The 474 is a count of repeated-text groups, not the number of duplicate rows; duplicate excess-row count is still unknown. Because all repeated texts share one label within each group, this is not a label-conflict issue. Keep groups together in train/validation/test splits to prevent leakage; decide later whether to deduplicate within training to avoid overweighting repeated messages. Preserve raw dataset and record cleaning transformations.

Top five long-record previews reported: largest is Safe Email, 17,036,692 chars, begins with `0,"Subject: great part-time or summer job ...`; other examples include safe weblog/newsletter text (194,978 chars), a Phishing Email with MIME headers and GB2312 encoded content (129,635 chars), safe Enron/news digest text (120,761 chars), and safe Yahoo Groups newsletter text (107,989 chars). The largest record's CSV-like prefix and extraordinary size strongly suggest a malformed/concatenated record or parsing artifact, but verify before excluding. Other long examples are historical email threads/newsletters and may be legitimate long messages.

Next checks: (1) count duplicate excess rows and inspect representative repeated-text groups; (2) group identical email texts together when splitting; (3) inspect original CSV row/quoting for the 17M record if possible; (4) count records above length thresholds and inspect representative samples; (5) retain raw data and log all exclusions. Do not deduplicate or remove outliers until these checks are complete.

### Final Phase 1 report (2026-12-09; user-reported local run)

Raw 18,650 rows, 3 columns. Excluded 16 missing texts, 533 literal `empty` placeholders, 3 whitespace-only texts, 563 excess exact duplicate rows (473 repeated groups, 1,036 rows in those groups, zero conflicting-label groups after filtering), and one safe record of 17,036,692 characters using >1,000,000-character threshold. Total removed 1,116; final shape (17,534, 14), retention 94.02%. Labels: safe=0 (10,978; 62.61%), phishing=1 (6,556; 37.39%). Zero missing values and exact duplicate texts. Raw CSV retained. Candidate features: email_length, word_count, url_count, contains_url, http, https, www, ip_url, digit_ratio, special_char_ratio, uppercase_ratio. Heuristic URL detection is not exhaustive. Phishing/safe median lengths 764/1,021 chars, URL prevalence 11.44%/30.32%, IP URL prevalence 1.40%/0.03%. Initial split counts: train 12,273 (7,684 safe, 4,589 phishing); validation 2,630 (1,647 safe, 983 phishing); test 2,631 (1,647 safe, 984 phishing). Seed 42, stratified, all three pairwise exact text overlaps zero. These are local user-reported checks, not independently executed or committed data. Save local artifacts and verify dataset source/license before distributing any data. For selector training, reserve a separate portion of training data before base models fit, or generate out-of-fold predictions; do not train selector on validation/test predictions used for final tuning/evaluation. No model training yet.

### Phase 2 baseline — first validation run (user-reported; 2026-12-09)

Notebook: `04_logistic_regression.ipynb`. Pipeline: `TfidfVectorizer(max_features=100000, ngram_range=(1,2), min_df=2, sublinear_tf=True)` followed by `LogisticRegression(max_iter=1000, random_state=42)`. Fitted on 12,273 training rows; evaluated on 2,630 validation rows. Target mapping: 0=Safe Email, 1=Phishing Email.

Reported classification metrics: safe precision 0.98, recall 0.99, F1 0.98 (support 1,647); phishing precision 0.98, recall 0.96, F1 0.97 (support 983); accuracy 0.98; macro and weighted F1 0.98. Confusion matrix (true rows, predicted columns; labels [0,1]): `[[1629, 18], [36, 947]]`. Thus TN=1,629, FP=18, FN=36, TP=947; phishing recall from counts = 947/983 = 96.34%; 36 phishing emails missed; 18 safe emails flagged as phishing; accuracy = 2,576/2,630 = 97.95%. These are validation metrics only, not test results. High performance should be treated cautiously until error analysis and external/source-aware evaluation; dataset artifacts or overlap beyond exact duplicates may inflate scores.

Next: inspect false negatives and false positives, preferably sorted by predicted phishing probability; save model and vectorizer together as the fitted sklearn Pipeline; compare word-only, word+char features and regularization without touching test set. No test evaluation yet.



### Baseline error analysis — first validation examples (user-reported; 2026-12-09)

The user inspected the 10 lowest-confidence false negatives and 10 highest-confidence false positives from the validation set. False negatives: 36 total; sample previews include event/exhibition promotion (Hotel Show), Ford military offer, document-related thread, museum/faculty discussion, unsolicited commercial/project message, mixed/unclear text, Windows update-like message, forwarded message, and Industrial Linux newsletter. False positives: 18 total; sample previews include subscription/opt-in message, Compaq scanner promotion, discount certificate, Energy News Live newsletter, CDNow order confirmation, conversational reply, and other mixed messages.

Initial interpretation: errors appear to include promotional, newsletter, mailing-list and transactional content on both sides. This may reflect overlap in language/content and possible ambiguity/noise in dataset labels. These snippets are truncated; do not relabel any examples based only on previews. Inspect full messages safely and record a human-readable error category (e.g. marketing/newsletter, transactional, mailing list, suspicious solicitation, credential lure, unclear) while preserving the dataset's original label. The false-negative examples have predicted phishing probabilities around 0.256–0.337; false positives around 0.598–0.939. Current threshold is the default 0.5.

Next: inspect complete redacted examples; summarize common words/phrases and error categories; test threshold/precision-recall trade-off on validation only after error review. Do not tune threshold on test data. DistilBERT comparison later should check which of these fast-model errors it fixes versus introduces.



### Expanded validation error review — uploaded examples (user-provided; 2026-12-09)

Reviewed five false negatives and five false positives from the user's uploaded Pasted text(4).txt excerpt. False negatives (actual phishing, predicted safe) include a hotel exhibition promotion, Ford military vehicle sales offer, short 'your document please read attached file' lure, a museum/legal-text message, and an unusual wealth/business opportunity solicitation. False positives (actual safe, predicted phishing) include opt-in Motley Fool investment newsletters, Compaq scanner/product promotion, Foot Locker discount coupon, and Energy News Live registration/welcome messages.

Interpretation: the classifier appears to learn promotional/marketing/urgency/investment vocabulary. Such wording appears in both classes. Some positive-class examples look like bulk commercial spam or suspicious solicitation rather than clearly demonstrated credential theft or impersonation; some safe examples are marketing/newsletter messages. This suggests the dataset's class distinction may be broader/noisier than strict phishing vs legitimate. It does not prove any individual label is wrong: full context, headers, links and source annotations are unavailable in the excerpts. Preserve original labels; do not manually relabel based on these previews. For the portfolio project, disclose the dataset limitation and categorize errors for discussion.

Suggested error categories for manual review: (1) commercial promotion/newsletter, (2) transactional/registration confirmation, (3) suspicious attachment/document lure, (4) fraudulent solicitation/business opportunity, (5) ordinary discussion/news digest, (6) unclear. Do not open links or attachments. Continue with additional error analysis and model comparison; compare DistilBERT's corrections and regressions against this baseline.

### Baseline persistence (2026-12-11)

User confirmed saving the fitted sklearn pipeline locally (expected path `models/logistic_regression_pipeline.pkl` from preceding instructions). File not independently inspected; reload/smoke test pending. Current baseline used all 12,273 training rows, so those in-sample predictions must not be used as selector supervision. Before final comparison, reserve a stratified router-training subset from the training partition and refit both base models on the remaining subset, or use out-of-fold predictions. Keep validation for tuning and test locked. Optional baseline tuning and latency measurements remain open.

### Baseline reload smoke test (2026-12-11)

User reported successful reload and inference: meeting agenda example predicted safe (phishing probability 0.132); urgent password verification example predicted phishing (0.9018). These are illustrative smoke tests, not evaluation metrics. Proposed next step: stratified 80/20 subdivision of original 12,273 training rows (seed 42) for base-model fitting and independent selector supervision; validation and test remain unchanged. Partition creation and saving now confirmed by user; refitting pending.

### Independent selector partition (2026-12-11)

User confirmed saving base_train.csv and selector_train.csv locally. Selected notebook output: base training (9818, 14), safe 6147, phishing 3671; selector training (2455, 14), safe 1537, phishing 918. Original validation and test remain unchanged. Next: check device/dependencies, learn DistilBERT tokenization, refit Logistic Regression on base_train and train DistilBERT using the same subset. No transformer training confirmed. Verify exact overlap when loading partitions; keep test locked.

### Transformer environment (2026-12-11; user-reported)

New `.venv312` Jupyter kernel verified: Python 3.12.16, PyTorch 2.15.0, MPS available True, interpreter in project `.venv312/bin/python`. Existing Python 3.9 environment retained. Next: verify remaining imports, inspect pretrained tokenizer outputs and hardware memory before choosing batch size. No transformer fine-tuning yet.

### Experiment register

No experiments have been run or verified yet. For every run record: run ID/date, commit, dataset version and split IDs, model/configuration, seed, hardware, training command, metrics, latency, escalation budget, artifact path and interpretation. Keep validation and locked test results separate.

### Project target and dataset decision (user decision, 2026-12-08)

The objective remains **binary phishing-vs-legitimate email detection**. For this normal resume project, the user prefers a practical dataset that works over an exhaustive search for a theoretically perfect corpus. **Use Kaggle `subhajournal/phishingemails` (`Phishing_Email.csv`) as the primary dataset**, with its supplied `Phishing Email` and `Safe Email` categories. Map `Phishing Email` to 1 and `Safe Email` to 0 in our own documented preprocessing, without silently changing source labels. Clearly state that labels are accepted as provided and that some borderline spam/promotional examples may exist; do not claim independently verified ground truth. Keep CEAS_08 as an explored backup/reference, not the primary dataset. Do not build a custom Nazario+Enron corpus at this stage. Preserve raw files, document exclusions, deduplicate exact repeated text before splitting (or use grouped splits), and keep a held-out test set. The original architecture remains TF-IDF + Logistic Regression, DistilBERT, confidence routing and a learned selector. Avoid unnecessary perfectionism, but keep the workflow reproducible and honest.

### Decision log

| Decision | Status / rationale |
| --- | --- |
| ML-first internship project | Agreed; prioritize learning and evaluation over UI |
| TF-IDF + Logistic Regression and DistilBERT | Planned baseline pair |
| Learned selector vs confidence routing | Core research question; no assumed winner |
| 20% escalation budget | Initial proposed comparison point; also sweep budgets |
| Group-aware data splits | Planned to prevent duplicate/template leakage |
| Frontend/backend | Optional after ML experiments |
| Dataset selection | Kaggle `Phishing_Email.csv` selected as primary for practical resume project; limitations documented |

### Session history (append, do not overwrite)

| Date | Completed / changed | Evidence | Remaining / next |
| --- | --- | --- | --- |
| 2026-12-05 | Created project roadmap | Initial commit 9f66544119549bd55a3011d1a1da8b3afab5977a | Verify CEAS_08 and start EDA |
| 2026-12-05 | Added persistent handoff, trackers and update protocol | Prior roadmap revision | Phase 1 next |
| 2026-12-05 | Initial CEAS_08 inspection completed locally | User-reported shape, schema, missingness and label counts | Duplicate analysis, urls semantics, text lengths, provenance and label verification |
| 2026-12-07 | Duplicate and URL EDA; filled missing subjects; created length features; captured complete length summaries | User-reported notebook outputs | Verify label and URL semantics; inspect extreme lengths and near-duplicates/templates |
| 2026-12-07 | URL-by-label crosstab and six example emails reviewed | User-reported outputs; URL prevalence 65.52% vs 68.17%; sample content categories recorded | Investigate label quality and source definitions; inspect extreme-length records and templates |
| 2026-12-07 | Reviewed the supplied Zenodo description and original paper citations; checked accessible paper abstracts/excerpts | Zenodo record 8339691; ISDFS DOI 10.1109/ISDFS60797.2024.10527344; ICMI DOI 10.1109/ICMI60790.2024.10585821 | Confirm CEAS_08 label mapping and `urls` definition from primary paper/codebook/source data |

| 2026-12-09 | Phase 1 single-cell cleaning, features and stratified splits passed locally; user saved cleaned/train/validation/test CSVs | User-reported final report: 17,534 rows, 11 features, zero missing/duplicates/exact split overlaps | Baseline notebook created; verify data loading and train TF-IDF + Logistic Regression |

| 2026-12-11 | User confirmed baseline model saved locally | Expected `models/logistic_regression_pipeline.pkl`; not independently verified | Reload smoke test; prepare independent router training and DistilBERT |

| 2026-12-11 | Baseline reload smoke test passed | User-reported two predictions | Prepare independent selector partition and DistilBERT |

| 2026-12-11 | Base and independent selector training partitions saved locally | User report and notebook selection: 9,818 and 2,455 rows | Device check, tokenizer setup and base-model refit |

| 2026-12-11 | Python 3.12 transformer kernel and Apple MPS verified | User-reported Python 3.12.16, torch 2.15.0, MPS True | Tokenizer setup, memory check, base-model training |

For future entries include commands run, outcomes, files changed, unresolved issues and exact next action. Update the checkpoint above rather than leaving stale summaries.

---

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
- [x] Inspect columns, missing values, label counts, lengths and exact duplicate messages (template inspection deferred).
- [x] Preserve Kaggle Email Text as supplied (no separate subject column); extract heuristic URL and punctuation features without visiting links.
- [x] Remove exact duplicate texts before splitting; zero exact overlap confirmed. Near-duplicate, source and temporal leakage remain limitations.
- [x] Create stratified 70/15/15 development/test partition, seed 42; exact overlap zero. Before base training, subdivide the 70% training partition into base fitting and held-out selector training (or use out-of-fold predictions); use validation for tuning and keep test locked.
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

## 10. Initial starting point (historical; use live checkpoint above for current work)

Complete Phase 1 before implementing the transformer or selector. The next concrete task is to persist the selected Kaggle dataset splits and begin the baseline using an independent selector-training partition. Learn each phase rather than copying a finished implementation.


### Practical project scope note (2026-12-08)

The user explicitly chose a pragmatic resume-project approach: use available data and tools that work; do not over-engineer dataset curation or pursue strict research-grade perfection. This does not mean hiding limitations or fabricating quality claims. Prefer a simple reproducible pipeline, transparent cleaning decisions, fair train/test separation and clear metric reporting. Do not change the project's objective or model-selection architecture.

| 2026-12-09 | Created `04_logistic_regression.ipynb` and loaded train/validation CSVs locally | User report in chat; train 12,273, validation 2,630, test 2,631 | Train first TF-IDF + Logistic Regression baseline |
| 2026-12-09 | Trained and evaluated first TF-IDF + Logistic Regression baseline | User-reported validation report and confusion matrix: [[1629,18],[36,947]], accuracy 97.95%, phishing recall 96.34% | Error samples reviewed; categorize full examples, save pipeline and compare baseline variants |
| 2026-12-09 | Reviewed 10 sample false negatives and 10 sample false positives | User-provided previews; promotions/newsletters/transactional content appear among both error types | Audit full examples and preserve source labels; evaluate threshold trade-offs on validation |
| 2026-12-09 | Reviewed uploaded detailed previews of five false negatives and five false positives | Pasted text(4).txt; commercial promotions, newsletter/registration emails, document lure and solicitation observed | Preserve labels; document dataset ambiguity; continue error analysis and compare DistilBERT |
