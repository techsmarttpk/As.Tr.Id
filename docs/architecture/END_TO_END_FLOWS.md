# As.Tr.Id — End-to-End Workflow Traces

Commit `792dbb2f`. Labels: **VERIFIED / INFERRED / UNKNOWN**. Line references are to `streamlit_app.py`.
Diagrams: [`04-scan-sequence`](diagrams/04-scan-sequence.html) · [`06-detection-workflow`](diagrams/06-detection-workflow.html) · [`05-data-flow`](diagrams/05-data-flow.html)

Five workflows are traced: **W1** network record → prediction → alert (the core path), **W2** startup and model load, **W3** AI incident report, **W4** rerun/interruption, **W5** non-matching CSV. No workflow touches a database, so "database queries" are replaced by the data operations D1-D16 in `DATABASE_AND_QUERIES.md`.

---

## W1 — One network record to prediction to alert

**What "alert" means here (VERIFIED).** There is no alert object, queue, notification, or store. An *alert* is only (a) an increment of `severity_counts[sev]` (`215`) and (b) a row in `recent_events` whose `Predicted` is not `BENIGN` (`227-233`). Nothing is emitted outside the browser.

### Initiation
User clicks **▶ Start radar scan** (`378`) after uploading a CSV (`359-365`).

### Call chain
1. `main()` builds `df_sim` (`372-376`) and calls `stream_simulation(df_sim, artifacts, delay_sec=delay, update_every=update_every)` (`379-384`).
2. `stream_simulation` pulls `iso = artifacts["iso_forest"]`, `rf = artifacts["rf_clf"]` (`167-168`) and calls `preprocess_df(df, artifacts)` (`170`):
   - add missing feature columns as 0 (`74-77`) → replace ±inf with NaN and NaN with 0 (`79-80`) → select the 79 columns (`82`) → `pre.transform(X)` (`83`) → `X_trans` of shape `(n, 93)`.
3. Counters, empty lists, and Streamlit placeholders are created (`172-195`).
4. **Loop** `for i in range(len(df))` (`198`):
   1. `row = df.iloc[i]` (`199`) — used only for metadata.
   2. `x_row = X_trans[i - 1].reshape(1, -1)` (`201`) — **BUG**: features come from row *i−1*; for `i = 0` NumPy wraps to the *last* row.
   3. `iso_pred = iso.predict(x_row)[0]` (`202`) (`+1` normal, `-1` anomaly) and `iso_score = iso.decision_function(x_row)[0]` (`203`).
   4. `total_events += 1`; `label = "BENIGN"` (`205-206`).
   5. If `iso_pred == -1` (`208`): `anomaly_count += 1` (`209`) → `label = rf.predict(x_row)[0]` (`210`) → `attack_counts[label] += 1` (`211`) → `sev = ATTACK_SEVERITY.get(label, "Medium")` (`214`) → `severity_counts[sev] += 1` (`215`) → `src_ip = getattr(row, "Source_IP", getattr(row, "Src_IP", "Unknown"))` (`218`) → `top_src_ip[src_ip] += 1` (`219`).
   6. `last_label = label` (`221`); metadata `ts`, `src`, `dst` read via `getattr` defaults (`223-225`).
   7. Append an event dict (`Timestamp`, `Src IP`, `Dst IP`, `IF score`, `Predicted`) and keep the last 40 (`227-234`); `cumulative_anomalies.append(anomaly_count)` (`236`).
   8. **Throttle:** `if total_events % update_every != 0 and total_events != len(df): continue` (`239-240`).
   9. Compute `threat_level = anomaly_count / max(1, min(total_events, 500))` (`242-243`) and redraw radar, KPIs, attack bar chart, cumulative timeline, severity chart, top-IP chart, event table (`246-301`).
   10. `time.sleep(delay_sec)` (`303`) — once per redraw.
5. After the loop, return the summary dict (`306-318`) to `main()`.

