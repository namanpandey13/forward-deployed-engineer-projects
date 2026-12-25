# Forward-Deployed AI Engineering — 12-Week Curriculum

**Audience:** new grads with CS or AI degrees who can already code in Python.
**Goal:** after 12 weeks they can go into an enterprise customer, find a real problem, and ship a reliable agent system that plugs into that customer's systems.
**Shape:** 4 phases. Each week has one concept block, one build, and one "FDE craft" skill. Every phase ends with something deployed, not just a notebook.

---

## Design principles

1. **Build every layer from scratch once, then use the framework.** They write a raw agent loop before touching an SDK, so the frameworks don't feel like magic.
2. **Teach evals early (week 4), not last.** In FDE work, being able to prove the system works matters more than features.
3. **Build in one domain all quarter.** Use a mock company (e.g. "Acme Logistics": CRM, ticketing, Postgres, internal wiki, a legacy web portal with no API). Each week's build adds to it, and the capstone becomes the agent system for Acme.
4. **The FDE skills of discovery, scoping, demos and writing run as a weekly thread**, not one lecture at the end.
5. **Keep it provider-agnostic in concepts, with one main stack in practice.** Recommendation: Claude API + MCP as the main stack, plus one look at the OpenAI Agents SDK and LangGraph so they can work in whatever stack a customer already uses.

## Week 0 — Prereq check (self-serve before day 1)
Python (async, typing), git, HTTP/REST + JSON, basic SQL, Docker, one cloud account, and how to read API docs.
*Gate:* a small FastAPI service in Docker that calls a public API.

---

## PHASE 1 — How LLMs actually work → first app (Weeks 1–4)

### Week 1 — LLM foundations: tokens, prediction, generation
- **Concepts:** tokenization (BPE) and why "strawberry" is hard; embeddings; the transformer as a next-token predictor (only an intuitive picture of attention); logits → probabilities → sampling (temperature, top-p); context windows; pretraining vs SFT vs RLHF and why chat models behave like assistants; why hallucinations happen; tokens as the unit of cost and latency.
- **Resources:**
  - Andrej Karpathy, *Deep Dive into LLMs like ChatGPT* (YouTube, ~3.5h). The main resource for this week.
  - Karpathy, *Let's build the GPT Tokenizer* (YouTube), plus the Tiktokenizer web app for hands-on play.
  - 3Blue1Brown, *Neural Networks* series, chapters 5–7 (GPT, attention, MLPs).
  - Georgia Tech Polo Club, *Transformer Explainer* (interactive, in the browser).
- **Build:** a "token lab" notebook. Tokenize text across models, compare token counts in different languages and in code, pull logprobs, and change temperature to watch the output distribution shift.
- **FDE craft:** explain to a non-technical exec in 2 minutes why the model "made something up."

### Week 2 — Talking to models: APIs and prompting
- **Concepts:** the Messages API (roles, system prompts, multi-turn state, since the model is stateless); streaming; structured outputs and JSON schemas; prompt engineering techniques (clear instructions, examples, XML tags, chain of thought, prefill); prompt caching; choosing between models on cost, latency and quality.
- **Resources:**
  - Anthropic, *Prompt Engineering Interactive Tutorial* + *Real-world prompting* (github.com/anthropics/courses).
  - Anthropic docs: prompt engineering overview, prompt caching, structured outputs.
  - Anthropic Academy (Skilljar), *Building with the Claude API*.
- **Build:** a CLI/Slack-style assistant with streaming, conversation memory, a structured-output mode, and a live cost/token meter.
- **FDE craft:** write a one-page "model choice" memo comparing quality, cost per 1K requests, and latency.

