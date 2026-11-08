# As.Tr.Id — Amazon SDE Intern Interview Guide

Everything below is grounded in the code at commit `792dbb2f` (see `ARCHITECTURE_OVERVIEW.md` for evidence labels). **Source-code facts** are stated plainly; anything that depends on *your* experience is written as `[YOU: …]` — fill it in only with what is true. Do not claim outcomes (accuracy, users, latency) that `CONTRIBUTION_EVIDENCE.md` shows you have not measured.

## 0. Ground rules for using this project in an interview
1. Lead with what it is: a **demonstration** of a detection pipeline on replayed CICIDS2017 data, not a production IDS (README:5, 88).
2. Volunteer one limitation early — it reads as engineering maturity. Strongest honest ones: no live capture, no persistence, no evaluation.
3. If you have *not* personally verified the two defects in §1 (the label feature and the off-by-one), present them as "I traced the code and found…" only after you have reproduced them yourself. Reproduce first (see §6).
4. Amazon interviewers probe depth: be ready to open the file and point at line numbers.

## 1. Facts cheat-sheet (all VERIFIED)

| Fact | Value | Where |
|---|---|---|
| App size | 1 file, 423 lines, 6 functions | `streamlit_app.py` |
| Pipeline | IF → (if −1) RF → severity → counters → dashboard → Ollama summary | `198-303`, `386-416` |
| IF | 200 trees, `max_samples_` 256, `contamination='auto'`, `offset_` −0.5, fitted on 200,000 rows | pickle |
| RF | 300 trees, `class_weight='balanced'`, `max_features='sqrt'`, 12 classes, no BENIGN | pickle |
| Scaler | `StandardScaler` on 78 columns, fitted on 2,830,743 rows | pickle |
| Model input width | 93 = 78 numeric + 15 one-hot **of the true label** | pickle |
| RF importance on label columns | 28.6 %; 100/300 trees split first on a label column | computed from stored trees |
| sklearn version in artifact | 1.2.2 | pickle |
| Persistence | none (only read: the model file, `64`) | grep |
| Tests / CI / Docker / logging | none | `git ls-files`, grep |
| Known bugs | `X_trans[i-1]` (`201`); threat level can exceed 100 % (`242-243`); `sleep` per redraw (`303`); severity keys drift (`16-31`); IP/timestamp lookup (`218`, `224-225`) | source |
| LLM | Llama 3.2 via Ollama, `POST localhost:11434`, 120 s timeout, no retry | `38-55` |

## 2. Scripts

### 60–90 seconds
See `ARCHITECTURE_OVERVIEW.md` §1.

### Two-minute architecture walkthrough
"It's one Streamlit process. `main()` loads a pickled bundle once — a fitted preprocessor, an Isolation Forest, and a Random Forest. The user uploads a CICIDS CSV; I clean it and transform the whole file once, then loop over rows. Stage one is the Isolation Forest: −1 means anomaly. Only anomalies go to the Random Forest, which returns one of twelve attack names; a dictionary maps the name to Critical, High, or Medium. I keep running counters and the last forty events, redraw the dashboard every N rows, and at the end I send the aggregate counts to a local Llama 3.2 through Ollama to produce a short SOC report. There's no database; everything is in memory, which is also the main limitation — and it's a replay, not live capture."

### Five-minute deep walkthrough (outline)
1. **Data and model** (60 s): CICIDS flow features, 78 numeric; two-stage rationale (§3 Q13-14).
2. **Request trace** (90 s): click → `stream_simulation` → `preprocess_df` (`74-83`) → loop (`198-303`) with line numbers.
3. **State and UI** (45 s): locals, placeholders, throttle, no `session_state`.
4. **LLM step** (30 s): prompt, timeout, graceful failure (`54-55`).
5. **What I found when I audited it** (75 s): label in the feature set; off-by-one; silent zero-fill; no BENIGN class; no evaluation. `[YOU: say which of these you verified yourself.]`
6. **What I'd do next** (30 s): retrain without the label, fix indexing, add tests and an evaluation harness, vectorise inference, persist alerts.

## 3. Technical questions with model answers

