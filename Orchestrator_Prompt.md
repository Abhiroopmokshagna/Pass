Build a clean, modular, production-structured Python foundation for an Enterprise Multi-Agent Orchestrator using **Google ADK (`google-adk`)**, **FastAPI**, **Pydantic v2**, and **httpx** (`asyncio`), driven entirely by the intake workbook `ADK_Orchestrator_Agent_Intake_Filled_Mock.xlsx` in the workspace root.

Do NOT hardcode agent routing, jargon, or workflows into core orchestrator code—everything must compile from the Excel sheet into versioned artifacts and load dynamically at runtime.

### 1. Project Structure
Create the following layout:
- `intake/ADK_Orchestrator_Agent_Intake_Filled_Mock.xlsx` (read from root or `intake/`)
- `scripts/compile_intake.py` — Build-time compiler reading all 4 tabs via `openpyxl` (automatically skipping any row where col 1 starts with `[SAMPLE]` or is blank). Outputs:
  - `registry/agents.json` (from Tab 1 + Tab 4A: `agent_id`, `tier` [`L0`|`L1`|`L2`], `domain`, `integration_type`, `staging_url`, `prod_url`, `timeout_sec`, `enabled: true`)
  - `glossary/jargon.json` (from Tab 2A: terms, canonical expansions, collision flags, disambiguation rules, routing hints)
  - `skills/<domain_slug>/SKILL.md` (from Tabs 1, 3, 4B, 4C, 4D: strict YAML frontmatter with `name`, `description`, `agents` + structured Markdown body for Scope/Negative Boundaries, Multi-Agent Workflows, Missing-Parameter Rules, Self-Healing Error Playbook, and HITL Guardrails)
  - `evals/golden_prompts.json` (from Tab 2B)
- `src/orchestrator/`
  - `config.py` — Pydantic Settings (`.env` support for LLM provider/model, `CONFIDENCE_THRESHOLD=0.85`, `MAX_SELF_HEAL_RETRIES=1`, `ENVIRONMENT=staging`).
  - `registry.py` — Dynamic Agent Registry that loads `registry/agents.json`, fetches live `/.well-known/agent-card.json` for A2A agents, runs async health checks, and supports runtime `enable`/`disable` and dynamic registration without restart.
  - `adapters/` — Uniform `BaseAgentAdapter` interface with 3 concrete implementations:
    - `a2a_adapter.py` (discovers `/.well-known/agent-card.json` and sends JSON-RPC A2A task requests with timeout + identity headers)
    - `rest_adapter.py` (calls standard REST JSON endpoints like `bi_insights_agent`)
    - `adk_local_adapter.py` (invokes in-process Google ADK sub-agents like `policy_faq_agent`)
  - `skills_loader.py` — Progressive Disclosure loader: exposes ONLY YAML frontmatter (`name` + `description`) during discovery, and dynamically loads full `SKILL.md` body on demand (integrate with ADK `SkillToolset` if available in the installed `google-adk` version, with a clean fallback loader so it never breaks on version differences).
  - `pipeline.py` — The **6-Stage Runtime Orchestrator Pipeline**:
    1. **Stage 1: Jargon Grounding & Collision Detection** — Scans user prompt against `glossary/jargon.json`. Attaches matched definitions to session state. If a collided term (e.g., `ARR`) appears with NO disambiguating context, immediately short-circuit and return a clarification question to the user without invoking any agent.
    2. **Stage 2: Skill Discovery (Progressive Disclosure)** — Matches grounded query against `SKILL.md` frontmatter metadata only, then loads full body of selected skill(s).
    3. **Stage 3: Dynamic Candidate Filtering** — Filters agents mentioned in loaded skills against live, enabled, healthy entries in `registry.py`.
    4. **Stage 4: System 1 / System 2 Routing + Self-Reflection** — Fast router (System 1) returns candidate plan + confidence score (`0.0–1.0`). If `confidence < CONFIDENCE_THRESHOLD` or multi-agent chaining is detected, escalate to System 2 reflection prompt using full `SKILL.md` negative boundaries and Tab 3 workflow rules to produce an explicit DAG execution plan (supporting sequential steps and `asyncio.gather` parallel fan-out).
    5. **Stage 5: Pre-Execution HITL Guardrail Gate** — Before dispatching any L1/L2 action, inspect `SKILL.md` risk rules:
       - `Read-Only`: execute immediately.
       - `Reversible Write`: pause for confirmation ONLY if parameters were inferred.
       - `High-Impact / Irreversible` (e.g., `execute_seat_upgrade`): MUST pause execution, persist pending state in an in-memory session store, and return a structured `pending_approval` response showing exact required confirmation details until approved via `/hitl/approve`.
    6. **Stage 6: Remote Execution & Self-Healing Loop** — Execute planned steps (parallel where specified) respecting per-agent timeouts. Enforce hard blocking rules (e.g., abort Step 3 if `apollo_invoice_status == OVERDUE` or `active_p0_count > 0`). On error codes (`ERR_TENANT_UNMAPPED`, `ERR_LEGACY_APOLLO_ACCOUNT`, `503`), consult the `SKILL.md` Self-Healing Playbook, run the recovery action (e.g., call `identity_lookup_agent` or reroute), and retry strictly capped at `MAX_SELF_HEAL_RETRIES`.
  - `api.py` — FastAPI app exposing:
    - `POST /chat` (returns response + full structured 6-stage execution trace for debugging/demos)
    - `POST /hitl/approve` (resumes paused high-impact actions with approve/reject)
    - `GET /registry/agents` & `POST /registry/agents/{agent_id}/toggle` (live enable/disable)
