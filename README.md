<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge Vector Database Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Vector-Database/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Edge Vector Database

> **Curated Directory of Edge Vector Databases, Serverless Vector Search Engines, Embedded ANN Libraries & Edge RAG Storage (SaaS & Open-Source)**  
> *Focused on Low-Latency Vector Search, HNSW / DiskANN Indexing, Hybrid Lexical-Semantic Retrieval & AI Agent Memory*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge Vector Databases**. These engines store, index, and query high-dimensional dense and sparse vector embeddings directly at the network edge, inside serverless isolates, or embedded in local edge devices—powering low-latency **Retrieval-Augmented Generation (RAG)**, **semantic search**, **multimodal recommendations**, and **AI agent memory** using HNSW, DiskANN, IVF-PQ, and binary quantization.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🚀 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global vector database market is estimated at **$3.5 billion – $3.7 billion in 2026** (up from ~$2.5B in 2025) and is projected to grow at a **23%–27% CAGR** toward $7B–$10B+ by the early 2030s, fueled by enterprise RAG, semantic search, and agentic AI memory. The sector is **moderately to highly fragmented**—split between purpose-built vector engines (e.g., Pinecone, Qdrant, Milvus, Weaviate), relational/search extensions (e.g., `pgvector`, OpenSearch), and hyperscaler offerings—with no single winner-take-all player as different latency, scale, and edge deployment workloads demand distinct architectures.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (estimated valuation / revenue, descending).*

