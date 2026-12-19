# Awesome-Edge-Vector-Database

## Top Edge Vector Database Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Low-Latency Vector Search, Embedded & Serverless Vector Engines, HNSW/DiskANN Indexing, Hybrid Lexical-Semantic Retrieval & Edge RAG Storage*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Vector Databases**. These engines store, index, and query high-dimensional dense and sparse vector embeddings directly at the network edge, inside serverless isolates, or embedded in local edge devices—powering low-latency Retrieval-Augmented Generation (RAG), semantic search, multimodal recommendation engines, and agent memory using HNSW, DiskANN, IVF-PQ, and binary quantization.



**Examples** include Cloudflare Vectorize, Pinecone, Qdrant Cloud, Weaviate Cloud, Milvus (Zilliz Cloud), Chroma Cloud, Turbopuffer, LanceDB, pgvector (Neon/Supabase), and Upstash Vector (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput Rust/C++ vector databases (Qdrant, Milvus, Weaviate, Chroma), zero-server embedded edge vector engines (LanceDB, DuckDB VSS, sqlite-vec, USearch, FAISS, hnswlib), and PostgreSQL/Redis vector extensions — ideal for AI engineers, edge compute developers, RAG architects, and embedded ML builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Paid Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Vectorize](https://cloudflare.com)** | Globally distributed vector database integrated directly with Cloudflare Workers and Workers AI for low-latency semantic search, recommendations, and edge RAG across 300+ cities. | **$5/month** (Workers Paid plan; includes 50M queried & 10M stored dimensions/mo) | **Free Forever (Workers Free):** 30M queried vector dimensions/mo, 5M stored dimensions, 100 indexes. |
| **[Pinecone](https://pinecone.io)** | Fully managed, serverless cloud vector database engineered for high-scale production AI search with separation of storage and compute, metadata filtering, and hybrid sparse-dense indexes. | **$50/month** minimum (Standard Plan; then $0.33/GB storage, $4/1M writes, $16/1M reads) | **Free Forever (Starter):** 2 GB storage (~300K 1536-dim vectors), 2M write units/mo, 1M read units/mo, 5 indexes. |
| **[Qdrant Cloud](https://qdrant.tech)** | Managed cloud deployment of the Rust-powered Qdrant vector search engine featuring distributed clustering, payload filtering, binary/scalar quantization, and hybrid search. | **~$0.014/hr (~$10/month)** for smallest paid cluster (resource-based on CPU/RAM/disk) | **Free Forever (Free Tier):** 1 GB RAM, 0.5 vCPU, 4 GB disk (~1M 768-dim vectors); suspends after 1 week of inactivity. |
| **[Weaviate Cloud (WCD)](https://weaviate.io)** | Managed AI-native vector database service offering hybrid BM25 + vector search, multi-tenancy, generative search modules, and automated HNSW index tuning. | **$45/month** minimum (Flex Plan; scales by vector dimensions & storage) | **Free Forever (Sandbox):** 1 database, 100,000 objects, 1 GB RAM, 10 GB disk, 1 collection (up to 3 tenants). |
| **[Zilliz Cloud (Managed Milvus)](https://zilliz.com)** | Fully managed cloud-native vector database built by the creators of Milvus delivering billion-scale GPU/CPU vector indexing, tiered storage, and enterprise RBAC. | **~$4/1M vCUs** (Serverless) or **$126/month** (Dedicated Standard starting tier) | **Free Forever (Free Tier):** 5 GB storage, 2.5M vCUs/mo, up to 5 collections. |
| **[Chroma Cloud](https://trychroma.com)** | Managed serverless version of the developer-favorite open-source AI-native embedding database designed for rapid RAG prototyping and multi-tenant applications. | **Pay-as-you-go** after starter credits (billed per write, read, and GB stored) | **Free Starter Credits:** $0/mo base with **$5 in free credits** upon signup (up to 5M records/collection). |
| **[Turbopuffer](https://turbopuffer.com)** | Fast, serverless vector and full-text search engine built from the ground up on cloud object storage (S3) for ultra-low-cost, high-scale multi-tenant workloads. | **$16/month** minimum (Launch Plan; metered on logical bytes stored, writes, & queries) | **No Free Tier:** Requires Launch Plan ($16/month minimum). |
| **[LanceDB Cloud](https://lancedb.com)** | Serverless multimodal lakehouse and vector database built on the open-source Lance columnar format providing low-latency ANN search directly over object storage. | **~$16–$50/month** (legacy usage-based tiers; current cloud/BYOC is custom-scoped) | **Free Trial / OSS:** Previously $100 free trial credits; **LanceDB OSS** is free forever with no limits. |
| **[Neon & Supabase (Managed pgvector)](https://supabase.com)** | Serverless and developer-first cloud PostgreSQL platforms combining ACID relational data with `pgvector` HNSW/IVFFlat vector indexing and hybrid SQL + semantic queries. | **Supabase Pro:** $25/mo; **Neon Launch:** $0.106/CU-hr + $0.35/GB-mo | **Free Forever:** **Supabase:** 500 MB DB, 2 projects (pauses after 1 wk idle); **Neon:** 1 GB storage, 100 CU-hrs/mo. |
| **[Upstash Vector](https://upstash.com)** | Serverless, HTTP-based vector database designed specifically for edge runtimes (Cloudflare Workers, Vercel Edge, Deno) with DiskANN indexing and pay-per-request pricing. | **$0.40 per 100K requests** + **$0.25/GB-mo** storage (Pay-As-You-Go) | **Free Forever:** 1 database, 10,000 requests/day, 200M total dimensions (~260K 768-dim vectors), 1 GB storage. |



## Open-Source GitHub Projects



- **[Qdrant (`qdrant/qdrant`)](https://github.com)**  

  Flagship open-source vector similarity search engine written in Rust offering rich JSON payload filtering, binary/product quantization, sparse vectors, and single-binary edge or clustered deployment.



- **[Milvus (`milvus-io/milvus`)](https://github.com)**  

  Cloud-native, distributed open-source vector database built for billion-scale AI applications with hardware-accelerated indexes (HNSW, DiskANN, IVF, GPU_CAGRA) and Milvus Lite for embedded edge use.



- **[Weaviate (`weaviate/weaviate`)](https://github.com)**  

  Open-source, AI-native vector database written in Go featuring hybrid BM25 + dense vector search, dynamic HNSW/flat quantization, and GraphQL/gRPC/REST APIs.



- **[Chroma (`chroma-core/chroma`)](https://github.com)**  

  Popular open-source AI-native embedding database offering an intuitive Python/JS developer experience, embedded local persistence, and client-server deployment modes.



- **[LanceDB (`lancedb/lancedb`)](https://github.com)**  

  Zero-server, embedded open-source vector database written in Rust on top of the Apache Arrow-based Lance format—ideal for edge devices, laptops, and serverless functions reading straight from disk or S3.



- **[pgvector (`pgvector/pgvector`)](https://github.com)**  

  Industry-standard open-source vector similarity search extension for PostgreSQL supporting exact and approximate nearest neighbor search (HNSW, IVFFlat), half-precision vectors, and binary quantization.



- **[pgvectorscale (Timescale)](https://github.com)**  

  Open-source Rust extension complementing `pgvector` with StreamingDiskANN indexing and Statistical Binary Quantization (SBQ) for high-performance, low-memory vector search in PostgreSQL.



- **[USearch (`unum-cloud/USearch`)](https://github.com)**  

  Ultra-fast, single-file open-source vector search and clustering engine written in C++11 with bindings across Python, Rust, Go, JS, C#, and Java—engineered for memory-mapped edge execution.



- **[sqlite-vec (`asg017/sqlite-vec`)](https://github.com)**  

  Zero-dependency, pure-C open-source vector search extension for SQLite running anywhere SQLite runs—including edge workers, mobile apps, browsers (Wasm), and embedded Linux devices.



- **[DuckDB VSS (`duckdb/duckdb-vss`)](https://github.com)**  

  Official open-source Vector Similarity Search extension for DuckDB adding HNSW indexing and array distance functions directly inside analytical SQL pipelines and edge nodes.



- **[FAISS (Meta Research)](https://github.com)**  

  Foundational, battle-tested open-source C++/CUDA library developed by Meta for efficient similarity search and clustering of dense vectors at massive scale.



- **[hnswlib](https://github.com)**  

  Header-only, ultra-fast open-source C++ implementation of Hierarchical Navigable Small World (HNSW) graphs powering dozens of production vector engines and edge Python libraries.



- **[DiskANN (Microsoft Research)](https://github.com)**  

  Open-source suite of scalable graph-based vector indexing algorithms engineered to serve billion-point vector search directly from NVMe SSDs with minimal RAM footprint.



- **[Valkey / Redis Vector Search (`valkey-io/valkey-search`)](https://github.com)**  

  Open-source, ultra-low-latency in-memory vector similarity module for Valkey supporting HNSW and flat indexing alongside real-time key-value caching at the edge.



- **[Vespa](https://github.com)**  

  Enterprise-grade open-source big data serving engine uniting real-time tensor/vector ANN search, lexical BM25 ranking, and ML model inference in a single distributed system.



- **[Marqo](https://github.com)**  

  End-to-end open-source tensor search engine written in Python and Rust that integrates embedding generation (text, image, multimodal) and HNSW vector indexing behind a single API.



- **[Meilisearch](https://github.com)**  

  Lightning-fast open-source search engine written in Rust offering typo-tolerant full-text search combined with hybrid semantic vector search out of the box.



- **[Typesense](https://github.com)**  

  Fast, memory-first open-source search engine written in C++ supporting native vector search, hybrid lexical-semantic ranking, and geo-distributed clustering.



- **[OpenSearch (k-NN Plugin)](https://github.com)**  

  Apache 2.0-licensed open-source vector search engine plugin for OpenSearch integrating FAISS, NMSLIB, and Lucene HNSW engines for enterprise hybrid search.



- **[Orama (`oramasearch/orama`)](https://github.com)**  

  Zero-dependency, <2KB open-source full-text, vector, and hybrid search engine written in TypeScript running natively inside web browsers, Cloudflare Workers, Deno, and Node.js.



### Additional Strong Open-Source Options



- **[Voy (`tantaraio/voy`)](https://github.com)** — Tiny, fast WebAssembly semantic vector search engine written in Rust designed specifically for edge workers and client-side browser RAG.

- **[SCaNN (Google Research)](https://github.com)** — High-efficiency open-source Anisotropic Vector Quantization library for maximum inner-product search at scale.

- **[VectorChord (`tensorchord/VectorChord`)](https://github.com)** — Open-source PostgreSQL extension storing high-dimensional vectors on disk with RaBitQ quantization for cost-effective large-scale search.
