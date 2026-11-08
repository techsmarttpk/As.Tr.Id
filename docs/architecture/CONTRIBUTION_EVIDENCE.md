# As.Tr.Id — Personal Contribution and Evidence Ledger

Commit `792dbb2f`. This file separates **what the repository proves** from **what only you can attest**. Nothing here assumes you wrote any particular line.

## 1. What the code proves exists
- A Streamlit app (423 lines) with the functions and behaviours in `COMPONENT_MAP.md` (**VERIFIED**).
- A 5.4 MB model bundle with a fitted `ColumnTransformer`, an `IsolationForest`, and a `RandomForestClassifier` (**VERIFIED** by structural inspection).
- A README describing scope, roadmap, and limitations (**VERIFIED**).

It does **not** prove: that the models were trained by the repository owner, how, on what split, or with what results; that anyone used the app; or any performance figure.

## 2. What Git history can and cannot establish

| Fact | Source |
|---|---|
| Two commits on `main`: `6d6e46b` (2026-03-02 13:07 +05:30, "Initial Commit") adds `network_ids_models.pkl` and `streamlit_app.py`; `792dbb2` (2026-08-10, "readme file updated") adds `README.md` | `git log`, `git show --stat` |
| Author names recorded: "Pranav Krishna P" (commit 1) and "Pranav Krishna" (commit 2); the same commit email `techsmarttpk@outlook.com` on both | `git log` |
| Line attribution in the committed `streamlit_app.py`: all 423 lines → `6d6e46b`; README: all 102 lines → `792dbb2` | `git blame` in a clone at the commit |
| File timestamps in the working tree (21-22 Nov 2025) are **earlier** than the first commit | filesystem `mtime`; shows work existed before it was committed — the Git history has no earlier states |
| Only one remote: `https://github.com/techsmarttpk/As.Tr.Id.git` | `git remote` |

**Limits:** commit metadata records the configured name/email, not who typed the code. A single "Initial Commit" cannot show how the work evolved. The local copy of `streamlit_app.py` uses CRLF line endings (12,974 B vs 12,551 B committed), so `git blame` on the working tree reports "Not Committed Yet"; use a clone for authorship questions. Confirm that `techsmarttpk@outlook.com` and both author names are *yours* before claiming the repository.

## 3. What the existing documentation claims (README)

| Claim | Status |
|---|---|
| Two-stage IF + RF on CICIDS2017, 12 classes, Ollama report | matches the code/artifact |
| "79 flow-level features … 78 scaled numerically" | misleading: the 79th is the label (F1) |
| Performance "not benchmarked" | accurate |
| Roadmap items (live capture, SIEM, SOAR, MISP, retraining, evaluation) | explicitly **not implemented** |

## 4. Outcomes actually measured
**None are recorded in the repository.** No accuracy, precision, recall, false-positive rate, latency, throughput, user counts, or demo feedback appear anywhere. The only numbers available are *properties of the artifact* (tree counts, feature widths, sample counts) and my static measurements (importance share, node counts).

## 5. What remains unknown
- Who trained the model, with which notebook, dataset files, split, and metrics (training code absent, README:62).
- Whether including `' Label'` as a feature was intentional.
- Whether the IF was fitted on benign flows only (inference from the artifact, not proof).
- Whether any generative-AI coding assistance, tutorials, or templates were used (affects how you describe "built").
- Whether the Streamlit/Ollama setup was ever exercised on another machine.

## 6. Questions only you can answer (complete before using this project in an interview)

**Ownership and authorship**
1. Did you write `streamlit_app.py` yourself? Which parts did you design vs. adapt from examples, tutorials, or AI assistance?
2. Are "Pranav Krishna P" / "Pranav Krishna" and `techsmarttpk@outlook.com` both you? Who else, if anyone, contributed?
3. What happened between the Nov 2025 file dates and the March 2026 first commit?

**Data and model**
4. Where did the CICIDS2017 files come from, and which days did you use for training? Do you still have the notebook?
5. How did you split train/test (random, by day, by flow)? Was the scaler fitted before the split? (it saw 2,830,743 rows — apparently the whole dataset)
6. Why does the feature list include `' Label'`? Did you notice the model has 93 inputs?
7. What data was the Isolation Forest fitted on (200,000 rows of which classes)?
8. Why those hyper-parameters (200/300 trees, `random_state=42`)? Any tuning?
9. Do you have any evaluation results (confusion matrix, per-class recall)? Can you regenerate them?

**Application**
10. Did you intend `X_trans[i - 1]` (line 201)? When did you notice the offset?
11. Did you test with a CSV that has IP/timestamp columns? What did the top-IP chart show?
12. Why Ollama/Llama 3.2? Did you compare other approaches? Were the reports useful, and to whom?
13. Did you run it on another machine or share it with anyone? Any feedback?

**Impact and learning**
14. What was the hardest problem you actually solved? What did you learn?
15. What would you do differently now (use `IMPROVEMENTS.md` as a prompt)?
16. How long did it take, and was it part of a course, a team, or personal?

**Reporting rule:** only cite outcomes you can reproduce today. If a number cannot be regenerated, describe the work, not the number.
