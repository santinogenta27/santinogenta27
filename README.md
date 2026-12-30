# Santino Genta

### Senior AI Engineer · Agentic systems, RAG and LLM evaluation

I design and ship AI agents that companies can trust with real actions: moving money, changing orders and talking to
customers. My focus is the engineering around the model, which is what decides whether an agent survives production.

**How I build**

- **The LLM proposes, code decides.** Permissions, limits and money live in deterministic code, never in the prompt.
- **Evals before opinions.** Changes are judged by a test set with thresholds and a CI gate, not by a good demo.
- **Grounded or silent.** Answers carry a source or come from a tool. Otherwise the agent hands off to a person.
- **Built to fail safely.** Human approval for risky actions, circuit breakers, fallbacks and a full audit trail.

📍 Buenos Aires, working remotely · **Open to Senior AI Engineer and LLM Engineer roles**<br>
💼 [LinkedIn](https://www.linkedin.com/in/santinogenta) · ✉️ [santinogenta2325@gmail.com](mailto:santinogenta2325@gmail.com) · 🌐 [enterprisedataai.com](https://www.enterprisedataai.com/)

---

## Selected work

### 🏢 Enterprise Data AI · Founder & AI Engineer
**AI sales and support agent for online stores, on WhatsApp and web chat.** Designed, built and deployed end to end.

- **Multi-tenant by design:** PostgreSQL Row-Level Security keeps each company's data isolated
- **Hybrid RAG** (full-text + vector search on pgvector) over catalogs, policies and documents
- **Policy layer in code:** every tool call is checked before it runs, and risky actions wait for a person
- **Tamper-evident audit log:** append-only and hash-chained · **2,000+ automated tests**
- **Connectors** for WooCommerce, Shopify and Tiendanube

`Python` `FastAPI` `PostgreSQL` `pgvector` `MCP` `Next.js` `TypeScript` `WhatsApp Cloud API`

🌐 [**Website & demo**](https://www.enterprisedataai.com/) · 🎥 [Video](https://www.enterprisedataai.com/#demo) · 🔒 Commercial product, private codebase. Walkthrough on request.

### 🏛️ SentinelOps · Autonomous payment dispute resolution
**An agent that resolves billing disputes without letting the LLM decide money.** The model reads the ticket. Payouts
come only from the verified ledger, and refunds over $200 or high-risk cases stop for human approval.

- LangGraph workflow with self-correction loops, prompt-injection defense and an LLM judge on every reply
- Circuit breaker with a deterministic fallback, so it keeps working when the model provider fails
- **494 automated tests** · **120-case evaluation suite** as a CI gate · `mypy --strict`

`Python` `LangGraph` `FastAPI` `Pydantic v2` `Stripe (test mode)` `Gemini` `Groq`

🌐 [**Live demo**](https://sentinelops-demo.onrender.com/) · 🎥 [Video](https://youtu.be/5cUCUeijuZU) · 💻 [Code](https://github.com/santinogenta27/sentinelops)

### ⚡ NexusAgent · Multi-agent deep research
**Competitive research where every claim is checked against its source.** Supervisor, retrieval, sandbox, synthesizer
and critic agents test hypotheses on a company's live pages. The critic rejects anything it can't match verbatim.

- Measured on a live case study: **~19 s** and **$0.0115** per report, **62/62 citations** verified verbatim
- SSRF-safe fetching, sandboxed calculations and a cost budget per run · **130-test suite**

`TypeScript` `Genkit` `Gemini` `Express` `React 19`

🌐 [**Live demo**](https://nexus-agent-rub3.onrender.com) · 🎥 [Video](https://youtu.be/h7WO4Wd5TJY) · 💻 [Code](https://github.com/santinogenta27/nexus-agent)

### 👻 GhostOperator · Autonomous web agent
**Give it a goal in plain language and it operates a real browser until the task is done.** It runs a perceive, reason,
act and validate loop, and streams every step live to a dashboard.

- Structured output in JSON and CSV, plus a video recording of every mission
- Multi-provider (Gemini and Claude) with retries and backoff

`Python` `FastAPI` `browser-use` `Playwright` `WebSockets` `React 19`

🎥 [Video](https://youtu.be/XUK7UIzj-vI) · 💻 [Code](https://github.com/santinogenta27/Autonomous-Web-Agent)

### 🏭 MCP Factory · Tool infrastructure for agents
**Describe the tools once and generate a typed MCP server.** A validated blueprint compiles into a server that runs
over stdio or HTTP, or as a Docker image.

- Strict input validation · retries, timing and token-aware cost tracking on every tool call

`Python` `MCP SDK` `Pydantic v2` `Jinja2` `FastAPI` `Docker`

💻 [Code](https://github.com/santinogenta27/mcp-factory)

### 📱 Visual Creator AI · Native iOS app for image and video generation
**A SwiftUI app that turns prompts into images and video,** with Midjourney-style variations, upscaling and blending.

- Integrates generation, translation and moderation APIs, with asynchronous job tracking
- In-app subscriptions (StoreKit), real-time sync (Firestore) and offline cache (Core Data)

`Swift` `SwiftUI` `Firebase` `StoreKit` `Core Data` `Core Image`

💻 [Code](https://github.com/santinogenta27/Midjourney-iOS-App)

---

## Toolbox

| | |
|---|---|
| **Agents & LLMs** | LangGraph · LangChain · Genkit · MCP · Claude · Gemini · OpenAI · Groq |
| **Retrieval** | Hybrid search · pgvector · ChromaDB · OCR pipelines |
| **Evaluation & reliability** | LLM-as-a-Judge · CI eval gates · pytest · mypy --strict · Playwright |
| **Backend** | Python · TypeScript · FastAPI · Express · PostgreSQL · Docker |
| **Frontend & mobile** | React 19 · Next.js · Tailwind · SwiftUI |
