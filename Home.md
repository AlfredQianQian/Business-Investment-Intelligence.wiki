# Business & Investment Intelligence — Wiki

> **Current release: v1.2.0** — [CHANGELOG](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CHANGELOG.md) · [Release v1.2.0](https://github.com/AlfredQianQian/Business-Investment-Intelligence/releases/tag/v1.2.0). Version DOI [10.5281/zenodo.25231296](https://doi.org/10.5281/zenodo.25231296); the all-versions concept DOI is [10.5281/zenodo.24681411](https://doi.org/10.5281/zenodo.24681411). The v1.1.9 archive remains at [10.5281/zenodo.24739474](https://doi.org/10.5281/zenodo.24739474).
>
> The working documentation lives in the repository. This wiki is a short index.

## Start here

| Document | What it covers |
|---|---|
| [Documentation site](https://alfredqianqian.github.io/Business-Investment-Intelligence/) | Published methodology pages, canonical reading entry point |
| [README](https://github.com/AlfredQianQian/Business-Investment-Intelligence#readme) | Positioning, scope boundary, installation, quick start, citation |
| [SKILL.md](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/SKILL.md) | Agent entry point: depth routing, six-stage workflow, evidence standard |
| [docs/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/docs) | Ten core methodology pages plus the Evidence Standard and crawler-access guidance |
| [Evidence Standard](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/docs/evidence-standard.md) | Value Type, Statement Class, Unknowns, and date semantics |
| [case-studies/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/case-studies/01-public-company-qoe) | Public-information QoE screens for SAP, Lemonade and Vipshop |
| [benchmarks/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/benchmarks) | Benchmark design and rubric; no results have been run |
| [tests/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/tests) | Calculation tests that check the three case outputs |
| [external-review/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/external-review) | External case review brief and form; no reviewer response recorded yet. Also holds `feedback-log.md` (public professional comments) and `field-reports.md` (three full analyses independent users produced on Claude Code, Codex and Grok — usage artefacts, not a benchmark) |
| [B05/B06 pilot](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/benchmarks/pilot-b05-b06) | First controlled pilot protocol with an optional B06-anchored hinted-valuation extension; no results recorded |
| [Chart-generation troubleshooting](https://github.com/AlfredQianQian/Business-Investment-Intelligence#chart-generation-troubleshooting) | GPT/ChatGPT boundary, preflight command, and common chart failures |
| [CITATION.cff](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CITATION.cff) · [llms.txt](https://alfredqianqian.github.io/Business-Investment-Intelligence/llms.txt) | Citation metadata and machine-reading navigation |
| [examples/](https://github.com/AlfredQianQian/Business-Investment-Intelligence/tree/main/examples) | Sample company, report/chart JSON, generated DOCX and charts |
| [EVALUATION.md](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/EVALUATION.md) | Ten agent tasks and an author-performed tooling smoke test |
| [CHANGELOG](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/CHANGELOG.md) | Version history from 0.1.0 to 1.2.0 |
| [LICENSE](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/LICENSE) | MIT License |

## Why this project exists

Most AI "financial analysis" prompts produce generic SWOT analyses or ratio summaries. This skill connects industry dynamics, business fundamentals, financial evidence, and investment decisions. Every material conclusion must be traceable to evidence, reasoning, and its effect on value.

## Core method

- Four intelligence dimensions: Industry / Business Model / Financial / Investment.
- Depth-based routing: Light / Medium / Full / Targeted.
- Six-part output standard: Finding / Evidence / Analysis / Risk Level / Financial Impact / Recommendation.
- Depth completion check (v1.1.9): confirm every stage the chosen depth requires before finalising; a Full request answered with financial analysis alone is a routing failure.
- Cell-level evidence typing (v1.1.9): Disclosed / Derived / Assumption labelled on every figure-bearing table cell and where a derived figure is introduced in prose.
- Chart language and no-script fallback (v1.2.0): chart legends follow the user's language; clients without local Python receive Markdown tables, Mermaid diagrams, and a paste-ready data block instead of an error.
- Interim-to-annual red line (v1.2.0): DIO and DSO computed on half-year or quarterly data must state the day-count or TTM basis; FY and interim series are not plotted together without a window label.
- Industry adaptation for SaaS, manufacturing, pharma, platforms, insurance brokerage, and asset-heavy businesses, plus brand retail and consumer / AI hardware (v1.2.0): SSSG, store productivity, inventory ageing, IP concentration; BOM margin, channel inventory, warranty rates.
- Non-circular valuation: estimate WACC, terminal growth, and cash flows independently.

## Scope split

This skill analyses established businesses, listed companies, and investment or M&A targets. The three public case studies use SEC filings and cover SAP SE, Lemonade, Inc. and Vipshop Holdings Limited.

The [AI-Native Business Casebook](https://github.com/AlfredQianQian/ai-native-business-casebook) is a separate empirical research project on AI products and businesses as carriers of AI capability: their organisational configurations, business models, and value-capture mechanisms. It is not an application example repository for this skill and not a database beneath it. Both projects share the Evidence Standard and study different research objects.

## Documentation site status

GitHub Pages is enabled from `main/docs` and the sitemap is generated. Domain-root `robots.txt` is deployed at <https://alfredqianqian.github.io/robots.txt>. See [crawler-access.md](https://github.com/AlfredQianQian/Business-Investment-Intelligence/blob/main/docs/crawler-access.md) for the deployed policy.

## Installation

Install via Skills CLI or manual clone. See the [README](https://github.com/AlfredQianQian/Business-Investment-Intelligence#installation). Claude Code installation has been tested; for other agents, load `SKILL.md` explicitly.

---

Created by **QIAN QIAN (Alfred)** — [LinkedIn](https://www.linkedin.com/in/qian-qian-alfred/)
