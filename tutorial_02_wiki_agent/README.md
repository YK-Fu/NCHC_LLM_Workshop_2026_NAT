# Tutorial 02: Wikipedia Research Agent

**Goal:** Build an agent that searches Wikipedia using the **ReAct** pattern.

> **Setup:** Complete the environment setup in the main [README](../README.md) before starting.

---

## The ReAct Pattern

ReAct = **Re**asoning + **Act**ing:

```
Question
   │
   ▼
┌──────────────────────────────────────────┐
│                react_agent               │
│                                          │
│  Thought: "I need to search Wikipedia"  │
│        ▼                                 │
│  Action: wiki_search("NVIDIA history")  │
│        ▼                                 │
│  Observation: [Wikipedia article text]  │
│        ▼                                 │
│  Thought: "I now know the answer"       │
│        ▼                                 │
│  Final Answer: "NVIDIA was founded..."  │
└──────────────────────────────────────────┘
```

---

## Run it

```bash
nat run --config_file tutorial_02_wiki_agent/configs/config.yml \
        --input "What is NVIDIA and when was it founded?"

nat run --config_file tutorial_02_wiki_agent/configs/config.yml \
        --input "Explain what a GPU is and list two common uses."

nat run --config_file tutorial_02_wiki_agent/configs/config.yml \
        --input "Describe how transformer neural networks work."
```

---

## Comparing Agent Types

| Agent Type | How it decides | Best for |
|---|---|---|
| `tool_calling_agent` | LLM's native tool-calling API | Fast, structured tasks |
| `react_agent` | Explicit Thought/Action/Observation loop | Visible reasoning, research tasks |

**Next:** [Tutorial 03 — Custom Tool Agent](../tutorial_03_custom_tool/README.md)
