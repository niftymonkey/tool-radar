---
name: Qdrant
problem-areas:
  - database
  - ai-agent-infra
ring: assess
ring-reasoning: Free cloud tier (single-node, 0.5 vCPU, 1 GB RAM, 4 GB disk) plus free cloud inference; fully free to self-host under Apache 2.0; self-serve signup; Premium tier adds SSO and a minimum spend requirement alongside usage billing.
summary: "Open-source, Rust-powered vector database built for high-performance similarity search and RAG, with a free cloud tier and top-ranked filtered-search latency in benchmarks."
pricing-note: "Free cloud tier (0.5 vCPU, 1 GB RAM, 4 GB disk); self-hosted always free (Apache 2.0); Cloud Standard usage-billed hourly; Premium has a minimum spend"
source: scraped
discovered-via: t3-sponsors
first-seen: 2026-08-31
last-researched: 2026-11-30
managed: auto
homepage: https://qdrant.tech
pricing: Free cloud tier (0.5 vCPU, 1 GB RAM, 4 GB disk, single-node, includes free cloud inference); self-hosted always free (Apache 2.0); Cloud Standard usage-billed hourly by vCPU/RAM/disk; Premium adds a minimum spend; Hybrid/Private Cloud by quote
---

# Qdrant

**What it is:** An open-source, Rust-powered vector database built for high-performance similarity search and retrieval-augmented generation (RAG).

**Problem it solves:** Storing and querying embedding vectors at production speed without the cost and lock-in of a managed-only vendor.

**When I'd reach for it:**
- Building a RAG or semantic search feature where I need low latency (sub-5ms p50 in standard benchmarks) on a budget
- Self-hosting on a small VPS to avoid per-vector cloud costs at 1M+ vector scale (actual resource needs depend on dimensions, payload size, index settings, and quantization)
- Needing hybrid dense + sparse (BM25) search in a single collection

**When I wouldn't:**
- When I want the simplest possible managed vector DB and don't want to tune index parameters — Pinecone serverless trades tuning control for zero-ops
- When I'm already on a Postgres stack — pgvector may be good enough and eliminates a separate service

**Pricing posture:** Self-hosting is always free; Cloud free tier is a single-node cluster (0.5 vCPU, 1 GB RAM, 4 GB disk) with free inference; paid Cloud is usage-billed hourly by compute/storage with no published per-unit rate, so cost projections require the pricing calculator; Premium adds a minimum spend requirement.

**Reality check:** Community and blog benchmarks consistently rank Qdrant's Rust core at the top of filtered vector search latency; independent results vary significantly by test setup, dataset dimensions, recall target, and concurrency — treat published p50 numbers as directional. Cloud free tier specs updated (confirmed 1 GB RAM, 4 GB disk). New deployment options include Edge (Beta) and Serverless (Waitlist) alongside Managed, Hybrid, and Private Cloud. The free tier now includes native cloud inference, removing the need to bring an external embedding model for quick evaluation. Note: self-hosted Qdrant is not secure by default — production deployments require authentication, TLS, and network controls. Cloud pricing opacity (no published $/GB rates) is the main friction when estimating cost.

**Links:**
- [Homepage](https://qdrant.tech)
- [Docs](https://qdrant.tech/documentation/)
- [GitHub](https://github.com/qdrant/qdrant)
- [Benchmarks](https://qdrant.tech/benchmarks/)

**Last researched:** 2026-11-30
