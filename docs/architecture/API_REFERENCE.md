# As.Tr.Id — Interface Reference

Commit `792dbb2f`. Labels: **VERIFIED / INFERRED / UNKNOWN**.

## 0. Summary
As.Tr.Id exposes **no HTTP routes, WebSocket endpoints, RPC services, or CLI commands of its own**. The file imports only `time`, `collections`, `requests`, `numpy`, `pandas`, `streamlit`, `pickle` (`streamlit_app.py:1-7`); there is no web framework, router, or argument parser. **VERIFIED.**

Its externally relevant interfaces are therefore:

| # | Interface | Direction |
|---|---|---|
| 1 | Process entry: `streamlit run streamlit_app.py` | in |
| 2 | Streamlit page controls (sidebar, uploader, button) | in (user) |
| 3 | CSV input contract | in (data) |
| 4 | Ollama `POST /api/generate` | **out** |
| 5 | Python contract with the pickled model bundle | in (file) |

Authentication and authorization: **not implemented** for any of them.

## 1. Process entry
`streamlit run streamlit_app.py` (README:81). The module's `__main__` guard (`422-423`) calls `main()`. Streamlit port, address, and server options are **not configured in the repo** (no `.streamlit/config.toml`) → defaults apply (**UNKNOWN** values; not in repo).

## 2. Page controls

| Control | Widget (lines) | Range / default | Effect |
|---|---|---|---|
| Delay between events (seconds) | `st.sidebar.slider` (`337-343`) | 0.05-1.0, default 0.15, step 0.05 | passed as `delay_sec`; the sleep happens **once per UI refresh**, not per event (`303`) |
| Max rows to simulate (0 = all) | `number_input` (`344-349`) | ≥ 0, default 1000, step 100 | `0 < max_rows < len(df)` → `df.iloc[:max_rows].copy()` (`372-373`); `0` → whole file |
| UI update every N events | `slider` (`350-357`) | 1-20, default 5, step 1 | redraw throttle (`239-240`) |
| CSV upload | `st.file_uploader(type=["csv"])` (`359-362`) | one file | parsed by `pd.read_csv` (`365`) |
| ▶ Start radar scan | `st.button` (`378`) | – | runs `stream_simulation` then the AI report |

Any widget interaction reruns the script; because nothing is stored in `st.session_state`, the button returns `False` again and the dashboard/report disappear (**INFERRED**, Streamlit semantics).

## 3. CSV input contract (what the code actually needs)

**Required (silently defaulted to 0 if absent):** the 79 names in `artifacts["feature_columns"]` (`71`, `74-77`), spelled exactly as in the pickle, *including leading spaces*. The 78 numeric names, then `' Label'`:

```
' Destination Port', ' Flow Duration', ' Total Fwd Packets', ' Total Backward Packets',
'Total Length of Fwd Packets', ' Total Length of Bwd Packets', ' Fwd Packet Length Max',
' Fwd Packet Length Min', ' Fwd Packet Length Mean', ' Fwd Packet Length Std',
'Bwd Packet Length Max', ' Bwd Packet Length Min', ' Bwd Packet Length Mean',
' Bwd Packet Length Std', 'Flow Bytes/s', ' Flow Packets/s', ' Flow IAT Mean', ' Flow IAT Std',
' Flow IAT Max', ' Flow IAT Min', 'Fwd IAT Total', ' Fwd IAT Mean', ' Fwd IAT Std',
' Fwd IAT Max', ' Fwd IAT Min', 'Bwd IAT Total', ' Bwd IAT Mean', ' Bwd IAT Std',
' Bwd IAT Max', ' Bwd IAT Min', 'Fwd PSH Flags', ' Bwd PSH Flags', ' Fwd URG Flags',
' Bwd URG Flags', ' Fwd Header Length', ' Bwd Header Length', 'Fwd Packets/s',
' Bwd Packets/s', ' Min Packet Length', ' Max Packet Length', ' Packet Length Mean',
' Packet Length Std', ' Packet Length Variance', 'FIN Flag Count', ' SYN Flag Count',
' RST Flag Count', ' PSH Flag Count', ' ACK Flag Count', ' URG Flag Count',
' CWE Flag Count', ' ECE Flag Count', ' Down/Up Ratio', ' Average Packet Size',
' Avg Fwd Segment Size', ' Avg Bwd Segment Size', ' Fwd Header Length.1',
'Fwd Avg Bytes/Bulk', ' Fwd Avg Packets/Bulk', ' Fwd Avg Bulk Rate', ' Bwd Avg Bytes/Bulk',
' Bwd Avg Packets/Bulk', 'Bwd Avg Bulk Rate', 'Subflow Fwd Packets', ' Subflow Fwd Bytes',
' Subflow Bwd Packets', ' Subflow Bwd Bytes', 'Init_Win_bytes_forward',
' Init_Win_bytes_backward', ' act_data_pkt_fwd', ' min_seg_size_forward', 'Active Mean',
' Active Std', ' Active Max', ' Active Min', 'Idle Mean', ' Idle Std', ' Idle Max',
' Idle Min', ' Label'
```

