# As.Tr.Id — Architecture Overview

| | |
|---|---|
| **Repository** | `techsmarttpk/As.Tr.Id` (GitHub), branch `main` |
| **Commit analysed** | `792dbb2f0cd2eeffe3ac50b10524ed87472c4a7b` ("readme file updated", 2026-08-10) |
| **Working tree** | clean at analysis time (`git status` empty); this `docs/` folder is the only addition |
| **Analysis date** | 2026-10-15 |
| **Method** | Static reading of every source line + structural inspection of the model pickle. The app was **not run** (no dependencies installed, none may be installed for this task). The pickle was read with an *inert* unpickler whose classes are stubs, so no code from the file was executed. |

**Evidence labels used everywhere in this folder**

- **VERIFIED** — established directly by source text, the pickle's stored state, or a command I ran.
- **INFERRED** — a reasonable reading that the evidence does not itself prove (usually library behaviour I did not execute).
- **UNKNOWN** — not enough evidence in the repo; the missing evidence is stated.

Line references look like `streamlit_app.py:201` and were checked against the committed bytes (the local copy has CRLF endings; line numbers are identical).

---

## 1. Executive overview

### What it is
As.Tr.Id ("Autonomous Threat and Intrusion Detection System") is a **single-file Streamlit demo** (`streamlit_app.py`, 423 lines) that replays an uploaded CICIDS2017 flow CSV one row at a time through a **two-stage scikit-learn pipeline** — an Isolation Forest to flag anomalies and a Random Forest to name the attack type — draws a live dashboard, and finally asks a **local Llama 3.2 model (via Ollama)** to write a short SOC-style summary.

- **Users:** a security-minded analyst or demo audience at the same machine (README:5, 88).
- **Problem it addresses:** show an ML-based detection → triage → narrative pipeline end to end on historical flow data.
- **What it is not** (README:5, 86-95, 99-102): no live packet capture, no SIEM/SOAR/MISP integration, no automated response, no retraining, no benchmarked accuracy.

### Principal user journeys
1. **Launch** — `streamlit run streamlit_app.py` (README:81); the model bundle loads once (`streamlit_app.py:334`, `62-66`).
2. **Configure + upload** — sidebar sliders and a CSV uploader (`336-365`).
3. **Scan** — press "▶ Start radar scan" (`378`); the dashboard updates every N rows (`239-303`).
4. **Read the AI report** — after the last row an Ollama call produces text shown in an info box (`386-416`).

### Major subsystems

| Subsystem | Lines | Role |
|---|---|---|
| UI shell `main()` | 325-419 | page setup, sidebar controls, upload, orchestration |
| Model loader `load_artifacts()` | 62-66 | `pickle.load` of the bundle, cached per process |
| Preprocessor `preprocess_df()` | 69-84 | zero-fill missing columns, clean inf/NaN, `ColumnTransformer.transform` |
| Streaming scorer `stream_simulation()` | 156-318 | per-row Isolation Forest → (if anomaly) Random Forest, counters, event log |
| Severity grading `ATTACK_SEVERITY` | 16-31 | label → Critical/High/Medium |
| Dashboard renderer | 91-149, 246-301 | KPI tiles, charts, event table, CSS "radar" |
| LLM reporter `ask_ollama()` | 38-55, 390-416 | prompt + `POST localhost:11434/api/generate` |
| Model artifact `network_ids_models.pkl` | (binary) | fitted preprocessor + two models + metadata |

### Technology stack

| Technology | Role |
|---|---|
| Python, Streamlit | UI and the only runtime (no separate backend) |
| pandas / NumPy | CSV parsing, cleaning, row access, small DataFrames for charts |
| scikit-learn **1.2.2** (version recorded inside the pickle) | `ColumnTransformer`, `StandardScaler`, `OneHotEncoder`, `IsolationForest`, `RandomForestClassifier` |
| `pickle` | model serialization (security implications in `SECURITY_AND_RELIABILITY.md`) |
| `requests` + Ollama (Llama 3.2) | local LLM incident summary |