Each answer is a model, not a script. Follow-ups are what a good interviewer asks next.

**Q1. Walk me through what happens when you click "Start radar scan".**
*Answer:* The button (`378`) calls `stream_simulation(df_sim, artifacts, delay, update_every)` (`379-384`). It pulls the models from the bundle (`167-168`), runs `preprocess_df` once for the whole frame (`170` → `69-84`), creates placeholders (`181-193`), then loops over rows (`198`). Per row it scores with the Isolation Forest, optionally the Random Forest, updates counters and the event log, and redraws every N rows (`239-303`). It returns a summary dict (`309-317`) that `main()` turns into an LLM prompt (`390-411`).
*Follow-ups:* Where does time go? (per-row model calls, redraws.) What's blocking? (`sleep`, Ollama call.)  *LP:* Dive Deep.

**Q2. Which function handles this, and what does it call?**
*Answer:* `stream_simulation` (`156-318`). It calls `preprocess_df`, `iso.predict`, `iso.decision_function`, `rf.predict` for anomalies, `show_radar`, various `st.*` calls and `time.sleep`.

**Q3. Which tables are read or modified?**
*Answer:* None — there is no database. The only file read is the model pickle (`64`); nothing is written (grep for `open(`, `to_csv`). State is in function locals and one `@st.cache_resource` object.
*Follow-up:* "So how would you persist alerts?" → `alerts(scan_id, row_number, ts, src_ip, dst_ip, label, severity, if_score)` with a unique `(scan_id, row_number)` for idempotency; index `(scan_id, severity)`. (Proposal, not implemented.)

**Q4. What query is executed, and how do you know?**
*Answer:* No SQL exists. The equivalent operations are pandas/sklearn calls listed in `DATABASE_AND_QUERIES.md` (D1-D16). I know because the imports (`1-7`) contain no database library and a grep for `sqlite|sqlalchemy|psycopg|redis` is empty. Be precise rather than inventing queries.

**Q5. What happens if the database is unavailable?** *(adapt: what if a dependency is?)*
*Answer:* There's no DB, so I'd say which dependencies *can* fail. Ollama down → `[LLM ERROR]` text, rest of the app fine (`54-55`). Model file missing → startup traceback because `load_artifacts` isn't guarded (`334`). I'd add a clear error panel and a health check.

**Q6. What if the process crashes midway through a scan?**
*Answer:* All counters are local variables (`172-178`), so everything is lost and the user restarts from row 0. For a real system I'd checkpoint `(scan_id, last_row, counters)` or persist each alert as it is produced so a restart can resume.

**Q7. How do you prevent duplicate processing?**
*Answer:* Currently I don't — there are no retries, queues, or stored outputs, so nothing can be reprocessed behind your back, but also nothing is idempotent. With persistence I'd key results by `(scan_id, row_number)` and use upserts.

**Q8. A user says "Top attacking IPs" is always 'Unknown'. How do you debug it?**
*Answer:* Check the code at `218`: it uses `getattr` on a *Series* (`199`) with names `Source_IP`/`Src_IP`. Series attribute lookup only matches exact identifiers; CICIDS headers like `Source IP` don't match. I confirmed the behaviour with a small pandas test. Fix: strip header whitespace and index explicit columns. Then add a fixture test with real header names. *LP:* Dive Deep, Ownership.

**Q9. What is the bottleneck if the file is 10× bigger?**
*Answer:* Memory first — `X_trans` is dense `rows × 93 × 8 B` (500k rows ≈ 372 MB) and `max_rows=0` removes the cap (`372-376`). Then time: three single-row model calls per event and full re-plotting of the cumulative list every refresh. Fix: batch inference, rolling windows, chunked reading. (Magnitudes inferred, not profiled.)

**Q10. Which component would you change first, and why?**
*Answer:* The model artifact: it includes the ground-truth label as an input (93 = 78 + 15). Until that's fixed, no accuracy number means anything. Second, the one-character indexing fix at `201`. Both are higher value than UI polish.

