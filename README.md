# Job Outreach Assistant

A personal tool for applying to tech companies (built for Ankara): it finds companies and postings, researches each one, writes a tailored letter and a one-page CV that cite their sources, sends only what you approve, and tracks every application.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jinja](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Gmail API](https://img.shields.io/badge/Gmail_API-EA4335?logo=gmail&logoColor=white)
![Typst](https://img.shields.io/badge/Typst-239DAD?logo=typst&logoColor=white)
![Tests](https://img.shields.io/badge/tests-390_passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

**The problem:** cold applications to dozens of small tech companies are either generic, and get ignored, or take an evening each to research and write.
**The approach:** the app reads your background once, and each company's site and posting per application, then drafts a letter and a CV grounded in both. Code does everything that doesn't need language understanding (detection, filtering, checking); the LLM does the rest, and code checks its work. Nothing is sent without your approval.

## The app, page by page

*Screenshots use fictional data, regenerated with `python scripts/screenshots.py` against a throwaway database.*

### Today

![Today](docs/screenshots/today.png)

One list of what needs you, most urgent first: drafts to review, applications with no reply, postings to approve, companies ready for a letter or needing a decision. Each row has one button; the bar above shows counts and this month's LLM cost.

### Job postings

![Job postings](docs/screenshots/postings.png)

Postings come from public ATS boards (Greenhouse, Lever, Ashby, SmartRecruiters), your companies' careers pages (re-read only when their text changed), or a link or text you paste. They wait under **New** until you keep or dismiss them; fit evaluation quotes the posting.

![Posting filter](docs/screenshots/posting-filter.png)

The filter is applied by code and saved as you type: roles with aliases ("ml" matches "machine learning", Turkish titles too), excluded words and levels, and location rules per place (Ankara: any; Istanbul: hybrid or remote). Abroad counts only when the posting is open to Turkey, so "Remote - Canada" is out. Boards report what they skipped and why ("48 read, 3 new, 30 other roles, 7 wrong level").

### Reviewing an application

![Application review](docs/screenshots/application.png)

The letter is shown as the company will see it. "Check before sending" highlights every sentence code could not verify (here, "I led a team of three" has no record behind it). Edit in place, pick the attachment, then **Approve & send** or **Rewrite with feedback**. Reasoning, alternative angles, evidence and sources sit in tabs below.

### Companies and discovery

![Companies](docs/screenshots/companies.png)

Companies are added by hand, in bulk or from directories. Research runs right away: code finds emails, forms and ATS boards; the LLM writes a short summary, each sentence backed by a quote from the site.

![Discovery](docs/screenshots/discovery.png)

Five Ankara technoparks are built in (about 1,500 companies), plus any directory page, JSON endpoint, CSV/XLSX or GitHub organizations by location. Free checks run first (is the site alive, is it your sector), then an AI read only for those that passed. Approved companies join your list; rejected ones are never suggested again.

### Profile and CV builder

![Profile](docs/screenshots/profile.png)

CVs, GitHub repos, a LinkedIn export and your portfolio are read one item at a time and synthesized into one editable "about me". Since repos rarely say your role, team size or real result, the app asks **questions only you can answer**; the answers become facts letters may claim. Unchanged repos are never re-read.

![CV builder](docs/screenshots/cv-builder.png)

Each project gets 1–3 bullets, approvable only once code passes them (ATS rules, and every number and technology found in the record). For every draft, code assembles a tailored CV in your current layout (Typst) and checks its PDF text layer the way an ATS reads it.

### Settings and outcomes

![Settings](docs/screenshots/settings.png)

Letter language, your details (read from your CV), hard and soft preferences, an optional cover-letter template, and writing-style rules. Outcomes (`/funnel`) shows reply and interview rates by source, channel, CV and angle, plus every LLM call with its cost.

## Getting started

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set LLM_PROVIDER (gemini | claude) and that provider's key
uvicorn app.main:app --reload --port 8000
```

Open http://127.0.0.1:8000 (localhost only, no login). Tables are created on first start in `data/app.db`; later schema changes are additive migrations.

| Feature | Needs |
|---|---|
| Anything that calls the LLM | `LLM_PROVIDER` + `ANTHROPIC_API_KEY` or `GEMINI_API_KEY` |
| Sending and reply checks | Gmail OAuth `credentials.json` + `GMAIL_SENDER_ADDRESS`. Publish the OAuth app ("In production"), or the token expires after 7 days. |
| ATS board search | `SEARCH_API_ENABLED=true` + a Tavily `SEARCH_API_KEY` |
| LinkedIn research (optional) | `LINKEDIN_RESEARCH_ENABLED=true` + a throwaway account, see [below](#linkedin-research-optional) |
| CV rendering | nothing extra: Typst ships in its wheel and Lato is bundled |

**A first run:** upload your CV → build the profile and answer its questions → set dealbreakers and letter language → approve CV bullets → add companies or postings → review and send from **Today**.

## How it works

```mermaid
flowchart LR
    subgraph Profile["Profile (once, refreshed on change)"]
        S[CVs, GitHub repos,<br/>LinkedIn export, sites] -->|facts by code,<br/>one record per item| I[Profile records]
        I -->|synthesis| P[About me]
        I -->|bullets you approve| B[Bullet bank +<br/>skills]
    end
    subgraph Targets["Companies and postings"]
        X[Directories, CSV,<br/>GitHub orgs] -->|liveness + sector by code,<br/>AI reading, you approve| W[Company]
        J[ATS boards, careers pages,<br/>pasted postings] -->|filter by code,<br/>fit evaluation| Q[Posting]
        W -->|fetch + sanitize;<br/>emails, forms, ATS by code| R[Research pages]
    end
    I -->|pre-rank by code,<br/>LLM picks ~8| E[Evidence]
    R --> A[Angle: quoted hook +<br/>your record]
    Q --> A
    E --> A
    A --> L[Letter, plain text]
    L -->|every sentence checked<br/>against its source| V[Review]
    B -->|assembled by code,<br/>Typst, ATS check| C[Tailored CV]
    C --> V
    V -->|feedback| L
    V -->|approve, sent once| G[Gmail + CV]
    G --> T[Tracking: bounces, replies,<br/>follow-ups, outcomes]
```

### Design decisions

- **One backend, no background jobs.** FastAPI + Jinja2 on SQLite; the backend makes every LLM call, fetch, render and send. Every action is a click. The UI is plain HTML forms with a little JS, and works without it.
- **Deterministic first; the LLM is the last and smallest step.** Discovery dedups, checks liveness and sector words before any AI read. Postings are deduped by URL and content hash and filtered before fit. An unchanged repo (same `pushed_at` and HEAD SHA) is never sent again. Cheaper, predictable, and easier to trust.
- **The LLM sits behind one interface** (`LLMProvider.generate`), implemented for Claude and Gemini, with a cheap reading model for research and checks and a stronger draft model for anything a company reads. Every call is logged with tokens and cost.
- **Prose and metadata are separate calls.** The letter is plain text; a second, structured call maps each sentence to its source, and that is what code checks.
- **Typst for CVs:** a real text-layer PDF from a template, with no LaTeX install.
- **Human approval is a hard rule, not a setting.** No auto-send, no auto-submit; forms are detected, never filled.

### Company research

1. **Fetch** home, careers, about, contact and up to three job pages, only from the URL you gave or the directory listed. No guessing websites, no model web search.
2. **Sanitize:** hidden elements, invisible characters and instruction-shaped lines ("ignore previous instructions") are removed or flagged, with a warning on the page.
3. **Detect by code** from raw HTML: emails (including footer and Cloudflare-obfuscated ones, HR first), application forms, ATS boards, the LinkedIn link.
4. **Budget the context** by priority (job pages, careers, about, home, contact), so a long homepage can't crowd out a posting.
5. **One reading-model call** for the summary, positions and preference check. Code keeps a sentence only if its quote is on a page, and points each flag at the page its snippet is on.
6. **Cache:** unchanged site text reuses the previous summary.

### How hallucination is kept out

Enforced by code, not by asking the model nicely:

- **The app owns retrieval.** The model never browses, and fetched text is fenced as untrusted in every prompt.
- **Ids, URLs and quotes are checked.** Anything the model cites that wasn't fetched or offered is dropped and shown to you.
- **Every letter sentence is checked** (`app/applications/claims.py`): company claims need a page quote, claims about you need a record quote. Factual-looking sentences are checked even when the model says there's nothing to verify.
- **Model output is never reused as fact.** Model-written angles are labelled "model framing" and never citable; only verified quotes, code-computed facts (stack from manifests, maturity from the file tree, commit share from git), your own words and verbatim CV text count.
- **It is measured.** `scripts/hallucination_eval.py` runs the real pipeline on six trap cases (a technology you don't have, an invented "500 users", inflated experience…) and scores each letter by code. While building it, scripted fake-model cases exposed two paths where an unverified claim could pass the checker; both were fixed. On a real run (Claude Sonnet, 6 cases × 3 runs = 18 letters), no letter fell for a trap. The check is conservative: about 19% of sentences were flagged, all true but not quoted from a record (e.g. "I am a computer engineering graduate"), so flags are for you to review.
- **Not covered:** a sentence can be backed by a quote and still overstate it. That is why you stay the reviewer.

### Problems worth knowing about

| Problem | What was done |
|---|---|
| A double-click or Gmail timeout could send twice | The send claims the application with a conditional update first; a timeout is reconciled against the Sent folder, not retried. |
| Contact emails sit in footers or are obfuscated | Found in raw HTML by code, not by the LLM. |
| JavaScript-only directories | Read through the JSON endpoint they call. |
| Remote postings bound to another country | Location rules per place; abroad only when open to Turkey. |
| The PDF text layer split words ("Py thon") | Typst kerning off, hyphenated words boxed, every CV checked with `pypdf`. |
| Re-reading 40 repos for one change | Change detection by `pushed_at` + HEAD SHA; changes shown as a diff, your edits survive. |

### Security boundaries

- **Localhost only, no auth.** Don't expose the port. Cross-site POSTs are refused (`Sec-Fetch-Site`, then `Origin`/`Referer`), and so are other hosts (DNS rebinding).
- **Each send is approved, exactly once.** A sent application can't be edited or regenerated.
- **External providers are opt-in.** LinkedIn research and Tavily search are off until enabled; search only finds ATS board slugs.
- **Secrets stay local** (`.env`, `credentials.json`, `token.json` are git-ignored). There is no SSRF filter, since only the owner enters URLs; add one before exposing this to anyone else.

### LinkedIn research (optional)

Off by default. When enabled, a company page gets a card with headcount, recent activity, openings and people worth contacting, via [stickerdaniel/linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server) (`uvx mcp-server-linkedin@latest --login` once). It runs one company per click, reads company pages only, and never messages anyone.

## Tests

```bash
python -m pytest tests/                           # 390 tests, no API key needed
python scripts/hallucination_eval.py --runs 3     # real-model eval (costs money)
```

The suite runs on a throwaway SQLite file, fakes the LLM (`tests/fakes.py`), Gmail, HTTP, ATS boards, LinkedIn and search, and refuses any real Gmail or LLM call. CV rendering uses the real Typst compiler.

## Layout

```
app/
  llm/              provider interface, Claude + Gemini, call log + costs
  profile_builder/  CV / LinkedIn / GitHub / site ingestion, repo facts, synthesis
  companies/        fetch, sanitizer, emails, budgeted context, research
  channels/         form / ATS / portal detection
  discovery/        directory readers, liveness, sector filter, AI reading
  postings/         intake, filter + location rules, fit, ATS boards, careers watch
  applications/     evidence, angles, letter + sentence checks, send, replies, follow-ups
  cv_builder/       bullet bank, skills, assembly, Typst template, ATS check
  preferences/      hard/soft checker, keyword pre-screen
  email_send/       Gmail OAuth2
  web/              routes, templates, i18n (EN/TR)
scripts/            screenshots, hallucination eval, Gmail smoke tests
tests/              pytest suite
```

MIT licensed.
