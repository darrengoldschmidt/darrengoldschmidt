# Hi, I'm Darren 👋

I'm an **Applied AI Engineer**. I design and ship production AI systems end-to-end — multi-agent pipelines, MCP servers, anti-hallucination eval loops — and the load-bearing infrastructure underneath them (Postgres + RLS, OAuth multi-tenancy, idempotent ETL, signed approval flows) so the AI part gets clean inputs and produces clean, auditable outputs.

## Open-source projects

**🗂️ [Planner Dashboard + MCP server](https://github.com/darrengoldschmidt/planner-dashboard)** — An AI-native task manager with a custom **MCP server exposing 53 tools**, so Claude Code, Cursor, and Claude Desktop can read and write tasks directly. Hand-rolled vanilla-TS frontend, Fastify + Supabase backend, local (SQLite/stdio) and cloud (Postgres/HTTP) parity from one codebase. Live: [planner-dashboard-one.vercel.app](https://planner-dashboard-one.vercel.app)

**🤖 [AI Marketing Agent Team](https://github.com/darrengoldschmidt/ai-marketing-agent-team)** — A **10-agent Meta-ads system** where every handoff is validated against a JSON Schema before the next agent runs. Single chokepoint for all side effects, two-step PAUSED-by-default approval, and HMAC-signed email approval links via Supabase edge functions. Includes a dependency-free, stdlib-only JSON Schema 2020-12 validator.

**🖥️ [Desktop Overlay (Tauri 2.0 + Rust)](https://github.com/darrengoldschmidt/desktop-overlay)** — A native Windows screen-censoring app that ships as a tiny ~5 MB signed binary, with global hotkeys, click-through mode, and persistent layouts.

**🌐 [Coaching Website](https://github.com/darrengoldschmidt/coaching-website)** — Production Next.js site with Stripe variable-amount checkout, **custom AI-traffic attribution in GA4** (detects ChatGPT/Perplexity/Gemini referrals), and AEO-first JSON-LD throughout. Live: [michoelgoldschmidt.com](https://michoelgoldschmidt.com)

**🎥 [Google Meet Focus Mode](https://github.com/darrengoldschmidt/google-meet-image-blocker)** — A Tampermonkey userscript that masks participant tiles while *guaranteeing* the shared screen stays visible — real-time DOM work in 700 lines of vanilla JS.

## Selected production work (private codebases)

Systems I built and run in production for real businesses. The code is private (client / internal), but I'm glad to walk through the architecture.

- **A daily marketing-data pipeline unifying 8 platforms** (Google Apps Script) for a Shopify menswear brand — pulls ad spend and performance from **Meta, Google Ads, TikTok, Snapchat, and AppLovin**, affiliate cost from **Impact**, sessions from **GA4**, and orders/revenue from **Shopify**, into one operations dashboard refreshed every morning. Each source is a different integration pattern: REST with exponential-backoff retries, GraphQL pagination, and an async job-queue poller for Impact's reporting API. The Shopify integration alone reconciles orders, new-vs-returning customers, revenue, shipping, and same-day cancellations; the Meta extraction pulls creative-level detail across a wide, brittle field set. Idempotent de-duplication keeps re-runs clean. Replaced manual reporting and a paid agency function — on the order of **$72k/year saved**.

- **A multi-agent SEO/AEO system** — a "director + specialists" team wired through **MCP servers and a broad stack of search, commerce, and analytics APIs** (Shopify, Google Search Console, GA4, Google Business Profile, AI-citation tooling, and more), so the agents don't just advise — they *execute*: publish changes, pull analytics, run audits. Each specialist reads from a **curated, LLM-optimized knowledge vault** (indexed, source-receipted) so it starts grounded, then writes its learnings back — a **self-improvement loop that compounds the system's knowledge over time**. Every external change passes a human-approval gate.

- **An AI ad-analyst grounded in real data** — a Meta-ads data warehouse that ingests creative-level performance across a large, brittle field set, joins it into a single analysis table, and grounds a Gemini chat layer in that data — every claim is validated against the actual numbers before it answers, so it reports rather than hallucinates.

## How I work

I write tools *for* agents, not just code that calls them — custom MCP servers, JSON-schema-contracted multi-agent pipelines, validators with repair loops, persistent agent memory, and human-in-the-loop approval gates for anything that spends money or ships to production.

I also build the boring, load-bearing infrastructure underneath — Postgres + RLS, OAuth multi-tenancy, idempotent ETL, timezone-correct date math, signed auto-updaters — so the AI layer has clean inputs and clean, auditable outputs.

## Get in touch

📧 [darrengoldschmidt@gmail.com](mailto:darrengoldschmidt@gmail.com)
