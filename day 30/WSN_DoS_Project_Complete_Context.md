# WSN-DoS-Detection-ML — Complete AI Project Context

> **Purpose:** Upload this file to an AI assistant to establish the context of this M.Tech project. This is a context handoff compiled from prior project discussions, **not** a source-code audit. Exact details marked *verify* must be checked against the current repository, original paper, and result files.
>
> **Context compiled:** 4 November 2026.

## 1. Project identity and objective

- **Project:** WSN-DoS-Detection-ML — Machine-learning detection of denial-of-service attacks in wireless sensor networks.
- **Academic setting:** M.Tech in Computer Network Engineering, UVCE, Bengaluru.
- **Base paper:** *Detection of Denial-of-Service Attack in Wireless Sensor Networks: A Lightweight Machine Learning Approach* (IEEE, 2023; verify full bibliographic metadata against the PDF).
- **Primary objective:** Reproduce the base paper's lightweight ML detection experiments on WSN-DS, rigorously evaluate generalization, and develop an original, defensible extension for an M.Tech dissertation and potential research publication.
- **Implementation environment:** Python, VS Code; an interactive web dashboard has been developed/discussed for displaying results, plots, metrics, and model comparisons. Its current framework, filenames, and operational state should be verified against code.

## 2. Problem and motivation

Wireless sensor networks contain resource-constrained sensor nodes that exchange control and sensed data. Denial-of-service attacks can degrade network availability and communication. A practical intrusion-detection pipeline should distinguish normal network behavior from attack patterns, assess performance on minority attack classes, avoid overly optimistic validation caused by duplicate or overlapping records, and consider inference cost for constrained deployments.

**Research question:** How accurately and efficiently can classical ML classifiers detect multiple DoS-related WSN-DS attack categories, and how do performance claims change under stronger, leakage-conscious evaluation?

## 3. Dataset and labels

- **Dataset:** WSN-DS.
- **Original file:** `WSN-DS.csv`.
- **Reported size:** 374,661 rows, 19 columns.
- **Target column:** `Attack type` (confirm precise capitalization/spacing in actual CSV).
- **Five classes:** `Normal`, `Blackhole`, `Grayhole`, `Flooding`, `TDMA`.
- **Deduplicated dataset:** `WSN-DS-deduplicated.csv` was created for additional evaluation.
- **Preprocessing:** Strip leading/trailing whitespace from column names; separate features and target; apply the feature configuration below. Confirm encoding, missing-value handling, scaling and model-specific preprocessing from scripts rather than assuming them.
- **Caution:** Do not assume WSN-DS is a live network stream or that this project has been tested on physical sensor nodes.

## 4. Feature selection and ablations

- **Paper-reproduction configuration:** 16 selected input features from the original dataset; the discussions specify excluding `dist_CH_To_BS` and `DATA_R` from the input feature set. Verify the exact 16-column list and whether any other column is excluded from the feature matrix using the scripts.
- **Additional ablation discussed/tested:** Remove `id`, `Time`, and `who CH` to assess dependence on identifiers and potentially shortcut-prone attributes.
- **Important limitation:** Published Gini feature weights were **not independently reproduced**; do not claim they were.
- **Potential improvement:** Compare all paper-selected features against reduced, cost-aware feature subsets, with model selection performed only on training data.

## 5. Implemented models

The baseline model set consists of:

1. Decision Tree (DT)
2. Random Forest (RF)
3. XGBoost (XGB)
4. K-Nearest Neighbors (KNN)

Check the actual code for hyperparameters, scaling, seeds, parallelism, package versions, and fitted pipelines. Do not fabricate model settings.

## 6. Experimental methodology

### 6.1 Paper-oriented reproduction

- **Validation:** Stratified 10-fold cross-validation.
- **Known configuration:** `shuffle=True`, `random_state=42`.
- **Reported metrics:** Mean accuracy, accuracy standard deviation, macro-F1, training time, and prediction time.
- **Implementation script discussed:** `cross_validation.py`.
- **Purpose:** Match the paper's evaluation as closely as feasible, then compare numerical results with the published table.

### 6.2 Leakage-conscious evaluation

- **Dataset:** Deduplicated WSN-DS.
- **Split:** `GroupShuffleSplit(test_size=0.2, random_state=42)`.
- **Groups:** Hashes of original 16-feature vectors, intended to keep identical feature vectors from crossing train/test groups.
- **Implementation script discussed:** `group_split.py`.
- **Purpose:** Reduce identical-vector overlap and assess how results hold up under a separate holdout evaluation.
- **Scientific caveat:** Hash-based grouping of identical feature vectors is **not** equivalent to splitting by independent network deployments, sensors, simulations, or time periods. It does not prove absence of all forms of leakage. Also check whether deduplication included the target label, and whether identical inputs can have different labels.
- **Methodological note:** If the data is already deduplicated on the exact feature vectors, the grouping may be redundant; compare its behavior with a normal holdout and explain the distinction precisely.

## 7. Previously reported results

