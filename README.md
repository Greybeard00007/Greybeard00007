# Kirk Keel

**Well control specialist building verifiable engineering software, and the AI layer that sits on top of it.**

## Flagship project

**[Wells Suite](https://wells.kirkkeel.com)** · live demo (use the demo login button on the page)

A web platform for designing wells, running drilling and well-control calculations, and tracking well control equipment and crew certifications across a rig fleet.

<a href="https://youtu.be/l5hdHfPLvos"><img src="https://img.youtube.com/vi/l5hdHfPLvos/maxresdefault.jpg" alt="Watch the 2-minute Wells Suite demo on YouTube" width="640"></a>

*2-minute demo: one platform for well planning, operations tracking and well control assurance*

**How it's built:** tested CI/CD (GitHub Actions → GHCR → auto-deploy), deterministic calculation engines, guarded AI document extraction, and a safe public demo account.

---

Senior Well Control Specialist with a major oilfield service company · Certified Well Control Instructor · 25+ years in drilling, completions and well intervention, land and offshore, surface and subsea BOPs, conventional and MPD.

---

### The principle behind this work

> **An LLM should never compute a wellbore pressure.**
> In safety-critical operations, the model's job is to read the situation, choose the right tool and explain the result. The numbers come from deterministic, tested physics engines whose every formula and constant traces back to a published source.

The repositories below are those engines, plus the first pieces of the AI layer.

---

## Engineering engines

| Repository | What it does | How you can check it |
|---|---|---|
| **[wellsim](https://github.com/Greybeard00007/wellsim)** | Blowout rate (dry gas, gas-water, black oil), dynamic kill with minimum kill rate, relief-well hydraulics, kick tolerance, swab/surge, MPD. Streamlit app with PDF/Word procedure export. | 926 tests in the default suite. Every number is traced to a public source in `docs/PROVENANCE.md`. Correlations warn when used outside their published range. Validation plan benchmarks against Oudeman (SPE) and the Macondo flow-rate literature. |
| **[kill-sheet-calculations](https://github.com/Greybeard00007/kill-sheet-calculations)** | IWCF/IADC surface and subsea kill sheets, plus a 45-module drilling, completion and intervention calculation suite. Zero-dependency core that also runs in the browser via Pyodide. | 726 passing tests. Worked-example notebooks for deepwater, extended-reach, volumetric and kick-tolerance cases. |
| **[wellcontrol](https://github.com/Greybeard00007/wellcontrol)** | Full-lifecycle kill planner (7 kill methods, stripping and snubbing), a forward-dynamic choke and BOP simulator, and an **MCP server** that exposes the planner and simulator as tools an AI agent can call. | 1,393 tests. Zero-dependency calculation core. |
| **[5kr-kill-sheet](https://github.com/Greybeard00007/5kr-kill-sheet)** | Single-page IADC WellSharp kill sheet that applies the course's directional rounding rules (kill mud weight rounded up, MAASP rounded down) and tracks the choke schedule live. | 12 tests against the IADC decimal-place tables. |

## AI layer

| Repository | What it does | Status |
|---|---|---|
| **[wellcontrol › MCP server](https://github.com/Greybeard00007/wellcontrol)** | Gives an LLM agent (for example Claude Desktop or Claude Code) tools to evaluate kill methods, plan a kill, plan stripping or snubbing, and drive the simulator, so the model never does the arithmetic itself. | Working; transcript of a worked example coming soon |
| **[witsml-edge-agent](https://github.com/Greybeard00007/witsml-edge-agent)** | Rig-edge sidecar: validates WITSML-style telemetry, runs a small local model (Ollama) to flag invisible lost time and well-control events, and **overrides the model with deterministic SOP rules** whenever they disagree. Built for rigs with poor satellite links. | Working prototype; next step is an eval set showing how often the guardrail catches the model |

## In progress

An agent that reads a synthetic kick scenario, gets every number it needs from `wellcontrol` and `wellsim` over MCP, and writes a kill recommendation. It will be judged against a labelled eval set that scores whether its numbers match the physics engines and whether it refuses when data is missing, and it will report cost and latency. I'll build it in the open, with tagged releases.

---

**Stack used in these repos:** Python (pytest, Pydantic, NumPy, FastAPI, Streamlit, Pyodide) · Node.js (Express, Zod) · Model Context Protocol · LangChain + Ollama · TimescaleDB, Prometheus, Grafana · Docker · GitHub Actions

**Domain:** surface and subsea well control (IWCF, IADC, API RP 53), dynamic kill and relief-well hydraulics, coiled tubing, snubbing, hydraulic workover and wireline, MPD, torque and drag, multiphase flow.

---

**Contact:** Kirk Keel · [kirk.david.keel@gmail.com](mailto:kirk.david.keel@gmail.com) · GitHub [@Greybeard00007](https://github.com/Greybeard00007)
