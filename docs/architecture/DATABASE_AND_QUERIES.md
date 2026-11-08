# As.Tr.Id — Persistence, Data Operations and Data Lifecycle

Commit `792dbb2f`. Labels: **VERIFIED / INFERRED / UNKNOWN**.
Diagram: [`diagrams/05-data-flow.html`](diagrams/05-data-flow.html)

## 1. Persistence mechanisms actually used

| Mechanism | Used? | Evidence |
|---|---|---|
| Relational DB (SQLite/PostgreSQL/…), ORM, migrations | **No** | no import of `sqlite3`, `sqlalchemy`, `psycopg`; no `.sql`/migration files; grep of the source for `sqlite|sqlalchemy|psycopg|redis` is empty |
| Document DB, Redis, object storage, queue | **No** | same grep; imports at `1-7` |
| File **read**: model bundle | **Yes — only file access in the program** | `open(MODEL_PATH, "rb")` at `streamlit_app.py:64` is the sole `open(` call |
| File **write** (CSV/JSON/pickle/logs) | **No** | grep for `to_csv|to_pickle|open(` shows only line 64 |
| In-process cache | Yes — `@st.cache_resource` on `load_artifacts` (`62`) | model bundle only |
| `st.session_state`, `st.cache_data` | **No** | grep |
| Uploaded CSV | held in memory by Streamlit/pandas for one script run (`365`) | not saved by the app |

**There are therefore no tables, collections, columns, keys, indexes, foreign keys, migrations, or SQL in this repository.** Any "schema" below describes the binary model artifact and in-memory structures, not a deployed database. I did not invent tables or queries.

## 2. Artifact "schema" (the closest thing to a schema)

```mermaid
flowchart LR
  B["bundle (dict, 8 keys)"] --> P["preprocessor: ColumnTransformer"]
  B --> I["iso_forest: IsolationForest (200 trees)"]
  B --> R["rf_clf: RandomForestClassifier (300 trees)"]
  B --> M["feature_columns[79], numeric_columns[78], categorical_columns[' Label'], label_col, attack_classes[12]"]
  P --> N["num: StandardScaler x 78 cols"]
  P --> C["cat: OneHotEncoder x 1 col (' Label', 15 categories)"]
  N --> V["93-dim vector: 0..77 scaled, 78..92 label one-hot"]
  C --> V
  V --> I
  V --> R
```

Details of each element are in `COMPONENT_MAP.md` §6. The artifact is created **outside this repo** (training code absent, README:62), is read-only at runtime, and is versioned only by Git blob identity (`242b8639…`). **VERIFIED.**

## 3. Data-operation inventory (equivalent of a query inventory)

The program's "queries" are pandas/NumPy/scikit-learn operations on in-memory data. No SQL is generated or executed anywhere (**VERIFIED**).

| # | Operation (representation) | Source | Trigger | Inputs (origin) | Output → consumer |
|---|---|---|---|---|---|
| D1 | `pickle.load(open(MODEL_PATH,"rb"))` → dict | `64-65` (`load_artifacts`) | first `main()` run per process | constant path (`12`) | bundle → `main` (`334`) → `stream_simulation` |
| D2 | `pd.read_csv(uploaded)` → DataFrame | `365` | file uploaded, every rerun | user file | `df` → trim/shape display |
| D3 | `df.iloc[:max_rows].copy()` | `372-373` | `0 < max_rows < len(df)` | sidebar value | `df_sim` |
| D4 | add missing columns: `df[c] = 0` | `74-77` | each scan | `feature_columns` ∖ `df.columns` | mutated frame |
| D5 | `df.replace([±inf], NaN).fillna(0)` | `79-80` | each scan | whole frame | cleaned frame (new object) |
| D6 | `df[feat_cols]` projection (79 cols) | `82` | each scan | cleaned frame | `X` |
| D7 | `ColumnTransformer.transform(X)` → ndarray `(n, 93)` | `83` | each scan | `X` | `X_trans` (kept for the whole loop) |
| D8 | `df.iloc[i]` → Series | `199` | every event | loop index | metadata (`getattr`) |
| D9 | `X_trans[i-1].reshape(1,-1)` | `201` | every event | `X_trans` | `x_row` (**off-by-one**) |
| D10 | `iso.predict(x_row)` / `iso.decision_function(x_row)` | `202-203` | every event | `x_row` | ±1 flag, score |
| D11 | `rf.predict(x_row)` | `210` | only if flag == −1 | `x_row` | attack label (str) |
| D12 | dict increments `attack_counts`, `severity_counts`, `top_src_ip` | `211-219` | anomalies | label, severity, IP | counters |
| D13 | list append + slice `recent_events[-40:]` | `227-234` | every event | per-event dict | log table (`300`) |
| D14 | `cumulative_anomalies.append` | `236` | every event | counter | timeline (`269-275`) |
| D15 | DataFrame construction for charts | `260-266`, `269-275`, `280-286`, `290-296`, `300` | every N events | counters | `st.bar_chart` / `line_chart` / `dataframe` |
| D16 | `sorted(top_src_ip.items(), …)[:5]` | `315` | end of scan | counter | summary dict → prompt (`397`) |

