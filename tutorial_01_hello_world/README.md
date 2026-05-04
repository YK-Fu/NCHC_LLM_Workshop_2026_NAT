# Tutorial 01: Hello World

**Goal:** Run the simplest possible NeMo Agent Toolkit workflow — one LLM, one tool, one question.

> **Setup:** Complete the environment setup in the main [README](../README.md) before starting.

---

## Concepts in This Tutorial

```
Your Question
     │
     ▼
┌─────────────────────────────────┐
│       tool_calling_agent        │
│                                 │
│  1. LLM reads your question     │
│  2. LLM decides to call a tool  │
│  3. Tool runs, returns result   │
│  4. LLM writes final answer     │
└─────────────────────────────────┘
     │
     ▼
   Answer
```

**`tool_calling_agent`** — the agent uses the LLM's built-in tool-calling capability to decide *when* and *how* to invoke tools.

**`current_datetime`** — a built-in tool that returns the current date and time.

---

## Run it

From the `nchc_llm_workshop_2026/` directory:

```bash
nat run --config_file tutorial_01_hello_world/configs/config.yml \
        --input "What time is it right now? And say hello to the NCHC workshop!"
```

Try other questions:
```bash
nat run --config_file tutorial_01_hello_world/configs/config.yml \
        --input "What day of the week is it today?"

nat run --config_file tutorial_01_hello_world/configs/config.yml \
        --input "How many hours until midnight?"
```

---

## What to Expect

```
Invoking tool: get_time(...)
Tool result: The current time of day is 2026-04-30 10:30:00

Workflow Result:
['Hello NCHC Workshop! The current time is 10:30 AM on April 30, 2026.']
```

**Next:** [Tutorial 02 — Wikipedia Research Agent](../tutorial_02_wiki_agent/README.md)