**Optional metadata** read with `getattr(row, name, default)` on a *pandas Series* (`218`, `223-225`): `Timestamp` (default: row index `i`), `Source_IP`/`Src_IP` (default `"Unknown"` for the top-IP counter, `""` for the log), `Destination_IP`/`Dst_IP` (default `""`). Because `getattr` on a Series only resolves index labels that are exact identifiers, CICIDS headers such as `Source IP` or ` Timestamp` do **not** match (verified with a small pandas experiment; exact dataset headers **INFERRED**). The comment at `217` ("after itertuples") describes a different access method than the one used (`df.iloc[i]`, `199`).

**Behaviour on bad input:** no validation. Missing columns → zeros; ±inf/NaN → 0 (`79-80`); wrong dtype → whatever `transform` raises; non-UTF-8 → `read_csv` raises (**INFERRED**).

## 4. Outbound API — Ollama `POST /api/generate`

| Aspect | Value (source) |
|---|---|
| URL | `http://localhost:11434/api/generate` — plain HTTP, hard-coded (`44`) |
| Method | `POST`, JSON body via `requests.post(..., json=...)` (`43-49`) |
| Body | `{"model": "llama3.2", "prompt": <str>, "stream": false}` (`45-49`, `13`) |
| Headers | none set; **no authentication** |
| Timeout | 120 s (`50`) |
| Success | `res.json().get("response", "")` (`53`) → str (empty string if key missing) |
| Errors | `raise_for_status()` (`52`) then a blanket `except Exception as e: return f"[LLM ERROR] {e}"` (`54-55`) — covers connection refused, timeout, HTTP 4xx/5xx, bad JSON |
| Retries | none |

**Prompt (`401-411`):** fixed role text ("AI SOC Analyst"), asks for (1) a 3-5 line situational report, (2) three mitigations, (3) one tuning suggestion, followed by `summary_text` (`390-399`): total events, anomalies, final threat %, the `attack_counts` and `severity_counts` dict reprs, `top_src_ip` list of `(ip, count)`, and the last label.

**Illustrative example** (shape only; the repo contains no recorded response — Ollama's response field named `response` is what the code reads):

```jsonc
// request body (ILLUSTRATIVE values)
{ "model": "llama3.2",
  "prompt": "\nYou are an AI SOC Analyst. ...\nSummary:\n\nTotal events: 1000\nTotal anomalies: 312\nFinal threat level: 62.40%\n\nAttack counts: {'DoS Hulk': 180, 'PortScan': 90, 'Bot': 42}\nSeverity counts: {'High': 180, 'Medium': 132}\nTop attacking IPs (ip, count): [('Unknown', 312)]\nMost recent detected label: BENIGN\n",
  "stream": false }
// response consumed by the app (ILLUSTRATIVE)
{ "response": "Situational report: ..." }
```

Note the illustrative `('Unknown', 312)` and a threat percentage that can exceed 100 % — both are real consequences of F6/F7, not test data.

## 5. Python contract with the model bundle
`pickle.load` must return a mapping with at least:

| Key used | Where | Used as |
|---|---|---|
| `feature_columns` | `71`, `74-82` | column check/selection |
| `preprocessor` | `72`, `83` | `.transform(X)` → ndarray `(n, 93)` |
| `iso_forest` | `167`, `202-203` | `.predict` (±1), `.decision_function` |
| `rf_clf` | `168`, `210` | `.predict` → str label |

`ATTACK_SEVERITY` keys are not validated against `rf_clf.classes_`.

## 6. Request trace (adapted to this app)
**Browser → Streamlit server (script rerun) → `main()` → widgets/uploader → `read_csv` → `stream_simulation` → `preprocess_df` → sklearn objects (in-process) → counters → placeholders → returned summary → `ask_ollama` → Ollama (HTTP) → `st.info`.** No middleware, authentication layer, repository/ORM, or database exists between those steps. See `END_TO_END_FLOWS.md` for the line-level chain and `diagrams/04-scan-sequence.html` for the sequence.

## 7. Tests
None exist for any interface (`git ls-files`).