**Transaction boundaries / rollback:** none — no durable state exists to roll back. **Indexes / constraints:** none. **Joins / aggregations:** only dictionary counting and `sort_values`.

### Complete read path (artifact)
`streamlit run` → `main()` (`325`) → `load_artifacts()` (`334`) → `open(MODEL_PATH,"rb")` (`64`) → `pickle.load` (`65`) → dict returned (`66`) → used by `preprocess_df` (`71-72`) and `stream_simulation` (`167-168`).

### Complete write path
**None to storage.** The nearest equivalent is the in-memory update chain `rf.predict` (`210`) → `attack_counts[label] += 1` (`211`) → `severity_counts[sev] += 1` (`215`) → `top_src_ip[src_ip] += 1` (`219`) → `recent_events.append` (`227`), all discarded at the end of the script run.

## 4. Data lifecycle

| Stage | What happens | Integrity protections |
|---|---|---|
| Create | CSV uploaded; one `DataFrame` | none (no schema/size/encoding checks) |
| Validate | **not done**; missing columns become 0, inf/NaN become 0 (`74-80`) | silent defaulting hides bad input |
| Transform | scale 78 numeric columns; one-hot the label column (`83`) | transform fitted on training data (2,830,743 rows) |
| Score | IF, then RF for anomalies | none beyond library behaviour |
| Update | local counters; log keeps last 40 events | – |
| Delete | all state discarded when the script reruns or the session ends | – |
| Recover | not possible; nothing is persisted | – |
| Idempotency / retries / duplicates | not applicable / none / not detected | – |

### Cleaning side effects worth knowing (**VERIFIED** code, impact **INFERRED**)
- `inf → NaN → 0` converts rate columns such as `Flow Bytes/s` and `Flow Packets/s`, when infinite in CICIDS, into 0 — a value that also means "no traffic".
- Zero-filling absent columns uses a numeric 0 even for the string-valued `' Label'` column.

## 5. Memory and performance characteristics
- `X_trans` is a dense `rows × 93` float64 matrix (8 B each): 1,000 rows ≈ 0.74 MB; 500,000 rows ≈ 372 MB (arithmetic). `max_rows = 0` removes the cap (`372-376`).
- Three single-row model calls per anomalous event (`202`, `203`, `210`) rather than batched calls; the cumulative anomaly list is re-plotted in full at each refresh, so total plotting work grows roughly quadratically with rows ÷ `update_every`. (Magnitudes **INFERRED**; not profiled.)
- No N+1-style database issue exists because there is no database.

## 6. Future persistence suggestions (not implemented)
If alerts must outlive a session, add a table such as `alerts(scan_id, event_ts, src_ip, dst_ip, predicted_label, severity, if_score, created_at)` with an index on `(scan_id, severity)`, keyed idempotently by `(scan_id, row_number)`. This is a **proposal**, not something found in the code. See `IMPROVEMENTS.md` P2-6.
