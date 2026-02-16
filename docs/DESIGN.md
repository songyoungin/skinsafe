# Sensitive Skin Skincare Recommendation Web App — MVP Design Document

## 1. Project Overview

### 1.1 Problem Statement

Users with sensitive skin face excessive research costs before purchasing cosmetics — checking ingredients, cross-referencing reviews, and comparing against their skin trouble history. Information is scattered across multiple platforms (Hwahae, Glowpick, Olive Young, blogs, etc.), requiring repetitive manual effort to find suitable products.

### 1.2 Solution

A conversational web app with a natural language interface that takes user skin conditions and requirements as input, then provides product recommendations combining **real-time web search-based ingredient analysis + review summarization**.

### 1.3 MVP Scope

- **Categories**: Basic skincare (toner, essence/serum, cream, cleanser)
- **Target users**: Sensitive skin (including dry/oily/combination subtypes)
- **Core flow**: Natural language query → web search for product discovery → ingredient collection/analysis → review summarization → evidence-based recommendation

### 1.4 Core Design Principle

**"The agent discovers, judges, and learns on its own."** — Minimize pre-built data. The agent performs product discovery, ingredient collection, safety reference lookup, and review gathering entirely via web search. Results are incrementally accumulated in a cache DB, making the system faster and more accurate with use.

---

## 2. Key User Scenarios

### Scenario 1: Condition-Based Recommendation

```
User: "I have dry + sensitive skin and I'm looking for a ceramide cream for barrier repair. No fragrance or alcohol."

System:
1. Intent parsing → skin type: dry+sensitive, function: barrier repair, preferred: ceramide, avoided: fragrance/alcohol, category: cream
2. Web search for candidate products ("sensitive skin ceramide cream recommendation", "Olive Young ceramide cream ranking", etc.)
3. Collect ingredient lists for candidates (cache hit → use immediately / miss → fetch from web and store in cache)
4. Ingredient safety analysis (cache hit → use immediately / miss → judge based on web search references and store in cache)
5. Collect/summarize reviews for candidates
6. Present top 3~5 recommendations with evidence
```

### Scenario 2: Specific Product Ingredient Analysis

```
User: "Is the Innisfree Green Tea Seed Serum okay for sensitive skin?"

System:
1. Collect product ingredient list (cache or web)
2. Analyze safety of each ingredient (cache or web search references)
3. Collect/summarize reviews from sensitive skin users
4. Overall assessment + alternatives
```

### Scenario 3: Comparison Request

```
User: "Atopalm Cream vs Illiyoon Ceramide Cream — which is better for sensitive skin?"

System:
1. Collect ingredient lists for both products + analyze safety for each
2. Summarize sensitive skin reviews for each product
3. Comparative analysis + recommendation
```

---

## 3. System Architecture

### 3.1 Overall Structure

```
┌─────────────────────────────────────────────────┐
│                   Frontend                       │
│              (Streamlit MVP)                     │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│              API Server (FastAPI)                │
│                                                  │
│  ┌───────────────────────────────────────────┐  │
│  │         Agent Orchestrator                 │  │
│  │         (Claude tool-use)                  │  │
│  │                                            │  │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────┐ │  │
│  │  │ Intent   │ │ Product  │ │ Review    │ │  │
│  │  │ Parser   │ │ & Ingr.  │ │ Search    │ │  │
│  │  │          │ │ Search   │ │           │ │  │
│  │  └──────────┘ └────┬─────┘ └─────┬─────┘ │  │
│  │                     │             │        │  │
│  │              ┌──────▼─────────────▼─────┐ │  │
│  │              │  Ingredient Analyzer     │ │  │
│  │              │  (Web Search + LLM +     │ │  │
│  │              │   Cache)                 │ │  │
│  │              └──────────────────────────┘ │  │
│  └───────────────────────────────────────────┘  │
│                       │                          │
└───────────────────────┼──────────────────────────┘
                        │
              ┌─────────┼──────────┐
              │         │          │
     ┌────────▼──┐  ┌──▼────────┐ │
     │ Cache DB  │  │ Web Search│ │
     │(PostgreSQL)│  │ (Tavily)  │ │
     │           │  │           │ │
     │ - Product │  │ - Product │ │
     │   Ingr.   │  │   search  │ │
     │ - Ingr.   │  │ - Ingr.   │ │
     │   Analysis│  │   lookup  │ │
     │           │  │ - Safety  │ │
     │           │  │ - Reviews │ │
     └───────────┘  └───────────┘ │
                                   │
```

