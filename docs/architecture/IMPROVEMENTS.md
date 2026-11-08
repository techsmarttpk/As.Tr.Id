# As.Tr.Id — Architecture Critique and Improvements

Commit `792dbb2f`. Priority scale: **P0** critical correctness/security · **P1** high-impact reliability/correctness · **P2** meaningful maintainability/performance · **P3** optional.
Each item is marked **Confirmed** (established by source or artifact) or **Potential** (depends on unexecuted behaviour or unknown context). No speculative item is ranked above P2.

---

## P0

### P0-1 — Ground-truth label is a model input (target leakage) — **Confirmed**
- **Evidence:** pickle: `feature_columns` = 78 numeric names + `' Label'`; `categorical_columns = [' Label']`; `OneHotEncoder.categories_` = 15 label strings; `iso_forest.n_features_in_ = rf_clf.n_features_in_ = 93 = 78 + 15`. RF trees: **28.6 %** of impurity importance on label columns; **100/300** trees split first on one. `streamlit_app.py:71`, `82-83` feed those columns to the transform.
- **Problem:** on a CICIDS file the RF can read the answer; on an unlabeled stream the label block is all zeros — an input pattern absent in training. Any accuracy figure from this artifact is not a detection result, and real traffic never carries the label.
- **Change:** retrain without the label as a feature (target `y = Label`), export a bundle whose `feature_columns` contain only flow features, and re-validate. The training code is not in the repo, so this cannot be fixed in `streamlit_app.py` alone.
- **Benefit:** honest, deployable model; defensible metrics.
- **Trade-off:** reported scores will drop (that is the point); needs the training data and a day-wise split.
- **Tests:** `test_label_not_a_feature`; `test_models_match_transform_width` (`TESTING_AND_DEPLOYMENT.md`).
- *Caveat (UNKNOWN):* whether the label inclusion was deliberate or a notebook accident.

---

## P1

### P1-1 — Off-by-one feature selection — **Confirmed**
- **Evidence:** `streamlit_app.py:201` `X_trans[i - 1]`; reproduced indexing gives rows `[4,0,1,2,3]` for a 5-row file.
- **Problem:** each event's label is computed from the previous row; event 0 uses the last row; metadata (IP, timestamp) comes from row *i* (`199`, `223-225`).
- **Change:** `x_row = X_trans[i].reshape(1, -1)`.
- **Benefit:** log lines and counters describe the same flow.
- **Trade-off:** none.
- **Tests:** alignment test with a synthetic `X_trans` where row *k* is `[k]`.

### P1-2 — No evaluation methodology or results — **Confirmed**
- **Evidence:** no metrics, notebooks, datasets, or training code; README:62, 95, 102.
- **Problem:** nothing supports detection claims; class imbalance and false-positive cost are unmeasured.
- **Change:** add `evaluate.py` + a notebook: temporal/day-wise split, per-class precision/recall/F1, PR-AUC, benign false-positive rate, confusion matrix; store results in `docs/`.
- **Benefit:** interview-grade evidence; guards regressions.
- **Trade-off:** requires the dataset (large) and retrained model (see P0-1).
- **Tests:** metric function unit tests on a tiny labelled fixture.

### P1-3 — Silent schema mismatch — **Confirmed behaviour, impact depends on input**
- **Evidence:** `74-77` zero-fill; `79-80` NaN→0; no counters/warnings.
- **Problem:** stripped headers or a different CICIDS export yield a constant matrix and plausible-looking output.
- **Change:** normalise whitespace on both sides, compare sets, show/raise on missing > 0 (allow only an explicit "missing optional" list), report imputed-cell counts.
- **Benefit:** fails loudly; faster debugging.
- **Trade-off:** stricter UX for imperfect files.
- **Tests:** missing-column and renamed-column cases expect an error.

