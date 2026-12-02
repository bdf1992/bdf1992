### Brandon Freeman

I build AI agents, the platforms they run on, and the AI-native delivery that ships them.

AI engineer and product owner at **Print Reach, a Fullsteam company**. I own an internal AI system across four products: a state-machine workflow engine with retrieval over company knowledge and a human approval at each decision. I'm also designing the shared AI platform behind it: a token broker, MCP gateway and PII controls that let agents reach internal systems with least-privilege access.

I build AI-first every day. Agentic coding tools are how I work, and I hold their output to the same bar as anything else I ship: tested, traceable and governed. Most of my systems work lives in private repos; the ones below are public and runnable.

**Portfolio:** [bdo.recd.stream](https://bdo.recd.stream) has agent demos you can step through in the browser.

---

#### Start here

- **[software-factory](https://github.com/bdf1992/software-factory)**: moves a legacy C++ estimating kernel to C# / ASP.NET Core without changing a price. One acceptance procedure (IL audit, characterization tests, parity over 20,000 jobs at both the CLI and the HTTP API) rejects 12 of 12 seeded porting mistakes, and model-proposed ports run only in an isolated sandbox with no network or environment access. Hardened by an adversarial review, written up as a case study.
- **[bounded-agents](https://github.com/bdf1992/bounded-agents)**: a governed support agent you can run in one command. State-machine workflow, least-privilege MCP server, PII and card redaction, traces with cost budgets, and an eval suite that gates CI.
- **[portfolio](https://github.com/bdf1992/portfolio)**: browser demos of a bounded support agent, an authoring agent that builds and monitors its own workflow, and one permission policy enforced across editor, HTTP and MCP.

#### MCP and agent-facing tools

- **[schematically](https://github.com/bdf1992/schematically)** (SOV Schematic): AI-native schematic editor. People and agents edit one data core through a browser API, HTTP and MCP. Installs as an agent skill.
- **[Owl](https://github.com/bdf1992/Owl)** (Draw the Owl): a skill plus a local MCP server that turns a rough request into a complete result and redraws it from feedback without drift.

#### Skills and AI-native delivery

- **[HowDo](https://github.com/bdf1992/HowDo)**: understanding-before-acting discipline for agents (map, path, check, do, look, update), packaged as an installable plugin with a verify step.
- **[nostalgia](https://github.com/bdf1992/nostalgia)**: equips agents to study existing games through shared CLI and MCP operations, then rebuild what a player asks for.

**Skills:** Python · TypeScript/JavaScript · MCP servers and tool design · agent orchestration and state machines · RAG and search · evals and CI quality gates · tracing and cost budgets · context files and agent skills · PII redaction and least-privilege access · AWS · Claude Code

[bdf1992.fb@gmail.com](mailto:bdf1992.fb@gmail.com)