These values were reported in previous project discussions; use the actual `results/` files as the source of truth before publication.

| Model | Stratified 10-fold mean accuracy | Accuracy std. (percentage points) | Macro-F1 | Training time | Prediction time |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 99.5137% | 0.0571 | 0.9699 | 2.13 s | 0.0087 s |
| Random Forest | 99.6907% | 0.0371 | 0.9801 | 7.996 s | 0.108 s |
| XGBoost | 99.7128% | 0.0327 | ~0.9810 | Verify | Verify |
| KNN | Included in evaluation | Verify CSV | Verify CSV | Verify CSV | Verify CSV |

**Base paper accuracy figures reported in discussions:** DT 99.5%, RF 99.7%. Other paper values should be transcribed from the original PDF, not guessed.

**Accuracy comparison:**

- DT: 99.5137% versus paper 99.5% = **+0.0137 percentage points**.
- RF: 99.6907% versus paper 99.7% = **−0.0093 percentage points**.

**Separate leakage-conscious holdout example:** approximately 69,038 evaluated samples, macro-averaged precision ~0.97, recall ~0.96, F1 ~0.96; `Normal` class approximately 1.00 precision and recall. Confirm which model generated this report and retrieve the full class-wise metrics before making claims.

**Timing warning:** Model runtime is hardware-, implementation-, and measurement-dependent. Avoid claiming embedded-device suitability based only on desktop training/prediction times.

## 8. Files and project structure known from discussions

```text
WSN-DoS-Detection-ML/
├── WSN-DS.csv                         # Original dataset (location may differ)
├── WSN-DS-deduplicated.csv            # Deduplicated dataset (location may differ)
├── cross_validation.py               # 10-fold experiments
├── group_split.py                     # Group-based holdout experiments
├── main.py                            # Web dashboard entry point discussed
├── results/                           # Per-model metrics and comparison CSVs
└── README.md                          # Project summary/documentation
```

**This tree is illustrative, not a verified directory listing.** Ask for the actual tree when modifying code. Other dependencies, modules, assets, or directories may exist.

## 9. Web dashboard — intended capabilities

A `main.py` web interface was requested to show model performance, graphs, result metrics, and comparison tables without needing to manually open separate files. Previous work involved dashboard troubleshooting and code replacement. **Do not assume the current dashboard is fully functional** without inspecting the latest code and running it. The exact framework, chart library, and routes are unverified.

Desired dashboard views include:

- Overview: dataset size, attack classes, workflow.
- Model comparison: accuracy, macro-F1, timings.
- Detailed evaluation: confusion matrix, precision/recall/F1 per class, class support.
- Cross-validation: fold-by-fold accuracy and variability.
- Paper comparison: published vs reproduced values.
- Holdout evaluation: leakage-conscious experiment results clearly separated from cross-validation.
- Feature importance or feature ablations, **only if computed and saved**.

Never generate decorative or simulated results and present them as measured outputs.

## 10. Architecture and data flow

```text
WSN-DS CSV
    |
    v
Data inspection and column cleanup
    |
    v
Label separation + paper-aligned feature selection
    |
    +--> Stratified 10-fold CV --> DT / RF / XGB / KNN
    |                                  |
    |                                  v
    |                        Fold metrics and comparisons
    |
    +--> Deduplication + grouped holdout
                                       |
                                       v
                             Holdout metrics and reports
                                       |
                                       v
                              Results CSV / dashboard
```

Note that all fitting operations (e.g. scalers, imputers, learned feature selectors) should be trained **within each training fold**. Verify whether this is true in the existing implementation.

## 11. What has been achieved vs what remains

### Reported as completed in previous discussions

- Selected and implemented the WSN-DS DoS-detection paper as the main M.Tech project.
- Loaded and preprocessed WSN-DS.
- Evaluated DT, RF, XGBoost, and KNN with stratified 10-fold CV.
- Reproduced the paper's approximately 99.5% DT accuracy.
- Added accuracy variance, macro-F1, and runtime metrics.
- Created a deduplicated dataset and a separate group-based holdout experiment.
- Produced results CSVs and a comparison table.
- Developed/iterated on a web dashboard for displaying experiments.

### Still requires verification or completion

- Exact 16-feature list and preprocessing implementation.
- Full KNN metrics, exact XGBoost timing and macro-F1.
- Exact paper citation, hyperparameters, and methodology alignment.
- Class-wise reports and confusion matrices for each model.
- Dashboard's latest working state and dependencies.
- Complete feature-ablation outputs.
- Statistical uncertainty and robustness across independent splits/seeds.
- Measured memory footprint, inference latency, and deployment suitability.
- Truly novel extension with independently evaluated experimental evidence.
- Formal dissertation manuscript and any publishable paper.

## 12. Difference between the paper and this project

**Baseline replication:** Uses the same general dataset/model family and aims to reproduce the published classification performance.

