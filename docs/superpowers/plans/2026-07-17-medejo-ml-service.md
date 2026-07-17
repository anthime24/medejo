# Medéjo ml-service Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A standalone Python service that scores the semantic similarity between two French words and logs resolved turns, ready for the Medéjo mobile app to call over HTTP.

**Architecture:** FastAPI app exposing `POST /similarity` (cosine similarity between sentence-embeddings from a pre-trained open-source French model) and `POST /log-turn` (append-only JSONL log, anonymous, no player names). No database — the log file is the only persistent state. Runs standalone; the mobile app is the only consumer, connected only through this HTTP contract.

**Tech Stack:** Python 3.11, FastAPI, sentence-transformers (`dangvantuan/sentence-camembert-base`), pytest, Docker (for later free-tier hosting, e.g. Hugging Face Spaces).

## Global Constraints

- 0€ récurrent : pas d'API cloud payante — modèle open-source auto-hébergé uniquement (voir `CLAUDE.md`).
- Français uniquement pour l'instant.
- Le service ne doit jamais bloquer indéfiniment : toute défaillance doit permettre à l'app de retomber sur le vote humain (le contrat HTTP doit rester simple et rapide à échouer, jamais de dépendance qui pourrait pendre).
- Aucune donnée personnelle (nom de joueur) ne doit transiter par `/log-turn` — seulement les mots et le résultat.

---

### Task 1: Project skeleton + `/health` endpoint

**Files:**
- Create: `ml-service/requirements.txt`
- Create: `ml-service/pytest.ini`
- Create: `ml-service/app.py`
- Create: `ml-service/tests/test_app.py`
- Create: `ml-service/.gitignore`

**Interfaces:**
- Produces: `app` — the FastAPI application instance importable from `ml-service/app.py`, used by every later task in this plan.

- [ ] **Step 1: Create the requirements file**

`ml-service/requirements.txt`:
```
fastapi==0.115.0
uvicorn[standard]==0.32.0
sentence-transformers==3.2.1
pydantic==2.9.2
pytest==8.3.3
httpx==0.27.2
```

- [ ] **Step 2: Create the pytest config**

`ml-service/pytest.ini`:
```ini
[pytest]
markers =
    slow: integration tests that load the real ML model (skipped by default)
addopts = -m "not slow"
```

- [ ] **Step 3: Create the service .gitignore**

`ml-service/.gitignore`:
```
__pycache__/
*.pyc
.venv/
venv/
data/
.pytest_cache/
```

- [ ] **Step 4: Set up the virtual environment and install dependencies**

Run:
```bash
cd ml-service
python -m venv .venv
.venv/Scripts/activate   # on Windows; use `source .venv/bin/activate` on macOS/Linux
pip install -r requirements.txt
```
Expected: install completes without errors (the `sentence-transformers` install pulls in `torch`, this can take a few minutes and ~1-2 GB of disk).

- [ ] **Step 5: Write the failing test for `/health`**

`ml-service/tests/test_app.py`:
```python
from fastapi.testclient import TestClient

from app import app


def test_health_returns_ok():
    client = TestClient(app)
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **Step 6: Run the test to verify it fails**

Run (from `ml-service/`, with the venv active): `pytest -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'app'` or a collection error (the file doesn't exist yet).

- [ ] **Step 7: Write the minimal implementation**

`ml-service/app.py`:
```python
from __future__ import annotations

from fastapi import FastAPI

app = FastAPI(title="medejo-ml-service")


@app.get("/health")
def health() -> dict:
    return {"status": "ok"}