### Validation and business rules
- *Validation:* none beyond widget bounds. *Rules:* anomaly = IF output −1; attack type = RF output; severity = dict lookup with default "Medium" (`16-31`, `214`).
- Whether an IF false positive is possible: yes, and the RF has no BENIGN class, so it will be named as one of 12 attacks (VERIFIED: `rf_clf.classes_` excludes BENIGN).

### Worked example (ILLUSTRATIVE — not from a run)
For a five-row file, the rows whose features are actually scored for `i = 0..4` are `[4, 0, 1, 2, 3]` (checked with a tiny NumPy snippet reproducing `X[i-1]`). So the event shown as row 3 in the log, with row 3's IP/timestamp, was classified from row 2's features.

### Success / failure
- *Success:* final redraw on the last row (`239`), summary returned.
- *Failure:* any exception (bad dtype from `transform`, `KeyError`, etc.) propagates; Streamlit prints a traceback; counters are lost. There is no `try/except` in the loop.
- *Retry / recovery / duplicate handling:* none; a rerun starts over.
- *Tests:* none.

---

## W2 — Startup and model load
1. Browser opens the Streamlit page → script runs → `main()` (`325`).
2. `load_artifacts()` (`334` → `62-66`): first call executes `open(MODEL_PATH,"rb")` + `pickle.load`; later calls return the cached object (`@st.cache_resource`, **INFERRED** semantics).
3. **Failure:** `FileNotFoundError` (path is `D:\Projects\As.Tr.Id\…`, `12`), `UnpicklingError`, or library-version problems abort the page before any control renders. **Recovery:** edit `MODEL_PATH` and refresh (README:84).
4. **Security note:** `pickle.load` executes whatever the file instructs; the file is a committed binary with no integrity check.

## W3 — AI incident report
1. After `stream_simulation` returns, `main()` writes a heading (`387-388`), formats `summary_text` (`390-399`) and `ai_prompt` (`401-411`).
2. `with st.spinner(...)`: `ask_ollama(ai_prompt)` (`413-414`) → `requests.post("http://localhost:11434/api/generate", json={model, prompt, stream: False}, timeout=120)` (`43-50`) → `raise_for_status()` (`52`) → `.json().get("response","")` (`53`).
3. `st.info(ai_reply)` (`416`).
4. **Failure:** any exception, including connection refused, timeout (120 s), HTTP 4xx/5xx, and invalid JSON, becomes the string `[LLM ERROR] <message>` (`54-55`), shown in the same info box. The dashboard computed before the call is already on screen; the UI blocks for up to 120 s.
5. **Retry / duplicates:** none. **Tests:** none.

## W4 — Rerun / interruption (INFERRED Streamlit behaviour)
Moving any sidebar widget during a scan triggers a script rerun that stops the running loop; the new run sees `st.button` as `False`, so no scan or report is drawn and all counters are gone. The app has no `st.session_state` (grep) to keep results. Fix: `IMPROVEMENTS.md` P2-6.

## W5 — A CSV that does not match training headers
1. `read_csv` (`365`) succeeds, shape shown (`366-369`).
2. `preprocess_df` adds every absent name in `feature_columns` as 0 (`74-77`). Three cases (all **INFERRED** for model outputs; the *code path* is VERIFIED):
   - **CICIDS day file with ` Label`:** every feature present; the **true label** enters both models as 15 one-hot inputs (F1). Predictions are then not a fair test of detection.
   - **Same features but no label column:** `' Label'` becomes 0; the encoder emits an all-zero one-hot block (unknown → ignored), a pattern the RF never saw in training.
   - **Headers with leading spaces stripped:** all 79 names are "missing" → a constant-zero (then scaled) matrix → every row scores identically with no warning.
3. There is no check, warning, or count of defaulted columns.

---

## Sequence summary
See [`diagrams/04-scan-sequence.html`](diagrams/04-scan-sequence.html). Participants: Analyst → `main()` → model file (once) → `stream_simulation` → sklearn objects (preprocess once, IF per row, RF per anomaly) → dashboard (every N rows) → summary → Ollama → `st.info`.