### 3.2 Component Details

#### 3.2.1 Agent Orchestrator

An agent leveraging Claude API's tool-use capability. It analyzes user queries and invokes appropriate tools to generate responses.

**Tool Definitions:**

| Tool | Role | Input | Output |
|------|------|-------|--------|
| `search_products` | Search web for products matching conditions | Search keywords (category, ingredients, skin type, etc.) | Candidate product list (name, brand) |
| `get_product_ingredients` | Look up product ingredient list (cache first → web fallback) | Product name + brand | Full ingredient list |
| `search_ingredient_safety` | Look up ingredient safety references (cache first → web fallback) | Ingredient name (INCI) | EWG rating, irritation reports, related studies, etc. |
| `analyze_ingredients` | Comprehensive ingredient assessment based on collected data | Ingredient list + references + skin type | Per-ingredient safety evaluation + evidence |
| `search_reviews` | Search web for product reviews | Product name + keywords | Review summary (positive/negative/cautions) |
| `compare_products` | Comparative product analysis | Analysis results for 2~3 products | Comparison table + recommendation |

#### 3.2.2 Cache-First Lookup Flow (Product Ingredients & Ingredient Safety)

All data lookups follow a **cache-first** strategy. Web search is only performed on cache miss, and results are stored in cache to incrementally build the DB.

```
[Data Request]
     │
     ▼
[Cache Lookup] ──hit──→ Return cached result
     │
    miss
     │
     ▼
[Fetch via Web Search]
     │
     ▼
[LLM Parsing/Analysis]
     │
     ▼
[Store in Cache] → Save to DB
     │
     ▼
[Return Result]
```

#### 3.2.3 Cache DB (PostgreSQL)

Starts with no pre-seeded data. Results collected/analyzed by the agent are incrementally accumulated.

**product_ingredients_cache table:**

```sql
CREATE TABLE product_ingredients_cache (
    id SERIAL PRIMARY KEY,
    product_name VARCHAR(200) NOT NULL,
    brand VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    ingredients JSONB NOT NULL,       -- [{name_ko, name_inci, order_position}, ...]
    source_url TEXT,                   -- Source URL for ingredient list
    fetched_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP DEFAULT (NOW() + INTERVAL '180 days'),
    UNIQUE (product_name, brand)
);

CREATE INDEX idx_product_lookup ON product_ingredients_cache(product_name, brand);
```

**ingredient_analysis_cache table:**

```sql
CREATE TABLE ingredient_analysis_cache (
    id SERIAL PRIMARY KEY,
    name_inci VARCHAR(200) NOT NULL,
    name_ko VARCHAR(200),
    skin_type VARCHAR(50) NOT NULL,   -- sensitive_dry, sensitive_oily, etc.
    risk_level SMALLINT NOT NULL,     -- 0: safe, 1: caution, 2: avoid
    risk_summary TEXT NOT NULL,
    evidence_sources JSONB,           -- [{url, title, snippet}, ...]
    analyzed_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP DEFAULT (NOW() + INTERVAL '90 days'),
    UNIQUE (name_inci, skin_type)
);

CREATE INDEX idx_ingredient_lookup ON ingredient_analysis_cache(name_inci, skin_type);
CREATE INDEX idx_cache_expiry ON ingredient_analysis_cache(expires_at);
```

**Cache Policy:**
- Product ingredients: TTL 180 days (ingredient lists rarely change)
- Ingredient safety analysis: TTL 90 days (reflects research/evaluation updates)
- Expired cache entries are automatically refreshed on next lookup
- No cache warming — populated only by user requests

---

## 4. Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | Streamlit | Fast MVP implementation, future migration to Next.js |
| Backend API | FastAPI | Async processing, type hints, auto-generated OpenAPI docs |
| LLM | Claude API (Sonnet) | Tool-use support, strong Korean language performance, cost-efficient |
| DB | PostgreSQL | Cache storage only, no embedding/vector search needed |
| Web Search | Tavily API | Good search quality, LLM-friendly response format |
| Infrastructure (MVP) | Docker Compose | Local/single-server deployment |
| Package Management | uv | Fast dependency resolution |

---

## 5. Agent Design Details

### 5.1 System Prompt Core Structure