```

- [ ] **Step 8: Run the test to verify it passes**

Run: `pytest -v`
Expected: `test_app.py::test_health_returns_ok PASSED`

- [ ] **Step 9: Commit**

```bash
git add ml-service/requirements.txt ml-service/pytest.ini ml-service/.gitignore ml-service/app.py ml-service/tests/test_app.py
git commit -m "feat(ml-service): add project skeleton with /health endpoint"
```

---

### Task 2: `storage.py` — append-only turn log

**Files:**
- Create: `ml-service/storage.py`
- Create: `ml-service/tests/test_storage.py`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: `TurnLogEntry` (dataclass: `word_a: str, word_b: str, score: float, resolution: str, verdict: bool`) and `append_turn_log(entry: TurnLogEntry, log_path: Path | None = None) -> None`, used by Task 5.

- [ ] **Step 1: Write the failing tests**

`ml-service/tests/test_storage.py`:
```python
import json
from pathlib import Path

from storage import TurnLogEntry, append_turn_log


def test_append_turn_log_writes_one_jsonl_line(tmp_path: Path):
    log_path = tmp_path / "turn_log.jsonl"
    entry = TurnLogEntry(word_a="voiture", word_b="roue", score=0.82, resolution="auto", verdict=True)

    append_turn_log(entry, log_path=log_path)

    lines = log_path.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 1
    record = json.loads(lines[0])
    assert record["word_a"] == "voiture"
    assert record["word_b"] == "roue"
    assert record["score"] == 0.82
    assert record["resolution"] == "auto"
    assert record["verdict"] is True
    assert "logged_at" in record


def test_append_turn_log_appends_multiple_entries(tmp_path: Path):
    log_path = tmp_path / "turn_log.jsonl"
    append_turn_log(TurnLogEntry("chat", "chien", 0.7, "auto", True), log_path=log_path)
    append_turn_log(TurnLogEntry("chat", "souris", 0.6, "vote", False), log_path=log_path)

    lines = log_path.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2


def test_append_turn_log_creates_parent_directory(tmp_path: Path):
    log_path = tmp_path / "nested" / "dir" / "turn_log.jsonl"
    append_turn_log(TurnLogEntry("a", "b", 0.5, "vote", True), log_path=log_path)
    assert log_path.exists()
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_storage.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'storage'`

- [ ] **Step 3: Write the implementation**

`ml-service/storage.py`:
```python
from __future__ import annotations

import json
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from pathlib import Path

LOG_PATH = Path(__file__).parent / "data" / "turn_log.jsonl"


@dataclass
class TurnLogEntry:
    word_a: str
    word_b: str
    score: float | None
    resolution: str
    verdict: bool


def append_turn_log(entry: TurnLogEntry, log_path: Path | None = None) -> None:
    target = log_path if log_path is not None else LOG_PATH
    target.parent.mkdir(parents=True, exist_ok=True)
    record = asdict(entry)
    record["logged_at"] = datetime.now(timezone.utc).isoformat()
    with target.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")
```

Note: `log_path` defaults to `None` and `LOG_PATH` is resolved from the module global *inside* the function body — not as a bound default-argument value. This matters for Task 5's tests, which monkeypatch `storage.LOG_PATH` and rely on `append_turn_log` picking up the patched value at call time.

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_storage.py -v`
Expected: 3 passed

- [ ] **Step 5: Commit**

```bash
git add ml-service/storage.py ml-service/tests/test_storage.py
git commit -m "feat(ml-service): add append-only JSONL turn log storage"
```

---

### Task 3: `model.py` — cosine similarity (pure function, no model load)

**Files:**
- Create: `ml-service/model.py`
- Create: `ml-service/tests/test_model.py`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces: `cosine_similarity(vec_a, vec_b) -> float` and `SimilarityModel` class with `score(word_a: str, word_b: str) -> float` (returns a value in `[0, 1]`), used by Task 4.

- [ ] **Step 1: Write the failing tests for the pure math function**

