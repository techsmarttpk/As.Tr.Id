# As.Tr.Id — Security, Reliability and Observability

Commit `792dbb2f`. Findings use: **Verified protection / Verified weakness / Not implemented / Unknown**, plus the evidence labels **VERIFIED / INFERRED / UNKNOWN**. This is a local demo; severities are judged for that context.

## Part H — Security and permissions

| Area | Classification | Finding | Evidence |
|---|---|---|---|
| Authentication, sessions, tokens | **Not implemented** | Anyone who can reach the Streamlit port can use the app. | no auth code; imports `1-7` |
| Authorization / RBAC / tenancy | **Not implemented** (not applicable: single user, no data store) | – | – |
| Password hashing / credentials | **Not implemented** (nothing to protect) | – | – |
| Secret management | **Verified**: no secrets in source | grep for `api_key|token|password|secret|environ|getenv` is empty; no `.env` | whole file |
| Input validation | **Not implemented** | CSV schema, size, dtype, encoding unchecked; missing columns silently zero-filled | `359-376`, `74-77` |
| SQL injection | **Not applicable** | no SQL | – |
| CORS / CSRF | **Unknown** | no Streamlit config in repo; framework defaults not inspected | – |
| File upload | **Verified weakness (low)** | whole file parsed in memory; only a `type=["csv"]` filter; `max_rows=0` processes everything. Streamlit's own size limit is not set in the repo (**UNKNOWN**) | `359-365`, `372-376` |
| Deserialization | **Verified weakness (medium for shared use)** | `pickle.load` of a committed binary, no hash/signature, no `weights_only`-style restriction; a modified file runs arbitrary code with the user's rights | `64-65` |
| Model integrity / version pinning | **Verified weakness** | artifact tied to scikit-learn 1.2.2; no pin or check (README `pip install` is unversioned) | pickle `_sklearn_version`; README:75 |
| HTML injection | **Verified protection** | the only `unsafe_allow_html=True` (`149`) interpolates `int(threat_level*100)` into static CSS/HTML | `91-149` |
| LLM output handling | **Verified protection (partial)** | shown with `st.info` (markdown), no HTML flag; the LLM has no tools or actions | `416` |
| Prompt injection | **Verified weakness (low)** | `top_src_ip` keys come from the CSV and are interpolated into the prompt; a crafted IP/label column could steer the report text. Impact is limited to wording because nothing executes | `218-219`, `315`, `397`, `401-411` |
| Network exposure | **Partially unknown** | Ollama call is plain `http://localhost:11434` without auth (`44`); Streamlit's bind address/port not configured (**UNKNOWN**) | `43-50` |
| Sensitive-data handling | **Verified**: flow data (IPs) stays in memory; only aggregate counts and up to five IPs go to the local LLM | `309-317`, `390-399` | |
| Hard-coded environment | **Verified weakness (minor)** | absolute Windows `MODEL_PATH` | `12` |
| ML-specific: label leakage | **Verified weakness (correctness/assurance)** | the ground-truth label is a model input, so reported detection quality would be illusory | pickle (see `IMPROVEMENTS.md` P0-1) |
| ML-specific: evasion/poisoning | **Not implemented** | no adversarial-robustness or data-provenance controls | – |

**Not claimed:** the app is not "secure"; it simply has a very small attack surface because it is a local, unauthenticated, no-persistence demo.

## Part I — Error handling, reliability, observability

| Topic | Current behaviour | Evidence |
|---|---|---|
| Exception handling | one broad `except Exception` in `ask_ollama`; none elsewhere | `54-55` |
| Timeouts | Ollama 120 s only; none for file read or scoring | `50` |
| Retries | none | – |
| Logging | none (`logging`/`print` absent) | grep |
| Health / readiness checks | none | – |
| Metrics / tracing | none | – |
| State persistence / recovery | none; all state in locals | `172-178` |
| DB disconnect behaviour | not applicable (no DB) | – |
| Queue / worker recovery | not applicable | – |
| Offline behaviour | works offline except the LLM step | `54-55`, README:84 |
| Resource cleanup / graceful shutdown | none needed; file handle closed by `with` | `64` |
| Partial failure | a crash mid-scan discards counters and leaves the page half-drawn | `198-303` |

### Failure scenarios traced

**F-A. Ollama not running, model not pulled, or slow.**
`requests.post` raises `ConnectionError` / returns 404 / times out → `raise_for_status` or the call itself raises (`43-52`) → `except` returns `"[LLM ERROR] …"` (`54-55`) → displayed by `st.info` (`416`). The scan results above remain visible. A hung server blocks the UI up to 120 s. No retry, no distinct error styling. **Recovery:** start Ollama, rerun the scan (the whole scan, because nothing was saved).

**F-B. Model file missing, moved, or incompatible.**
`load_artifacts()` is the first dependency call in `main()` (`334`), and nothing wraps it. Missing file → `FileNotFoundError` (path `12`); damaged file → `UnpicklingError`; version mismatch → library warning or error (**UNKNOWN** which). The page shows a traceback and no control renders. **Recovery:** fix `MODEL_PATH`/restore the file/install scikit-learn 1.2.2.

**F-C. CSV with unexpected headers.** (see `END_TO_END_FLOWS.md` W5)
Zero-fill (`74-77`) produces a valid-looking but meaningless result; no error, no log. This is the most dangerous failure because it is *silent*.

**F-D. User interaction during a scan.** (INFERRED) A widget change reruns the script and cancels the in-flight loop; results vanish (W4).

**F-E. Very large CSV with `max_rows = 0`.** `read_csv` + dense `rows × 93` matrix could exhaust memory (≈372 MB for 500k rows for the matrix alone); the process, not the app, would fail. **UNKNOWN** whether Streamlit's upload cap intervenes first.

## Reliability posture in one sentence
Fine for an interactive demo on one machine; has **no durability, observability, validation, or tests**, so correctness problems (F1, F3) can persist unnoticed.