```
Role: Sensitive skin skincare specialist advisor

Principles:
- Product discovery, ingredient collection, and safety assessment are all performed via web search
- Ingredient safety judgments must be based on references collected through web search
- Never guess safe/dangerous without references
- Prioritize trusted sources: EWG Skin Deep, PubMed, dermatology journals, KFDA, etc.
- All recommendations must include ingredient analysis evidence + sources
- Explicitly disclose uncertain information

Data Collection Guidelines:
- Always check cache first; skip web search if cache hit
- All data collected from web (ingredient lists, analysis results) must be stored in cache
- Normalize ingredient names using INCI names as the canonical key
- If evidence is insufficient, classify as "judgment withheld" and inform the user
```

### 5.2 Intent Parsing Output Schema

```json
{
  "intent": "recommend | analyze | compare",
  "skin_type": "dry | oily | combination | null",
  "sensitivity_level": "mild | moderate | severe | null",
  "category": "toner | serum | cream | cleanser | null",
  "desired_effects": ["barrier_repair", "hydration", "soothing"],
  "preferred_ingredients": ["ceramide", "centella"],
  "avoided_ingredients": ["fragrance", "alcohol", "essential_oil"],
  "specific_products": [],
  "budget": "budget | mid | premium | null"
}
```

### 5.3 Agent Execution Flow Example

```
User: "Recommend a ceramide cream, fragrance-free"

1. [Intent Parsing]
   → intent: recommend, category: cream,
     preferred: ceramide, avoided: fragrance

2. [search_products] → Web search
   → "sensitive skin ceramide cream recommendation 2025"
   → "Olive Young ceramide cream ranking"
   → Collect 8~10 candidate products

3. [get_product_ingredients] × N → Cache lookup + web fallback
   → Cache hit: 3 (previously queried products)
   → Cache miss: 5 → web search "product name full ingredients" → parse → store in cache
   → Filter out products containing fragrance

4. [search_ingredient_safety] × N → Cache lookup + web fallback
   → Only web search for ingredients with cache miss among candidate products
   → Search "ingredient_name EWG sensitive skin safety"
   → Store analysis results in cache

5. [analyze_ingredients] → Comprehensive judgment
   → Integrate cached analysis + new analysis

6. [search_reviews] × 3~5 → Search reviews for top candidates
   → Web search "product name sensitive skin review"

7. [Generate Final Response]
   → Top 3 recommendations + ingredient analysis evidence + review summary + sources
```

### 5.4 Response Format

```
## Recommendations

### 1. [Brand] Product Name
- **Price Range**: ₩XX,XXX / XXml
- **Key Ingredients**: Ceramide NP, Panthenol, Madecassoside
- **Avoided Ingredient Check**: ✅ Fragrance-free | ✅ Alcohol-free
- **Ingredient Safety**: X caution ingredients out of N total
  - ⚠️ [Ingredient]: [Risk reason + source]
- **Sensitive Skin Review Summary**: "Most reviews report no irritation with good moisturizing. Some mention stickiness."
  - Sources: Hwahae, Olive Young reviews
- **Recommendation Reason**: ...

### 2. ...

---
⚠️ Note: Ingredient safety analysis is based on public data from EWG, PubMed, etc.
Individual skin reactions may vary. Review summaries are based on web search results.
```

---

## 6. Project Structure

```
skinsafe/
├── pyproject.toml
├── docker-compose.yml
├── .env.example
├── README.md
│
├── src/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app entrypoint
│   │
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── orchestrator.py      # Agent main logic
│   │   ├── tools.py             # Tool definitions and implementations
│   │   ├── prompts.py           # System prompts, templates
│   │   └── schemas.py           # Intent parsing schemas, etc.
│   │
│   ├── cache/
│   │   ├── __init__.py
│   │   ├── product_cache.py     # Product ingredient cache manager
│   │   └── ingredient_cache.py  # Ingredient analysis cache manager
│   │
│   ├── search/
│   │   ├── __init__.py
│   │   ├── product_search.py    # Web-based product discovery
│   │   ├── ingredient_search.py # Web-based ingredient list collection + safety search
│   │   └── review_search.py     # Web-based review search
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── models.py            # SQLAlchemy models (cache tables)
│   │   └── session.py           # DB session management
│   │
│   └── api/
│       ├── __init__.py
│       └── routes.py            # API endpoints
│
├── frontend/
│   └── app.py                   # Streamlit app
│
├── docs/
│   └── DESIGN.md                # Design document
│
└── tests/
    ├── test_agent.py
    ├── test_cache.py
    └── test_search.py
```