`ml-service/tests/test_model.py`:
```python
import numpy as np
import pytest

from model import cosine_similarity


def test_cosine_similarity_identical_vectors_is_one():
    vec = np.array([1.0, 2.0, 3.0])
    assert cosine_similarity(vec, vec) == pytest.approx(1.0)


def test_cosine_similarity_orthogonal_vectors_is_zero():
    vec_a = np.array([1.0, 0.0])
    vec_b = np.array([0.0, 1.0])
    assert cosine_similarity(vec_a, vec_b) == pytest.approx(0.0)


def test_cosine_similarity_opposite_vectors_is_minus_one():
    vec_a = np.array([1.0, 0.0])
    vec_b = np.array([-1.0, 0.0])
    assert cosine_similarity(vec_a, vec_b) == pytest.approx(-1.0)


def test_cosine_similarity_zero_vector_returns_zero():
    vec_a = np.array([0.0, 0.0])
    vec_b = np.array([1.0, 1.0])
    assert cosine_similarity(vec_a, vec_b) == 0.0
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_model.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'model'`

- [ ] **Step 3: Write the implementation**

`ml-service/model.py`:
```python
from __future__ import annotations

import numpy as np
from sentence_transformers import SentenceTransformer

MODEL_NAME = "dangvantuan/sentence-camembert-base"


def cosine_similarity(vec_a: np.ndarray, vec_b: np.ndarray) -> float:
    denom = np.linalg.norm(vec_a) * np.linalg.norm(vec_b)
    if denom == 0:
        return 0.0
    return float(np.dot(vec_a, vec_b) / denom)


class SimilarityModel:
    def __init__(self, model_name: str = MODEL_NAME) -> None:
        self._model = SentenceTransformer(model_name)

    def score(self, word_a: str, word_b: str) -> float:
        embeddings = self._model.encode([word_a, word_b])
        similarity = cosine_similarity(embeddings[0], embeddings[1])
        # cosine similarity lives in [-1, 1]; rescale to [0, 1] so the app's
        # threshold logic (SIMILARITY_AUTO_ACCEPT_THRESHOLD) has a simple 0-1 range.
        return (similarity + 1.0) / 2.0
```

`SimilarityModel.__init__` is not exercised by this task's tests — instantiating it downloads and loads the real model, which is covered separately by Task 6's integration test.

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_model.py -v`
Expected: 4 passed

- [ ] **Step 5: Commit**

```bash
git add ml-service/model.py ml-service/tests/test_model.py
git commit -m "feat(ml-service): add cosine similarity function and SimilarityModel wrapper"
```

---

### Task 4: `POST /similarity` endpoint

**Files:**
- Modify: `ml-service/app.py`
- Create: `ml-service/tests/test_similarity_endpoint.py`

**Interfaces:**
- Consumes: `SimilarityModel` from `model.py` (Task 3).
- Produces: `get_model()` FastAPI dependency (overridable in tests) and the `POST /similarity` route, consumed by the mobile app's `similarityClient.ts` (see the app plan).

- [ ] **Step 1: Write the failing tests**

`ml-service/tests/test_similarity_endpoint.py`:
```python
from fastapi.testclient import TestClient

from app import app, get_model


class FakeModel:
    def score(self, word_a: str, word_b: str) -> float:
        return 0.9 if word_a == word_b else 0.42


def _client() -> TestClient:
    app.dependency_overrides[get_model] = lambda: FakeModel()
    return TestClient(app)


def test_similarity_returns_score_from_model():
    client = _client()
    response = client.post("/similarity", json={"word_a": "voiture", "word_b": "roue"})
    assert response.status_code == 200
    assert response.json() == {"score": 0.42}


def test_similarity_rejects_empty_word():
    client = _client()
    response = client.post("/similarity", json={"word_a": "", "word_b": "roue"})
    assert response.status_code == 422


def test_similarity_rejects_missing_field():
    client = _client()
    response = client.post("/similarity", json={"word_a": "voiture"})
    assert response.status_code == 422
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_similarity_endpoint.py -v`
Expected: FAIL — `ImportError: cannot import name 'get_model' from 'app'`

- [ ] **Step 3: Extend `app.py`**

`ml-service/app.py` (full file after this change):
```python
from __future__ import annotations

