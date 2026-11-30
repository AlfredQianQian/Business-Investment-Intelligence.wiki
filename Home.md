# Business & Investment Intelligence — Wiki

> **Current release: v1.0.1** — [CHANGELOG](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CHANGELOG.md) · [Release v1.0.1](https://github.com/AlfredQianQian/Business-Investment-Intelligence/releases/tag/v1.0.1)
>
> **Citable knowledge base (in build-out):** [`docs/`](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/docs) methodology pages, [`CITATION.cff`](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CITATION.cff), and [`llms.txt`](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/llms.txt) are now in the repository.

This wiki is a short index for the project. The working documentation lives in the repository; this page explains where to start and why the project exists.

## Start here

| Document | What it covers |
|---|---|
| [README](https://github.com/AlfredQianQian/Business-Investment-Intelligence#readme) | Positioning, capability boundary, installation, quick start, reproducible demo |
| [SKILL.md](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/SKILL.md) | Agent entry point: depth routing, six-stage workflow, evidence standard |
| [CHANGELOG](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CHANGELOG.md) | Version history from 0.1.0 to 1.0.1 |
| [docs/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/docs) | Published methodology pages: definitions, reasoning, worked examples, limitations |
| [CITATION.cff](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CITATION.cff) · [llms.txt](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/llms.txt) | Citation metadata and a low-cost machine-reading entry point |
| [examples/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/examples) | Sample company, report/chart JSON, generated DOCX and charts, investment memo |
| [EVALUATION.md](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/EVALUATION.md) | Ten agent evaluation tasks and a recorded tooling smoke test |
| [LICENSE](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/LICENSE) | MIT License |

## Why this project exists

Most AI "financial analysis" prompts produce generic SWOT analyses or ratio summaries. This skill connects **industry dynamics, business fundamentals, financial evidence and investment decisions** — and requires every material conclusion to be traceable to evidence, analysis, and its effect on value.

## Core method

- **Four intelligence dimensions** — Industry / Business Model / Financial / Investment.
- **Depth-based routing** — Light / Medium / Full / Targeted; run only the modules the task needs.
- **Six-part evidence standard** — Finding / Evidence / Analysis / Risk Level / Financial Impact / Recommendation.
- **Industry adaptation** — SaaS, manufacturing, pharma, platforms, insurance brokerage, and asset-heavy businesses; thresholds are screening indicators, not universal standards.
- **Non-circular valuation** — estimate WACC, terminal growth and cash flows independently; never reverse-solve parameters to match a pre-set EV.

## Scope boundary

A methodology-driven Agent Skill plus two local generators (JSON → DOCX report, JSON → PNG charts). Not automated data collection, financial modelling, or valuation software. For research and internal decision-making only — **not investment, legal, or audit advice**.

## Installation

Install via Skills CLI or manual clone — see the [README](https://github.com/AlfredQianQian/Business-Investment-Intelligence#installation). Only the Claude Code installation has been tested; for other agents, load `SKILL.md` explicitly.

---

Created by **Alfred QIAN QIAN** — [LinkedIn](https://www.linkedin.com/in/qqian/)