**Q11. How would you test the row-alignment edge case?**
*Answer:* Extract the per-row step into a pure function, feed `X_trans` where row *k* is `[k]`, and assert that scoring event *i* reads `X_trans[i]`; add a case for `i = 0` (must not wrap to the last row).

**Q12. What trade-off did you make, and what alternative did you consider?**
*Answer (grounded options):* Tolerant preprocessing (zero-fill, NaN→0) avoided crashes but hid schema errors; alternative is strict validation with counts of imputed cells. Or: the local LLM gave privacy and zero cost but a 120 s blocking call; alternative is a templated report. `[YOU: pick the one you actually weighed.]`

**Q13. Why Isolation Forest first?**
*Answer:* It's unsupervised and cheap, so it can gate the heavier classifier and could in principle flag unseen attacks. *But:* its `contamination='auto'` threshold (`offset_ = −0.5`) isn't tuned, and I can't tell from the repo what data it was fitted on (200,000 rows; the label one-hot columns are never split on, which suggests a single-class fit — inference).
*Follow-up:* "How would you choose the threshold?" → precision/recall curve on a validation set at the operating FPR the SOC can tolerate.

**Q14. Why not one multiclass model?**
*Answer:* A single model including BENIGN would avoid the two-stage error compounding; the current RF has no benign class, so every IF false positive becomes an attack label (`classes_` has 12 attacks). I would compare both with per-class PR on a day-wise split.

**Q15. How do you handle class imbalance?**
*Answer:* The RF uses `class_weight='balanced'` (pickle). That reweights the loss but doesn't prove performance on rare classes like Heartbleed/Infiltration; I'd report per-class recall and use PR-AUC rather than accuracy.

**Q16. Which metrics, and why not accuracy?**
*Answer:* CICIDS is dominated by benign flows, so accuracy rewards predicting benign. Use per-class precision/recall/F1, PR-AUC, and the benign false-positive rate, because alert fatigue is the SOC's real cost.

**Q17. How was the model evaluated?**
*Honest answer:* The repo has no evaluation or training code (README:62, 95, 102). `[YOU: describe what you actually did, with numbers you can reproduce — or say it wasn't evaluated and explain what you'd do.]` Never quote an accuracy you can't regenerate.

**Q18. What is data leakage, and does this project have it?**
*Answer:* Leakage is information at training time that won't exist at inference. Here the true `' Label'` is one-hot encoded into the model input (`categorical_columns = [' Label']`, both models expect 93 features). RF impurity importance on those columns is 28.6 % and in 100 of 300 trees it's the root split. At inference there is no label in real traffic, so the model sees an all-zero block it never trained on. Fix: drop it and retrain; add a contract test.
*LP:* Insist on the Highest Standards, Learn and Be Curious.

**Q19. How does the LLM report work and what can go wrong?**
*Answer:* Aggregate counts → fixed prompt → `POST /api/generate`, `stream: false`, 120 s (`401-411`, `43-50`). Risks: hallucinated advice, prompt content derived from CSV fields, blocking UI, errors shown like reports (`416`). Mitigations: structured output, distinct error display, async call, and keeping the human in the loop.

**Q20. How secure is it?**
*Answer:* Small surface, but real issues: `pickle.load` of a committed binary (`64-65`) executes code if the file is modified; no authentication or upload limits; plain-HTTP call to localhost; the only `unsafe_allow_html` interpolates an int (`149`). I'd hash-check the model or use `skops`/ONNX.

**Q21. Why Streamlit, and what would production look like?**
*Answer:* Streamlit = fastest path to an interactive demo. Production: packet capture + flow extraction → message queue → stateless scoring service (`/v1/score`) → alert store → dashboard; models in a registry; metrics and tracing; drift monitoring.

**Q22. If you exposed this as an API, what would the endpoints be?**
*Answer (proposal):* `POST /v1/flows:score` with `{flows:[{features…}]}` → `{results:[{anomaly, score, label, severity}]}` and `GET /healthz`. Validate schema, version the model in the response, set payload limits, authenticate, and return per-item errors.

**Q23. What's the hardest bug you hit?** `[YOU: only use a bug you personally fixed.]` A grounded candidate you can discuss *if you verify it*: tracing why the dashboard counts and the event table disagreed → off-by-one at `201`.

