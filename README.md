# NCHC LLM Workshop 2026 — NVIDIA NeMo Agent Toolkit Tutorials

This workshop walks you through building AI agents with the **NVIDIA NeMo Agent Toolkit**
using the `nemotron-3-nano-30b-a3b` model served via NIM.

## What is the NeMo Agent Toolkit?

The NeMo Agent Toolkit (package: `nvidia-nat`, CLI: `nat`) is NVIDIA's open-source library
for building AI agent workflows.

| Concept | What it is |
|---|---|
| **Function / Tool** | A Python function the agent can call (web search, calculator, custom logic) |
| **LLM** | The language model making decisions (here: `nemotron-3-nano-30b-a3b` via NIM) |
| **Workflow / Agent** | Glues LLM + tools together to answer a question |
| **Config YAML** | Declarative file describing the entire workflow |

---

## Environment Setup

### Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/) — install with:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- Python 3.11 or 3.12 (uv will download it automatically if missing)

### 1 — Create the environment and install dependencies

```bash
uv sync
```

This reads `pyproject.toml`, creates `.venv/`, and installs everything in one step.

### 2 — Set your API key

```bash
export NVIDIA_API_KEY=nvapi-xxx   # replace with the key provided by your instructor
```

Add this line to your shell profile (`~/.bashrc` or `~/.zshrc`) to avoid re-typing it each session.
Alternatively, the first code cell of each notebook will prompt you to enter it interactively.

### 3 — Launch Jupyter

```bash
uv run jupyter lab
```

`uv run` executes the command inside the project virtual environment — no manual kernel
selection needed. Open the tutorial notebooks from the Jupyter file browser.

---

## Tutorials

| # | Notebook | Concept Covered |
|---|---|---|
| 01 | [tutorial_01_hello_world.ipynb](tutorial_01_hello_world.ipynb) | Basic workflow — LLM + built-in datetime tool |
| 02 | [tutorial_02_wiki_agent.ipynb](tutorial_02_wiki_agent.ipynb) | ReAct pattern — agent reasoning + Wikipedia search |
| 03 | [tutorial_03_custom_tool.ipynb](tutorial_03_custom_tool.ipynb) | Writing your own tool in Python |

Work through them in order — each builds on the previous.

---

## Troubleshooting

**`nat: command not found`** — run `uv sync` again and use `uv run jupyter lab` to launch.

**`NVIDIA_API_KEY` not set** — the first code cell in each notebook will warn you.

**Slow first run** — the model and Wikipedia articles are fetched at runtime; subsequent runs are faster.

**Wrong time from the datetime tool** — the `local_datetime` tool handles the timezone automatically; no manual `TZ` setting needed.
