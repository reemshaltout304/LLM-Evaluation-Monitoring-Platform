# LLM Evaluation & Monitoring Platform

A lightweight evaluation workbench for testing local LLM applications on a repeatable question-answering dataset. It stores prompt versions, evaluation runs, case-level outputs, quality metrics, and latency in SQLite, with a Streamlit dashboard and FastAPI endpoints.

## Why this project matters

Current AI engineering roles increasingly ask for evaluation infrastructure, golden datasets, regression testing, observability, latency/cost analysis, and reliability—not only building chatbots. This repository demonstrates a practical starting point for that workflow.

## Features

- JSON-based evaluation datasets with reference answers and supporting context
- Local inference through Ollama (default: `qwen2.5:7b`)
- Exact Match and token-level F1 metrics
- Heuristic context lexical coverage (explicitly not a factuality detector)
- Per-case latency and error tracking
- Prompt name/version records and historical evaluation runs
- Streamlit dashboard to inspect runs and failure cases
- FastAPI endpoints to trigger and inspect evaluations
- SQLite persistence and basic metric unit tests

## Architecture

`JSON dataset -> Ollama inference -> metrics -> SQLite -> Streamlit dashboard / FastAPI`

## Quick start

### 1. Requirements

- Python 3.10+
- Ollama installed locally
- Enough RAM/VRAM to run the selected Ollama model

### 2. Install and download model

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
ollama pull qwen2.5:7b
```

Keep Ollama running in another terminal.

### 3. Launch dashboard

```bash
streamlit run app/ui.py
```

### 4. Launch API

```bash
uvicorn app.api:app --reload
```

Open `/docs` on the local API server for interactive endpoint documentation.

## Dataset format

Edit `data/sample_dataset.json`. Each record must include:

```json
{
  "id": "case-001",
  "question": "What is the capital of Egypt?",
  "expected_answer": "Cairo",
  "context": "Cairo is the capital of Egypt."
}
```

## API example

```bash
curl -X POST http://127.0.0.1:8000/evaluate \
  -H "Content-Type: application/json" \
  -d '{"dataset_path":"data/sample_dataset.json","run_name":"baseline","prompt_name":"qa","prompt_version":"v1"}'
```

## Metrics and limitations

- **Exact Match** is strict normalized string equality and may be too harsh for paraphrases.
- **Token F1** measures word overlap; it does not understand meaning.
- **Context coverage** is a lexical-overlap heuristic only. It must not be presented as a factuality or hallucination score.
- Estimated cost is currently stored as `0.0`; local Ollama usage does not expose a portable per-token price in this implementation.
- The project does not yet implement LLM-as-a-judge, semantic similarity, distributed tracing, authentication, background jobs, or cloud deployment.
- The sample dataset is a tiny demonstration set, not a benchmark. Create a representative, human-reviewed golden dataset before drawing conclusions.
- Model outputs and metrics have not been benchmarked in this repository. Results depend on model, hardware, prompt, and dataset.
- The API is intended for local development. Add authentication, input validation, rate limits, and secure deployment controls before exposing it publicly.

## Run tests

```bash
pytest -q
```

## Suggested next improvements

1. Add RAGAS or DeepEval metrics with a carefully reviewed judge model.
2. Add semantic similarity and Arabic-aware evaluation.
3. Add prompt regression gates in GitHub Actions.
4. Add OpenTelemetry / Langfuse tracing and dashboards.
5. Add background execution, authentication, and role-based access control.

## License

Add a license before redistributing or accepting contributions.