from fastapi import Depends, FastAPI
from pydantic import BaseModel, Field

from model import SimilarityModel

app = FastAPI(title="medejo-ml-service")
_model: SimilarityModel | None = None


def get_model() -> SimilarityModel:
    global _model
    if _model is None:
        _model = SimilarityModel()
    return _model


class SimilarityRequest(BaseModel):
    word_a: str = Field(min_length=1)
    word_b: str = Field(min_length=1)


class SimilarityResponse(BaseModel):
    score: float


@app.get("/health")
def health() -> dict:
    return {"status": "ok"}


@app.post("/similarity", response_model=SimilarityResponse)
def similarity(payload: SimilarityRequest, model: SimilarityModel = Depends(get_model)) -> SimilarityResponse:
    score = model.score(payload.word_a, payload.word_b)
    return SimilarityResponse(score=score)
```

`get_model` is a real FastAPI dependency (not called directly), so tests override it via `app.dependency_overrides` instead of loading the actual multi-hundred-MB model on every test run.

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_similarity_endpoint.py tests/test_app.py -v`
Expected: all passed (the `/health` test from Task 1 must still pass unchanged)

- [ ] **Step 5: Commit**

```bash
git add ml-service/app.py ml-service/tests/test_similarity_endpoint.py
git commit -m "feat(ml-service): add POST /similarity endpoint"
```

---

### Task 5: `POST /log-turn` endpoint

**Files:**
- Modify: `ml-service/app.py`
- Create: `ml-service/tests/test_log_turn_endpoint.py`

**Interfaces:**
- Consumes: `TurnLogEntry` and `append_turn_log` from `storage.py` (Task 2).
- Produces: `POST /log-turn` route, consumed by the mobile app after every resolved turn.

- [ ] **Step 1: Write the failing test**

