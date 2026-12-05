# Search Queries for Job Scraper

Configured by `/setup` on 2026-10-18 for Ali Shafique: Milton, ON (GTA), Canada. English only.

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Enabled for this market: `linkedin-search` and `freehire-search` (country-agnostic). The four Danish demo portals (`jobindex`, `jobbank`, `jobdanmark`, `jobnet`) stay **disabled**. They are Danish boards, not Canada's Job Bank. To add Indeed Canada, Canada Job Bank (jobbank.gc.ca), or Workopolis as a CLI, run `/add-portal`.

The `site:` query templates below are the **WebSearch fallback**, for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** English only (see CLAUDE.md's Languages table). A posting that requires French (or any other language) as a job condition is excluded per `04-job-evaluation.md`'s Language Gate. "French is an asset" is not a requirement, so those postings pass.

## Search Sites

Primary:
- **ca.indeed.com** - Canada's largest general job board
- **linkedin.com/jobs** - LinkedIn (filter: Canada / Greater Toronto Area); also covered by the `linkedin-search` CLI
- **jobbank.gc.ca** - Government of Canada Job Bank
- **glassdoor.ca** - listings plus company reviews (optional)

Secondary (company career pages via Google):
- Direct searches with `site:` filters for target companies (see CLAUDE.md Target Sectors)

## Query Categories

Organized by function. Combine each query with GTA location terms ("Toronto", "Mississauga", "Oakville", "Greater Toronto Area", "Ontario", or "remote Canada").

### Priority 1: Salesforce business analysis (core lane)

Strongest and most desired direction: Salesforce BA / Senior BA / Business Systems Analyst.

```
site:ca.indeed.com "Salesforce Business Analyst" Toronto
site:ca.indeed.com "Senior Salesforce Business Analyst" Ontario
site:ca.indeed.com "Business Systems Analyst" Salesforce Toronto
site:linkedin.com/jobs "Salesforce Business Analyst" Toronto
site:linkedin.com/jobs "Senior Business Analyst" Salesforce Canada remote
site:jobbank.gc.ca "Salesforce" "business analyst" Ontario
```

### Priority 2: Salesforce functional consulting (consulting firms / SIs)

```
site:ca.indeed.com "Salesforce Functional Consultant" Toronto
site:ca.indeed.com "Salesforce Consultant" Sales Cloud Ontario
site:linkedin.com/jobs "Salesforce Functional Consultant" Canada
site:linkedin.com/jobs "Salesforce Functional Analyst" Toronto
```

### Priority 3: CRM / RevOps systems

```
site:ca.indeed.com "CRM Business Analyst" Toronto
site:ca.indeed.com "Sales Operations Systems" Salesforce Ontario
site:linkedin.com/jobs "Revenue Operations" "Salesforce" analyst Toronto
site:linkedin.com/jobs "CRM Manager" Salesforce Toronto
site:linkedin.com/jobs "Salesforce Product Owner" Canada
```

### Priority 4: AI automation / AI solutions / technical PM (wider net)

Adjacent roles that use the AI automation work (Claude Code, n8n, multi-agent systems).

```
site:ca.indeed.com "AI Business Analyst" Toronto
site:ca.indeed.com "Automation Business Analyst" Ontario
site:linkedin.com/jobs "AI Solutions Consultant" Canada
site:linkedin.com/jobs "Agentforce" consultant OR analyst Canada
site:linkedin.com/jobs "Technical Project Manager" Salesforce Toronto
site:linkedin.com/jobs "Business Analyst" "AI" automation Toronto
```

### Target-company watch (optional)

```
site:jobs.rogers.com "Salesforce"
site:jobs.rbc.com "Salesforce" business analyst
site:jobs.td.com "Salesforce" business analyst
site:careers.hydroone.com "business analyst"
"Deloitte" OR "Accenture" OR "PwC" "Salesforce Business Analyst" Toronto
```

## Location Filter

Home: Milton, ON. Hybrid preferred; remote in Canada accepted.
- **Ideal:** Milton, Oakville, Burlington, Mississauga, Halton Region, remote (Canada)
- **Acceptable:** Toronto (downtown via GO train, hybrid 1-3 days/week), Brampton, Etobicoke, Vaughan
- **Borderline:** Markham, Richmond Hill, Scarborough, Hamilton, Guelph, Kitchener-Waterloo (~60-90 min); acceptable only for remote or 1 day/week onsite
- **Too far:** Ottawa, Montreal, anything outside southern Ontario requiring regular onsite presence or relocation; fully onsite 4-5 days/week downtown is a negative

## Language Filter

English only. Apply `04-job-evaluation.md`'s Language Gate: exclude postings that require French/bilingual (e.g. "bilingual English/French required"). Flag, don't exclude, postings where French is only "an asset".

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Salary Filter

Flag roles with a posted salary below $110K CAD base (or below ~$60/hr for contracts). Don't exclude roles with no posted salary.

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape agentforce" -> Priority 4 queries + custom Agentforce-specific queries
- "/scrape contract" -> Priority 1-2 queries with "contract" added
