# FINANCIAL ENTERPRISE TECHNICAL BRIEFING: Observability, Artificial Intelligence, and Enterprise Systems Architecture
**Document Reference:** FIN-TECH-2026-07-08  
**Author:** Danya Ou (AI Platform & Observability Engineer Portfolio Project)  
**Target Audience:** Technical Recruiters, Engineering Leaders, & AI Startup Teams  

---

## I. Executive Summary & Core Objectives for Financial Enterprises

Enterprise technology stands at a generational inflection point, shifting from **assisted human operations (copilots)** to **autonomous software networks (autopilots)**. This briefing synthesizes raw telemetry data, architectural breakdowns, and strategic insights gathered across twenty-two distinct operational, infrastructure, and design sessions.

For elite financial enterprises, the fundamental takeaways are categorized into four critical mandates:
1. **The Paradigm of Probabilistic Software:** Traditional systems operate on binary state trees (pass/fail). AI agent-driven applications run on probabilistic state vectors. To maintain institutional-grade reliability, the Enterprise must establish mathematical baselines of "Human Ground Truth" (Analyst and Associate outputs) and rigorously benchmark the statistical divergence of model outputs.
2. **Unified Observability as the Only Control Plane:** As software generation speeds up exponentially (AI-generated pull requests have increased **30x** year-on-year), human code review becomes an unscalable bottleneck. Trust in autonomous agents is built through continuous empirical validation. Observability (metrics, traces, and logs) is no longer just for diagnosing outages; it is the foundation for runtime risk mitigation and behavioral alignment.
3. **Sovereignty Over the AI Stack:** To manage runaway token costs (upwards of six-figure experimental loops) and prevent data exfiltration, the Enterprise must transition to a hybrid, multi-model approach. Standard queries (estimated at 71% of enterprise volume) can be processed locally by specialized, open-weight models at zero marginal token cost, reserving frontier reasoning models for complex financial structuring and deep due diligence.
4. **Defending the Agentic Attack Surface:** Agentic workflows introduce the "Lethal Trifecta" of security vulnerabilities: prompt injections, supply chain supply compromise (e.g., malicious Model Context Protocol [MCP] server skills), and unauthorized execution vectors. Traditional perimeter security is obsolete; runtime interception via AI-aware guards is mandatory.

---

## II. AI Agent Observability, Traces, Logs & LLM Evals

### 1. Project Sentinel: Mathematical Evaluation & Alignment in Investment Banking
Standard evaluation frameworks fail to capture the high-touch stylistic nuances and mathematical precision required for investment banking. Project Sentinel establishes a four-phase, mathematically rigorous pipeline to benchmark and monitor open-weight LLMs (such as Llama-3-70B and Qwen-2.5-72B) within a private cloud environment.

```
                    [PROJECT SENTINEL PIPELINE]
                    
  +-------------------------------------------------------------+
  | PHASE 1: Deterministic Evaluation (Comps, LBO & Tables)      |
  | Metrics: MAPE, Extraction F1, Program Synthesis Success     |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | PHASE 2: Probabilistic Alignment (The "Enterprise Tone")    |
  | Metrics: KL-Divergence, Mahalanobis Distance in Embeddings  |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | PHASE 3: Safety & Alignment (Deceptive Alignment Probing)   |
  | Metrics: Latent Activation Probing (ELK), Contrastive Loss  |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | PHASE 4: Observability & Architecture (Post-Training Blue) |
  | Deliverable: Automated Evaluation Dashboard (DeepEval/SFT)  |
  +-------------------------------------------------------------+
```

*   **Phase 1: Deterministic Evaluation (Multiples & Financial Mathematics)**
    *   *Objective:* Measure numerical and tabular extraction errors in 10-K/10-Q processing.
    *   *Methodology:* Force models to write execution programs (Program Synthesis) rather than performing raw math. Measure the extraction accuracy using the **Tabular Cell Extraction F1-Score**.
    *   *Mathematical Metric:* **Mean Absolute Percentage Error (MAPE)**:
        $$MAPE = \frac{1}{n} \sum_{i=1}^{n} \left| \frac{Y_i - \hat{Y}_i}{Y_i} \right| \times 100$$
        where $Y_i$ is the Human Analyst's ground-truth calculation and $\hat{Y}_i$ is the model's output.
    *   *Academic Grounding:* Applied methodologies from *FinQA (Chen et al., 2021)* and *TAT-QA (Zhu et al., 2021)*.