`ml-service/tests/test_log_turn_endpoint.py`:
```python
import json
from pathlib import Path

import storage
from app import app, get_model
from fastapi.testclient import TestClient


class FakeModel:
    def score(self, word_a: str, word_b: str) -> float:
        return 0.5


def test_log_turn_writes_entry_and_returns_status(tmp_path: Path, monkeypatch):
    monkeypatch.setattr(storage, "LOG_PATH", tmp_path / "turn_log.jsonl")
    app.dependency_overrides[get_model] = lambda: FakeModel()
    client = TestClient(app)

    response = client.post("/log-turn", json={
        "word_a": "voiture",
        "word_b": "roue",
        "score": 0.82,
        "resolution": "auto",
        "verdict": True,
    })

    assert response.status_code == 200
    assert response.json() == {"status": "logged"}
    lines = (tmp_path / "turn_log.jsonl").read_text(encoding="utf-8").splitlines()
    assert len(lines) == 1
    record = json.loads(lines[0])
    assert record["word_a"] == "voiture"
    assert record["verdict"] is True


def test_log_turn_accepts_null_score(tmp_path: Path, monkeypatch):
    monkeypatch.setattr(storage, "LOG_PATH", tmp_path / "turn_log.jsonl")
    app.dependency_overrides[get_model] = lambda: FakeModel()
    client = TestClient(app)

    response = client.post("/log-turn", json={
        "word_a": "chat",
        "word_b": "chien",
        "score": None,
        "resolution": "vote",
        "verdict": False,
    })

    assert response.status_code == 200
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pytest tests/test_log_turn_endpoint.py -v`
Expected: FAIL with 404 (route doesn't exist) — assertion on `response.status_code == 200` fails.

- [ ] **Step 3: Extend `app.py`**

Add to `ml-service/app.py` (after the `/similarity` route, alongside the existing imports — add `from storage import TurnLogEntry, append_turn_log` to the top of the file):
```python
class LogTurnRequest(BaseModel):
    word_a: str
    word_b: str
    score: float | None
    resolution: str
    verdict: bool


@app.post("/log-turn")
def log_turn(payload: LogTurnRequest) -> dict:
    append_turn_log(TurnLogEntry(
        word_a=payload.word_a,
        word_b=payload.word_b,
        score=payload.score,
        resolution=payload.resolution,
        verdict=payload.verdict,
    ))
    return {"status": "logged"}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest -v` (full suite)
Expected: all passed (this also re-confirms Tasks 1-4 still pass)

- [ ] **Step 5: Commit**

```bash
git add ml-service/app.py ml-service/tests/test_log_turn_endpoint.py
git commit -m "feat(ml-service): add POST /log-turn endpoint"
```

---

### Task 6: Gold-set integration test (real model)

**Files:**
- Create: `ml-service/tests/gold_set.json`
- Create: `ml-service/tests/test_gold_set.py`

**Interfaces:**
- Consumes: `SimilarityModel` from `model.py` (Task 3), loaded for real this time.
- Produces: a repeatable accuracy check used to sanity-check `SIMILARITY_AUTO_ACCEPT_THRESHOLD` (defined app-side) before trusting the model in-game.

This test is marked `slow` and is skipped by a plain `pytest` run (see `pytest.ini` from Task 1). It downloads the real model on first run (~440 MB from Hugging Face Hub) and needs internet access for that one-time download.

- [ ] **Step 1: Create the gold set**

`ml-service/tests/gold_set.json` — a starter set of French word pairs, hand-labeled related/unrelated. Expand this over time as Phase 2 (see the project roadmap) collects real gameplay data; 20 pairs is enough to catch a badly broken model or threshold now, not enough to be a final benchmark:
```json
[
  {"word_a": "voiture", "word_b": "roue", "related": true},
  {"word_a": "chat", "word_b": "chien", "related": true},
  {"word_a": "soleil", "word_b": "lune", "related": true},
  {"word_a": "pain", "word_b": "beurre", "related": true},
  {"word_a": "orange", "word_b": "violet", "related": true},
  {"word_a": "orange", "word_b": "pomme", "related": true},
  {"word_a": "mer", "word_b": "poisson", "related": true},
  {"word_a": "hiver", "word_b": "neige", "related": true},
  {"word_a": "livre", "word_b": "bibliothèque", "related": true},
  {"word_a": "feu", "word_b": "fumée", "related": true},
  {"word_a": "voiture", "word_b": "nuage", "related": false},
  {"word_a": "chat", "word_b": "ordinateur", "related": false},
  {"word_a": "pain", "word_b": "avion", "related": false},
  {"word_a": "soleil", "word_b": "chaussette", "related": false},
  {"word_a": "mer", "word_b": "clavier", "related": false},
  {"word_a": "livre", "word_b": "tomate", "related": false},
  {"word_a": "feu", "word_b": "parapluie", "related": false},
  {"word_a": "hiver", "word_b": "guitare", "related": false},
  {"word_a": "orange", "word_b": "escalier", "related": false},
  {"word_a": "chien", "word_b": "montagne", "related": false}
]
```

- [ ] **Step 2: Write the integration test**

`ml-service/tests/test_gold_set.py`:
```python
import json
from pathlib import Path

import pytest

from model import SimilarityModel

GOLD_SET_PATH = Path(__file__).parent / "gold_set.json"
CANDIDATE_THRESHOLD = 0.75
MIN_ACCURACY = 0.7


@pytest.mark.slow
def test_model_beats_minimum_accuracy_on_gold_set():
    pairs = json.loads(GOLD_SET_PATH.read_text(encoding="utf-8"))
    model = SimilarityModel()

    correct = 0
    misclassified = []
    for pair in pairs:
        score = model.score(pair["word_a"], pair["word_b"])
        predicted_related = score >= CANDIDATE_THRESHOLD
        if predicted_related == pair["related"]:
            correct += 1
        else:
            misclassified.append((pair["word_a"], pair["word_b"], pair["related"], score))

    accuracy = correct / len(pairs)
    assert accuracy >= MIN_ACCURACY, (
        f"Accuracy {accuracy:.2f} below {MIN_ACCURACY} at threshold {CANDIDATE_THRESHOLD}. "
        f"Misclassified: {misclassified}"
    )
```

- [ ] **Step 3: Run the integration test manually**

Run: `pytest -m slow -v`
Expected: first run downloads the model (can take a few minutes), then `test_model_beats_minimum_accuracy_on_gold_set PASSED`. If it fails, read the `misclassified` list in the assertion message — decide whether to adjust `CANDIDATE_THRESHOLD` here and the matching `SIMILARITY_AUTO_ACCEPT_THRESHOLD` in the app's `config.ts`, or accept that pair as a known model weakness to be fixed in Phase 2.

- [ ] **Step 4: Commit**

```bash
git add ml-service/tests/gold_set.json ml-service/tests/test_gold_set.py
git commit -m "test(ml-service): add gold-set accuracy check for the real embedding model"
```

---

### Task 7: Dockerfile + README (local run + deployment notes)

**Files:**
- Create: `ml-service/Dockerfile`
- Create: `ml-service/README.md`

**Interfaces:**
- Consumes: nothing new — packages Tasks 1-6 for local/containerized use.
- Produces: a runnable container image and documented `ML_SERVICE_BASE_URL` contract the app plan's `similarityClient.ts` targets.

- [ ] **Step 1: Write the Dockerfile**

`ml-service/Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

- [ ] **Step 2: Write the README**

`ml-service/README.md`:
```markdown
# medejo ml-service

Service de scoring de similarité sémantique entre deux mots français, pour Medéjo.

## Lancer en local

    python -m venv .venv
    .venv/Scripts/activate   # macOS/Linux: source .venv/bin/activate
    pip install -r requirements.txt
    uvicorn app:app --reload --port 8000

Le service écoute sur http://localhost:8000. Endpoints :
- `GET /health`
- `POST /similarity` `{"word_a": "voiture", "word_b": "roue"}` -> `{"score": 0.82}`
- `POST /log-turn` `{"word_a": ..., "word_b": ..., "score": ..., "resolution": "auto|vote|contestation", "verdict": true|false}`

## Tests

    pytest                # tests rapides (pas de chargement du vrai modèle)
    pytest -m slow         # + le test d'exactitude sur le jeu de mots annotés (télécharge le modèle, ~440 Mo la première fois)

## Déploiement gratuit (pour les tests entre amis)

Pas d'API payante : ce service est prévu pour être auto-hébergé gratuitement, par exemple sur
[Hugging Face Spaces](https://huggingface.co/spaces) (tier CPU gratuit, supporte les apps FastAPI/Docker).
Étapes manuelles (nécessite un compte Hugging Face, gratuit) :
1. Créer un nouveau Space, SDK "Docker".
2. Pousser ce dossier (`ml-service/`) comme contenu du Space — il utilisera le `Dockerfile` ci-dessus.
3. Une fois déployé, récupérer l'URL publique du Space et la mettre dans `EXPO_PUBLIC_ML_SERVICE_URL`
   côté app (voir `app/src/config.ts`).

Le tier gratuit peut avoir un cold start après une période d'inactivité — l'app doit déjà gérer
ce cas en repliant sur le vote humain (voir `similarityClient.ts`, timeout + fallback).
```

- [ ] **Step 3: If Docker is available locally, verify the image builds**

Run (optional — skip if Docker isn't installed on the dev machine): `docker build -t medejo-ml-service ./ml-service`
Expected: build completes successfully.

- [ ] **Step 4: Commit**

```bash
git add ml-service/Dockerfile ml-service/README.md
git commit -m "docs(ml-service): add Dockerfile and README with run/deploy instructions"
```
