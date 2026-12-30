# Kirk Keel

**Senior Well Control Specialist · AI Architect**

Building verifiable drilling and well control software — and the AI layer that sits on top of it.

## Flagship: [Wells Suite](https://wells.kirkkeel.com)

**[Wells Suite](https://wells.kirkkeel.com)** · live demo (use the demo login button on the page)

A 27-module platform that plans and builds a well from scratch and runs operations and well control assurance — backed by science and real data, not AI guesses.

<a href="https://youtu.be/l5hdHfPLvos"><img src="https://img.youtube.com/vi/l5hdHfPLvos/maxresdefault.jpg" alt="Watch the 2-minute Wells Suite demo on YouTube" width="640"></a>

*2-minute demo: one platform for well planning, operations tracking, and well control assurance*

Wells Suite brings the full engineering and assurance workflow into one platform:
- **Well planning & design** — casing, trajectory and surveys, torque and drag, hydraulics, swab/surge, hole cleaning, MPD, and kick tolerance
- **Well control & blowout engineering** — surface and subsea kill sheets, full-lifecycle kill planning, choke and BOP simulation, blowout rate modeling, dynamic kill, and relief-well hydraulics
- **Operations & assurance** — daily operations tracking, rig fleet well-control equipment readiness, and crew certification tracking
- **Built for verification** — deterministic, tested physics engines whose formulas trace back to published sources, guarded AI document extraction, automated CI/CD, and a safe public demo account

### The principle behind this work

> **An LLM should never compute a wellbore pressure.**
> In safety-critical operations, the model's job is to read the situation, choose the right tool, and explain the result. The numbers come from deterministic, tested physics engines backed by science and real data — never AI guesses.

---

## Separate data source

| Repository | What it does |
|---|---|
| **[witsml-edge-agent](https://github.com/Greybeard00007/witsml-edge-agent)** | Rig-edge telemetry data source and sidecar: ingests and validates WITSML-style rig data, runs a small local model (Ollama) to flag invisible lost time and well-control events, and **overrides the model with deterministic SOP rules** whenever they disagree. Built for rigs with poor satellite links. |

---

## Background

Senior Well Control Specialist with a major oilfield service company · Certified Well Control Instructor · 25+ years in drilling, completions, and well intervention — land and offshore, surface and subsea BOPs, conventional and MPD.

**Stack:** Python (pytest, Pydantic, NumPy, FastAPI, Streamlit) · TypeScript / React · Node.js · Model Context Protocol · LangChain + Ollama · PostgreSQL / TimescaleDB · Docker · GitHub Actions

**Domain:** Surface and subsea well control (IWCF, IADC, API RP 53), dynamic kill and relief-well hydraulics, coiled tubing, snubbing, hydraulic workover and wireline, MPD, torque and drag, multiphase flow.

---

**Contact:** Kirk Keel · [kirk.david.keel@gmail.com](mailto:kirk.david.keel@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kirk-keel) · GitHub [@Greybeard00007](https://github.com/Greybeard00007)