### P1-4 — Closed-set classifier with no benign/unknown outcome — **Confirmed design property**
- **Evidence:** `rf_clf.classes_` (12 attacks); `210` applies it to every IF anomaly.
- **Problem:** every IF false positive is reported as a specific attack.
- **Change:** use `predict_proba`, report `Unclassified anomaly` below a threshold, or evaluate a single multiclass model including BENIGN (compare via P1-2).
- **Benefit:** fewer confident-but-wrong alerts.
- **Trade-off:** more tuning; threshold choice needs the evaluation set.
- **Tests:** a benign-looking row flagged by IF must not receive a confident attack label (fixture-based).

---

## P2

| ID | Finding (status) | Evidence | Recommended change | Benefit / trade-off | Tests |
|---|---|---|---|---|---|
| P2-1 | Unsafe deserialization (**Confirmed weakness**) | `64-65` | check a SHA-256 of the file before `pickle.load`, or move to `skops`/ONNX | blocks tampering / adds a build step | tampered-file rejection |
| P2-2 | Per-row inference (**Confirmed pattern**, speed gain **Potential**) | `201-210` | one `decision_function(X_trans)`, threshold at 0, `rf.predict` on the anomaly subset; replay results for the animation | large speedup expected / precompute before animation | equality of batched vs. per-row labels |
| P2-3 | Severity keys drift (**Confirmed**) | `16-31` vs `classes_` | key on normalised labels; assert `set(classes_) ⊆ keys` at load | removes silent defaults / small config change | map-coverage test |
| P2-4 | `threat_level` can exceed 100 % (**Confirmed**) | `242-243` | use a rolling window (`deque(maxlen=500)`) of anomaly flags | meaningful 0-100 % / needs an extra deque | bound test |
| P2-5 | `delay` applies per redraw, not per event (**Confirmed**) | `239-240`, `303` | sleep each event or rename the control | UI matches behaviour / slower runs | timing/unit test of control semantics |
| P2-6 | No state persistence; reruns erase results (**Confirmed absence**; rerun effect **Inferred**) | no `session_state` | store results in `st.session_state`; write alerts to SQLite/Parquet keyed by `(scan_id,row)` | resumable, auditable alerts / adds a store | session-state and idempotency tests |
| P2-7 | IP/timestamp lookup via `getattr` on a Series (**Confirmed code**; headers **Inferred**) | `199`, `218`, `223-225` | strip header whitespace; read explicit columns (`Source IP`, `Destination IP`, `Timestamp`) with `.get` | working "top attacking IPs" / header assumptions | fixture with real header names |
| P2-8 | Hard-coded Windows path; unpinned deps (**Confirmed**) | `12`; README:75 | `MODEL_PATH` from env/relative path; `requirements.txt` pinning scikit-learn 1.2.2; optional Dockerfile | portability / maintenance | CI install-and-import |
| P2-9 | No tests or CI (**Confirmed**) | `git ls-files` | pytest + GitHub Actions running P1/P2 tests | regression safety / upkeep | — |
| P2-10 | UI and logic fused in one function (**Confirmed**) | `156-318` | extract `ids_engine.py` (`load`, `prepare`, `score`, `grade`) | unit-testable core / refactor effort | all above |
| P2-11 | Upload decoding (**Potential**) | `365` | `pd.read_csv(..., encoding_errors="replace")` or `latin-1`; matches training label strings (U+FFFD) | web-attack file loads / may alter label text | encoding fixture |

---

## P3 (optional)
- Add `logging` (scan id, rows, anomalies, defaulted columns, LLM latency).
- Show LLM failures with `st.error`/`st.warning`, not the success box (`416`).
- Ask the LLM for structured JSON and render it; cap prompt content.
- Cache preprocessing by file hash; keep the rolling window light.
- Add `.gitignore`, `LICENSE`, dataset citation, and move the 5.4 MB binary out of Git history (e.g. Git LFS or a release asset).
- Replace the CSS radar (cosmetic, README:100) with a real small time-series or remove it.

## Suggested order of work
P0-1 (retrain) and P1-1 (one-character fix) first; P1-2 immediately after the retrain so metrics exist; then P1-3/P1-4; the P2 items as a refactor pass with tests.
