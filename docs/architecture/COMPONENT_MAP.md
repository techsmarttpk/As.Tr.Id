# As.Tr.Id — Repository & Component Map

Commit `792dbb2f` · labels: **VERIFIED / INFERRED / UNKNOWN** (see `ARCHITECTURE_OVERVIEW.md`).
Diagram: [`diagrams/02-components.html`](diagrams/02-components.html) · [`diagrams/06-detection-workflow.html`](diagrams/06-detection-workflow.html)

## 1. Repository map

```
As.Tr.Id/
├── README.md                  102 lines   description, mermaid architecture, roadmap, limitations
├── network_ids_models.pkl     5,359,290 B pickled dict: preprocessor + IsolationForest + RandomForest + metadata
├── streamlit_app.py           423 lines   the entire application
└── docs/architecture/         (added by this analysis; not in the commit)
```

`git ls-files` returns exactly the first three entries. There is no `requirements.txt`, test directory, Dockerfile, CI workflow, `.gitignore`, license, or training code. **VERIFIED.**

## 2. True entry point and startup trace

The entry point is the command in README:81, `streamlit run streamlit_app.py`; the file ends with `if __name__ == "__main__": main()` (`streamlit_app.py:422-423`). Streamlit re-executes the whole script top-to-bottom on every user interaction (**INFERRED**, Streamlit semantics).

Startup, in order:

1. Imports (`1-7`): `time`, `defaultdict`, `requests`, `numpy`, `pandas`, `streamlit`, `pickle`.
2. Constants (`12-31`): `MODEL_PATH` (hard-coded `D:\Projects\As.Tr.Id\network_ids_models.pkl`), `OLLAMA_MODEL = "llama3.2"`, `ATTACK_SEVERITY` dict.
3. Function definitions (`38-318`).
4. `main()` (`325`):
   - `st.set_page_config(... layout="wide")` (`326-330`), title (`332`).
   - `artifacts = load_artifacts()` (`334`) → `@st.cache_resource` wrapper → `open(MODEL_PATH,"rb")` + `pickle.load` (`64-65`). **Any failure here aborts the page** (no `try`).
   - Sidebar controls (`336-357`) and `st.file_uploader` (`359-362`).
   - If a file is present: `pd.read_csv(uploaded)` (`365`), row-cap logic (`372-376`), start button (`378`).
   - Button press → `stream_simulation(...)` (`379-384`) → AI report block (`386-416`).
   - No file → info text (`418-419`).
5. No background workers, threads, async tasks, or shutdown hooks exist in the repo code. **VERIFIED** (grep).

## 3. Function-level map

| Symbol | Lines | Responsibility | Called by | Calls | Why it exists |
|---|---|---|---|---|---|
| `ATTACK_SEVERITY` | 16-31 | label → tier dict | `stream_simulation` (`214`) | – | triage tiers for the dashboard |
| `ask_ollama(prompt, model)` | 38-55 | POST to local Ollama, return text or `[LLM ERROR] …` | `main` (`414`) | `requests.post` (`43`) | optional narrative report |
| `load_artifacts()` | 62-66 | load pickle bundle once | `main` (`334`) | `open`, `pickle.load` | train/serve parity: ship fitted preprocessor + models together |
| `preprocess_df(df, artifacts)` | 69-84 | zero-fill missing columns, clean inf/NaN, transform | `stream_simulation` (`170`) | `pre.transform` (`83`) | same transform as training |
| `show_radar(threat_level)` | 91-149 | decorative CSS radar + "Threat level: N%" text | `stream_simulation` (`247`) | `st.markdown(unsafe_allow_html=True)` | visual; README:100 calls it cosmetic |
| `stream_simulation(df, artifacts, delay_sec, update_every)` | 156-318 | per-row scoring loop, counters, dashboard, summary dict | `main` (`379`) | `preprocess_df`, `iso.predict`, `iso.decision_function`, `rf.predict`, `show_radar`, `st.*`, `time.sleep` | core "SIEM-style" simulation |
| `main()` | 325-419 | UI shell and orchestration | `__main__` (`423`) | everything above | entry |

### Dependency direction
`main` → {`load_artifacts`, `stream_simulation`, `ask_ollama`}; `stream_simulation` → {`preprocess_df`, `show_radar`, sklearn objects, `ATTACK_SEVERITY`}. Dependencies point inward from UI to logic, but **UI and logic share one function** (`stream_simulation` both scores and draws), so there is no layer to test or reuse in isolation.

