## Jack H. Park

**Product Manager who builds the systems he specs.**

I work on the seam between product judgment and running software: turning the parts of PM work
that are actually procedural — sensing, framing, deciding, documenting — into systems with
explicit contracts, human approval gates, and telemetry, so the judgment part gets more room.

Most of what I build is an *operating layer*: the strategy, guardrails, and contracts live in
versioned documents; code is added only where it earns its place.

🌐 [jackhpark.com](https://www.jackhpark.com)

---

### What I'm building

**1. A PM intelligence system** — a multi-repo stack that runs a `SENSE → DECIDE → LEARN` loop.
Outside material is curated into Insights. When one raises a real product question, I ask for a
decision, and it goes through a 7-stage workflow: four persona evaluations, human decision
gates, and a written record at the end. Deliberately not an autopilot: a person starts every
run, and direction, evaluation, and routing stay human decisions.

- an execution engine (stage state machine, gate transitions, artifact persistence)
- a reasoning-asset source (identity, product context, prompts, rubrics) kept separate from execution
- a knowledge base that records *how* decisions were actually made, not just what was decided
- PM Console, one place to see what is waiting for a decision, how each run went, whether the
  data is fresh, and what the models cost

**2. Agentic operations** — a versioned control plane for long-running agents: profiles, skills,
distribution policies, runbooks. Behavior lives in `SKILL.md` contracts rather than in code, which
makes agent changes reviewable as diffs. The same pattern drives an
[agentic brokerage trading layer](https://github.com/jack-h-park/stock-trading-skills) built as a
provider abstraction with hard guardrails and human-in-the-loop execution — a small, bounded-risk
domain is the honest way to test whether an agent operating model actually holds up.

**3. Production RAG and LLM observability** —
[**jackhpark-studio**](https://github.com/jack-h-park/jackhpark-studio) is my portfolio platform and
my reference implementation: Next.js 15 + Notion CMS, a RAG chat assistant on Supabase/pgvector and
LangChain, configurable retrieval and guardrails, and full tracing through Langfuse and PostHog.
Built to be read as much as run.

---

### How I work

- **Contracts before code.** Layer boundaries, output shapes, and ownership get written down first.
- **Human gates on anything consequential.** Automation earns scope by being observable, not by being confident.
- **Documentation is architecture.** If the system map can't be read in one file, the system is wrong.
- **Don't promote a pattern until it repeats.** Write the playbook; add the abstraction only when a second consumer shows up.
- **Instrument from day one.** Cost, latency, drift, and freshness are product surfaces, not ops afterthoughts.

---

### Public repositories

| Repo | What it is |
|---|---|
| [**pm-intelligence-engine**](https://github.com/jack-h-park/pm-intelligence-engine) | 7-stage PM decision workflow engine — typed stages, human gates, provider-neutral LLM wiring |
| [**jackhpark-studio**](https://github.com/jack-h-park/jackhpark-studio) | Portfolio platform — Next.js 15, Notion CMS, production RAG chat, Langfuse + PostHog observability |
| [**stock-trading-skills**](https://github.com/jack-h-park/stock-trading-skills) | Skill-first agentic brokerage trading layer — strategy, guardrails, provider adapters |
| [**personal-finance-observatory**](https://github.com/jack-h-park/personal-finance-observatory) | Local-first personal finance dashboard — assets, cash flow, and US/Korean tax records and planning. Public code, private data |
| [**react-notion-x**](https://github.com/jack-h-park/react-notion-x) | Fork of the React renderer for Notion, used by the portfolio stack |

Much of the PM intelligence and agent-operations work lives in private repositories. Happy to walk
through the architecture, decision logs, or dashboards in a conversation.

---

### Stack

`TypeScript` · `Python` · `Next.js` · `React` · `Tailwind` · `Supabase / Postgres / pgvector` ·
`LangChain` · `Claude / OpenAI APIs` · `MCP` · `Langfuse` · `PostHog` · `Notion API` ·
`Cloudflare Workers & Pages` · `GitHub Actions`

---

📫 [jackhpark.com](https://www.jackhpark.com) · [LinkedIn](https://www.linkedin.com/in/jackhpark)
