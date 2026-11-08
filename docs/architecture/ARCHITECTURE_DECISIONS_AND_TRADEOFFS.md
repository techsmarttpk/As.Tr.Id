# As.Tr.Id — Design Decisions and Trade-offs

Commit `792dbb2f`. Everything about *why* the developer chose something is a **hypothesis (H)**; what the code does is **VERIFIED**. The training notebook, design notes, and commit messages ("Initial Commit", "readme file updated") contain no rationale.

| # | Decision | Evidence |
|---|---|---|
| D1 | Two-stage model: Isolation Forest gate → Random Forest typing | `167-168`, `202-210`; `classes_` has no BENIGN |
| D2 | One pickle bundling preprocessor + both models + metadata | `62-66`; pickle keys |
| D3 | One-file Streamlit application | repo has 3 files |
| D4 | "Stream" simulated by a per-row loop with throttled redraw and sleep | `198-303` |
| D5 | Local LLM via Ollama for the narrative | `38-55` |
| D6 | Static severity dictionary | `16-31` |
| D7 | Tolerant preprocessing: zero-fill + inf/NaN → 0 | `74-80` |
| D8 | Per-row model calls | `201-210` |
| D9 | Model cached with `@st.cache_resource` | `62` |

---

### D1 — Isolation Forest then Random Forest
- **Does:** IF predicts ±1 per flow; only −1 flows go to the RF, whose 12 classes are all attacks.
- **Problem addressed (H):** separate "is this unusual?" from "what kind of attack?", and avoid running the heavier classifier on every row.
- **Benefits:** cheap gate; can in principle flag attack types never labelled; RF `class_weight='balanced'` counters CICIDS class imbalance (README:60).
- **Costs (VERIFIED):** the RF is a closed set with no "benign/unknown" output, so every IF false positive is *guaranteed* to be mis-named as one of 12 attacks; any attack the IF misses is never classified; the two stages' errors multiply.
- **Alternatives:** a single multiclass RF/gradient-boosted model that includes BENIGN; IF as a feature or ranking signal; RF `predict_proba` with an "unclassified anomaly" threshold.
- **Evidence needed to choose:** per-class precision/recall and BENIGN false-positive rate for each design on a day-wise held-out split — none exists in the repo.

### D2 — Bundle everything in one pickle
- **Does:** one dict carries the fitted `ColumnTransformer`, both models, feature lists, and class names.
- **Problem (H):** guarantee the scaler/encoder used at inference is the one fitted in training.
- **Benefits:** train/serve parity, trivial loading, one artifact to version.
- **Costs:** pickle executes code on load; tied to scikit-learn 1.2.2; opaque to review; 5.4 MB binary in Git history forever. The bundle also shipped a feature list that includes the **label** (F1) with no contract test to stop it.
- **Alternatives:** `skops` or ONNX export; `joblib` plus a SHA-256 manifest; a model registry.
- **Evidence needed:** the deployment threat model (shared vs. personal machine) and target runtime.

### D3 — Single-file Streamlit app
- **Does:** UI, preprocessing, scoring, aggregation, and LLM call in one module; `stream_simulation` both computes and draws.
- **Problem (H):** fastest route to an interactive demo.
- **Benefits:** very little code (423 lines), no frontend/back-end split to deploy.
- **Costs:** no unit-testable core; state lives in function locals; reruns discard results; logic changes risk UI changes.
- **Alternative:** extract an `ids_engine` module with pure functions; keep Streamlit as a thin client; or FastAPI + separate dashboard.
- **Evidence needed:** whether this must become a multi-user service.

### D4 — Simulated stream with throttled redraw
- **Does:** `for i in range(len(df))`; redraw only every `update_every` rows (`239-240`); sleep once per redraw (`303`).
- **Problem (H):** give a live-monitor feel while keeping Streamlit responsive.
- **Benefits:** lightweight; user can tune smoothness vs. load (`350-357`).
- **Costs:** `delay` is not per event (F8); cumulative timeline re-plotted fully; the "threat level" is not a rolling window (F7); not a real streaming architecture.
- **Alternatives:** score all rows in a vectorised batch, then replay the stored results to the UI; or true streaming (queue + worker).
- **Evidence needed:** target data rate and latency budget.

### D5 — Local LLM (Ollama, Llama 3.2) for the report
- **Does:** sends aggregate counts, gets free text (`38-55`, `401-411`).
- **Problem (H):** give analysts a readable narrative and next steps without a cloud API or sending traffic data off-box.
- **Benefits:** privacy, no per-call cost, optional (app works without it, `54-55`).
- **Costs:** up to 120 s blocking call; free-form output can be generic or wrong; error and report share one widget; no output validation.
- **Alternatives:** template-based report for determinism; structured (JSON) LLM output; async call with a spinner and cancel.
- **Evidence needed:** whether analysts act on these reports (no usage data exists).

### D6 — Static severity map
- **Does:** `ATTACK_SEVERITY.get(label, "Medium")`.
- **Benefits:** transparent triage rule, trivially editable.
- **Costs:** keys can drift from model classes (three entries never match — see `COMPONENT_MAP.md` §7.5); unknown labels silently become Medium; severity ignores confidence or volume.
- **Alternative:** config file validated against `classes_` at load; severity from rules + counts.
- **Evidence needed:** the organisation's own triage policy.

### D7 — Tolerant preprocessing
- **Does:** fill absent columns with 0; replace ±inf and NaN with 0.
- **Benefits:** CICIDS files contain inf/NaN; the app never crashes on them.
- **Costs:** hides schema errors entirely (F4); 0 is a legitimate value for many features; applies to the string `' Label'` column as well.
- **Alternative:** normalise header whitespace, assert the required set, report counts of imputed cells, impute using training medians stored in the bundle.
- **Evidence needed:** how the training pipeline treated the same values (code absent).

### D8 — Per-row model calls
- **Does:** `iso.predict`, `iso.decision_function`, `rf.predict` on a single-row array each iteration.
- **Benefits:** mirrors a one-event-at-a-time mental model; simple.
- **Costs:** per-call overhead dominates for 200- and 300-tree ensembles (**INFERRED**, not profiled); `predict` and `decision_function` each traverse the 200 trees (**INFERRED** from scikit-learn's design).
- **Alternative:** one vectorised `decision_function(X)` for all rows, threshold at 0, then `rf.predict(X[anomalies])`; replay results for the animation.
- **Evidence needed:** a profile on a representative CSV.

### D9 — `@st.cache_resource` for the bundle
- **Does:** loads the pickle once per process.
- **Benefits:** avoids reloading 5.4 MB on each rerun.
- **Costs:** a stale model after replacing the file until process restart; one shared object across sessions (thread-safety of `predict` assumed — **UNKNOWN**).
- **Alternative:** cache keyed on file mtime or hash.