**Additional evaluation:** Reports macro-F1 and standard deviation, measures runtime, and performs deduplicated/grouped holdout testing to investigate possible overoptimism from record overlap. These are useful methodological additions, but they should not automatically be described as a novel algorithm or proof of real-world generalization.

**Proposed research contribution:** Develop and validate a lightweight, leakage-conscious detection pipeline that maintains minority-attack performance while reducing feature count, model size, or prediction cost. This is **a proposed extension, not yet an experimentally demonstrated improvement**.

## 13. Recommended next research extension

A focused and defensible direction is **cost-aware feature reduction with rigorous validation**:

1. Freeze a clean baseline and save its exact dataset, feature list, hyperparameters, seed, package versions, and outputs.
2. Construct an independent holdout where possible; if deployment/time/group identifiers exist, use meaningful groups. Keep all test data untouched during model and feature selection.
3. Compare the 16-feature baseline with the existing `id`/`Time`/`who CH` ablation and additional systematically selected subsets.
4. Use training-only feature selection, then measure macro-F1, per-class recall, false-positive rate, model size, peak RAM (if measurable), and per-sample inference latency.
5. Report the tradeoff between resource cost and detection quality, including minority attacks.
6. Run multiple seeds or repeated group-aware splits, quantify variability, and examine failure cases.
7. Only claim a new research contribution when experimental evidence supports it; avoid claiming novelty from merely comparing standard classifiers.

Other possibilities to evaluate later: imbalance-aware learning, calibrated confidence/abstention, concept-drift testing, explainability, or deployment profiling. Do not pursue all extensions simultaneously without a clear hypothesis.

## 14. How to explain the project to a guide

**Opening:** “My M.Tech project investigates machine-learning-based denial-of-service attack detection in wireless sensor networks using the WSN-DS dataset. I first reproduced a published 2023 lightweight-ML study, then extended the evaluation to examine minority-class performance and data leakage risks.”

**Evidence:** “Our Decision Tree achieved 99.5137% mean accuracy in stratified 10-fold cross-validation, close to the paper's 99.5%. We also evaluated Random Forest, XGBoost, and KNN, reporting macro-F1 and execution times.”

**Critical insight:** “High accuracy alone may hide weaknesses, especially with imbalanced classes or overlapping examples. Therefore we created a deduplicated dataset and evaluated a separate grouped holdout. This provides an additional check, although it does not fully simulate unseen WSN deployments.”

**Proposed extension:** “Next I want to optimize the feature set and compare accuracy, minority-class recall, and inference cost under a rigorous split. The goal is a more defensible lightweight detection system rather than only a higher accuracy number.”

**Close:** “The baseline reproduction is substantially complete; the original contribution and deployment-oriented evaluation are the next research stages.”

## 15. Execution and reproducibility checklist

Before running the project on a new machine, request or inspect:

- Current repository tree and `README.md`.
- `requirements.txt`, `pyproject.toml`, or environment export.
- Exact dataset locations and a safe source for obtaining WSN-DS.
- `cross_validation.py`, `group_split.py`, `main.py`.
- Results CSVs and any saved plots or model artifacts.
- Python version, OS, hardware, package versions, and execution commands.

**Do not invent a run command.** Determine whether the dashboard is Streamlit, Flask, Dash, or another framework from the actual imports and configuration. Do not request private credentials, and do not put secrets or huge datasets into the context document.

## 16. Instructions for any AI assistant receiving this file

You are assisting with a real M.Tech Computer Network Engineering project named **WSN-DoS-Detection-ML**.

1. Treat this file as a **context summary**, not proof that every code path or claim is correct.
2. Preserve the distinction between the **2023 paper's published claims**, **results previously reported by the student**, **verified current repository outputs**, and **future proposals**.
3. Do not fabricate code, feature lists, model settings, experimental metrics, citations, graphs, or test outcomes.
4. When code is supplied, inspect it before suggesting replacements; preserve working behavior and provide complete, runnable files when requested.
5. Prefer concise, sequential, beginner-friendly instructions with concrete commands and verification steps.
6. For research questions, prioritize validity, class-wise performance, reproducibility, and meaningful novelty over marginal accuracy gains.
7. For presentations, explain problem, motivation, architecture, methodology, comparison with paper, achieved results, limitations, and proposed contribution in accessible technical English.
8. For paper writing, do not describe a proposed improvement as implemented or published; require evidence for novelty and claims.
9. Ask for missing files or logs **only when necessary**; use the verified context here for ordinary explanations.
10. Keep the main WSN-DS project separate from the student's earlier Wi-Fi link-quality prediction project involving EMA/COM/LNN and NS-3.

## 17. First response template for a new AI chat

> Read the attached `WSN_DoS_Project_Complete_Context.md` as the context for my M.Tech project. Summarize what is already completed, which numerical results are reported, what is not yet verified, and the next most useful implementation step. Do not assume you have seen my source code. Help me extend the project rigorously toward a defensible research contribution.

---

**Document status:** Context handoff prepared from prior conversations. For exact scientific and implementation claims, the repository, dataset, results CSVs, and source research paper remain authoritative.