## 4. State ownership and lifecycle

| State | Owner | Lifetime | Notes |
|---|---|---|---|
| Model bundle | `@st.cache_resource` (`62`) | process lifetime (**INFERRED**) | only cached object |
| Uploaded CSV / `df` / `df_sim` | `main()` locals (`365-376`) | one script run | re-read on every rerun |
| `X_trans` | `stream_simulation` local (`170`) | one run | dense `rows × 93` float matrix |
| `total_events`, `anomaly_count`, `attack_counts`, `severity_counts`, `top_src_ip`, `recent_events`, `cumulative_anomalies`, `last_label` | `stream_simulation` locals (`172-178`, `195`) | one run | lost when the script reruns |
| Widget values | Streamlit | session | – |
| Persisted data | none | – | no `st.session_state`, no files written (grep) |

## 5. Execution model
Everything is **synchronous and single-threaded in repo code**: the loop blocks on `time.sleep` (`303`) and the Ollama call blocks up to 120 s (`50`). There are no transactions or locks because nothing is shared or written. Concurrency across multiple browser sessions is Streamlit's (threads per session; shared cached bundle) — **INFERRED**, not exercised here.

## 6. Model artifact anatomy (`network_ids_models.pkl`)

Read with an inert stub unpickler (no pickled code run). **VERIFIED** unless marked.

| Key | Type | Content |
|---|---|---|
| `preprocessor` | `ColumnTransformer` | `num` → `StandardScaler` on 78 columns (fit on **2,830,743** rows); `cat` → `OneHotEncoder` on `[' Label']` (15 categories, `handle_unknown='ignore'`); `remainder='drop'`; dense output; `n_features_in_ = 79` |
| `iso_forest` | `IsolationForest` | 200 trees, `max_samples_=256`, `contamination='auto'` (`offset_=-0.5`), `random_state=42`, `n_features_in_=93`, fitted on 200,000 rows, tree depth 8 |
| `rf_clf` | `RandomForestClassifier` | 300 trees, `class_weight='balanced'`, `max_features='sqrt'`, bootstrap, `random_state=42`, `n_features_in_=93`, 12 classes |
| `feature_columns` | `list[str]` ×79 | the 78 numeric names **plus `' Label'` as the 79th** |
| `numeric_columns` | `list[str]` ×78 | what the scaler sees |
| `categorical_columns` | `[' Label']` | – |
| `label_col` | `' Label'` | – |
| `attack_classes` | `list[str]` ×12 | Bot, DDoS, DoS GoldenEye, DoS Hulk, DoS Slowhttptest, DoS slowloris, Heartbleed, Infiltration, PortScan, SSH-Patator, Web Attack � Brute Force, Web Attack � XSS (� = U+FFFD) |
| `_sklearn_version` (inside each estimator) | str | `1.2.2` |

The application reads only four keys: `feature_columns`, `preprocessor`, `iso_forest`, `rf_clf` (`71-72`, `167-168`). `numeric_columns`, `categorical_columns`, `label_col`, `attack_classes` are never used.

**Output layout of `preprocessor.transform` (93 columns):** columns 0-77 are the scaled numeric features in `numeric_columns` order; columns 78-92 are the one-hot of `' Label'` in the order `BENIGN, Bot, DDoS, DoS GoldenEye, DoS Hulk, DoS Slowhttptest, DoS slowloris, FTP-Patator, Heartbleed, Infiltration, PortScan, SSH-Patator, Web Attack � Brute Force, Web Attack � Sql Injection, Web Attack � XSS`. (Order follows the transformer list `num`, `cat`; **INFERRED** from the standard ColumnTransformer concatenation, consistent with `n_features_in_ = 93 = 78 + 15`.)

**Consequences measured from the stored trees** (see `IMPROVEMENTS.md` P0-1):
- RF: 300 trees, 33-187 nodes each (median 87), depth 8-21; **28.6 %** of impurity-based importance sits on the 15 label columns; **100/300** trees split first on a label column.
- IF: **0 %** of split nodes use a label column (uniform-random choice would give ≈16 %), consistent with those columns being constant at fit time — e.g. an IF fitted on a single class. Why is **UNKNOWN** (training code absent).

## 7. Component details (section D)

