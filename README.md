# seo-geo-audit

A Claude Code skill that audits a frontend codebase for both **classical SEO** (meta tags, semantic HTML, structured data, sitemaps) and **GEO** — Generative Engine Optimization, the things *language models* care about when they read your content. Outputs a markdown report card with severities, `file:line` citations, and concrete fixes.

The novel value is GEO. Classical SEO scanners have existed for years. But "is your site easy for a language model to extract, cite, and reason about?" is a question only Claude can really answer — because Claude is the consumer.

## What it produces

```markdown
# Audit report — example.dev

## Score

| Category | Grade | Score | Findings |
|---|---|---|---|
| SEO  | A   | 92/100 | 0 high · 2 medium · 4 low |
| GEO  | A-  | 88/100 | 0 high · 3 medium · 2 low |
| A11y | not audited | — | run /a11y-audit for accessibility scoring |

## Top fixes (highest leverage first)

### 1. GEO-008 — FAQ pages lack `FAQPage` schema  · *medium*
**Where:** `src/pages/faq.astro:1`
**What's wrong:** The FAQ page renders questions and answers as plain markdown headings...
**Fix:** [concrete code snippet]
...
```

See `examples/good-site-report.md` and `examples/bad-site-report.md` for full sample outputs.

## Quick install

```bash
git clone https://github.com/<you>/seo-geo-audit ~/.claude/skills/seo-geo-audit
```

Or:

```bash
cp -r seo-geo-audit ~/.claude/skills/seo-geo-audit
```

Then in any frontend repo:

```
/audit
```

…or say "audit this site for SEO" / "is this LLM-friendly".

## Invocation cheatsheet

| You say | What happens |
|---|---|
| `/audit` or `/seo-geo` | Standard audit: SEO + GEO |
| `/audit deep` | Walk all routes/pages |
| `/audit seo` | Classical SEO only |
| `/audit geo` | GEO only |
| `/audit fix` | Audit, then propose concrete file edits |

## What it audits

The skill auto-detects the framework from `package.json` and finds the right files:

- **Next.js** (App Router and Pages Router)
- **Astro**
- **Nuxt**
- **SvelteKit**
- **Remix**
- **Gatsby**
- **Vue (vanilla)**
- **Plain HTML**

Then it runs:

- **30 classical SEO checks** (titles, descriptions, canonicals, viewport, semantic landmarks, alt text, robots, sitemaps, OG/Twitter tags, anti-patterns)
- **37 GEO checks** (llms.txt, JSON-LD coverage, FAQ/HowTo/Article schema, content scannability, citation density, code-as-screenshots, server-side rendering, ...)

See `checks/seo.md` and `checks/geo.md` for the full lists.

## What's in the box

```
seo-geo-audit/
├── SKILL.md
├── checks/
│   ├── seo.md            ← classical SEO checklist
│   ├── geo.md            ← GEO checklist (the novel checks)
│   └── scoring.md        ← severity-to-points rubric
├── templates/
│   └── report-card.md    ← markdown report template
├── scripts/
│   ├── discover.sh       ← framework-aware file discovery
│   ├── extract-head.sh   ← pull <head> content
│   ├── find-jsonld.sh    ← extract JSON-LD blocks
│   └── check-llms-txt.sh ← cross-skill probe
└── examples/
    ├── good-site-report.md
    └── bad-site-report.md
```

## Safety

- **Read-only** by default. `fix` mode previews every edit and asks before applying.
- **Source repo only.** Doesn't fetch live sites — that's Lighthouse territory.
- **Never modifies** `robots.txt`, `noai` meta, or `llms.txt` without explicit user request.

## Part of the claude-skills family

One of several small, opinionated Claude Code skills:

- [claude-poetry-skill](../claude-poetry-skill) — poetic git commit messages
- [llms-txt](../llms-txt) — generate llms.txt index files
- [break-time](../break-time) — ambient break reminders via hooks
- [vibeasfunc](../vibeasfunc) — VBA → functional C# modernization
- [bpmnemonic](../bpmnemonic) — BPMN → specs.md / prd.md translation
