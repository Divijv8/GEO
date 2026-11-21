# Local GEO Tracker (working name)

**AI visibility for local businesses.** More customers now ask ChatGPT, Gemini or Perplexity *"best biryani near Sector 18"* or *"laptop repair shop open on Sunday in Lajpat Nagar"*. This tool shows a local merchant (a restaurant, hotel, PG, computer or mobile repair shop, any shop) whether AI answers mention them, which nearby competitors get recommended instead, which sources the AI trusts, and what to do to get recommended.

> Status: **planning complete, build not started** (as of 2026-11-21).
> Budget: **₹0** (₹500 max, emergencies only). Free tiers only, no paid API keys.
> Pick a final name and visual identity of our own. Don't reuse "GEO Radar" or SquadStack branding: that screenshot was only inspiration.

---

## Table of contents

1. [Core principles](#1-core-principles)
2. [Who it's for and what they get](#2-who-its-for-and-what-they-get)
3. [Engines: how we get AI answers for free](#3-engines-how-we-get-ai-answers-for-free)
4. [Free-tier quota math](#4-free-tier-quota-math)
5. [Tech stack](#5-tech-stack)
6. [Architecture](#6-architecture)
7. [Data model](#7-data-model)
8. [The pipeline](#8-the-pipeline)
9. [Metrics: precise definitions](#9-metrics-precise-definitions)
10. [Local presence audit](#10-local-presence-audit)
11. [Dashboard pages](#11-dashboard-pages)
12. [Accuracy evaluation](#12-accuracy-evaluation)
13. [Engineering standards](#13-engineering-standards)
14. [Roadmap (8 weeks)](#14-roadmap-8-weeks)
15. [Pilot plan with real shops](#15-pilot-plan-with-real-shops)
16. [Budget policy (₹500)](#16-budget-policy-500)
17. [Risks and pitfalls](#17-risks-and-pitfalls)
18. [Setup status and accounts](#18-setup-status-and-accounts)
19. [Next session: start here](#19-next-session-start-here)

---

## 1. Core principles

- **Don't scrape ChatGPT, Perplexity or Gemini consumer apps.** It breaks their terms of service and gets accounts banned. We build our own **answer engines** from free LLM APIs and free web search instead, and we document that method openly. Being honest about the method is what makes the tool credible.
- **Never depend on one free provider.** Free tiers change without notice. Groq shut down its web-search "Compound" models in Sept 2026, and Gemini's Google Search grounding isn't available on the free tier. Every provider sits behind one adapter interface with a **fallback chain**.
- **Store everything raw.** Every AI answer is saved verbatim with the exact model version. When extraction improves, we re-process old answers without spending quota.
- **Statistical honesty.** LLM answers vary from run to run. We sample more than once, show confidence intervals, and don't claim a change that isn't significant.

## 2. Who it's for and what they get

**Users:** local merchants such as restaurants, cafés, hotels, PGs, computer and mobile repair shops, salons and clinics. Later: agencies or freelancers who manage many shops.

**Onboarding (about 30 seconds):** business name, category, area and city, plus an optional website or Justdial/Zomato link. The tool then:

1. generates local customer questions automatically,
2. discovers nearby competitors automatically,
3. runs the first check on its own.

**Output an owner actually uses:**

- A simple score: *"AI visibility: 2 of 10 local questions mention you."*
- The **top 3 actions** in plain language, for example *"AI answers in your area cite Justdial 60% of the time. You aren't listed there."*
- A report link they can share on WhatsApp.
- English first, Hindi labels later.

## 3. Engines: how we get AI answers for free

| Engine | How it's built | Cost | Represents |
|---|---|---|---|
| **Search-grounded (primary)** | Tavily search → fetch top listing pages → free LLM answers with numbered citations `[1][2]` | Free (Tavily: 1,000 credits/month, pay-as-you-go **OFF**) | How ChatGPT Search, Perplexity and Gemini actually answer local questions. **Source of all citation data.** |
| **GPT (memory only)** | GitHub Models (OpenAI models), no search | Free (about 50–150 requests/day per model) | Baseline: does the AI know you exist at all? |
| **Gemini (memory only)** | Google AI Studio free tier, Flash models | Free | Google model knowledge baseline |
| **Open models** | Groq / OpenRouter free models (Llama, Qwen, GPT-OSS) | Free | Answering LLM for the search-grounded engine, and a fallback |
| **Local** | Ollama `qwen2.5:7b` on the laptop (16 GB RAM) | Free, unlimited | Extraction step and last-resort fallback |

**Why search-grounded is primary:** AI models know almost nothing about small local shops from memory, so memory-only answers show close to 0% visibility for nearly everyone. Real assistants answer local queries by searching, so the search-grounded engine is the realistic one. Memory-only engines are a cheap secondary signal.

All the cloud providers expose **OpenAI-compatible** endpoints, so we need one adapter, a per-provider rate limiter (token bucket) and an ordered fallback list.

## 4. Free-tier quota math

**Per business, per run:**

- 25 prompts × 2 engines × 2 samples = **100 answers**
- Extraction runs on local Ollama, so it costs ₹0 and uses no cloud quota.

**Search:**

- **Search results are cached per (category + locality).** Ten restaurants in the same area share one set of searches.
- With 1,000 Tavily credits a month, we can serve **about 20–40 businesses**, each refreshed every 2 weeks. That's enough for a real pilot.

**Pacing:**

- A run is spread over a **run window** of 1–3 days, and the scheduler respects each provider's daily quota.
- On a 429 (rate limit), the job moves to the next provider or waits for the quota to reset.

**Costs page:** shows the actual ₹0.00 alongside *"what this run would cost on paid APIs"*.

## 5. Tech stack

| Layer | Choice | Cost |
|---|---|---|
| Monorepo | pnpm workspaces + Turborepo, strict TypeScript | Free |
| Web app | Next.js (App Router), Tailwind, shadcn/ui, Recharts, Leaflet + OpenStreetMap tiles for maps | Free |
| Hosting | Vercel Hobby | Free |
| Worker | Node + TypeScript CLI that runs on **GitHub Actions cron** (free scheduler and compute) and also runs locally | Free |
| Database + auth | Supabase (Postgres, Auth, row-level security) | Free; the cron keeps the project from pausing |
| ORM | Drizzle | Free |
| LLM layer | Vercel AI SDK; `generateObject` + zod for structured output | Free |
| Search | Tavily (primary); Exa or SearXNG later as fallbacks | Free |
| Competitor discovery | OpenStreetMap **Overpass API** + Nominatim geocoding, no key needed | Free |
| Crawler | undici + cheerio; Playwright for checking pages that need JavaScript | Free |
| Errors and monitoring | Sentry (account created, not wired yet) | Free |
| Tests and CI | Vitest, Playwright end-to-end tests, ESLint + Prettier, GitHub Actions | Free |
| Domain | Free `.me` / `.tech` through the GitHub Student Pack | Free |

**Planned repo layout:**

```
/
├─ apps/
│  ├─ web/            # Next.js dashboard
│  └─ worker/         # collector, extractor, scorer, auditor CLI
├─ packages/
│  ├─ db/             # Drizzle schema, migrations, seed
│  ├─ engines/        # provider adapters, rate limiter, fallback chain
│  ├─ extract/        # mention / position / citation extraction
│  ├─ metrics/        # scoring + statistics
│  ├─ prompts/        # prompt template library per vertical
│  └─ config/         # shared tsconfig, eslint, zod env schema
├─ eval/              # hand-labelled gold set + extractor eval
├─ docs/              # methodology, architecture, decision records (ADRs)
└─ .github/workflows/ # ci.yml, scheduled-run.yml
```

## 6. Architecture

```
            ┌────────── GitHub Actions cron (every 2 weeks) / "Run now" ──────────┐
            │ worker:                                                              │
            │  1. prompts (templates × locality × intent)                          │
            │  2. engines ── search-grounded: Tavily → fetch pages → LLM + cites   │
            │             └─ memory-only: GitHub Models / Gemini / Groq / OpenRouter│
            │  3. extract (regex aliases + Ollama structured extraction)           │
            │  4. score (metrics + confidence intervals)                           │
            │  5. discover competitors (OSM Overpass + names found in answers)     │
            │  6. presence audit (listings, NAP, reviews, website checks)          │
            │  7. insights (LLM writes actions grounded in the data)               │
            └───────────────────────────────┬──────────────────────────────────────┘
                                            ▼
                           Supabase Postgres (raw answers + derived tables)
                                            ▲
                   Next.js dashboard on Vercel (read data, trigger "Run now")
```

## 7. Data model

| Table | Holds |
|---|---|
| `workspaces`, `members` | Multi-tenant: an owner or an agency, with roles |
| `businesses` | Name, category, address, lat/lng, locality, city, website, phone, listing URLs, name aliases |
| `localities` | Area, city, lat/lng. Used to share the search cache between businesses |
| `competitors` | Nearby businesses from OSM or from answers; linked to a business; source + distance |
| `prompt_templates` | Per vertical, e.g. `best {category} near {landmark}`; intent and language (en / hinglish) |
| `prompts` | Generated text, linked to a business; intent tag; active flag |
| `runs` | Type (answers / audit), status, window start and end, totals, cost |
| `responses` | **Raw answer**, engine, exact model ID, sample number, latency, tokens, cache key |
| `search_results` | Cached Tavily results per (query, locality, date) |
| `mentions` | Response, business or competitor, position, top-pick flag, sentiment, snippet |
| `citations` | Response, URL, domain, source type (listing / review / community / own site / media / other) |
| `listings` | Business × platform (Justdial, Zomato, Swiggy, TripAdvisor, MakeMyTrip, Sulekha, Google Maps…): found or not, URL, rating, review count, name/address/phone as listed |
| `audits`, `audit_issues` | Presence audit results with severity and the fix |
| `insights` | Prioritised actions with supporting evidence |
| `cost_ledger` | Per-call provider, tokens and ₹ cost (₹0 actual + paid-equivalent) |

## 8. The pipeline

1. **Prompt generation.**
   - Templates for each vertical × locality × intent: best, cheap, open now, near a landmark, a specific service such as *"laptop screen replacement"* or *"veg thali"*, plus Hinglish versions.
   - Each business gets about 25 prompts. The owner can edit them.

2. **Collect.**
   - Each prompt × engine × sample becomes one **idempotent job**.
   - Retries use exponential backoff with jitter.
   - On a 429, the job falls back to the next provider.
   - The cache key is `hash(prompt + engine + model + date)`.

3. **Extract.** Two layers, cross-checked:
   - **(a) Deterministic.** Unicode normalisation, then a dictionary of name variants per business (e.g. "Sharma Computers", "Sharma Computer Repair"), word-boundary regex and fuzzy matching. Decides whether a business is mentioned and where.
   - **(b) LLM extraction on local Ollama, with a zod schema.** Returns the ordered list of businesses recommended, the top pick and sentiment for each.
   - When (a) and (b) disagree, the answer is flagged for review.

4. **Citations.**
   - Remove tracking parameters from URLs and reduce them to the registrable domain with `tldts`.
   - Classify each source type.
   - Map listing URLs to businesses where possible.

5. **Competitor discovery.**
   - OSM Overpass finds businesses of the same type within X km.
   - Any business named in an answer is added as well.
   - The two lists are de-duplicated with fuzzy name matching plus distance.

6. **Score.** Compute the metrics in section 9.

7. **Insights.** For each gap, the LLM receives the evidence (competitors named, sources cited, missing listings) and writes concrete actions. It doesn't invent anything: every action links to its evidence.

## 9. Metrics: precise definitions

| Metric | Definition |
|---|---|
| **Visibility** | answers that mention the business ÷ all answers |
| **Share of voice** | mentions of the business ÷ mentions of all tracked local businesses |
| **Local rank** | the business's place among nearby competitors, sorted by visibility |
| **Top-pick rate** | answers where the business is recommended first ÷ all answers |
| **Avg position** | average position in the recommendation list, counting only answers that mention the business |
| **Citation share** | citations pointing to the business's own pages or listings ÷ all citations |
| **Listing coverage** | important platforms the business is listed on ÷ platforms the AI cites for its category and area |

**Rigor:**

- Every prompt is sampled at least 2× per engine.
- Rates show **95% Wilson confidence intervals**.
- Period-over-period changes are flagged as *not significant* when a two-proportion test says so.
- With no previous run, the UI says *"changes appear after the next run"*.

## 10. Local presence audit

Replaces the "technical audit" from SaaS GEO tools, because many local shops have no website.

**Listings and reputation**

- Is the business on the platforms the AI cites for its category and area? Checked with Tavily site-restricted searches. Platforms include Justdial, Zomato, Swiggy, TripAdvisor, MakeMyTrip, Sulekha and Google Maps.
- **Consistent name, address and phone (NAP)** across listings. Mismatches confuse AI.
- Rating and review count compared with nearby competitors.
- Opening hours, photos and services or menu present on each listing.

**Website (if any)**

- Structured data (JSON-LD): `LocalBusiness`, `Restaurant`, `Hotel`, `Store` and similar, with address, geo, opening hours and price range
- A phone link that's clickable on mobile, the address on the page, an embedded map
- A menu or services page, FAQ, prices
- Content readable **without JavaScript** (AI crawlers mostly don't run JS)
- robots.txt rules for GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended and CCBot; `llms.txt`; sitemap
- Title, meta and H1, canonical URL, broken links

Crawling is polite: it respects robots.txt, makes about 1 request per second, and is capped at about 100 pages for a small-business site.

## 11. Dashboard pages

| Page | Contents |
|---|---|
| **Overview** | Score, KPI tiles, trend, *"X of 25 local questions never mention you"*, filters (engine, intent, period vs previous period) |
| **Questions** | Each local question, who the AI recommended on each engine, raw answers |
| **Gaps** | Questions where nearby competitors appear and the business doesn't |
| **Competitors** | Leaflet/OSM map + table of each competitor's AI visibility |
| **Sources** | Which listing sites and pages the AI cites, and whether the business is on them |
| **Presence audit** | Listings, NAP, reviews, website checks, with severity and fixes |
| **Actions** | Prioritised to-dos with evidence |
| **Runs** | History, status, logs, "Run now" |
| **Costs** | ₹0 actual vs paid-equivalent, quota used per provider |
| **Settings** | Business details, aliases, prompts, engines, schedule |
| **Team** | Supabase auth, roles (owner / agency / viewer) |
| **Public report** | Read-only link to share on WhatsApp |

## 12. Accuracy evaluation

- Hand-label about **100 answers**: businesses mentioned, their order, the top pick. Store them in `eval/gold.jsonl`.
- Run the extractor against them **in CI**, reporting precision, recall and F1.
- **Target:** mention F1 ≥ 0.97.
- Publish the numbers in this README. Measured accuracy is what separates this from a toy project.

## 13. Engineering standards

- Strict TypeScript; every env var validated with zod at startup.
- **No secrets in git.** Use `.env` locally (`.env.example` is committed) and GitHub Actions secrets in CI.
- Supabase row-level security on every tenant table.
- Every LLM call logged with provider, exact model ID, tokens, latency and cost.
- Unit tests (Vitest) for extraction, metrics and URL normalisation; end-to-end tests (Playwright) for the main dashboard flows.
- CI runs lint, typecheck, tests and the extractor eval on every push.
- Docs: `docs/methodology.md` (how engines and metrics work, plus limitations), `docs/architecture.md`, `docs/adr/` (decision records).
- Demo mode with seeded data, so anyone can explore without running anything.

## 14. Roadmap (8 weeks)

| Week | Deliverable |
|---|---|
| 1 | Monorepo, env schema, DB schema + migrations, seed data, prompt template library for the first 2–3 verticals |
| 2 | Provider adapters, rate limiter, fallback chain; Tavily search + cache; collector CLI writes raw answers for one real shop |
| 3 | Extractor (regex + Ollama); citation normalisation; gold set + eval in CI |
| 4 | Metrics engine; Next.js app with Overview + Questions pages; wire up Sentry |
| 5 | OSM competitor discovery; Competitors (map), Gaps and Sources pages |
| 6 | Presence audit (listings, NAP, reviews, website checks) + audit page |
| 7 | GitHub Actions scheduled runs, "Run now", Runs, Costs, Actions/insights, auth + Team, public report link |
| 8 | Tests, demo mode, docs, deploy, a 2-minute demo video, pilot results write-up |

## 15. Pilot plan with real shops

- Onboard **3–5 real nearby businesses**, for example a computer repair shop, a restaurant and a hotel or PG.
- Run the tool and give each owner their report and top 3 actions.
- Record what they change: new listings, reviews, website fixes.
- Next run, show a **before → after** comparison.

Real users with measured results matter more than any feature.

## 16. Budget policy (₹500)

- Default spend is **₹0**.
- Tavily pay-as-you-go stays **OFF**, so going over 1,000 credits fails instead of billing.
- The domain is free through the GitHub Student Pack.
- Spend only if a demo really needs a real paid engine for a one-off comparison run. Check minimum top-ups first.

## 17. Risks and pitfalls

| Risk | Mitigation |
|---|---|
| A free tier is removed or reduced | Adapter interface + fallback chain; local Ollama as last resort |
| Our engines differ from the real consumer apps | Document the method in `docs/methodology.md`; call results "AI visibility estimates" |
| LLM answers vary between calls | Multiple samples, confidence intervals, significance flags |
| Model updates shift metrics | Exact model ID stored on every response; shown in Runs |
| Mismatched names across sources | Name variants + fuzzy matching + distance; disagreements flagged for review |
| Supabase free project pauses | Scheduled cron activity keeps it alive |
| Leaked keys | `.env` git-ignored, secret scanning on, keys rotated if exposed |
| Too much load on OSM / sites | Cache Overpass results; polite crawling; respect robots.txt |

## 18. Setup status and accounts

| Item | Status |
|---|---|
| GitHub Student Developer Pack | ✅ |
| Google AI Studio (Gemini key) | ✅ |
| Groq | ✅ |
| OpenRouter | ✅ |
| Tavily (Researcher plan, 1,000 credits/month, pay-as-you-go OFF) | ✅ |
| Supabase | ✅ |
| Vercel | ✅ |
| Sentry | ✅ account only; wire into Next.js in week 4 |
| GitHub Models token (fine-grained PAT, `models: read`) | ⬜ to do |
| Node 22, git | ✅ installed |
| Ollama | ✅ installed; run `ollama pull qwen2.5:7b` (about 4.7 GB) |
| pnpm | ⬜ run `corepack enable` then `corepack prepare pnpm@latest --activate` |
| Docker, gh CLI | Optional, not needed for now |

Laptop: 16 GB RAM, which is enough for a 7–8B model in Ollama.

## 19. Next session: start here

**Decisions still open:**

1. **Demo city + area.** Your own locality is best, because you can check the answers yourself.
2. **First 2–3 business types.** Suggested: restaurants, computer/mobile repair shops, hotels/PGs.
3. **Final product name.**

**Small tasks before the session:**

- Create the GitHub Models token.
- Install pnpm.
- Pull the Ollama model.

**First build steps (weeks 1–2):**

1. Scaffold the monorepo (pnpm + Turborepo, shared config, zod env schema, `.env.example`, `.gitignore`), then `git init`.
2. Drizzle schema + first migration on Supabase.
3. Prompt template library for the chosen verticals.
4. Engine adapters (GitHub Models, Gemini, Groq, OpenRouter, Ollama) with rate limiter + fallback.
5. Tavily search-grounded engine with a cache per locality.
6. Collector CLI: `pnpm worker collect --business <id>` produces raw answers for one real shop.
