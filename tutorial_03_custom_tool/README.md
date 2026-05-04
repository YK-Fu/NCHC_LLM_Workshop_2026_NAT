# Tutorial 03: Custom Tool Agent

**Goal:** Write your own tools in Python and plug them into a NeMo Agent Toolkit workflow.

> **Setup:** Complete the environment setup in the main [README](../README.md) before starting.

---

## What You'll Build

| Tool | What it does |
|---|---|
| `temperature_converter` | Celsius ↔ Fahrenheit ↔ Kelvin |
| `distance_converter` | km, m, miles, feet, inches, … |
| `simple_math` | Arithmetic expressions |

---

## Anatomy of a Custom Tool

Every tool follows this 4-part pattern:

```python
# 1. Config class — sets the _type name used in YAML
class MyToolConfig(FunctionBaseConfig, name="my_tool"):
    pass

# 2. Decorator — registers the tool with nat
@register_function(config_type=MyToolConfig)
async def my_tool_builder(config: MyToolConfig, builder: Builder):

    # 3. Inner async function — the logic the agent calls
    async def _my_tool(text: str) -> str:
        return "result"

    # 4. FunctionInfo — wraps the function with a description the LLM reads
    yield FunctionInfo.from_fn(_my_tool, description="What this tool does. Example: '10 km to miles'")
```

---

## How Tools Get Discovered

The `pyproject.toml` declares an entry point:

```toml
[project.entry-points.'aiq.components']
nchc_unit_converter = "nchc_unit_converter.register"
```

When you install the package, Python registers this entry point.
When `nat` starts, it imports every registered module, triggering `@register_function`
and making the `_type` names available in YAML configs.

---

## Installing the Custom Tool Package

After writing the code (done inside the notebook), install it into the active environment:

```bash
uv pip install -e tutorial_03_custom_tool/
```

Or equivalently from inside a Jupyter cell:
```python
%pip install -e tutorial_03_custom_tool/
```

Verify registration:
```bash
nat info components | grep -E "temperature|distance|simple_math"
```

---

## Run it

```bash
nat run --config_file tutorial_03_custom_tool/configs/config.yml \
        --input "Convert 100 Celsius to Fahrenheit."

nat run --config_file tutorial_03_custom_tool/configs/config.yml \
        --input "How many miles is a marathon (42.195 km)?"

nat run --config_file tutorial_03_custom_tool/configs/config.yml \
        --input "What is 2 to the power of 10, divided by 8?"
```

---

## Exercise: Add Your Own Tool

Add a **weight converter** (kg, lb, oz, g):
1. Add `WeightConverterConfig` + `@register_function` to `register.py`
2. Add `weight_converter` to `tool_names` in `config.yml`
3. Reinstall: `uv pip install -e tutorial_03_custom_tool/`
4. Run: `nat run ... --input "Convert 70 kg to pounds"`