---

## 7. MVP Development Roadmap

### Phase 1: Infrastructure + Cache Layer (3~4 days)

- [ ] Set up PostgreSQL environment (Docker Compose)
- [ ] Create cache table schemas
- [ ] Implement SQLAlchemy models and cache managers
- [ ] Integrate Tavily API and implement search utilities

### Phase 2: Agent Core (1~2 weeks)

- [ ] Implement Claude tool-use based agent orchestrator
- [ ] Implement tool: `search_products` (web search → extract candidate products)
- [ ] Implement tool: `get_product_ingredients` (cache lookup → web fallback → parse ingredient list → store in cache)
- [ ] Implement tool: `search_ingredient_safety` (cache lookup → web fallback → collect references → store in cache)
- [ ] Implement tool: `analyze_ingredients` (comprehensive judgment based on collected data)
- [ ] Intent parsing and condition extraction logic
- [ ] System prompt design and tuning

### Phase 3: Reviews + Comparison (3~5 days)

- [ ] Implement tool: `search_reviews` (web search → review summarization)
- [ ] Implement tool: `compare_products` (comparative analysis)
- [ ] Design review search query templates
- [ ] Summarization prompt tuning

### Phase 4: Frontend + Integration (1 week)

- [ ] Implement Streamlit chat UI
- [ ] FastAPI ↔ Streamlit integration
- [ ] Recommendation result rendering (ingredient tables, comparison tables, source links)
- [ ] Loading state indicators (feedback during web search)
- [ ] Error handling and fallback responses

### Phase 5: Testing + Improvement (1 week)

- [ ] E2E tests for key scenarios
- [ ] Ingredient list parsing accuracy validation (manual review of 10~20 products)
- [ ] Ingredient analysis accuracy validation (manual review of 20~30 ingredients)
- [ ] Cache hit rate monitoring
- [ ] Recommendation quality evaluation (manual review of 10~20 cases)
- [ ] Iterative prompt tuning
- [ ] Response speed optimization

**Estimated total duration: 4~5 weeks**

---

## 8. Cost Estimation (MVP Operation Baseline)

### Initial Stage (Empty Cache, Cold Start)

| Item | Unit Price | Estimated Usage per Request | Cost per Request |
|------|-----------|---------------------------|-----------------|
| Claude Sonnet API | $3/1M input, $15/1M output | ~5K input, ~2K output | ~$0.05 |
| Tavily API | $0.01/search (1K free) | 10~20 searches | ~$0.10~0.20 |
| PostgreSQL | Docker self-host | - | $0 |

Initial: approximately **$0.15~0.25 per request**

### After Cache Stabilization

As popular products/ingredients accumulate in cache, Tavily calls decrease significantly.

Approximately **$0.05~0.10 per request** (web searches reduced to 2~5)

### Monthly Estimate (assuming 50 requests/day)

- First month: ~$375/month
- After stabilization: ~$100~150/month

---

## 9. Risks and Mitigations

### Ingredient List Parsing Accuracy

Ingredient lists collected from the web may be inaccurate. Prioritize structured sources such as Hwahae and Olive Young. Include a confidence flag on parsed results and notify users when data is uncertain.

### Web Search Dependency

Tavily API outages affect the entire service. Cached data should remain servable offline, but on cache miss, explicitly inform users: "Search is currently unavailable."

### Initial Response Speed

When the cache is empty, many web search calls make responses slow (10~20 seconds). Mitigate with streaming responses + step-by-step progress indicators, and reduce latency through parallel web searches.

### Cost Spikes

Unexpected traffic can cause Tavily costs to surge. Implement daily/hourly search rate limits and monitor cache hit rates.

---

## 10. Future Expansion (Post-MVP)

- **User Profiles**: Store skin type/allergy history for personalized recommendations
- **Ingredient Conflict Analysis**: Check ingredient combinations against currently used products
- **Price Comparison**: Real-time lowest price search integration
- **Skin Journal**: Track product usage + skin condition over time
- **Frontend Upgrade**: Migrate to Next.js, mobile optimization
- **Cache Quality Dashboard**: Monitor per-ingredient analysis accuracy, manual correction UI
- **Community Features**: Collect user reviews/ratings natively
- **Self-Hosted DB Transition**: Once cache is sufficiently built, transition to a static DB to reduce web dependency
