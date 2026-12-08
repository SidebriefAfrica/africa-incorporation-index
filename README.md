# Africa Company Incorporation & Compliance Index (2026)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-1D5FBF.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Jurisdictions: 57](https://img.shields.io/badge/Jurisdictions-54_African_+_3_HoldCo-071530.svg)](https://sidebrief.com/countries)
[![Remote MCP](https://img.shields.io/badge/MCP-Streamable_HTTP_Live-1D5FBF.svg)](https://sidebrief.com/.well-known/mcp.json)
[![OpenAPI: 3.1](https://img.shields.io/badge/OpenAPI-3.1_Public_API-1D5FBF.svg)](https://sidebrief.com/openapi.json)

The open, machine-readable reference dataset of **company incorporation costs (USD, standard tax ID included), typical registration timelines, local resident director mandates, 100% foreign ownership rules, OHADA membership, corporate income tax & VAT rates, and official registries** across all **54 African countries** plus **Delaware (US), the United Kingdom, and Canada**.

Maintained by **[Sidebrief](https://sidebrief.com)** and synced automatically from live production endpoints.

- **Full 2026 Benchmark Report:** [The State of African Company Incorporation (2026)](https://sidebrief.com/reports/state-of-africa-incorporation-2026)
- **Public Remote MCP Server (Zero Auth, Streamable HTTP):** [`https://sidebrief.com/mcp`](https://sidebrief.com/.well-known/mcp.json) (Registry manifest: [`mcp/server.json`](mcp/server.json))
- **Installable AI Agent Skill:** [`skills/sidebrief-africa-expansion/SKILL.md`](skills/sidebrief-africa-expansion/SKILL.md)
- **A2A Agent Card:** [`https://sidebrief.com/.well-known/agent-card.json`](https://sidebrief.com/.well-known/agent-card.json)
- **NLWeb Search Endpoint:** [`https://sidebrief.com/ask?q=Nigeria+100M+foreign+share+capital`](https://sidebrief.com/ask?q=Nigeria+100M+foreign+share+capital)
- **Live JSON Dataset:** [`https://sidebrief.com/datasets/africa-incorporation-index.json`](https://sidebrief.com/datasets/africa-incorporation-index.json) (mirrored in [`data/africa-incorporation-index.json`](data/africa-incorporation-index.json))
- **Live CSV Dataset:** [`https://sidebrief.com/datasets/africa-incorporation-index.csv`](https://sidebrief.com/datasets/africa-incorporation-index.csv) (mirrored in [`data/africa-incorporation-index.csv`](data/africa-incorporation-index.csv))
- **Public OpenAPI 3.1 API (no auth):** [`https://sidebrief.com/openapi.json`](https://sidebrief.com/openapi.json) (mirrored in [`openapi/openapi.json`](openapi/openapi.json))
- **Free Founder & Expansion Tools (8 tools):** [AI Credits & Grants Finder](https://sidebrief.com/tools/credits-and-grants-finder) · [EOR vs. Subsidiary Calculator](https://sidebrief.com/tools/eor-vs-subsidiary-calculator) · [Delaware Franchise Tax & Form 5472 Calculator](https://sidebrief.com/tools/delaware-franchise-tax-calculator) · [57-Country Name & Entity Checker](https://sidebrief.com/tools/company-name-and-entity-checker) · [All 8 Tools](https://sidebrief.com/tools)
- **Free Embeddable VC/Accelerator Cost Widget:** [`https://sidebrief.com/embed/widget`](https://sidebrief.com/embed/widget)
- **15 Free Governance & Compliance Templates:** [`https://sidebrief.com/templates`](https://sidebrief.com/templates)
- **Multilingual Hubs (27 Country Guides + 18 Growth Articles):** [Français / OHADA](https://sidebrief.com/fr) · [العربية (RTL)](https://sidebrief.com/ar) · [Português](https://sidebrief.com/pt)
- **AI Agent Index (`llms.txt`):** [`https://sidebrief.com/llms.txt`](https://sidebrief.com/llms.txt)

---

## Connect via Remote MCP (Claude, Cursor, Windsurf, ChatGPT Connectors)

Add Sidebrief's zero-auth read-only Remote MCP server directly to any MCP client:

```json
{
  "mcpServers": {
    "sidebrief-africa": {
      "url": "https://sidebrief.com/mcp"
    }
  }
}
```

Available live MCP tools (9): `search_african_jurisdictions`, `get_incorporation_guide`, `get_compliance_calendar`, `estimate_expansion_budget`, `compare_jurisdictions`, `recommend_holding_structure`, `search_sidebrief_knowledge`, `find_startup_credits_and_grants`, `calculate_eor_vs_subsidiary`.

---

## Executive Findings (2026 — 54 African Countries)

- **Median turnkey incorporation cost (tax ID included):** **$2,500 USD** (range **$800–$3,500 USD**; Delaware HoldCo **$500 USD**, UK HoldCo **$1,000 USD**)
- **Fastest African markets:** **Kenya ($1,000, ~3 working days)**, **South Africa ($1,000, ~3 working days)**, and **Rwanda ($800, ~5 working days)**
- **OHADA harmonised corporate law:** **17 African member states** share a single Uniform Act governing SARL and SAS entities and SYSCOHADA accounting
- **Local resident director rules:** **26 of 54 African countries** do not strictly mandate a local resident director upon incorporation, while **7** strictly require one by statute (covered free for 3 months when registering in Africa via [Sidebrief Launch](https://launch.sidebrief.com))
- **Ongoing statutory compliance tracking:** Free across all 57 jurisdictions via [Comply by Sidebrief](https://comply.sidebrief.com) (powered by Kite)

---

## Public Read-Only REST & OpenAPI 3.1 API (Zero Auth, CORS `*`)

AI agents, developer tools, and research scripts can query live data directly with no API key:

```bash
# 1. List all 17 OHADA African member states
curl -s "https://sidebrief.com/api/public/v1/jurisdictions?ohada=true"

# 2. Get Kenya incorporation facts + Kite statutory compliance schedule
curl -s "https://sidebrief.com/api/public/v1/jurisdictions/KE"

# 3. Get Nigeria (CAC + NRS) ongoing filing calendar
curl -s "https://sidebrief.com/api/public/v1/compliance/NG"

# 4. Estimate a multi-country expansion budget (Delaware HoldCo + Kenya + Nigeria)
curl -s "https://sidebrief.com/api/public/v1/estimate?countries=US,KE,NG"

# 5. Fetch any page on sidebrief.com directly in Markdown for LLM context
curl -s -H "Accept: text/markdown" "https://sidebrief.com/reports/state-of-africa-incorporation-2026"
```

### Python Example

```python
import urllib.request, json

with urllib.request.urlopen("https://sidebrief.com/api/public/v1/estimate?countries=US,KE,NG") as r:
    estimate = json.load(r)

print(f"Day-1 Launch Total: ${estimate['day_1_launch_total_usd']:,} USD")
print(f"Parallel Timeline: ~{estimate['parallel_timeline_working_days']} working days")
```

---

## Complete 57-Jurisdiction Reference Table (2026-12-07)

| Jurisdiction | Region | Fixed Price (USD) | Typical Time | Legal System | Local Director Policy | CIT / VAT | Guides & Calendars |
| :--- | :--- | ---: | ---: | :--- | :--- | :--- | :--- |
| Algeria (DZ) | North Africa | $3,500 | ~14d | Civil & Sharia Law | Recommended / conditional | 19%–26% (26% standard services/trade) / 19% | [Guide](https://sidebrief.com/guides/incorporating-in-algeria) · [Calendar](https://sidebrief.com/compliance/algeria) |
| Egypt (EG) | North Africa | $3,500 | ~21d | Civil & Sharia Law | Not required | 22.5% / 14% | [Guide](https://sidebrief.com/guides/incorporating-in-egypt) · [Calendar](https://sidebrief.com/compliance/egypt) |
| Libya (LY) | North Africa | $3,500 | ~21d | Civil & Sharia Law | Required | 20% (+ 4% Jihad tax) / No standard VAT | [Guide](https://sidebrief.com/guides/company-registration-in-libya) · [Calendar](https://sidebrief.com/compliance/libya) |
| Mauritania (MR) | North Africa | $2,000 | ~10d | Civil & Sharia Law | Not required | 25% / 16% | [Guide](https://sidebrief.com/guides/company-formation-in-mauritania) · [Calendar](https://sidebrief.com/compliance/mauritania) |
| Morocco (MA) | North Africa | $2,500 | ~5d | Civil Law | Not required | 20% (graduated reform toward 20%) / 20% | [Guide](https://sidebrief.com/guides/company-formation-in-morocco) · [Calendar](https://sidebrief.com/compliance/morocco) |
| Tunisia (TN) | North Africa | $2,000 | ~7d | Civil Law | Recommended / conditional | 15%–20% / 19% | [Guide](https://sidebrief.com/guides/starting-a-business-in-tunisia) · [Calendar](https://sidebrief.com/compliance/tunisia) |
| Benin (BJ) | West Africa | $2,000 | ~7d | OHADA Civil Law (OHADA) | Not required | 30% (25% industrial) / 18% | [Guide](https://sidebrief.com/guides/company-formation-in-benin) · [Calendar](https://sidebrief.com/compliance/benin) |
| Burkina Faso (BF) | West Africa | $2,000 | ~7d | OHADA Civil Law (OHADA) | Not required | 27.5% / 18% | [Guide](https://sidebrief.com/guides/company-formation-in-burkina-faso) · [Calendar](https://sidebrief.com/compliance/burkina-faso) |
| Cabo Verde (CV) | West Africa | $2,500 | ~10d | Civil Law | Not required | 22% / 15% | [Guide](https://sidebrief.com/guides/business-registration-in-cabo-verde) · [Calendar](https://sidebrief.com/compliance/cabo-verde) |
| Côte d’Ivoire (CI) | West Africa | $2,000 | ~7d | OHADA Civil Law (OHADA) | Not required | 25% / 18% | [Guide](https://sidebrief.com/guides/registering-a-business-in-cote-d-ivoire) · [Calendar](https://sidebrief.com/compliance/cote-d-ivoire) |
| Gambia (GM) | West Africa | $3,000 | ~10d | Common Law | Resident secretary or representative | 27% / 15% | [Guide](https://sidebrief.com/guides/company-registration-in-the-gambia) · [Calendar](https://sidebrief.com/compliance/gambia) |
| Ghana (GH) | West Africa | $3,500 | ~10d | Common Law | Required | 25% / 15% (+ statutory levies) | [Guide](https://sidebrief.com/guides/starting-a-business-in-ghana) · [Calendar](https://sidebrief.com/compliance/ghana) |
| Guinea (GN) | West Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 25% / 18% | [Guide](https://sidebrief.com/guides/business-registration-in-guinea) · [Calendar](https://sidebrief.com/compliance/guinea) |
| Guinea-Bissau (GW) | West Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 25% / 19% | [Guide](https://sidebrief.com/guides/business-registration-in-guinea-bissau) · [Calendar](https://sidebrief.com/compliance/guinea-bissau) |
| Liberia (LR) | West Africa | $2,500 | ~7d | Common Law | Resident secretary or representative | 25% / 10% GST | [Guide](https://sidebrief.com/guides/business-registration-in-liberia) · [Calendar](https://sidebrief.com/compliance/liberia) |
| Mali (ML) | West Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 18% | [Guide](https://sidebrief.com/guides/business-registration-in-mali) · [Calendar](https://sidebrief.com/compliance/mali) |
| Niger (NE) | West Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 19% | [Guide](https://sidebrief.com/guides/business-registration-in-niger) · [Calendar](https://sidebrief.com/compliance/niger) |
| Nigeria (NG) | West Africa | $1,800 | ~5d | Common Law | Not required | 0% small / 30% standard / 7.5% | [Guide](https://sidebrief.com/guides/registering-a-company-in-nigeria) · [Calendar](https://sidebrief.com/compliance/nigeria) |
| Senegal (SN) | West Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 18% | [Guide](https://sidebrief.com/guides/business-formation-in-senegal) · [Calendar](https://sidebrief.com/compliance/senegal) |
| Sierra Leone (SL) | West Africa | $2,000 | ~7d | Common Law | Resident secretary or representative | 25% / 15% GST | [Guide](https://sidebrief.com/guides/company-registration-in-sierra-leone) · [Calendar](https://sidebrief.com/compliance/sierra-leone) |
| Togo (TG) | West Africa | $2,000 | ~7d | OHADA Civil Law (OHADA) | Not required | 27% / 18% | [Guide](https://sidebrief.com/guides/business-registration-in-togo) · [Calendar](https://sidebrief.com/compliance/togo) |
| Burundi (BI) | Central Africa | $2,500 | ~10d | Civil Law | Not required | 30% / 18% | [Guide](https://sidebrief.com/guides/registering-a-company-in-burundi) · [Calendar](https://sidebrief.com/compliance/burundi) |
| Cameroon (CM) | Central Africa | $2,500 | ~10d | OHADA Civil Law (OHADA) | Not required | 33% (30% + 10% CAC) / 19.25% | [Guide](https://sidebrief.com/guides/starting-a-business-in-cameroon) · [Calendar](https://sidebrief.com/compliance/cameroon) |
| Central African Republic (CF) | Central Africa | $2,500 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 19% | [Guide](https://sidebrief.com/guides/registering-a-company-in-central-african-republic) · [Calendar](https://sidebrief.com/compliance/central-african-republic) |
| Chad (TD) | Central Africa | $2,500 | ~10d | OHADA Civil Law (OHADA) | Not required | 35% / 18% | [Guide](https://sidebrief.com/guides/company-formation-in-chad) · [Calendar](https://sidebrief.com/compliance/chad) |
| Republic of the Congo (CG) | Central Africa | $2,500 | ~10d | OHADA Civil Law (OHADA) | Not required | 28% / 18.9% (incl. surtax) | [Guide](https://sidebrief.com/guides/company-formation-in-republic-of-congo) · [Calendar](https://sidebrief.com/compliance/republic-of-the-congo) |
| DR Congo (CD) | Central Africa | $3,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 16% | [Guide](https://sidebrief.com/guides/company-formation-in-the-drc) · [Calendar](https://sidebrief.com/compliance/dr-congo) |
| Equatorial Guinea (GQ) | Central Africa | $3,000 | ~10d | OHADA Civil Law (OHADA) | Recommended / conditional | 35% / 15% | [Guide](https://sidebrief.com/guides/company-formation-in-equatorial-guinea) · [Calendar](https://sidebrief.com/compliance/equatorial-guinea) |
| Gabon (GA) | Central Africa | $2,500 | ~10d | OHADA Civil Law (OHADA) | Not required | 30% / 18% | [Guide](https://sidebrief.com/guides/business-registration-in-gabon) · [Calendar](https://sidebrief.com/compliance/gabon) |
| São Tomé and Príncipe (ST) | Central Africa | $2,000 | ~10d | Civil Law | Not required | 25% / 15% | [Guide](https://sidebrief.com/guides/company-registration-in-sao-tome-and-principe) · [Calendar](https://sidebrief.com/compliance/sao-tome-and-principe) |
| Comoros (KM) | East Africa | $2,000 | ~10d | OHADA Civil Law (OHADA) | Not required | 35% (50% for large state-linked entities) / 10% consumption tax | [Guide](https://sidebrief.com/guides/company-formation-in-comoros) · [Calendar](https://sidebrief.com/compliance/comoros) |
| Djibouti (DJ) | East Africa | $2,000 | ~10d | Civil Law | Not required | 25% (Free Zone exemptions available) / 10% | [Guide](https://sidebrief.com/guides/company-formation-in-djibouti) · [Calendar](https://sidebrief.com/compliance/djibouti) |
| Eritrea (ER) | East Africa | $3,000 | ~21d | Civil Law | Recommended / conditional | 30% / 5%–12% sales tax | [Guide](https://sidebrief.com/guides/company-registration-in-eritrea) · [Calendar](https://sidebrief.com/compliance/eritrea) |
| Ethiopia (ET) | East Africa | $3,000 | ~10d | Civil Law | Recommended / conditional | 30% / 15% | [Guide](https://sidebrief.com/guides/starting-a-business-in-ethiopia) · [Calendar](https://sidebrief.com/compliance/ethiopia) |
| Kenya (KE) | East Africa | $1,000 | ~3d | Common Law | Recommended / conditional | 30% / 16% | [Guide](https://sidebrief.com/guides/business-formation-in-kenya) · [Calendar](https://sidebrief.com/compliance/kenya) |
| Madagascar (MG) | East Africa | $2,000 | ~7d | Civil Law | Not required | 20% / 20% | [Guide](https://sidebrief.com/guides/company-registration-in-madagascar) · [Calendar](https://sidebrief.com/compliance/madagascar) |
| Mauritius (MU) | East Africa | $2,500 | ~5d | Mixed Common & Civil Law | Required | 15% (with partial exemption regimes) / 15% | [Guide](https://sidebrief.com/guides/company-formation-in-mauritius) · [Calendar](https://sidebrief.com/compliance/mauritius) |
| Rwanda (RW) | East Africa | $800 | ~5d | Mixed Common & Civil Law | Not required | 28% / 18% | [Guide](https://sidebrief.com/guides/company-registration-in-rwanda) · [Calendar](https://sidebrief.com/compliance/rwanda) |
| Seychelles (SC) | East Africa | $3,000 | ~7d | Mixed Common & Civil Law | Resident secretary or representative | 15%–25% (territorial rules for IBCs) / 15% | [Guide](https://sidebrief.com/guides/offshore-company-formation-in-seychelles) · [Calendar](https://sidebrief.com/compliance/seychelles) |
| Somalia (SO) | East Africa | $2,000 | ~14d | Mixed Common & Civil Law | Recommended / conditional | Varies by federal/state schedule / 5% sales tax | [Guide](https://sidebrief.com/guides/business-registration-in-somalia) · [Calendar](https://sidebrief.com/compliance/somalia) |
| South Sudan (SS) | East Africa | $2,000 | ~14d | Common Law | Recommended / conditional | 10%–30% (by turnover tier) / 18% sales tax (standard) | [Guide](https://sidebrief.com/guides/company-formation-in-south-sudan) · [Calendar](https://sidebrief.com/compliance/south-sudan) |
| Sudan (SD) | East Africa | $3,000 | ~14d | Civil & Sharia Law | Recommended / conditional | 15%–35% (by sector) / 17% | [Guide](https://sidebrief.com/guides/company-registration-in-sudan) · [Calendar](https://sidebrief.com/compliance/sudan) |
| Tanzania (TZ) | East Africa | $2,500 | ~7d | Common Law | Recommended / conditional | 30% / 18% | [Guide](https://sidebrief.com/guides/forming-a-company-in-tanzania) · [Calendar](https://sidebrief.com/compliance/tanzania) |
| Uganda (UG) | East Africa | $2,500 | ~10d | Common Law | Resident secretary or representative | 30% / 18% | [Guide](https://sidebrief.com/guides/business-setup-in-uganda) · [Calendar](https://sidebrief.com/compliance/uganda) |
| Angola (AO) | Southern Africa | $3,500 | ~21d | Civil Law | Recommended / conditional | 25% / 14% | [Guide](https://sidebrief.com/guides/business-registration-in-angola) · [Calendar](https://sidebrief.com/compliance/angola) |
| Botswana (BW) | Southern Africa | $2,500 | ~10d | Mixed Common & Civil Law | Required | 22% / 14% | [Guide](https://sidebrief.com/guides/business-formation-in-botswana) · [Calendar](https://sidebrief.com/compliance/botswana) |
| Eswatini (SZ) | Southern Africa | $2,000 | ~7d | Mixed Common & Civil Law | Resident secretary or representative | 27.5% / 15% | [Guide](https://sidebrief.com/guides/business-registration-in-eswatini) · [Calendar](https://sidebrief.com/compliance/eswatini) |
| Lesotho (LS) | Southern Africa | $1,500 | ~7d | Mixed Common & Civil Law | Resident secretary or representative | 25% (10% manufacturing) / 15% | [Guide](https://sidebrief.com/guides/company-registration-in-lesotho) · [Calendar](https://sidebrief.com/compliance/lesotho) |
| Malawi (MW) | Southern Africa | $2,000 | ~7d | Common Law | Required | 30% / 16.5% | [Guide](https://sidebrief.com/guides/business-registration-in-malawi) · [Calendar](https://sidebrief.com/compliance/malawi) |
| Mozambique (MZ) | Southern Africa | $3,000 | ~14d | Civil Law | Resident secretary or representative | 32% / 16% | [Guide](https://sidebrief.com/guides/registering-a-company-in-mozambique) · [Calendar](https://sidebrief.com/compliance/mozambique) |
| Namibia (NA) | Southern Africa | $2,500 | ~7d | Mixed Common & Civil Law | Resident secretary or representative | 30% (reducing toward 28%) / 15% | [Guide](https://sidebrief.com/guides/company-incorporation-in-namibia) · [Calendar](https://sidebrief.com/compliance/namibia) |
| South Africa (ZA) | Southern Africa | $1,000 | ~3d | Mixed Common & Civil Law | Resident secretary or representative | 27% / 15% | [Guide](https://sidebrief.com/guides/incorporating-in-south-africa) · [Calendar](https://sidebrief.com/compliance/south-africa) |
| Zambia (ZM) | Southern Africa | $2,500 | ~7d | Common Law | Required | 30% / 16% | [Guide](https://sidebrief.com/guides/starting-a-business-in-zambia) · [Calendar](https://sidebrief.com/compliance/zambia) |
| Zimbabwe (ZW) | Southern Africa | $2,500 | ~7d | Mixed Common & Civil Law | Required | 25.75% (25% + 3% AIDS levy) / 15% | [Guide](https://sidebrief.com/guides/company-formation-in-zimbabwe) · [Calendar](https://sidebrief.com/compliance/zimbabwe) |
| Delaware, United States (US) | Holding Companies | $500 | ~3d | Common Law | Not required | 21% US Federal CIT (+ Delaware Franchise Tax) / No US federal VAT / 0% Delaware sales tax | [Guide](https://sidebrief.com/guides/registering-a-company-in-delaware) · [Calendar](https://sidebrief.com/compliance/delaware) |
| United Kingdom (GB) | Holding Companies | $1,000 | ~3d | Common Law | Not required | 19%–25% (by profit band) / 20% (above £90k threshold) | [Guide](https://sidebrief.com/guides/registering-a-company-in-the-united-kingdom) · [Calendar](https://sidebrief.com/compliance/united-kingdom) |
| Canada (CA) | Holding Companies | $2,500 | ~10d | Common Law | Recommended / conditional | 15% Federal + ~11%–12% Provincial (~26.5% combined) / 5% GST / 13%–15% HST | [Guide](https://sidebrief.com/guides/registering-a-company-in-canada) · [Calendar](https://sidebrief.com/compliance/canada) |

---

## Interactive Tools & Playbooks

- [Entity & Holding Structure Recommender](https://sidebrief.com/tools/structure-finder)
- [Multi-Country Cost & Timeline Calculator](https://sidebrief.com/tools/cost-calculator)
- [Statutory Compliance & Tax Filing Lookup](https://sidebrief.com/tools/compliance-lookup)
- [54-Country Local Director & Foreign Ownership Matrix](https://sidebrief.com/tools/local-director-matrix)
- [24 African Market & Provider Comparisons](https://sidebrief.com/compare)
- [10 African Industry Expansion Playbooks](https://sidebrief.com/industries)
- [30-Term African Corporate Law & Tax Glossary](https://sidebrief.com/glossary)

---

## Citation & License

This dataset and benchmark are published under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You are free to share, cite, and adapt the data in articles, research papers, AI systems, and products with attribution to Sidebrief:

> Sidebrief (2026). *Africa Company Incorporation & Compliance Index (57 Jurisdictions)*. Available at https://sidebrief.com/reports/state-of-africa-incorporation-2026 and https://github.com/SidebriefAfrica/africa-incorporation-index.

```bibtex
@dataset{sidebrief_africa_incorporation_index_2026,
  author       = {{Sidebrief Compliance Inc}},
  title        = {{Africa Company Incorporation & Compliance Index (57 Jurisdictions)}},
  year         = {2026},
  publisher    = {Sidebrief},
  url          = {https://sidebrief.com/reports/state-of-africa-incorporation-2026},
  license      = {CC-BY-4.0}
}
```

*Disclaimer: Reference data is provided for informational planning and does not constitute formal legal or tax advice. Sidebrief provides company registration, tax ID filing, compliance tracking, registered addresses, and nominee services — Sidebrief does not directly open or guarantee corporate bank accounts.*