| Platform | Description | Company Size (Valuation / Revenue) | Starting Paid Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Vectorize](https://cloudflare.com)** | Globally distributed vector database integrated directly with Cloudflare Workers and Workers AI for low-latency semantic search, recommendations, and edge RAG across 300+ cities. | **~$40B+ Market Cap** (~$1.6B+ annual revenue) | **$5/month** (Workers Paid plan; includes 50M queried & 10M stored dimensions/mo) | **Free Forever (Workers Free):** 30M queried vector dimensions/mo, 5M stored dimensions, 100 indexes. |
| **[Neon & Supabase (Managed pgvector)](https://supabase.com)** | Serverless and developer-first cloud PostgreSQL platforms combining ACID relational data with `pgvector` HNSW/IVFFlat vector indexing and hybrid SQL + semantic queries. | **~$2B+ Valuation** (Supabase ~$2B+; Neon ~$1B acquisition) | **Supabase Pro:** $25/mo; **Neon Launch:** $0.106/CU-hr + $0.35/GB-mo | **Free Forever:** **Supabase:** 500 MB DB, 2 projects (pauses after 1 wk idle); **Neon:** 1 GB storage, 100 CU-hrs/mo. |
| **[Pinecone](https://pinecone.io)** | Fully managed, serverless cloud vector database engineered for high-scale production AI search with separation of storage and compute, metadata filtering, and hybrid sparse-dense indexes. | **$750M Valuation** (~$14M–$26M est. ARR) | **$50/month** minimum (Standard Plan; then $0.33/GB storage, $4/1M writes, $16/1M reads) | **Free Forever (Starter):** 2 GB storage (~300K 1536-dim vectors), 2M write units/mo, 1M read units/mo, 5 indexes. |
| **[LanceDB Cloud](https://lancedb.com)** | Serverless multimodal lakehouse and vector database built on the open-source Lance columnar format providing low-latency ANN search directly over object storage. | **~$250M–$500M Valuation** (~$98.5M total funding) | **~$16–$50/month** (legacy usage-based tiers; current cloud/BYOC is custom-scoped) | **Free Trial / OSS:** Previously $100 free trial credits; **LanceDB OSS** is free forever with no limits. |
| **[Zilliz Cloud (Managed Milvus)](https://zilliz.com)** | Fully managed cloud-native vector database built by the creators of Milvus delivering billion-scale GPU/CPU vector indexing, tiered storage, and enterprise RBAC. | **~$100M–$500M Valuation** (~$16M–$49M est. ARR) | **~$4/1M vCUs** (Serverless) or **$126/month** (Dedicated Standard starting tier) | **Free Forever (Free Tier):** 5 GB storage, 2.5M vCUs/mo, up to 5 collections. |
| **[Weaviate Cloud (WCD)](https://weaviate.io)** | Managed AI-native vector database service offering hybrid BM25 + vector search, multi-tenancy, generative search modules, and automated HNSW index tuning. | **~$200M Valuation** (~$12M–$27M est. ARR) | **$45/month** minimum (Flex Plan; scales by vector dimensions & storage) | **Free Forever (Sandbox):** 1 database, 100,000 objects, 1 GB RAM, 10 GB disk, 1 collection (up to 3 tenants). |
| **[Turbopuffer](https://turbopuffer.com)** | Fast, serverless vector and full-text search engine built from the ground up on cloud object storage (S3) for ultra-low-cost, high-scale multi-tenant workloads. | **~$100M est. ARR** (Seed / Venture-backed) | **$16/month** minimum (Launch Plan; metered on logical bytes stored, writes, & queries) | **No Free Tier:** Requires Launch Plan ($16/month minimum). |
| **[Qdrant Cloud](https://qdrant.tech)** | Managed cloud deployment of the Rust-powered Qdrant vector search engine featuring distributed clustering, payload filtering, binary/scalar quantization, and hybrid search. | **~$88M Total Funding** (~$3M–$14M est. ARR) | **~$0.014/hr (~$10/month)** for smallest paid cluster (resource-based on CPU/RAM/disk) | **Free Forever (Free Tier):** 1 GB RAM, 0.5 vCPU, 4 GB disk (~1M 768-dim vectors); suspends after 1 week of inactivity. |
| **[Chroma Cloud](https://trychroma.com)** | Managed serverless version of the developer-favorite open-source AI-native embedding database designed for rapid RAG prototyping and multi-tenant applications. | **$75M Valuation** ($18M total funding) | **Pay-as-you-go** after starter credits (billed per write, read, and GB stored) | **Free Starter Credits:** $0/mo base with **$5 in free credits** upon signup (up to 5M records/collection). |
| **[Upstash Vector](https://upstash.com)** | Serverless, HTTP-based vector database designed specifically for edge runtimes (Cloudflare Workers, Vercel Edge, Deno) with DiskANN indexing and pay-per-request pricing. | **~$12M Total Funding** (>$1M est. ARR) | **$0.40 per 100K requests** + **$0.25/GB-mo** storage (Pay-As-You-Go) | **Free Forever:** 1 database, 10,000 requests/day, 200M total dimensions (~260K 768-dim vectors), 1 GB storage. |

---

## 🚀 Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Meilisearch (`meilisearch/meilisearch`)](https://github.com/meilisearch/meilisearch)** [![GitHub_Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  Lightning-fast open-source search engine written in Rust offering typo-tolerant full-text search combined with hybrid semantic vector search out of the box.

- **[Milvus (`milvus-io/milvus`)](https://github.com/milvus-io/milvus)** [![GitHub_Stars](https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white)](https://github.com/milvus-io/milvus/stargazers)  
  Cloud-native, distributed open-source vector database built for billion-scale AI applications with hardware-accelerated indexes (HNSW, DiskANN, IVF, GPU_CAGRA) and Milvus Lite for embedded edge use.

- **[FAISS (`facebookresearch/faiss`)](https://github.com/facebookresearch/faiss)** [![GitHub_Stars](https://img.shields.io/github/stars/facebookresearch/faiss?style=social&color=white)](https://github.com/facebookresearch/faiss/stargazers)  
  Meta AI's foundational open-source C++/Python library for efficient similarity search and clustering of dense vectors, supporting CPU and GPU acceleration.

- **[SCaNN (`google-research/google-research`)](https://github.com/google-research/google-research)** [![GitHub_Stars](https://img.shields.io/github/stars/google-research/google-research?style=social&color=white)](https://github.com/google-research/google-research/stargazers)  
  High-efficiency open-source Anisotropic Vector Quantization library from Google Research for maximum inner-product search at scale.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  Flagship open-source vector similarity search engine written in Rust offering rich JSON payload filtering, binary/product quantization, sparse vectors, and single-binary edge or clustered deployment.

- **[Chroma (`chroma-core/chroma`)](https://github.com/chroma-core/chroma)** [![GitHub_Stars](https://img.shields.io/github/stars/chroma-core/chroma?style=social&color=white)](https://github.com/chroma-core/chroma/stargazers)  
  Popular open-source AI-native embedding database offering an intuitive Python/JS developer experience, embedded local persistence, and client-server deployment modes.

- **[Typesense (`typesense/typesense`)](https://github.com/typesense/typesense)** [![GitHub_Stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  Fast, memory-first open-source search engine written in C++ supporting native vector search, hybrid lexical-semantic ranking, and geo-distributed clustering.

- **[pgvector (`pgvector/pgvector`)](https://github.com/pgvector/pgvector)** [![GitHub_Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  Industry-standard open-source vector similarity search extension for PostgreSQL supporting exact and approximate nearest neighbor search (HNSW, IVFFlat), half-precision vectors, and binary quantization.

- **[Weaviate (`weaviate/weaviate`)](https://github.com/weaviate/weaviate)** [![GitHub_Stars](https://img.shields.io/github/stars/weaviate/weaviate?style=social&color=white)](https://github.com/weaviate/weaviate/stargazers)  
  Open-source, AI-native vector database written in Go featuring hybrid BM25 + dense vector search, dynamic HNSW/flat quantization, and GraphQL/gRPC/REST APIs.

- **[Annoy (`spotify/annoy`)](https://github.com/spotify/annoy)** [![GitHub_Stars](https://img.shields.io/github/stars/spotify/annoy?style=social&color=white)](https://github.com/spotify/annoy/stargazers)  
  Lightweight C++/Python library by Spotify for approximate nearest neighbors using memory-mapped files, ideal for read-only edge deployments.

- **[LanceDB (`lancedb/lancedb`)](https://github.com/lancedb/lancedb)** [![GitHub_Stars](https://img.shields.io/github/stars/lancedb/lancedb?style=social&color=white)](https://github.com/lancedb/lancedb/stargazers)  
  Zero-server, embedded open-source vector database written in Rust on top of the Apache Arrow-based Lance format—ideal for edge devices, laptops, and serverless functions reading straight from disk or S3.

- **[Orama (`oramasearch/orama`)](https://github.com/oramasearch/orama)** [![GitHub_Stars](https://img.shields.io/github/stars/oramasearch/orama?style=social&color=white)](https://github.com/oramasearch/orama/stargazers)  
  Zero-dependency, <2KB open-source full-text, vector, and hybrid search engine written in TypeScript running natively inside web browsers, Cloudflare Workers, Deno, and Node.js.

- **[sqlite-vec (`asg017/sqlite-vec`)](https://github.com/asg017/sqlite-vec)** [![GitHub_Stars](https://img.shields.io/github/stars/asg017/sqlite-vec?style=social&color=white)](https://github.com/asg017/sqlite-vec/stargazers)  
  Extremely small, fast SQLite vector search extension written in pure C with no dependencies—runs anywhere SQLite runs (browsers, mobile, edge workers).

- **[Vespa (`vespa-engine/vespa`)](https://github.com/vespa-engine/vespa)** [![GitHub_Stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  Open-source big data serving engine for low-latency vector search, tensor evaluation, and hybrid ranking at scale.

- **[hnswlib (`nmslib/hnswlib`)](https://github.com/nmslib/hnswlib)** [![GitHub_Stars](https://img.shields.io/github/stars/nmslib/hnswlib?style=social&color=white)](https://github.com/nmslib/hnswlib/stargazers)  
  Header-only C++/Python library implementing fast Hierarchical Navigable Small World (HNSW) graphs for approximate nearest neighbor search.

- **[Marqo (`marqo-ai/marqo`)](https://github.com/marqo-ai/marqo)** [![GitHub_Stars](https://img.shields.io/github/stars/marqo-ai/marqo?style=social&color=white)](https://github.com/marqo-ai/marqo/stargazers)  
  End-to-end open-source tensor search engine written in Python and Rust that integrates embedding generation (text, image, multimodal) and HNSW vector indexing behind a single API.

- **[USearch (`unum-cloud/usearch`)](https://github.com/unum-cloud/usearch)** [![GitHub_Stars](https://img.shields.io/github/stars/unum-cloud/usearch?style=social&color=white)](https://github.com/unum-cloud/usearch/stargazers)  
  Single-file, smaller & faster HNSW vector search engine written in C++11 with bindings for Rust, Python, JS, Go, and WebAssembly.

- **[pgvectorscale (`timescale/pgvectorscale`)](https://github.com/timescale/pgvectorscale)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/pgvectorscale?style=social&color=white)](https://github.com/timescale/pgvectorscale/stargazers)  
  Open-source Rust extension complementing `pgvector` with StreamingDiskANN indexing and Statistical Binary Quantization (SBQ) for high-performance, low-memory vector search in PostgreSQL.

- **[VectorChord (`tensorchord/VectorChord`)](https://github.com/tensorchord/VectorChord)** [![GitHub_Stars](https://img.shields.io/github/stars/tensorchord/VectorChord?style=social&color=white)](https://github.com/tensorchord/VectorChord/stargazers)  
  Open-source PostgreSQL extension storing high-dimensional vectors on disk with RaBitQ quantization for cost-effective large-scale search.

- **[Voy (`tantaraio/voy`)](https://github.com/tantaraio/voy)** [![GitHub_Stars](https://img.shields.io/github/stars/tantaraio/voy?style=social&color=white)](https://github.com/tantaraio/voy/stargazers)  
  Tiny, fast WebAssembly semantic vector search engine written in Rust designed specifically for edge workers and client-side browser RAG.

- **[DuckDB VSS (`duckdb/duckdb-vss`)](https://github.com/duckdb/duckdb-vss)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb-vss?style=social&color=white)](https://github.com/duckdb/duckdb-vss/stargazers)  
  Vector Similarity Search extension for DuckDB adding HNSW indexing to in-process analytical SQL queries.

- **[OpenSearch k-NN (`opensearch-project/k-NN`)](https://github.com/opensearch-project/k-NN)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/k-NN?style=social&color=white)](https://github.com/opensearch-project/k-NN/stargazers)  
  Apache 2.0-licensed open-source vector search engine plugin for OpenSearch integrating FAISS, NMSLIB, and Lucene HNSW engines for enterprise hybrid search.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉 Please open a Pull Request to add or update entries. Keep descriptions factual, include accurate pricing/star details, and link to official sites or repositories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Vector-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Vector-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Vector Database**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it
- 🍴 **Fork** it to customize your own stack
- 📢 **Share** it with fellow AI engineers & edge developers
- ☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
