# As.Tr.Id — Testing, Validation, Configuration and Deployment

Commit `792dbb2f`. Labels: **VERIFIED / INFERRED / UNKNOWN**.
Diagram: [`diagrams/03-deployment.html`](diagrams/03-deployment.html)

## Part J — Testing and validation

### Inventory
| Item | Finding |
|---|---|
| Test files, frameworks, fixtures, mocks | **None.** `git ls-files` = `README.md`, `network_ids_models.pkl`, `streamlit_app.py`. |
| Test commands / config (`pytest.ini`, `tox`, CI) | **None.** |
| Evidence of expected outputs | **None** (no sample CSV, no golden results, no metrics file). |
| Evaluation of the ML models | **None in repo.** README:62 says training code is not included; README:95 and 102 list formal evaluation as planned/unbenchmarked. |
| Tests executed by me | **None** — nothing to run, and dependencies were not installed. |

### Behaviours with no coverage that matter most (ranked)
1. **Row/feature alignment** — would have caught `X_trans[i-1]` (`201`).
2. **Model-artifact contract** — feature columns must not contain the label; transform width must equal `n_features_in_` of both models (would catch F1 at CI time).
3. **Schema mismatch handling** — missing/renamed columns should fail loudly, not zero-fill (`74-77`).
4. **Severity map coverage** — every `rf_clf.classes_` entry must exist in `ATTACK_SEVERITY` (`16-31`).
5. **Threat-level bounds** — `0 ≤ threat_level ≤ 1` (`242-243`).
6. **`ask_ollama` failure modes** with mocked `requests` (timeout, 500, bad JSON, missing `response`).
7. **Golden-output test** on a ~50-row CSV with fixed expected labels.
8. **Metric tests** once an evaluation module exists (precision, recall, false-positive rate per class on a held-out *by day* split).

### Sketch of the two highest-value tests (proposal; not in the repo)
```python
# tests/test_artifact_contract.py  — run only against a model file you trust (pickle executes code)
import pickle

def load():
    with open("network_ids_models.pkl", "rb") as f:
        return pickle.load(f)

def test_label_not_a_feature():
    a = load()
    assert a["label_col"] not in a["feature_columns"]          # fails today: ' Label' is the 79th entry

def test_models_match_transform_width():
    a = load()
    n_out = a["preprocessor"].transform(  # needs a small valid frame; build one from numeric_columns
        __import__("pandas").DataFrame([[0]*len(a["feature_columns"])], columns=a["feature_columns"])
    ).shape[1]
    assert a["iso_forest"].n_features_in_ == n_out == a["rf_clf"].n_features_in_
```
```python
# tests/test_scoring_alignment.py  — requires extracting the per-row step from stream_simulation
def test_row_i_scored_with_features_i(...):
    # build X_trans where row k == [k]; assert the function scoring event i reads X_trans[i]
    ...
```
Both are **expected to fail on the current code** (the first on F1; the second needs the refactor in `IMPROVEMENTS.md` P2-10).

## Part K — Configuration, dependencies and deployment

| Topic | Finding |
|---|---|
| Application processes | one Python process (`streamlit run`), one optional external process (Ollama daemon) |
| Dependency manifest / lockfile | **None.** README:75 lists `streamlit pandas numpy scikit-learn requests` unpinned |
| Versions discoverable | the pickle records **scikit-learn 1.2.2**; Python, Streamlit, pandas, NumPy versions **UNKNOWN** |
| Environment variables | **None read** (grep for `environ|getenv`); configuration is two constants: `MODEL_PATH` (`12`) and `OLLAMA_MODEL` (`13`) |
| Ports / networking | Ollama `localhost:11434` (`44`); Streamlit port not set in repo (**UNKNOWN**, framework default applies) |
| Volumes / storage | none; reads one local file |
| Startup command | `streamlit run streamlit_app.py` (README:81) |
| Model setup | `ollama pull llama3.2` (README:79) — optional |
| DB init / migrations | not applicable |
| Dockerfile / Compose / CUDA | none (CPU scikit-learn only) |
| CI/CD | none |
| Build/test workflow | none |
| External dependencies | local Ollama + Llama 3.2 (optional); CICIDS2017 CSVs supplied by the user |
| Local vs test vs deployed | no distinction exists; the only configuration is hard-coded for `D:\Projects\As.Tr.Id` |

### Reproducibility checklist for a new machine (derived from the above)
1. Create a Python environment containing scikit-learn **1.2.2** (to match the pickle) plus Streamlit, pandas, NumPy, requests.
2. Edit `MODEL_PATH` (`streamlit_app.py:12`).
3. `streamlit run streamlit_app.py`.
4. Optional: install Ollama and `ollama pull llama3.2`.
5. Obtain a CICIDS2017 day CSV from the dataset owner and upload it.
Steps 1 and 2 are the ones the README does not make explicit. Proposed improvements (pinned `requirements.txt`, env-var path, Dockerfile) are in `IMPROVEMENTS.md` P2-8.