### Week 3 — First real app: grounding with your own data (RAG)
- **Concepts:** embeddings and vector search; chunking strategies; hybrid search (BM25 + vectors); reranking; contextual retrieval; citations; when to use long context instead of RAG.
- **Resources:**
  - Anthropic, *Introducing Contextual Retrieval* (engineering blog) and the matching cookbook.
  - Eugene Yan, *Patterns for Building LLM-based Systems & Products*.
  - Chip Huyen, *AI Engineering* (O'Reilly, 2025), the RAG chapter. This book is the course's reference text throughout.
- **Build:** "Ask Acme," a deployed web app that answers questions over the mock company wiki with citations.
- **FDE craft:** turn a messy customer data dump into a corpus you can actually search.

### Week 4 — Evals: proving it works
- **Concepts:** error analysis first, metrics second; golden datasets; code-based checks vs LLM-as-judge; regression testing for prompts; online vs offline evals; tracing.
- **Resources:**
  - Hamel Husain, *Your AI Product Needs Evals* and *Creating a LLM-as-a-Judge That Drives Business Results*.
  - Anthropic docs, *Define success criteria / Create strong empirical evaluations*.
  - Chip Huyen, *AI Engineering*, evaluation chapters.
- **Build:** an eval harness for Ask Acme (50+ graded cases, CI that fails on regressions), then use it to justify one prompt or retrieval change with data.
- **🏁 Phase 1 gate:** a deployed RAG app, an eval report, and a 5-minute demo to "the customer."

---

## PHASE 2 — Tools and integration: connecting models to the real world (Weeks 5–7)

### Week 5 — Tool use and calling APIs
- **Concepts:** how function calling works under the hood (the model emits a structured request, your code runs it, the result goes back); tool schema design; parallel tool calls; errors and retries; idempotency; why tool descriptions are a kind of prompt.
- **Resources:**
  - Anthropic docs, *Tool use* (overview + implementing tool use).
  - Anthropic engineering, *Writing effective tools for agents — with agents*.
  - OpenAI docs, *Function calling* (for comparison).
- **Build:** an Acme ops assistant that calls the mock CRM and ticketing REST APIs (look up a customer, open a ticket, check shipment status).
- **FDE craft:** read a customer's ugly API docs and wrap them cleanly.

### Week 6 — MCP: the standard plug for tools and data
- **Concepts:** MCP architecture (host / client / server); tools vs resources vs prompts; stdio vs streamable HTTP transports; auth (OAuth) for remote servers; when MCP is the right fit and when a direct API call is better; MCP security (tool poisoning, over-broad scopes).
- **Resources:**
  - modelcontextprotocol.io: spec, quickstarts, server/client guides.
  - Anthropic Academy, *Introduction to MCP* + *MCP: Advanced Topics*.
  - Hugging Face, *MCP Course* (free, Python + TS).
  - DeepLearning.AI × Anthropic, *MCP: Build Rich-Context AI Apps*.
- **Build:** an Acme MCP server (Postgres + CRM + wiki) used from Claude Desktop / Claude Code *and* from their own client app.
- **FDE craft:** write the security/permissions section of an integration design doc.

### Week 7 — Browser use and computer use
- **Concepts:** why it matters (enterprises run on legacy portals with no API); DOM / accessibility-tree agents vs screenshot + coordinates agents; Playwright as the base layer; reliability problems (flaky selectors, auth, CAPTCHAs, waits); prompt injection from web content; sandboxing.
- **Resources:**
  - Anthropic docs, *Computer use tool* + the reference implementation.
  - Playwright docs + Playwright MCP server (Microsoft).
  - `browser-use` (open source) and Stagehand (Browserbase): read the code to see how they turn a page into model context.
  - Simon Willison's blog, the prompt injection series, especially *The lethal trifecta*.
- **Build:** an agent that finishes a multi-step workflow on Acme's legacy portal (a sandboxed site you host), with screenshots logged at each step.
- **🏁 Phase 2 gate:** "integration day." Each engineer connects the system to one new mock system they've never seen, in one day.

---

## PHASE 3 — Agents: from toy to semi-autonomous (Weeks 8–10)

### Week 8 — The first toy agent (from scratch)
- **Concepts:** an agent is "an LLM using tools in a loop"; workflows vs agents; the 5 workflow patterns (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer); stopping conditions; ReAct.
- **Resources:**
  - Anthropic engineering, *Building Effective Agents*. The core text for this phase.
  - Lilian Weng, *LLM Powered Autonomous Agents*.
  - Hugging Face, *AI Agents Course* (units 1–2).
- **Build:** a ~150-line agent with no framework (loop, tool registry, max-steps, logging). Then rebuild it with the **Claude Agent SDK** and compare what the SDK gives you.
- **FDE craft:** decide whether a customer's ask needs an agent at all or just a workflow, and defend the answer.

### Week 9 — Context engineering and memory
- **Concepts:** context as a finite budget; compaction and summarization; note-taking and scratchpads; just-in-time retrieval vs preloading; short- vs long-term memory; skills and instruction files; subagents to keep context clean.
- **Resources:**
  - Anthropic engineering, *Effective context engineering for AI agents*.
  - Anthropic engineering, *Effective harnesses for long-running agents*.
  - HumanLayer, *12-Factor Agents* (GitHub).
- **Build:** extend the agent to run a 1-hour task (e.g. reconcile 500 Acme invoices) without losing track, using compaction and a progress file.

### Week 10 — Semi-autonomous: humans in the loop
- **Concepts:** approval gates for side-effecting actions; interrupt and resume; durable state and checkpoints; permission tiers (read / draft / execute); escalation; audit logs; graceful failure.
- **Resources:**
  - LangGraph docs + LangChain Academy, *Introduction to LangGraph* (human-in-the-loop, persistence).
  - Claude Agent SDK docs: permissions, hooks.
  - OpenAI Agents SDK docs: guardrails, human-in-the-loop.
- **Build:** an Acme "collections agent" that triages overdue accounts, drafts outreach, **pauses for approval** before sending, and resumes after a restart.
- **🏁 Phase 3 gate:** a live demo where a reviewer tries to break it (bad inputs, prompt injection, killing the process mid-task).

---

## PHASE 4 — Multi-agent systems and enterprise readiness (Weeks 11–12)

### Week 11 — Multi-agent systems and handoffs
- **Concepts:** orchestrator-worker vs peer handoffs vs pipelines; what passes at a handoff (task, context, artifacts); shared state and blackboards; **A2A** (agent cards, task lifecycle) for agents talking across systems and vendors, with MCP for tools inside each agent; costs (multi-agent setups burn many times the tokens); when *not* to go multi-agent.
- **Resources:**
  - Anthropic engineering, *How we built our multi-agent research system*.
  - Cognition, *Don't Build Multi-Agents*. Read it as the counterargument; the debate is the lesson.
  - LangChain, *How and when to build multi-agent systems*.
  - OpenAI Agents SDK docs: handoffs.
  - A2A protocol spec (a2a-protocol.org, Linux Foundation).
- **Build:** an Acme "order-to-resolution" setup. An intake agent hands off to specialist agents (billing, logistics via the browser agent, CRM via MCP), which hand results back to a supervisor. Everything is traced end to end.

### Week 12 — Production, security, enterprise + capstone
- **Concepts:** observability (OpenTelemetry traces, Langfuse/LangSmith-style tooling); cost controls and rate limits; secrets and identity (agents acting on behalf of users); data residency and PII; OWASP Top 10 for LLM Applications; red-teaming; deploying to the customer's cloud (Bedrock / Vertex / Azure); change management and adoption.
- **Resources:**
  - OWASP, *Top 10 for LLM Applications*.
  - Simon Willison on prompt injection (again, now at system scale).
  - Chip Huyen, *AI Engineering*, the production and architecture chapters.
  - Palantir blog, *A Day in the Life of a Palantir Forward Deployed Software Engineer*, plus a16z / SVPG pieces on the FDE model.
- **Capstone (whole week):** a simulated engagement. An instructor plays a customer with a vague brief. Engineers run discovery → scoping doc → build on the 12-week Acme stack → evals → red-team report → live demo → handover doc.

---

## The FDE craft thread (30–60 min every week)
| Wk | Skill |
|---|---|
| 1–2 | Explaining LLM behavior to non-technical people |
| 3 | Getting access to customer data; messy-data triage |
| 4 | Turning "make it better" into measurable success criteria |
| 5–6 | Reading hostile docs; integration design docs |
| 7 | Security conversations with IT/InfoSec |
| 8 | "Do you even need an agent?" scoping |
| 9–10 | Demos that build trust; handling failure live |
| 11 | Architecture tradeoff memos |
| 12 | Discovery interviews, SOWs, handover, and driving adoption |

The web version, with links to each resource, is at [fde.namanpandey.me/curriculum](https://fde.namanpandey.me/curriculum).
