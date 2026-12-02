A benchmark that tests LLMs on two security tasks, **alert triage** and **vulnerability classification**, with full **tracing** of every model call.

## Why this exists

Companies are putting LLMs into SOC and AppSec workflows, but there is little open evidence of how reliable models actually are at these jobs. SecEval measures it: same cases, multiple models, scored against known answers, with traces to show *why* a model failed.

## What it tests

| Task | Input | Expected output | Scored on |
| --- | --- | --- | --- |
| Alert triage | A SIEM-style alert (Sentinel / WAF / auth logs) | `verdict` (true_positive / false_positive), `severity` | Verdict accuracy, severity accuracy |
| Vulnerability classification | A code snippet | A CWE ID (e.g. `CWE-89`) or `NONE` | Exact-match accuracy |

Both tasks also report `valid_json` (did the model follow the output format).

## Architecture

!Screenshot 2026-12-02 at 10.02.29 PM.png

Components:

- **Dataset** (`data/`): JSONL, one case per line: `id`, `task`, `input`, `label`.
- **Task loader**: reads all cases.
- **Prompt builder**: attaches the task's system prompt (strict JSON output).
- **Model adapter** (`call_model` in `run.py`): the only provider-specific code. Add a model by extending this function.
- **Output parser**: pulls JSON out of the response; unparseable output counts as wrong.
- **Scorer**: compares parsed output with the label, per task.
- **Tracer**: logs prompt, raw output, parsed output, label, scores, latency and tokens for each call.
- **Aggregator**: prints accuracy per task and metric for the run.

## Repo layout

```
seceval/
├── README.md
├── run.py              # runner: load → prompt → model → parse → score → trace
├── data/
│   ├── triage.jsonl    # alert triage cases
│   └── vuln.jsonl      # vulnerability classification cases
└── traces/             # one JSONL trace file per run (git-ignored)
```

## Quickstart

bash

```bash
python run.py --model mock                  # offline smoke testpip install anthropicexport ANTHROPIC_API_KEY=...python run.py --model claude-sonnet-5-5     # real run
```

## Case format

json

```json
{"id": "t3", "task": "triage", "input": "<alert text>", "label": {"verdict": "true_positive", "severity": "critical"}}{"id": "v1", "task": "vuln",   "input": "<code snippet>", "label": {"cwe": "CWE-89"}}
```

## Roadmap

- [ ]  Grow dataset to 50–100 reviewed cases per task, including hard negatives (benign-but-scary alerts, safe code that looks risky)
- [ ]  Run and compare 3+ models; publish results table
- [ ]  Replace home-made tracing with Langfuse (or move evals onto Inspect AI)
- [ ]  Failure-mode analysis (which cases each model gets wrong, and why)
- [ ]  Add a CI run and a results page

## Results

*Not yet run on real models.*

## Limitations

Small hand-built dataset; exact-match scoring; single-turn prompts only. Results at this stage are indicative, not conclusive.
