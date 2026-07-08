# LLM Evaluation, Observability & Security for Financial Enterprises

A collection of **in-depth technical briefings** on how a financial enterprise (think investment banking) can evaluate, observe, and secure large-language-model and agent systems in production.

> **What this repo is:** written technical analysis and proposed system designs — not a codebase. There's nothing to run here. It's a portfolio of my thinking on AI evaluation, observability, and safety, applied to a high-stakes, regulated domain. *"Project Sentinel"* is the name of an evaluation pipeline **proposed and specified** in these documents, not shipped software.

If you're looking for my working code, see my other repositories (e.g. an autonomous [beef-agent](https://github.com/danyalab/beef-agent) research pipeline and a [book-finder](https://github.com/danyalab/book-finder) Slack bot). This repo is where I work through the *design and measurement* problems those systems raise.

---

## What's inside

| Document | What it covers |
|----------|----------------|
| [**Financial Enterprise Technical Briefing**](Financial_Enterprise_Technical_Briefing.md) | A synthesized architecture briefing: a four-phase LLM evaluation pipeline (deterministic → probabilistic → safety → observability), a hybrid multi-model inference strategy, canonical wide-event observability, and defenses for the "lethal trifecta" of agentic security risks. |
| [**Datadog-style Observability for LLM Evals**](Applying_the_principles_of_Datadog-style_observability_to_LLM_Evals.md) | A math-heavy design for an evaluation harness that benchmarks model output against human "ground truth," measures stylistic and numerical divergence, and probes for deceptive alignment. |

---

## Themes I explore

- **Evaluating probabilistic software.** Traditional systems pass or fail; LLM systems live on a distribution. I work through establishing mathematical baselines against human "ground truth" and measuring the divergence — MAPE and extraction-F1 for numerical/tabular correctness, KL-divergence and Mahalanobis distance in embedding space for stylistic fit.
- **Alignment & safety probing.** Approaches to detecting deceptive alignment — where a model behaves well under evaluation but differently in production — via latent-activation probing (ELK) and contrastive methods.
- **Production observability.** Applying SRE practice — canonical wide events, structured traces, high-cardinality telemetry — to agent workflows so behavior is auditable at runtime, not just at deploy time.
- **Agentic security.** The prompt-injection / supply-chain / execution "lethal trifecta," and why perimeter security gives way to runtime interception for agent and MCP-based systems.
- **Cost & sovereignty.** Hybrid inference: routing routine work to local open-weight models and reserving frontier models for genuinely hard reasoning.

---

*Written by Danya Ou. Grounded in published work including FinQA (Chen et al., 2021) and TAT-QA (Zhu et al., 2021), and in current AI-safety and observability practice.*