- `mocks/run_mock_agents.py` — A single script (using FastAPI + `uvicorn` or `multiprocessing`) that spins up local mock servers for `localhost:8001` through `localhost:8005`:
  - Serves real `/.well-known/agent-card.json` and A2A JSON-RPC task endpoints for `identity_lookup_agent` (8001), `billing_ops_agent` (8003), `it_ops_agent` (8004), and `enterprise_upgrade_agent` (8005).
  - Serves a mock REST endpoint for `bi_insights_agent` (8002).
  - Includes deterministic mock fixtures (e.g., `Acme Corp` -> `ten_acme01`, `billing_engine=APOLLO`, no overdue/P0; `Globex Corp` -> `ten_globex02`, `billing_engine=MODERN`; passing raw `"Acme Corp"` to `billing_ops_agent` returns `ERR_TENANT_UNMAPPED` so we can verify self-healing live).
- `tests/test_golden_evals.py` — `pytest` suite that loads `evals/golden_prompts.json` and tests:
  - Compiler output validity (all 4 artifacts generated, `[SAMPLE]` rows excluded).
  - Bare `ARR` triggers Stage 1 clarification.
  - `T&E` routes directly to L0 `policy_faq_agent` with no HITL.
  - `Apollo + Acme Corp + P0 + bump seats` executes `identity_lookup_agent` -> parallel `enterprise_upgrade_agent` + `it_ops_agent` -> pauses at Stage 5 HITL Gate -> completes after approval.
  - `ERR_TENANT_UNMAPPED` self-heals via `identity_lookup_agent` and succeeds within retry cap.
  - Out-of-scope PTO/payroll request is cleanly rejected.
  - Support a `MOCK_LLM=true` mode in tests so `pytest` runs deterministically even without external LLM API keys.

### 2. Engineering Requirements
- Use `pyproject.toml` compatible with `uv` / `pip`.
- Include `.env.example` and a clear `README.md` with exact step-by-step commands to: (1) compile the Excel sheet, (2) start the mock agent servers, (3) launch the FastAPI orchestrator, and (4) run `pytest`.
- Use clean type hints, structured logging for every pipeline stage, and zero hardcoded secrets.

Start by inspecting `ADK_Orchestrator_Agent_Intake_Filled_Mock.xlsx`, then build `scripts/compile_intake.py` and run it first to verify the generated artifacts before implementing the runtime orchestrator and mock servers.
