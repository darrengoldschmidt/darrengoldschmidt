# Hi, I'm Darren 👋

I'm an **Applied AI Engineer**. I design and ship production AI systems end-to-end — multi-agent pipelines, MCP servers, anti-hallucination eval loops — and the load-bearing infrastructure underneath them (Postgres + RLS, OAuth multi-tenancy, idempotent ETL, signed approval flows) so the AI part gets clean inputs and produces clean, auditable outputs.

## What I've shipped

**🗂️ [Planner Dashboard + MCP server](https://github.com/darrengoldschmidt/planner-dashboard)** — An AI-native task manager with a custom **MCP server exposing 53 tools**, so Claude Code, Cursor, and Claude Desktop can read and write tasks directly. Hand-rolled vanilla-TS frontend, Fastify + Supabase backend, local (SQLite/stdio) and cloud (Postgres/HTTP) parity from one codebase. Live: [planner-dashboard-one.vercel.app](https://planner-dashboard-one.vercel.app)

**🤖 [AI Marketing Agent Team](https://github.com/darrengoldschmidt/ai-marketing-agent-team)** — A **7-agent Meta-ads system** where every handoff is validated against a JSON Schema before the next agent runs. Single chokepoint for all side effects, two-step PAUSED-by-default approval, and HMAC-signed email approval links via Supabase edge functions. Includes a dependency-free, stdlib-only JSON Schema 2020-12 validator.

**🖥️ [Desktop Overlay (Tauri 2.0 + Rust)](https://github.com/darrengoldschmidt/desktop-overlay)** — A native Windows screen-censoring app that ships as a tiny ~5 MB signed binary, with global hotkeys, click-through mode, and persistent layouts.

**🌐 [Coaching Website](https://github.com/darrengoldschmidt/coaching-website)** — Production Next.js site with Stripe variable-amount checkout, **custom AI-traffic attribution in GA4** (detects ChatGPT/Perplexity/Gemini referrals), and AEO-first JSON-LD throughout. Live: [michoelgoldschmidt.com](https://michoelgoldschmidt.com)

**🎥 [Google Meet Focus Mode](https://github.com/darrengoldschmidt/google-meet-image-blocker)** — A Tampermonkey userscript that masks participant tiles while *guaranteeing* the shared screen stays visible — real-time DOM work in 700 lines of vanilla JS.

## How I work

I write tools *for* agents, not just code that calls them — custom MCP servers, JSON-schema-contracted multi-agent pipelines, validators with repair loops, persistent agent memory, and human-in-the-loop approval gates for anything that spends money or ships to production.

## Get in touch

📧 [darrengoldschmidt@gmail.com](mailto:darrengoldschmidt@gmail.com)