**Q24. How do you separate your contribution from the team's?**
*Answer structure:* `[YOU: state which parts you personally designed/implemented, what you reused from tutorials/libraries/AI assistance, and what you didn't do (e.g. the CICIDS dataset, CICFlowMeter, scikit-learn, Ollama).]` Commit metadata alone doesn't prove authorship.

**Q25. Is the shared model object thread-safe in Streamlit?**
*Answer:* The bundle is cached once per process and may be shared across sessions (`62`). scikit-learn prediction is generally read-only, so it's usually fine, but I haven't verified it here — I'd test with concurrent sessions.

**Q26. What does `contamination='auto'` do?**
*Answer:* In scikit-learn it uses the original paper's offset, `offset_ = −0.5`; the decision function is `score_samples − offset_`, and `predict` returns −1 where that is negative. The artifact confirms `offset_ = −0.5`.

**Q27. How big is the intermediate data?** *Answer:* `X_trans` has 93 float64 columns per row (≈0.74 MB per 1,000 rows).

**Q28. What would you log?** *Answer:* scan id, rows, defaulted columns, anomaly rate, per-stage latency, LLM latency and failure reason — none exists now.

## 4. Amazon Leadership Principles — evidence to cite

| Principle | Grounded evidence (from code) | What only you can add |
|---|---|---|
| **Dive Deep** | Traced indexing at `201`, `getattr` semantics (`218`), pickle internals (93-wide input) | how you discovered them |
| **Insist on the Highest Standards** | Spotting leakage; proposing contract tests and evaluation | what you changed |
| **Ownership** | Honest limitation list; README roadmap and scope note (README:5, 86-102) | what you shipped after finding issues |
| **Invent and Simplify** | Two-stage gate; throttled redraw; local LLM instead of cloud | why you chose them |
| **Learn and Be Curious** | Learned scikit-learn pipelines, IF vs RF, Streamlit rerun model | what you studied |
| **Customer Obsession** | Severity tiers and an analyst-style report are aimed at SOC users | whether real users ever saw it |
| **Bias for Action / Frugality** | Local-only stack, no paid services | – |

## 5. Whiteboard exercises (based on the real architecture)
1. **Draw the current system in two minutes** (use diagram 2): UI shell, loader, preprocessor, scorer, dashboard, LLM client, model file, Ollama.
2. **Fix the loop:** write corrected pseudo-code — normalise columns, assert schema, batch `decision_function`, `rf.predict` on the subset, replay with a rolling window.
3. **Real-time design:** sensor → flow extractor → queue → scoring workers → alert store → UI; discuss back-pressure, ordering, and at-least-once vs exactly-once alerts.
4. **Alert schema and idempotency:** table + unique key + upsert; how to deduplicate bursts from one source.
5. **Evaluation harness:** day-wise split, per-class PR, benign FPR, confusion matrix, model card.
6. **Safe model loading:** hash manifest, `skops`/ONNX, version pin, registry.

## 6. Reproduce the two findings yourself (do this before the interview)
- *Label in features:* in a Python session with scikit-learn 1.2.2 **and a model file you trust** (unpickling runs code), load the bundle and print `a["feature_columns"][-1]`, `a["categorical_columns"]`, `a["iso_forest"].n_features_in_`, `a["rf_clf"].n_features_in_`.
- *Off-by-one:* `import numpy as np; X = np.arange(5).reshape(5,1); [int(X[i-1,0]) for i in range(5)]` → `[4,0,1,2,3]`.

## 7. Honest explanations of known limitations
- **"It isn't real-time."** "It replays historical flows with a loop; live capture and SIEM integration are on the README roadmap, not built."
- **"No accuracy numbers?"** "I don't have a trustworthy evaluation yet — and my audit found the training features include the label, so I wouldn't quote scores from this artifact. Next step is retraining and a day-wise evaluation."
- **"Why is there no database?"** "It's a single-session demo; I'd persist alerts keyed by scan and row if it became a tool."
- **"Why pickle?"** "Convenient for train/serve parity; I'd harden it with a hash check or a safer format."
