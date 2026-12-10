Ergon Automation Labs
=====================

## Your Attention is Finite. Treat It Like a Scarce Resource.

Ergon is the research and development lab for the **Agent-Operable Standard**. We build the architectural reliability layer that transforms "Black Box" repositories into verifiable, autonomous assets.

The flagship project is **Bot Army** — a 85+ repo distributed operating system used as a provenance lab to test and refine the standards for production-grade agentic fleets.

---

## The Agent-Operable Standard

Most AI integration today relies on "The Firehose"—dumping context into a prompt and hoping for the best. This creates a **Reliability Gap**: the distance between a working demo and a production system.

Ergon defines the standard for closing this gap through three pillars:

1. **Semantic Navigation (The Map)**: Moving from text search to graph navigation. Repos provide a semantic map of relationships so agents don't have to guess.
2. **Proof-of-Validation (The Gate)**: Moving from trusting the model to verifying the artifact. Every change is gated by a physical proof-token (test/lint/trace).
3. **Operational Contracts (The Surface)**: Moving from manual procedures to stable execution surfaces. Operations are exposed as idempotent, contracted targets.

---

## See the Standard in Action: The Starter Kit

You can experience the Agent-Operable Standard today through our open-source distributions.

### Try It (60 seconds)
```bash
curl -fsSL https://raw.githubusercontent.com/ergon-automation-labs/ergon-starter/main/install.sh | bash
```
You'll get a local, self-contained instance of the Bot Army core:
- **12 core agents** (GTD, Para, Skills, Dispatcher, Synapse, Bridge, LLM, Job Scheduler, MCP, General, Graphify Cache, Elixir Tools)
- **PostgreSQL + NATS** (self-contained, local)
- **Web UI + CLI** (explore the system's priorities)

**Full docs:** [ergon-starter](https://github.com/ergon-automation-labs/ergon-starter) — Multi-pack Docker orchestrator with customization options.

---

## Architecture

```
                    ┌─────────────────────────────┐
                    │       The Reliability Loop   │
                    │ (Wrong Turn $\rightarrow$ Insight $\rightarrow$ Hardening) │
                    └────────────┬────────────────┘
                                 │
                    ┌────────────▼────────────────┐
                    │      Agent-Operable Repo      │
                    │ (Semantic Map $\cdot$ Proof Gate $\cdot$ Contract) │
                    └────────────┬────────────────┘
                                 │
                    ┌────────────▼────────────────┐
                    │           NATS              │
                    │   (fan-out, event delivery)  │
                    └──┬──────────────────────┬───┘
                       │                      │
          ┌────────────▼───┐        ┌─────────▼──────────┐
          │   Bot Workers  │        │   Surface Layer     │
          │  GTD · SRE     │        │  LiveView · TUI     │
          │  Fitness · etc │        │  Watch · Glasses    │
          └────────────────┘        └────────────────────┘
```

**The Goal**: An autonomous operator that doesn't just "write code," but verifies its own correctness and deploys via stable contracts.

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Elixir / BEAM / OTP |
| Messaging | NATS (fan-out, decentralized workers) |
| Config Management | SaltStack (grains-based targeting) |
| CI/CD | Jenkins |
| Web Surfaces | Phoenix LiveView |
| Terminal Surfaces | Ratatouille TUI |
| Push Surfaces | Apple Watch · Even Realities G2 AR Glasses |
| AI Layer | Multi-model LLM proxy (Blackbox AI) |
| Cloud | AWS · GCP · Kubernetes |
| Contracts | JSON Schema |

---

## Bot Inventory

| Bot | Domain | Surface |
|---|---|---|
| **GTD Bot** | Task and capture management | LiveView · TUI |
| **SRE Bot** | Infrastructure observability | TUI · Watch |
| **Fitness Bot** | Training, movement, recovery | Watch · LiveView |
| **Chore Bot** | Household task routing | LiveView |
| **Advocacy Bot** | Civic action tracking (One Colorado) | LiveView |
| **Learning Bot** | Skill acquisition, spaced practice | LiveView |
| **Terrain Bot** | Admin and orchestration layer | Internal |

---

## Available Resources

**The Standards**:
- **The Agent-Operable Standard**: Our framework for eliminating the "Black Box" liability in AI repos.

**Public Distributions**:
- **[portable_job_applications](https://github.com/ergon-automation-labs/portable_job_applications)** — Self-hosted job search stack with resume matching and recruiter triage.
- **[portable_job_applications_tui](https://github.com/ergon-automation-labs/portable_job_applications_tui)** — Terminal UI for the job search system.
- **[portable_llm_proxy](https://github.com/ergon-automation-labs/portable_llm_proxy)** — NATS-native LLM router for multi-provider request distribution.

**Monitoring & Transparency**:
- **[public_view](https://github.com/ergon-automation-labs/public_view)** — Real-time build and deployment metrics.

**Following the Build**:
- [YouTube (@AbbyMalson3)](https://www.youtube.com/@AbbyMalson3) — Deep dives on design decisions and live building sessions.

---

## About the Builder

Ergon is maintained by **[Abby](https://github.com/the-great-abby)** — an Agentic Systems Architect based in Denver, CO.

The project started as a personal operating system to compensate for ADHD-shaped attention patterns. It turned into a blueprint for production-grade AI autonomy.

→ [Personal GitHub](https://github.com/the-great-abby)
→ [LinkedIn](https://www.linkedin.com/in/abbymalson/)

---

<sub>Ergon Automation Labs · Denver, CO · Last updated December 2026</sub>
