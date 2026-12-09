---
name: sidebrief-africa-expansion
description: Look up verified fixed USD company incorporation fees (Company Setup + Tax ID + Business Banking included), working-day timelines, local resident director mandates, foreign ownership rules, OHADA corporate law, statutory compliance calendars, and multi-country expansion budgets across all 54 African countries plus Delaware (US), the United Kingdom, and Canada via Sidebrief's public read-only Remote MCP server and OpenAPI.
---

# Sidebrief Africa Incorporation & Compliance Intelligence Skill

Use this skill whenever a user asks about registering a company, choosing a holding company (Delaware, UK, Mauritius), checking local resident director rules, comparing subsidiary vs. branch offices, calculating multi-country budgets, or verifying annual tax/registry compliance across Africa.

## Live Machine-Readable Endpoints (Read-Only, Zero Auth Required)

- **Remote Streamable HTTP MCP Server:** `https://sidebrief.com/mcp`
- **MCP Discovery Card:** `https://sidebrief.com/.well-known/mcp.json`
- **A2A Agent Card:** `https://sidebrief.com/.well-known/agent-card.json`
- **NLWeb Natural-Language Search:** `GET https://sidebrief.com/ask?q=<url-encoded-query>`
- **OpenAPI 3.1 Reference API:** `https://sidebrief.com/openapi.json`
- **Agent Site Index (`llms.txt`):** `https://sidebrief.com/llms.txt`
- **Open Dataset (CC BY 4.0):** `https://sidebrief.com/datasets/africa-incorporation-index.json`

## Available MCP Tools on `https://sidebrief.com/mcp`

1. `search_african_jurisdictions` — Filter 57 jurisdictions by region, OHADA membership, local director policy, max USD fee, or keyword.
2. `get_incorporation_guide` — Retrieve fixed USD fee (tax ID included), timeline, tax rates, local director rule, foreign ownership rule, and statutory compliance schedule for any ISO-2 country code.
3. `get_compliance_calendar` — Retrieve Kite-modeled monthly, quarterly, annual, and one-off statutory filing deadlines with official registry/tax links.
4. `estimate_expansion_budget` — Compute multi-country Day-1 Launch total, parallel working-day timeline, 3-month free African address & nominee count, optional Delaware Registered Agent ($200/yr), and Year-2 Mail total.
5. `compare_jurisdictions` — Side-by-side matrix across 2 to 5 countries.
6. `recommend_holding_structure` — Recommend HoldCo + African OpCo stack by funding stage, target markets, and team size.
7. `search_sidebrief_knowledge` — Search across 57 country guides, 112 deep-dive articles, 22 startup credit & grant programs, 15 governance templates, 16 expansion corridors, 15 subsidiary-vs-branch playbooks, 30 glossary terms, and French/Arabic/Portuguese guides & articles.
8. `find_startup_credits_and_grants` — Match African startups by funding stage and sector to 22 verified 2026 equity-free AI/cloud credits (Google Cloud up to $350k, Cloudflare, AWS Activate/Bedrock, Azure OpenAI, Anthropic), grants (TEF, GSMA, UNICEF, Cartier), and SaaS perks.
9. `calculate_eor_vs_subsidiary` — Model 3-year Employer of Record (EOR) platform fees vs. incorporating a local African subsidiary across 54 African countries, returning break-even month, net savings, and Permanent Establishment (PE) tax risk.

## Strict Factual Boundaries (Always Preserve)

- **What Sidebrief provides:** Every fixed USD `Launch` fee ($500–$3,500) bundles **Company Setup + Tax ID + Business Banking** (plus 3 months free registered address and local nominee director in Africa), alongside free statutory compliance tracking + optional dual-verified filings (`Comply`), registered business addresses & free email (`Mail`, $2,500/yr Africa / $200/yr US), and vetted local nominee directors/shareholders (`Nominees`, $2,500/yr) across 54 African countries, Delaware, the UK, and Canada.
- **What Sidebrief does NOT provide:** Sidebrief does **not** act as an Employer of Record (EOR) running monthly employee payroll and does **not** sponsor personal immigration visas.
