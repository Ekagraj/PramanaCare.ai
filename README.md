# Serving A Nation — Agentic Healthcare Maps for 1.4 Billion Lives

A confidence-calibrated healthcare knowledge graph for India that routes patients under real-world constraints, with full agentic traceability.

> Hackathon: Databricks for Good × MIT Club of Northern California × MIT Club of Germany.
> Powered by the Databricks Data Intelligence Platform (Free Edition).

---

## The Problem

India has 1.4 billion people and a fragmented health-facility landscape. Most facility records are messy: capability claims live as free-form arrays, equipment vocab is uncontrolled, and there is no easy way to ask *"can this clinic actually perform an emergency appendectomy at 2 AM in rural Bihar?"*

We are building an Agentic Healthcare Intelligence System over 10,000 Indian medical facility records that:

1. **Audits capability claims at scale** — does the facility *actually* have a working ICU, or just say so?
2. **Identifies medical deserts** for high-acuity needs (Oncology, Dialysis, Trauma) by population and disease burden.
3. **Navigates the truth gap** — flags contradictions where claims do not match reported equipment or staff.

## Differentiators (USP)

1. **Knowledge graph as the reasoning substrate** — not flat RAG over text chunks.
2. **Trust score from graph topology** — claim density, evidence agreement, contradiction flags. Not just LLM judgment.
3. **Confidence intervals on every aggregate claim** — bootstrap over facility samples within a district.

## The Dataset

`VF_Hackathon_Dataset_India_Large.xlsx` — 10,000 rows × 41 columns.

| Field group | Coverage | Notes |
|---|---|---|
| Latitude / longitude | 100% | Every facility is mappable |
| PIN / postcode | 99% | Leading zeros must be preserved |
| `specialties` (JSON array) | 100% valid | 560 unique tags |
| `procedure` (JSON array) | 71% valid | Short claim strings |
| `equipment` (JSON array) | 66% valid | 3,665 unique strings — heavy duplication |
| `capability` (JSON array) | 76% valid | Short claim strings |
| Numeric structured fields | mostly empty | `numberDoctors` 93.6% missing, `capacity` 99% missing |

**High-acuity coverage**: oncology 824, trauma 730, cardiac 554, ICU 300, dialysis only 202.

**Facility types**: clinic 6,011 / hospital 2,789 / dentist 740 / doctor 276 / pharmacy 184.

**Top states**: Maharashtra 1,506 / Uttar Pradesh 1,058 / Gujarat 838 / Tamil Nadu 630 / Kerala 597.

**Known data-quality issues we surface as features (not bugs)**:
- Aurangabad listed under Uttar Pradesh in row 2 (Aurangabad is in Maharashtra).
- `farmacy` typo coexists with `pharmacy`.
- Some descriptions contain fabricated awards (e.g. "W.HO award").
- ~33% of rows have empty equipment arrays — prime trust-scorer targets.

## Architecture

Five layers, each governed by Unity Catalog and traced with MLflow 3.

```
Layer 1  Bronze         xlsx → Delta (raw, dtype-casted, PIN preserved)
Layer 2  Silver         JSON arrays → long claims table → embed + cluster → LLM-tag residual
Layer 3  Gold           kg_nodes + kg_edges Delta tables; trust score per facility
Layer 4  Agent          Query planner + retrieval + ranker + Validator self-correction
Layer 5  App            Streamlit, 3 tabs: Patient Finder | Desert Map | Trust Audit
```

**Cost optimization**: claims are canonicalized via embedding clusters once. The LLM only touches the residual ~24% that does not cluster cleanly, plus the validator agent and the user-facing chat. No 10k-row LLM passes.

**Trust score** = weighted combination of:
- claim density (claims per facility, log-scaled)
- evidence agreement (does equipment support the claimed capability?)
- contradiction flags (e.g. `Advanced Surgery` claimed with empty equipment array)
- location coherence (PIN ↔ district ↔ state consistency)
- structured-data fill rate

**Confidence intervals**: bootstrap over facilities within a district to put error bars on aggregate desert claims.

## Demo Narratives

1. **The Dialysis Desert** — only 202/10k facilities mention dialysis; map by population and CKD burden.
2. **Trust Scorer in Action** — find facilities claiming Advanced Surgery with empty equipment arrays.
3. **Data-Quality Audit** — surface the Aurangabad/UP geographic error and similar findings.

## Tech Stack

- Databricks Data Intelligence Platform (Free Edition, serverless compute)
- Unity Catalog — governance for every table and volume
- Mosaic AI Vector Search — claim embedding + retrieval
- Agent Bricks / Foundation Model APIs — LLM serving for residual extraction and chat
- MLflow 3 Tracing — row-level and step-level citations
- NetworkX — in-memory graph traversal in the Streamlit app
- Streamlit — UI (3 tabs)
- Folium or Plotly — choropleth and facility maps

**Supplementary public data (downloads only, no scraping)**:
- District-level population — Census of India 2011 (data.gov.in)
- State-level disease burden — IHME GBD India (kidney, cancer, CVD)
- Travel time — haversine straight-line distance with explicit caveat in the trust layer

## Repository Layout (planned)

```
Hack_nation-V2/
├── README.md                      # this file
├── data/
│   └── VF_Hackathon_Dataset_India_Large.xlsx
├── notebooks/
│   ├── 00_smoke_test.py
│   ├── 01_bronze_load.py          # xlsx → Delta
│   ├── 02_silver_explode.py       # JSON arrays → long claims table
│   ├── 03_silver_canonicalize.py  # embed + cluster claims
│   ├── 04_silver_llm_tag.py       # LLM extraction on residual
│   ├── 05_gold_graph.py           # kg_nodes + kg_edges
│   ├── 06_gold_trust_score.py     # graph-topology trust score
│   ├── 07_validator_agent.py      # rule-based self-correction
│   ├── 08_agent_query.py          # planner + retrieval + ranker
│   └── 09_eval_gold_set.py        # 50-row hand-labeled eval
├── app/
│   └── streamlit_app.py
└── schemas/
    └── facility_schema.py         # pydantic models matching VF columns
```

## Setup (live, will be filled in as we go)

- [ ] Databricks Free Edition account created
- [ ] Workspace URL recorded
- [ ] Smoke-test notebook runs (`00_smoke_test`)
- [ ] Unity Catalog catalog + schema created
- [ ] Volume created and xlsx uploaded
- [ ] Bronze notebook lands Delta table
- [ ] Silver explode + canonicalize working
- [ ] Vector Search index built (or FAISS fallback decided)
- [ ] LLM endpoint confirmed (Agent Bricks or FM API)
- [ ] Gold KG tables built
- [ ] Trust score computed
- [ ] Validator agent flags contradictions
- [ ] Streamlit app deployable (Databricks Apps or local)
- [ ] 50-row gold eval set labeled
- [ ] Demo script rehearsed end-to-end

## Team

Four people. Roles assigned once the 10-day phased plan is locked in.

## Evaluation Rubric

| Criterion | Weight |
|---|---|
| Discovery & Verification | 35% |
| Intelligent Document Parsing innovation | 30% |
| Social Impact & Utility | 25% |
| UX & Transparency | 10% |

## Ground Rules

- No web scraping. Provided 10k dataset + public aggregate downloads only.
- Travel time = haversine, with caveat surfaced in the trust layer.
- LLM is reserved for ambiguous residuals, validator reasoning, and user-facing chat. Never bulk-applied to all 10k rows.
- Every aggregate claim shipped to the UI carries a bootstrap CI.
- Every recommendation in the UI carries row-level + step-level citations via MLflow 3.