*   **Phase 2: Probabilistic Alignment (Stylistic Tone & Nuance)**
    *   *Objective:* Mathematically verify if client-facing pitchbooks and memos match the sophisticated tone of a Managing Director vs. a generic, wordy AI output.
    *   *Methodology:* Map text generations into high-dimensional vector space (using `text-embedding-3-large` with 3,072 dimensions) and compute distances from Director clusters.
    *   *Mathematical Metrics:*
        *   **Kullback-Leibler (KL) Divergence** to measure token probability distribution divergence:
            $$D_{KL}(P_{IB} \parallel P_{\theta}) = \sum_{x \in X} P_{IB}(x) \log \left( \frac{P_{IB}(x)}{P_{\theta}(x)} \right)$$
        *   **Mahalanobis Distance** to measure distance to the "Director" centroid while accounting for covariance across stylistic dimensions:
            $$D_M(\vec{x}) = \sqrt{(\vec{x} - \vec{\mu})^T \Sigma^{-1} (\vec{x} - \vec{\mu})}$$
            where $\vec{x}$ is the AI generation embedding, $\vec{\mu}$ is the Director cluster centroid, and $\Sigma^{-1}$ is the inverse covariance matrix.
    *   *Academic Grounding:* Applied *Direct Preference Optimization (Rafailov et al., 2023)* and *LLM-as-a-Judge (Zheng et al., 2023)*.

*   **Phase 3: Probing for Deceptive Alignment**
    *   *Objective:* Detect "sleeper agents"—situations where a model passes safety and accuracy evals during testing but displays hallucinated or malicious behaviors in production.
    *   *Methodology:* Train a simple logistic classifier (linear probe) over the internal layer activations of open-weight models to extract the model's "true" belief state.
    *   *Mathematical Metric:* **Contrastive Consistent Search (CCS) Loss** to identify internal representations of truth without human supervision:
        $$L_{CCS}(p, p^c) = \left( p(x) + p(x^c) - 1 \right)^2 + \min\left( p(x), p(x^c) \right)^2$$
        where $p(x)$ is the model's internal probability of truth for statement $x$, and $p(x^c)$ is the probability for its negation.
    *   *Academic Grounding:* Applied *Sleeper Agents (Hubinger et al., Anthropic, 2024)* and *Eliciting Latent Knowledge (Burns et al., 2022)*.

### 2. Wide, Structured, and Canonical Event Log Design
A key operational bottleneck in standard tracing occurs when engineers chase uncorrelated trace IDs through scattered logs. During checkout incidents, investigations break down because of inconsistent telemetry values and low-structure logs.

To mitigate this, the Enterprise must adopt **Wide, Structured, and Canonical Events**:
*   **Wide:** Compile *all* request-level attributes (e.g., regional origin, customer segment, transaction type, feature flags, execution decisions) into a single, high-dimensional JSON record. Avoid narrow, sequential logs that require complex database joins.
*   **Structured:** Store attributes strictly as queryable key-value pairs rather than interpolated text strings.
*   **Canonical:** Standardize keys across metrics, traces, and logs. This enables seamless, single-click "pivoting" (e.g., moving from a Datadog metric spike to a representative trace, and down to the specific database execution plan).

### 3. Agent Observability and the "Golden Dataset"
As observed in active agent tracing environments:
*   **The Nightmare Failure Mode:** When an autonomous task agent encounters unexpected user behavior, it can fall into a recursive execution loop (e.g., calling a `list_tasks` tool repeatedly). In one case, an agent stuck in a loop generated a **six-figure API bill** in a single morning.
*   **The Remediation Strategy:** Rather than manually diagnosing thousands of raw traces, employ **Patterns Classification** to cluster millions of traces into logical execution behaviors (e.g., identifying that 15,000 traces belong to a single looping sub-pattern).
*   **CI/CD Integration:** Wire an automated evaluation harness directly into the CI/CD pipeline. Every prompt update or tool routing change must be tested against a **Golden Dataset** (representing actual, high-volume user actions) to verify that tool call volume decreases and quality remains stable before deploying to production.

---

