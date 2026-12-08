Run a quick 3-step smoke test in PowerShell to make sure the generated code actually executes and isn't hiding broken imports or stubs:

1. **Set up the environment** (use `uv` if it's installed on your VDI, otherwise standard `venv`/`pip`):
```powershell
uv venv
uv pip install -e ".[dev]"
Copy-Item .env.example .env

```


*(If you don't have `uv`, run `python -m venv .venv`, then `.\.venv\Scripts\Activate.ps1`, then `pip install -e ".[dev]"`.)*
2. **Compile the mock workbook** to verify the Excel-to-artifact pipeline:
```powershell
python scripts/compile_intake.py --strict

```


3. **Run the offline test suite** (uses `MOCK_LLM=true` and in-process mocks, so no API keys or open ports are needed):
```powershell
pytest
```[cite: 3, 8]


```



If `pip install` or `google-adk` throws a proxy/SSL error on the VDI, or if `pytest` fails on any test, tell me what error pops up and we'll patch it. If all tests go green, we'll launch the mock agents and FastAPI server next so you can see the `/chat` and `/hitl/approve` flow working live.
