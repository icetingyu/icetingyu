### Hi, I'm Simon 👋

Backend / systems engineer. I build production services where correctness and reliability actually matter.

#### 🚀 Currently shipping — [mergedocx](https://mergedocx.dev)

A production **DOCX merge API**: combine N Microsoft Word documents into one clean `.docx` that opens without repair dialogs in Word (Mac & Windows). Built for document automation — contracts, policy packets, reports — where the output must stay **editable**.

- **Go-native OOXML engine** (proprietary) — reconciles conflicting styles, preserves headers / footers / sections / page margins, de-dupes embedded media, and produces deterministic, corruption-free output
- **Full self-serve SaaS** — API-key auth, usage metering, hard-cap billing (Lemon Squeezy · Merchant of Record), usage dashboard
- **Clean architecture** — data-plane (Go engine) / control-plane (Next.js) split, one shared Postgres, single-writer-per-table ownership boundaries
- Prometheus metrics · structured logging · OpenAPI 3.1

**Stack:** `Go` · `Next.js / TypeScript` · `PostgreSQL` · `Railway` · `Vercel`

🔗 **[mergedocx.dev](https://mergedocx.dev)**

#### What I care about

Correctness under messy real-world input · clean service boundaries · shipping the unglamorous production pieces — observability, billing, auth — that make a side project real.
