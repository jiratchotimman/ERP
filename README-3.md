# Zeronomic Platform

> **Enterprise Carbon Compliance SaaS** — EU CBAM · ISO 14064 · Supply Chain Decarbonisation

Zeronomic is a B2B platform that automates carbon footprint calculation and EU CBAM (Carbon Border Adjustment Mechanism) compliance reporting for Thai exporting firms. The platform processes Bill of Materials data through a semantic caching pipeline to deliver sub-second compliance reports at 95% lower LLM cost.

---

## Table of Contents

- [Business Context](#business-context)
- [Revenue Model](#revenue-model)
- [Market Sizing](#market-sizing)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Semantic Caching Pipeline](#semantic-caching-pipeline)
- [Year 0 Budget](#year-0-budget)
- [Financial Projections](#financial-projections)
- [Data Sources](#data-sources)
- [Enterprise Privacy Option](#enterprise-privacy-option)
- [Getting Started](#getting-started)

---

## Business Context

| Item | Detail |
|------|--------|
| **Problem** | Thai exporters face EU CBAM tariffs from 2026. Non-compliance = penalty up to **93.6M THB** per enterprise |
| **Solution** | Real-time carbon calculation engine + automated CBAM declaration via API |
| **Target** | 15,000 Thai companies in CBAM Annex I supply chains (metals, cement, fertilisers, packaging) |
| **Seed Stage** | TED Youth Incubator — **1,500,000 THB** all-in Y0 budget |
| **Exchange Rate** | Fixed at **39 THB / EUR** for financial model stability |

### MBB Value Proof

```
Enterprise client: 500M THB GMV export · 30,000 tonne CO₂

CBAM penalty risk:   30,000 t × 80 EUR × 39 THB  =  93,600,000 THB
Zeronomic cost:      500M × 1.0% + 30k × 1.0 EUR × 39 + 500k  =  6,670,000 THB

Cost-to-risk ratio: 7.1%  →  Highly defensible ROI for client
```

---

## Revenue Model

No SaaS subscription. Dual-extraction model:

### SME Tier (`< 100M THB GMV`)

| Stream | Formula | Rate |
|--------|---------|------|
| Integration fee (one-time) | `New_SME × Avg_GMV × 0.3%` | 0.3% of GMV |
| GMV revenue share | `Active_SME × Avg_GMV × 1.5%` | 1.5% of GMV |
| Carbon volume fee | `Active_SME × (GMV × CI / 1M) × 1.5 EUR × FX` | 1.5 EUR/tonne CO₂ |

### Enterprise Tier (`> 100M THB GMV`)

| Stream | Formula | Rate |
|--------|---------|------|
| Integration fee (flat) | `New_Ent × 500,000 THB` | 500k THB fixed |
| GMV revenue share | `Active_Ent × Avg_GMV × 1.0%` | 1.0% of GMV |
| Carbon volume fee | `Active_Ent × (GMV × CI / 1M) × 1.0 EUR × FX` | 1.0 EUR/tonne CO₂ |

### Consult Pool

```
(New_SME + New_Ent) × 20% conversion × 200,000 THB advisory fee
```

---

## Market Sizing

> Corrected TAM/SAM/SOM framework per VC due-diligence standards.
> Previous models citing 15,000 as SOM were statistically incorrect — 15,000 = SAM.

```
TAM  30,000 firms    All active Thai exporting firms
      └── Source: PIER 2024 firm-level export database

SAM  15,000 firms    CBAM Annex I + Scope 3 supply chain (metals, cement,
      │               fertilisers, auto parts, packaging, plastics)
      └── Source: Kasikorn Research Center 2025 — 28B THB export impact (3.8% of Thai EU exports)

SOM     150 firms    1% of SAM reachable in 5 years
                     100 SME + 50 Enterprise (Y5 target)
      └── Source: TGO 2023 — 131 CFP-certified firms = proven early adopter base
```

### Client Ramp (with 5% annual churn)

| Year | SME Active | Ent Active | Total |
|------|-----------|-----------|-------|
| Y0 2025 | 0 | 0 | 0 (POC only) |
| Y1 2026 | 5 | 2 | 7 |
| Y2 2027 | 15 | 8 | 23 |
| Y3 2028 | 29 | 15 | 44 |
| Y4 2029 | 58 | 29 | 87 |
| Y5 2030 | 95 | 47 | **142** |

---

## Tech Stack

```
┌─────────────────────────────────────────────────────────────────┐
│  Presentation Layer         React · Next.js · Tailwind UI       │
│  Carbon Dashboard · SSR · ISO 14064 PDF export                  │
├─────────────────────────────────────────────────────────────────┤
│  Application Layer          Node.js · Python                    │
│  Concurrent ERP requests · Carbon calc engine · NumPy/Pandas    │
│  SAP connector · Oracle API · RESTful JSON                      │
├─────────────────────────────────────────────────────────────────┤
│  Data & Caching Layer       Redis · PostgreSQL                  │
│  Vector semantic cache · Emission factor store                  │
│  Relational: clients, transactions, CBAM audit log              │
├─────────────────────────────────────────────────────────────────┤
│  Infrastructure & AI        AWS · OpenAI API · Claude API       │
│  Y0: t3.small POC → Y1+: ECS auto-scale                        │
│  LLM called only on cache miss (≈5% of queries)                 │
└─────────────────────────────────────────────────────────────────┘
```

### Y0 Stack Rationale

| Tool | Reason | Annual Cost |
|------|--------|-------------|
| `Next.js` | SSR reduces dashboard latency; SEO for inbound | ~~included~~ |
| `Tailwind UI` | Figma-to-code with component library; cuts dev time | 90,000 THB |
| `Node.js` | Non-blocking I/O for high-concurrency SAP/Oracle polling | dev cost |
| `Python` | NumPy/Pandas for emission factor matrix math | dev cost |
| `Redis` | Sub-10ms vector similarity lookup; semantic cache store | cloud bundle |
| `PostgreSQL` | ACID-compliant audit trail required for CBAM declaration | cloud bundle |
| `AWS t3.small` | Cheapest viable compute for 12-month POC | 60,000 THB |
| `OpenAI / Claude` | Cache-miss LLM routing; only ~5% of BOM items reach API | 200,000 THB |

---

## System Architecture

```
Client ERP (SAP / Oracle)
        │
        │  BOM data (JSON via REST)
        ▼
┌───────────────────┐
│   Node.js API     │  ← normalise, authenticate, rate-limit
│   Gateway         │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Python Carbon    │  ← vector embed BOM items
│  Calc Engine      │    query Redis for semantic similarity
└────────┬──────────┘
         │
    ┌────┴──────────────────────┐
    │                           │
    ▼  Cache HIT (≥95% sim)    ▼  Cache MISS (<95% sim)
    │                           │
┌───────────┐           ┌───────────────┐
│  Redis    │           │ OpenAI /      │
│  Vector   │           │ Claude API    │
│  Store    │           │               │
│  0 THB    │           │ token cost    │
└─────┬─────┘           └──────┬────────┘
      │                        │ store result in Redis
      └──────────┬─────────────┘
                 ▼
        Emission Factor
                 │
                 ▼
┌────────────────────────────┐
│  CO₂ × export volume       │
│  ISO 14064 report builder  │
│  CBAM XML declaration      │
└────────────────────────────┘
         │
         ▼
  Client portal (Next.js)
  + direct API response
```

---

## Semantic Caching Pipeline

The pipeline **decouples LLM cost from data volume** — the key mechanism protecting gross profit margin.

### Phase 1 — Ingest & Normalise
```
Legacy ERP → RESTful API → Node.js cleansing → standard JSON payload
```
Raw BOM data (material codes, quantities, units, supplier IDs) is normalised into a canonical schema before any processing.

### Phase 2 — Vector Embed & Cache Assessment
```python
# Pseudocode
embedding = embed_model.encode(bom_item_description)
similar_items = redis.vector_search(embedding, threshold=0.95)
```
Each BOM item description is converted to a vector embedding. Redis performs cosine similarity search against previously processed items.

### Phase 3 — Asynchronous Routing
```
similarity >= 0.95  →  CACHE HIT   →  fetch from Redis  →  cost: 0 THB
similarity <  0.95  →  CACHE MISS  →  LLM API call      →  cost: tokens
                                    →  store result in Redis for future use
```

### Phase 4 — Compliance Execution
```
emission_factor × export_quantity_tonnes = CO₂_footprint
CO₂_footprint → ISO 14064 report
ISO 14064 report → CBAM XML declaration
CBAM XML → client ERP via API callback
```

### Cost Reduction Example

```
Automotive parts manufacturer: 10,000 BOM line items

Without caching:  10,000 items × 1.5 THB/item = 15,000 THB per run
With caching:
  Cache hits  9,500 items (95%)  →   0 THB
  Cache miss    500 items  (5%)  → 750 THB

Savings: 95%  →  from 15,000 THB to 750 THB per run
GPM impact:  protects 75%+ gross profit margin target
```

---

## Year 0 Budget

> **Hard constraint: ALL costs (CAPEX + OPEX) = 1,500,000 THB**
> TED Youth Startup Incubator seed grant. Zero-Based Budgeting.
> Co-founders take 0 salary in Y0 (equity compensation).

| Category | Item | THB |
|----------|------|----:|
| **People** | 2 × Junior Developer (40,000 THB/mo × 12) | 960,000 |
| **People** | 3 × Co-Founders | 0 |
| **AI / API** | LLM tokens — OpenAI/Claude (POC) | 200,000 |
| **Cloud** | AWS t3.small (5,000 THB/mo × 12) | 60,000 |
| **Design** | Figma Pro + Tailwind UI component library | 90,000 |
| **Legal** | Company registration (บจก.) + IP filing | 80,000 |
| **Dev tools** | GitHub Team + dev licences + domain/SSL | 55,000 |
| **Validation** | 10 × enterprise prospect interviews | 25,000 |
| **Buffer** | Contingency | 15,000 |
| | | |
| **TOTAL** | | **1,500,000** |

**Developer salary progression:**

| Year | Monthly salary | Headcount (paid) | Annual HR cost |
|------|---------------|-----------------|---------------|
| Y0 | 40,000 THB/mo | 2 | 960,000 |
| Y1 | 48,000 THB/mo | 5 | 2,880,000 |
| Y2 | 52,800 THB/mo | 6 | 3,801,600 |
| Y3 | 58,080 THB/mo | 7 | 4,878,720 |
| Y4 | 63,888 THB/mo | 8 | 6,133,248 |
| Y5 | 70,277 THB/mo | 10 | 8,433,240 |

---

## Financial Projections

> All figures in THB. Exchange rate: 39 THB/EUR. ETS carbon price: 80→100 EUR/tonne.
> Carbon intensity: 45 tonne CO₂ per 1M THB export revenue.

| Metric | Y0 | Y1 | Y2 | Y3 | Y4 | Y5 |
|--------|----|----|----|----|----|----|
| Total Revenue | 0 | 13.5M | 49.9M | 99.5M | 211.2M | **360M** |
| Gross Profit | (1.2M) | 7.4M | 38.4M | 80.3M | 181.5M | **317M** |
| GP Margin | — | 54.7% | 76.9% | 80.7% | 85.9% | **88%** |
| Net Profit | (1.5M) | 4.6M | 27.6M | 58.8M | 135.1M | **234M** |
| Exit Valuation (P/E 20×) | — | — | — | — | — | **4.7B** |
| Equity IRR | — | — | — | — | — | **~99%** |

### VC Structure

| Round | Year | Raised | Post-Money | % Issued |
|-------|------|--------|-----------|---------|
| Angel | Y1 2026 | 10,000,000 | 40,000,000 | 25% |
| Series A | Y2 2027 | 20,000,000 | 133,333,333 | 15% |
| Series B | Y3 2028 | 30,000,000 | 600,000,000 | 5% |
| **Total VC** | | **60,000,000** | | **39.44%** |

---

## Data Sources

All assumptions are traceable to verifiable published sources:

| Source | Data Point | Used In |
|--------|-----------|--------|
| **PIER (2024)** — *The Impact of EU CBAM on Thai Exporting Firms* | TAM = 30,000 Thai exporters | Market sizing TAM |
| **Kasikorn Research Center (2025)** — *EU CBAM taking effect in 2026* | SAM = 15,000 firms · 28B THB impact (3.8% of Thai EU exports) | Market sizing SAM |
| **TGO (2023)** — Thailand GHG Management Organization CFP database | 131 TGO-certified early adopters = proof of demand | SOM Y1 seed target |
| **EU ETS / ICE forward curve** | Carbon price 80 EUR/t baseline · +5 EUR/yr escalation | Revenue formula |
| **Bank of Thailand — MPR 2024** | THB inflation 2.5% p.a. | GMV organic growth |
| **Thailand Revenue Code, Sec. 65 ter** | CIT 20% on net profit from Y2 | Tax model |

---

## Enterprise Privacy Option

Some enterprise clients (CIO policy) refuse to send BOM data to external LLMs (OpenAI, Claude).

### Resolution: Local SLM Deployment

```
Standard path:
  BOM → Redis cache → OpenAI/Claude on miss

Privacy-compliant path:
  BOM → Redis cache (on-prem) → Local SLM inside client VPC on miss
```

**Mechanism:**
- Deploy a small language model (e.g. `Llama 3`, `Mistral 7B`) inside the client's Virtual Private Cloud
- BOM data never leaves the client's infrastructure
- Cloud compute cost is 100% passed through to client (**Token Pass-Through Billing**)
- Zeronomic LLM cost = **0 THB**
- Client's CIO concern = resolved
- Zeronomic GPM = **protected**

---

## Getting Started

> Development environment setup for Y0 POC

### Prerequisites

```bash
node >= 20
python >= 3.11
docker (for Redis + PostgreSQL local)
aws-cli (configured)
```

### Install

```bash
git clone https://github.com/your-org/zeronomic.git
cd zeronomic

# Backend
cd backend
pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

### Environment variables

```env
# .env.example
OPENAI_API_KEY=sk-...
CLAUDE_API_KEY=sk-ant-...
REDIS_URL=redis://localhost:6379
DATABASE_URL=postgresql://user:pass@localhost:5432/zeronomic
AWS_REGION=ap-southeast-1
EUR_THB_RATE=39.0
CARBON_INTENSITY=45
CACHE_SIMILARITY_THRESHOLD=0.95
```

### Run locally

```bash
# Start infrastructure
docker compose up -d  # Redis + PostgreSQL

# Backend API
cd backend && uvicorn main:app --reload --port 8000

# Frontend
cd frontend && npm run dev
```

---

## Macro Assumptions (pinned for model reproducibility)

```yaml
eur_thb_rate: 39.0                  # Fixed — BOT reference rate
eu_ets_price_y1_eur: 80             # EU ETS carbon price Y1
eu_ets_escalation_eur_yr: 5         # +5 EUR/tonne per year
carbon_intensity_t_per_1m_thb: 45   # TGO 2023 heavy industry benchmark
annual_churn_rate: 0.05             # 5% — compliance platform low churn
sme_rev_share_rate: 0.015           # 1.5% of GMV
ent_rev_share_rate: 0.010           # 1.0% of GMV
sme_carbon_fee_eur: 1.5             # EUR per tonne CO₂
ent_carbon_fee_eur: 1.0             # EUR per tonne CO₂
ent_integration_fee_thb: 500_000    # Fixed one-time
consult_conversion_rate: 0.20       # 20% of new clients
consult_fee_thb: 200_000            # Per converted advisory client
semantic_cache_hit_target: 0.95     # 95% — key GPM protection lever
```

---

## License

MIT

---

*Built for TED Youth Startup Incubator · Bangkok, Thailand · 2025*
*Targeting EU CBAM compliance deadline: January 2026 (mandatory reporting phase)*