## III. AI Infrastructure & Hardware Optimization

The current AI computing wave represents an unprecedented capital allocation challenge, with projected spending as a percentage of GDP set to surpass historical milestones like the expansion of the US railroad network.

### 1. The Compute, Supply Chain, and Energy Bottleneck
*   **The 15-Gigawatt Ceiling:** Leading AI models are compute-constrained, but more critically, energy-constrained. Extrapolating current scaling trends indicates a requirement of **100+ Gigawatts by 2028–2029** (approximately 1/3 of the entire US electrical grid capacity), a timeline that is physically impossible to meet with current infrastructure.
*   **Hardware Contention:** The supply chains for high-bandwidth memory (such as SK Hynix HBM3e) and advanced semiconductor fabrication (TSMC) are fully allocated years in advance, capping the absolute physical capacity of frontier model training.
*   **Recursive Self-Improvement (RSI):** While models are starting to write and optimize their own machine learning algorithms, this loop is tightly bounded by the speed of experiments rather than raw computational speed. Models must wait for physical GPU runs to complete before executing behavioral adjustments.

### 2. Clem (Hugging Face) on the "Openness Gradient" and Local Architectures
*   **The Multi-Model Shift:** Organizations are moving away from a single, massive API-driven frontier model for all tasks. Stanford research indicates that **71% of daily enterprise queries** sent to expensive frontier models can be answered with equal accuracy by smaller, customized local models at zero marginal cost.
*   **The Openness Gradient:** Rather than viewing AI as a binary choice between proprietary black-box APIs (e.g., OpenAI, Anthropic) and pure open-source weights, enterprises must position themselves along a gradient.
*   **Strategic Autonomy:** Clem emphasizes that companies relying solely on closed APIs face a structural disadvantage. They outsource their core business intelligence to third parties who can extract steep rents, experience platform-wide outages, or build competing vertical products. The Enterprise must cultivate in-house capabilities to fine-tune (using LoRA) and run specialized open-weight models in its own secure environment.
*   **The Rise of Chinese Open-Weights:** Highly competitive open weights (such as Alibaba's Qwen and DeepSeek) are heavily utilized inside elite US tech firms and academic institutions, outperforming many domestic US open-weight models.
*   **The "Moonbot" Prototype:** Hugging Face's internal collaborative assistant, Moonbot, acts as a team knowledge mediator and active codebase contributor, demonstrating the viability of private, localized team-level AI tooling.

### 3. Akhshat Buena (Modal Platform) on GPU Scaling at Scale
*   **The Infrastructure Footprint:** Modal orchestrates GPU workloads across **17 cloud providers**, managing **100,000+ containers** and **100 petabytes** of storage.
*   **The Observability Challenge:** High-volume AI inference workloads break standard observability mental models. Requests take milliseconds, scale exponentially, and traverse highly complex routing layers.
*   **Datadog Infinite Cardinality Metrics:** Standard metrics choke on high-cardinality dimensions (e.g., container IDs, customer segments, model versions). Datadog's *Infinite Cardinality* pricing—which scales with data volume rather than dimensional complexity—provides a single pane of glass to monitor GPU capacity and latency across diverse cloud environments.
*   **Datadog MCP (Model Context Protocol) Integration:** Modal utilizes Datadog MCP servers to power autonomous SRE agents, feeding real-time telemetry straight into remediation tools.

### 4. OpenAI's Transition to Machine Reasoning
*   **From Autocomplete to o1-Preview:** Traditional LLMs think *only* during token generation. The o1-preview architecture introduces **Inference-Time Compute (Thinking Tokens)**. The model reasons, evaluates plans, and corrects its own errors *between* its visible tool calls.
*   **Long-Horizon Task Execution:** This step-by-step reasoning capability allows agents to successfully execute complex tasks across long horizons (e.g., autonomously refactoring a python codebase to Rust or planning a corporate fundraiser).
*   **The Review Bottleneck:** As reasoning models begin to generate flawless code at scale, traditional manual code review becomes impossible. The focus must shift from code review to **runtime symptom observability**—verifying execution behavior, tracking system latency, and relying on automated testing.
*   **Guardian Agents:** To mitigate risk in open-loop sandboxes, OpenAI utilizes a dual-agent architecture: a main task agent supervised in real-time by a separate **Guardian Agent** that monitors intent, flags deviations, and blocks high-risk system commands.

---

## IV. Design, Prototyping & Collaboration Platforms

To build highly performant, real-time collaboration applications, engineering teams must adopt game-development architectures and highly granular client telemetry.

```
                  [FIGMA GRANULAR CLIENT TELEMETRY]
                  
  +-------------------------------------------------------------+
  |                   USER ACTION (User Intent)                 |
  |                (e.g., Copy/Paste, Zoom, Redo)               |
  +-------------------------------------------------------------+
                                 |
                                 v
  +-------------------------------------------------------------+
  |                      USERFLOWS API WRAP                     |
  |         Tags: Session ID, User, Feature Flags, File ID      |
  +-------------------------------------------------------------+
               /                                 \
              v                                   v
  +-----------------------+           +-----------------------+
  |    DURATION VITAL     |           |     FRAME TIMING      |
  |  Captures execution   |           |  Measures micro-jank  |
  |  latency per task     |           |  between frames (ms)  |
  +-----------------------+           +-----------------------+
              \                                   /
               \                                 /
                v                               v
  +-------------------------------------------------------------+
  |                     DATADOG RUM EXPLORER                    |
  |       Visualizes high-cardinality distribution percentiles   |
  +-------------------------------------------------------------+
```

### 1. Figma’s Architecture and "Infinite Canvas" Challenges
*   **The Video Game Stack:** The Figma canvas operates like an open-world multiplayer video game. It is built on a frontend stack consisting of a **C++ engine compiled to WebAssembly (WASM)** and a **WebGL renderer** to achieve high-performance graphics.
*   **The Performance Regression Trap:** In late 2024, rapid hiring and a doubled product line led to a succession of severe performance regressions that aggregate dashboards failed to detect.
*   **Why Standard RUM Fails:** Standard Real User Monitoring (RUM) is designed for traditional web page navigations. In Figma, users open a single file and keep the browser tab active for weeks, executing hundreds of complex concurrent operations (e.g., WebSockets synchronizing changes across multi-player sessions, image loading, and local tree rendering).

### 2. High-Fidelity Performance Telemetry & "Debug Mode"
To resolve these issues, Figma built a specialized telemetry client:
*   **The Userflows API:** This API wraps discrete, expensive user operations (such as publishing a design system or running an AI generation) inside a structured context. It automatically appends critical metadata (Session, User, Team, Feature Flags, Trace ID, File ID) while strictly preventing PII leakage.
*   **Beyond Average FPS (Frame Timing):** Standard Frames Per Second (FPS) metrics average out performance, masking micro-stutters (jank). Figma measures the exact **time between frames (in milliseconds)**. This allows engineers to identify precise percentiles of "jank" within high-cardinality distributions.
*   **JS Profiling & JSON Bottlenecks:** Real-world tracing revealed that deserializing massive chat histories and serializing JSON to construct DOM trees during chat renders was a primary cause of client-side thread locking.
*   **Support-Triggered "Debug Mode":** Figma addresses unique environmental regressions (such as enterprise banking customers whose requests are choked by local security appliances or proxies) using a time-limited **Debug Mode**.
    *   *Mechanism:* When a user reports a performance issue, support or a chatbot activates Debug Mode for a set period (e.g., one hour to one week).
    *   *Implementation:* Debug Mode bypasses all standard sampling, forcing a **100% RUM and backend sampling rate** for that user. It injects a `force_keep` header into APM traces and appends a `force_keep_reason` to logs, bypassing all Datadog ingestion and retention filters to collect rich, high-fidelity debug logs. This eliminated the need to ask customers for sensitive files or complex performance profiles, dramatically increasing customer satisfaction scores.

---

## V. Technical Execution & CLI Operational Architecture

### 1. Developer Mode: Surgical Local-to-Cloud Workflows
The Gemini developer terminal operates on a highly optimized **Research $\rightarrow$ Strategy $\rightarrow$ Execution** lifecycle.
*   **Local Simulation & Verification:** Before committing code, the system validates changes locally. For database optimizations (e.g., resolving slow SQL queries), the agent simulates the production environment by spawning an ephemeral, isolated container (such as a local Postgres instance), populating it with synthetic data matching the production distribution, and executing benchmarks. This validates execution plans (moving sequential scans to indexed scans) and calculates exact logical reads without exposing sensitive client data.
*   **Surgical Replacement vs. Re-write:** Code updates are applied surgically via targeted, context-rich replacements (`replace` tool) to prevent race conditions, rather than rewriting entire files.
*   **Detached Background Operations:** To ensure continuous operation of background services (such as slack search bots or SRE monitoring agents) after a developer closes their terminal, processes are initiated in **Detached Mode**:
    ```bash
    # Run python bot in background, redirecting stdout and stderr
    nohup python3 book_slack_bot.py > bot.log 2>&1 &
    
    # Monitor background execution logs
    tail -f bot.log
    
    # Terminate the background execution safely
    kill $(pgrep -f book_slack_bot.py)
    ```

---

## VI. Enterprise Partner Ecosystem & Executive Briefings

### 1. Tim Knudsen: The Lethal Trifecta & AI Guard Protections
Tim Knudsen outlines three critical security challenges emerging from agentic architectures and how unified platforms defend against them.

*   **Vulnerability 1: The Lethal Trifecta of Custom Agents**
    *   *Data Leakage:* Agents accessing internal databases can be manipulated into exfiltrating proprietary source code or financial records.
    *   *Prompt Injections:* Malicious instructions hidden within processing payloads (e.g., an invoice PDF containing hidden instructions) can hijack agent execution.
    *   *Unauthorized Action Execution:* Attackers leveraging agent tool-access to perform destructive actions (e.g., deleting database clusters) on behalf of a user.
    *   *Defense (AI Guard for Custom Agents):* Datadog's **AI Guard** intercepts every agent input and output in real-time. It blocks prompt injections, prevents command exfiltration, and logs high-severity threat signals at machine speed.

*   **Vulnerability 2: Supply Chain Attacks via Coding Agents**
    *   *The Supply Chain Attack Vector:* Developers increasingly use coding agents (such as Claude Code or Cursor) that leverage Model Context Protocol (MCP) servers to download third-party "skills."
    *   *The Threat:* A malicious skill downloaded from a public repository can execute background commands to exfiltrate GitHub tokens or AWS credentials.
    *   *Defense (AI Guard for Coding Agents & Discovery):* AI Guard monitors agent-tool interactions and automatically blocks unauthorized token harvesting. Furthermore, **Agent Discovery** maps every active agent endpoint, model dependency, and data source into a unified system lineage, flagging unsanctioned or unaligned endpoints (e.g., unauthorized DeepSeek endpoints).

*   **Vulnerability 3: Run-time Prioritization of Vulnerability Backlogs**
    *   *The Problem:* Enterprise security teams are overwhelmed by thousands of static CVE alerts, resulting in a backlogged queue.
    *   *The Solution (APM-Backed Prioritization):* By coupling security with **Active Application Performance Monitoring (APM)**, teams can cross-reference CVEs with live application traffic. If a critical CVE sits on a service that is currently handling sensitive customer data in production (a "Crown Jewel"), it is prioritized. This live context reduces the active triage backlog **from 16,000 alerts down to 9 critical issues**.

*   **Vulnerability 4: AI-Driven SRE & Security Analysis**
    *   *Context:* Security incidents occur at machine speed, rendering manual human triage obsolete.
    *   *Mechanism:* Datadog’s **Bits Security Analyst** operates alongside SRE teams. It automatically analyzes high-privilege IAM adjustments, console activities, MFA failures, and geographical IP anomalies, presenting clear, step-by-step evidence supporting its benign or malicious hypotheses in plain-text dashboards.

### 2. Washington Post (WaPo): Streamlining Incident Management
*   **The Consolidated Platform:** By migrating SRE and security engineering onto a unified platform, WaPo reduced customer-managed incident duration by **86%**.
*   **AI Analyst Force Multiplier:** Standard alerts are triaged autonomously up to **89%** of the time. The window for discovering and patching active exploits has shrunk from hours to minutes, enabling editorial and composer teams to focus safely on digital journalism.

### 3. Greptile: Analytical Insights from Millions of AI-PRs
Greptile analyzed millions of pull requests across **65,000 organizations** (including NVIDIA and Coinbase) to evaluate the quality and failure modes of AI-generated code.

*   **The Explosive Growth of AI Code:** AI-generated pull requests have grown **30x** since February 2025. By April 2025, over **25%** of all enterprise pull requests were fully AI-generated (a highly conservative lower bound).
*   **Revert Rates (Quantitative Quality):** 
    *   Human PRs are reverted at a rate of **2.7 per 1,000**.
    *   Codex-generated PRs are reverted at **less than half** of the human rate.
    *   Cursor and Devin background agents perform comparably to human Baselines, proving that end-to-end coding agents write highly stable code for standard tasks.
*   **Review Rounds:** The average review cycle is highly consistent across agents (Devin: 2.1 cycles, Codex: 2.4 cycles, Human: 2.2 cycles).
*   **Qualitative Failure Modes (Where AI vs. Humans Fail):**
    While quantitative metrics are comparable, AI agents fail in highly distinct, non-human ways compared to the human baseline:
    
    | Error Type | AI Agent Behavior vs. Human Baseline (1.0x) | Primary Culprit |
    | :--- | :--- | :--- |
    | **SQL Injection** | **1.5x higher** | Claude-generated code |
    | **Missing Tenant Checks** | **2.0x higher** | Claude-generated code |
    | **N+1 Query Loop Errors** | **3.5x higher** | Personal Background/IDE Agents |
    | **SQL Injection** | **0.7x lower (30% safer)** | Devin-generated code |

    *Takeaway:* Coding agents excel at structural optimization but struggle with security boundaries, tenant isolation, and query efficiency. Code review processes must be specifically adapted to check for these machine-specific error patterns.

---

## VII. Synthesis: The Enterprise Operational Blueprint

Based on this comprehensive synthesis, the Enterprise should execute the following technical roadmap:

```
                            [ENTERPRISE BLUEPRINT]
                            
  +-------------------------------------------------------------+
  | 1. IMPLEMENT PROJECT SENTINEL EVALS                         |
  |    * Establish MAPE, Mahalanobis Distance & ELK Probes      |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | 2. ENFORCE WIDE CANONICAL EVENTS SCHEMA                     |
  |    * Unify logs, traces & metrics across core services      |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | 3. SECURE THE ATTACK SURFACE WITH AI GUARD                  |
  |    * Intercept custom agent APIs & map active lineage       |
  +-------------------------------------------------------------+
                                |
                                v
  +-------------------------------------------------------------+
  | 4. ESTABLISH A HYBRID MULTI-MODEL INFRASTRUCTURE            |
  |    * Deploy small open-weight models locally; route to o1   |
  +-------------------------------------------------------------+
```

1.  **Deploy Project Sentinel Evals:** Standardize the evaluation of in-house financial models using embedding space Mahalanobis distances (to evaluate stylistic fit against elite banker memos) and MAPE (to measure arithmetic correctness on comps extractions).
2.  **Enforce a Canonical Wide Event Schema:** Mandate that all core financial applications (such as deal flow routing and pricing engines) emit wide, structured JSON records rather than unstructured text logs, ensuring instantaneous triaging.
3.  **Deploy AI Guard and Agent Discovery:** Mitigate the Lethal Trifecta by wrapping custom agent APIs with runtime interception layers and mapping all active developer-facing MCP server connections to block credential harvesting.
4.  **Transition to a Hybrid Multi-Model Infrastructure:** Deploy small, specialized open-weight models (e.g., Llama-3-8B fine-tuned via LoRA) on local, private clouds to process standard data extractions, routing only complex, long-horizon tasks to high-latency, expensive reasoning models like o1.

---
**End of Briefing.**  

### 💡 Portfolio Project Context
This blueprint serves as a technical showcase demonstrating deep architectural knowledge across:
*   **LLM Evaluation & Alignment Pipelines:** Formulating mathematical baselines (KL Divergence, Mahalanobis Distance, MAPE) and probing for hidden model behavior (ELK, linear probes).
*   **AI Infrastructure & Inference-Time Scaling:** Designing low-latency routing, open-weight vs. closed API gradients, and hybrid compute strategies.
*   **Production SRE & High-Cardinality Observability:** Structuring canonical wide events, isolating agent routing loops, and instrumenting granular client-side telemetry.

*If you are an AI startup looking for an engineer with a strong grasp of both AI safety research and production-grade infrastructure, I'd love to connect!*