### 7.1 UI shell — `main()` (`325-419`)
- **Interface:** Streamlit widgets (`API_REFERENCE.md` §2).
- **Inputs/validation:** slider/number bounds only (`338-357`); the uploader accepts `type=["csv"]` (`361`); **no schema, size, or encoding validation.**
- **Outputs:** row/column count line (`366-369`), optional info on truncation (`374`), dashboard, AI report.
- **Error handling:** none; an uncaught exception renders Streamlit's traceback.
- **State:** none retained across reruns.
- **Failure modes:** `read_csv` on a non-UTF-8 file raises (**INFERRED**: the CICIDS web-attack file is commonly cp1252); `max_rows = 0` simulates and transforms the whole file.

### 7.2 Model loader — `load_artifacts()` (`62-66`)
- Reads a repo-local binary with `pickle.load`; returns the dict untouched.
- **Failure modes:** missing/moved file (the path is a Windows absolute path, `12`) → `FileNotFoundError`; version mismatch with scikit-learn 1.2.2 → warning or error (**UNKNOWN**: behaviour on newer versions not tested); tampered file → arbitrary code execution (`SECURITY_AND_RELIABILITY.md`).

### 7.3 Preprocessor — `preprocess_df()` (`69-84`)
- **Steps:** (a) add absent `feature_columns` as constant 0 (`74-77`), mutating the caller's frame; (b) replace ±inf with NaN (`79`) then all NaN with 0 (`80`) — also hides missing values; (c) select the 79 columns (`82`); (d) `pre.transform` (`83`).
- **Output:** dense `ndarray`, shape `(rows, 93)`.
- **Hidden coupling:** column names must match the training headers *including leading spaces* (e.g. `' Destination Port'`). A stripped-header CSV makes all 79 columns "missing" and yields a zero matrix **silently**.
- **Label handling:** if the CSV has `' Label'` (CICIDS day files do) the true label becomes model input; if not, it is `0` and the encoder produces an all-zero block (`handle_unknown='ignore'`, **INFERRED** for the integer-0-vs-string case).

### 7.4 Streaming scorer — `stream_simulation()` (`156-318`)
See `END_TO_END_FLOWS.md` W1 for the call chain. Notable mechanics:
- **Data structures:** `defaultdict(int)` counters; `recent_events` list (last 40 dicts, `227-234`); `cumulative_anomalies` list growing by one per row (`236`) and re-plotted whole at each refresh (`269-275`).
- **Per-row model calls:** `iso.predict` (`202`), `iso.decision_function` (`203`), and `rf.predict` for anomalies (`210`) — three single-row calls rather than one batched call.
- **Branching:** `iso_pred == -1` ⇒ anomaly (`208`).
- **Bug:** `x_row = X_trans[i - 1]` (`201`).
- **Throttle:** redraw only when `total_events % update_every == 0` or on the last row (`239-240`).
- **Return value:** summary dict (`309-317`).
- **Error handling:** none; any exception ends the scan and discards state.

### 7.5 Severity grading (`16-31`, `214`)
`dict.get(label, "Medium")`. Keys `"FTP-Patator"` and `"Web Attack   Sql Injection"` are **unreachable** because the RF cannot output them; the three-space web-attack keys do not equal the real class strings (`"Web Attack � …"`), so those labels fall to the default "Medium" — which happens to equal their configured tier. **VERIFIED**; no current behavioural impact, but fragile.

### 7.6 Dashboard renderer (`91-149`, `180-301`)
`st.empty()` placeholders created once (`181-193`) and refilled with `with placeholder.container():` blocks. `show_radar` injects static CSS plus one value, `int(threat_level*100)`, via `unsafe_allow_html=True` (`149`) — safe because the interpolated value is an int. `threat_level = anomaly_count / max(1, min(total_events, 500))` (`242-243`) mixes a cumulative numerator with a capped denominator (F7).

### 7.7 LLM reporter (`38-55`, `386-416`)
Builds a text summary from the returned dict (`390-399`), wraps it in a fixed prompt (`401-411`), posts with `stream: False` and `timeout=120`, returns `.json()["response"]` or the string `[LLM ERROR] <exception>`. The reply — success or error — is displayed with `st.info` (`416`), so errors look like reports. No retry, no auth, no output validation.

## 8. Logging, monitoring, diagnostics
None. No `logging`, `print`, metrics, or health endpoint (grep). Diagnostics are limited to Streamlit's own tracebacks and the `[LLM ERROR]` text.