### Classification
**Single-process, single-file monolith** (a "notebook-style" web app) with an **offline-trained ML artifact**. Evidence: all logic lives in one module with six functions (`COMPONENT_MAP.md`); no service boundary except the optional Ollama HTTP call (`43`); no database, queue, API server, container, or CI (`git ls-files` lists exactly `README.md`, `network_ids_models.pkl`, `streamlit_app.py`). It is *not* a distributed system, microservice set, or streaming pipeline — the "stream" is a `for` loop with a sleep (`198`, `303`).

### 60–90 second interview explanation
> "As.Tr.Id is a network-intrusion-detection demo I built around the CICIDS2017 dataset. A Streamlit app lets you upload a flow CSV and replays it row by row. Each row goes through a two-stage model: an Isolation Forest decides whether the flow is anomalous, and only anomalies go to a Random Forest that picks one of twelve attack types. The app maps each type to a severity, keeps running counters, and redraws a dashboard every few rows. When the replay ends, it sends the aggregate counts to a local Llama 3.2 through Ollama to produce an analyst-style report. It's honest to call it a demonstration: it replays historical data rather than capturing live traffic, there's no persistence or alert routing, and I've since found two real problems when I traced the code — an off-by-one when selecting each row's features, and the ground-truth label being included as a model input. I can walk through both and how I'd fix and properly evaluate the pipeline."
>
> *(The last sentence is only usable if you personally found/confirmed those issues — see `CONTRIBUTION_EVIDENCE.md`. Otherwise end after "no persistence or alert routing" and keep the findings for follow-up questions.)*

---

## 2. Implemented vs. claimed

| Capability | Status | Evidence |
|---|---|---|
| CSV upload + row-by-row replay | **Implemented** | `359-376`, `198-303` |
| Isolation Forest anomaly flag | **Implemented** | `167`, `202-208` |
| Random Forest attack typing (12 classes) | **Implemented** | `168`, `210`; classes in pickle |
| Severity mapping | **Implemented** (3 dead/unmatched keys) | `16-31`, `214` |
| Live dashboard | **Implemented** | `180-301` |
| LLM incident report | **Implemented**, optional, degrades to `[LLM ERROR]` text | `38-55`, `413-416` |
| Live capture, SIEM, SOAR, MISP, retraining, formal evaluation | **Not implemented** (README roadmap) | README:86-95; no code |
| Persistence, auth, logging, tests, containers, CI | **Not implemented** | grep + `git ls-files` |
| Training code / datasets / metrics | **Absent from repo** | README:62 |

## 3. Headline findings (details and priorities in `IMPROVEMENTS.md`)

| # | Finding | Status |
|---|---|---|
| F1 | Both models expect **93 inputs = 78 scaled numeric + 15 one-hot columns of the true `' Label'`**. The ground-truth label is a model feature. | **VERIFIED** (pickle: `n_features_in_ = 93` for both; `categorical_columns = [' Label']`; encoder categories = 15 labels) |
| F2 | RF impurity importance on the label one-hot columns is **28.6 %**; in **100 of 300** trees the root split is a label column. | **VERIFIED** (computed from stored tree arrays) |
| F3 | `X_trans[i - 1]` (`streamlit_app.py:201`) pairs row *i*'s metadata with row *i−1*'s features; row 0 scores the *last* row. | **VERIFIED** |
| F4 | Missing feature columns are silently zero-filled (`74-77`) — a CSV with stripped headers scores as all zeros without any error. | **VERIFIED** (code); effect on predictions **INFERRED** |
| F5 | RF has **no BENIGN/unknown class** (12 attack classes only), so every Isolation-Forest false positive becomes an attack label. | **VERIFIED** (`classes_`) |
| F6 | "Top attacking IPs" and event timestamps read `Source_IP`/`Src_IP`/`Timestamp` via `getattr` on a pandas row — normally resolves to `"Unknown"`/row index. | **VERIFIED** (code + pandas test); dataset column names **INFERRED** |
| F7 | `threat_level = anomalies_so_far / min(events, 500)` can exceed 100 %. | **VERIFIED** (`242-243`) |
| F8 | `time.sleep(delay)` runs once per *UI refresh* (every N rows), not per event. | **VERIFIED** (`239-240`, `303`) |
| F9 | No evaluation, tests, logging, persistence, or dependency pinning. | **VERIFIED** |

