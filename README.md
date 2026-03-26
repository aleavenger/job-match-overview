# Job Match — AI-Powered Job Hunting Automation

> Automated pipeline that scrapes job boards, uses AI to match jobs against your resume, generates tailored resumes per match, and notifies you via Telegram.

## What It Does

```
Schedule → Fetch Jobs → AI Match → Tailor Resume → Telegram Alert
```

1. **Fetches** jobs from Adzuna API (20+ countries), with scraper fallbacks for Google Jobs, Indeed, LinkedIn
2. **Matches** each job against your profile using AI — scores 0-100 with skill analysis
3. **Generates** a tailored resume per match, highlighting relevant experience
4. **Notifies** you via Telegram with job details, match score, and apply link
5. **Tracks** your applications through the full pipeline (notified → applied → interview → offer)

## Dashboard

Full React dashboard with 7 pages:

| Page | Description |
|---|---|
| **Dashboard** | Stats, high-score matches, pipeline trigger |
| **Jobs** | Browse fetched jobs with filters |
| **Matches** | AI-scored matches with skills breakdown |
| **Resumes** | Tailored resumes with preview & PDF export |
| **Applications** | Track status from notification to offer |
| **Profile** | Resume upload, skills, search queries, preferences |
| **Settings** | Providers, AI config, Telegram, schedule |

## Key Features

- **Pluggable providers** — Adzuna (free), JSearch ($25/mo), Google Jobs/Indeed/LinkedIn scrapers
- **Any AI backend** — OpenAI, Claude, Ollama, or any OpenAI-compatible endpoint via configurable `base_url`
- **Bilingual matching** — PT↔EN keyword mapping for cross-language job matching
- **Location-aware scoring** — different rules per work arrangement (remote anywhere, hybrid/onsite within X km)
- **Per-country search** — Adzuna endpoints for BR, US, UK, PT, DE, FR, and 15+ more
- **Resume PDF export** — AI-tailored markdown rendered to styled PDF via weasyprint
- **Deduplication** — SHA-256 fingerprint prevents duplicate jobs across providers
- **Budget control** — daily AI call limits, configurable concurrency
- **Telegram digest** — batches notifications when many matches found

## Architecture

```
┌──────────────────────────────────────────────┐
│              React Dashboard (:5173)          │
└──────────────────┬───────────────────────────┘
                   │ /api/v1/*
┌──────────────────▼───────────────────────────┐
│            FastAPI Backend (:8000)             │
│  Pipeline │ AI Client │ Telegram │ Scheduler   │
│  Adzuna API │ JSearch API (in-process)         │
└──────────────┬───────────────────────────────┘
               │
┌──────────────▼───────────────────────────────┐
│         Scraper Service (:8001)                │
│  Google Jobs │ Indeed │ LinkedIn (Playwright)   │
└──────────────────────────────────────────────┘
               │
     ┌─────────▼─────────┐
     │  PostgreSQL (:5432) │
     └───────────────────┘
```

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2.0, Alembic |
| Scraper | Playwright, BeautifulSoup (separate container) |
| Database | PostgreSQL 16 (8 tables) |
| AI | OpenAI-compatible API (configurable) |
| Frontend | React 19, TypeScript, Vite, TailwindCSS, React Query |
| Notifications | Telegram Bot API |
| Scheduler | APScheduler (configurable cron) |
| PDF Export | weasyprint |
| Infrastructure | Docker Compose (4 services) |

## How It Works

### Pipeline (runs on schedule or manual trigger)

```python
# 1. FETCH — Pull jobs from all enabled providers
for query in active_search_queries:
    jobs = await adzuna.search(query)  # Per-country endpoints (BR, US, UK, ...)
    await ingest(db, jobs)             # Fingerprint dedup

# 2. MATCH — AI scores each new job
for job in unmatched_jobs:
    if bilingual_keyword_overlap(job, profile.skills):  # PT↔EN pre-filter
        score = await ai.match(job, profile, preferences)  # Location-aware
        if score >= threshold:
            save_match(job, score)

# 3. ADAPT — Generate tailored resume
for match in high_score_matches:
    resume = await ai.tailor(base_resume, job, matched_skills)
    save_resume(match, resume)  # Markdown + PDF export

# 4. NOTIFY — Telegram alert
for match in new_matches:
    await telegram.send(job_title, score, apply_link)
```

### AI Matching Prompt

The AI receives:
- Job description + requirements + location + type
- Candidate profile (skills, experience, summary)
- **Location preferences** (remote scope, hybrid/onsite distance from city)

And returns:
```json
{
  "match_score": 85,
  "matched_skills": ["Python", "SQL", "Financial Reporting"],
  "missing_skills": ["Kubernetes"],
  "match_reason": "Strong alignment with financial automation needs..."
}
```

On-site jobs far from your city automatically score 0-20 regardless of skill match.

## Quick Start

```bash
cp .env.example .env  # Add API keys
docker compose up -d  # Start all 4 services
# Open http://localhost:5173
```

## Status

**Active** — Running in production, finding real job matches daily.

## Author

Built by [Alexandre P. Santos](https://resume.theinfopower.dev) — Solution Automation Engineer.

---

> *This is a public overview of a private project. Source code is in a private repository.*