## 4. README vs. implementation

| README claim | Reality |
|---|---|
| "79 flow-level features … 78 scaled numerically" (README:58) | 78 numeric flow features **plus `' Label'`**, i.e. the target, fed through a one-hot encoder (pickle). The README's "features" count includes the label. |
| "Isolation Forest — 200 estimators, `contamination='auto'`" (README:59) | **Matches** pickle (`n_estimators=200`, `contamination='auto'`, `offset_=-0.5`, `max_samples_=256`, fitted on 200,000 rows). |
| "Random Forest — 300 estimators, `class_weight='balanced'`, 12 classes" (README:60) | **Matches** pickle (also `max_features='sqrt'`, bootstrap on). Class names contain U+FFFD where the original dash was lost. |
| "Preprocessing: StandardScaler + OneHotEncoder, fit during training" (README:61) | True, but the OneHotEncoder is on the **label** column — not mentioned. |
| "Top attacking source IPs" panel (README:51) | Wired to attribute names that usually don't exist (`218`, `224-225`); see F6. |
| "UI refreshes throttled (`update_every`)" (README:51) | **Matches** (`239-240`). |
| "Cached via `@st.cache_resource` … once per session" (README:47) | `cache_resource` caches per *process* across sessions (**INFERRED**, Streamlit semantics). |
| "Without Ollama … the app still works" (README:84) | **Matches** (`54-55`). |
| "Performance claims … are not benchmarked" (README:102) | **Correct and honest**; but note F1 means any metric computed with this artifact would be meaningless. |

## 5. Diagrams (open in a browser)

| # | File | Shows |
|---|---|---|
| 1 | [`diagrams/01-system-context.html`](diagrams/01-system-context.html) | actors, local trust boundary, Ollama and the model file |
| 2 | [`diagrams/02-components.html`](diagrams/02-components.html) | functions/components inside the Streamlit process |
| 3 | [`diagrams/03-deployment.html`](diagrams/03-deployment.html) | processes, files, ports as documented (single workstation) |
| 4 | [`diagrams/04-scan-sequence.html`](diagrams/04-scan-sequence.html) | runtime sequence of one scan |
| 5 | [`diagrams/05-data-flow.html`](diagrams/05-data-flow.html) | data movement, transformation, persistence (none) |
| 6 | [`diagrams/06-detection-workflow.html`](diagrams/06-detection-workflow.html) | per-event decision logic (IF gate → RF → severity → log) |

Each node carries `SRC` badges linking to the exact source ranges; the JSON behind each diagram is in `diagrams/sources/`. Edges that are inferred rather than read from a call site are limited to: the browser↔Streamlit session (README:81 only) in diagram 3. Generated with the `/archify` skill and checked by its validate / deliver / check / real-browser gates, then visually inspected by me in a 1440 px screenshot.

## 6. Document map

| File | Covers dossier sections |
|---|---|
| `ARCHITECTURE_OVERVIEW.md` (this) | A, headline findings, README discrepancies |
| `COMPONENT_MAP.md` | B, D (+ model-artifact anatomy) |
| `API_REFERENCE.md` | E (no HTTP API; UI, CSV, Ollama and artifact contracts) |
| `DATABASE_AND_QUERIES.md` | F (no database; data-operation inventory and lifecycle) |
| `END_TO_END_FLOWS.md` | G |
| `SECURITY_AND_RELIABILITY.md` | H, I |
| `TESTING_AND_DEPLOYMENT.md` | J, K |
| `ARCHITECTURE_DECISIONS_AND_TRADEOFFS.md` | L |
| `IMPROVEMENTS.md` | M |
| `AMAZON_INTERVIEW_GUIDE.md` | N |
| `CONTRIBUTION_EVIDENCE.md` | O |

## 7. Limits of this analysis
- No execution: behaviour that depends on scikit-learn/pandas/Streamlit internals (marked **INFERRED**) was not run.
- The training notebook and dataset are not in the repo, so *why* the label was included and how the models were evaluated are **UNKNOWN**.
- The model's real accuracy cannot be established from this repository (F1).
