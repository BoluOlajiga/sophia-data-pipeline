# Sophia: An AI Study Assistant for Nigerian University Aspirants

**A team-built RAG pipeline and AI assistant that mines and structures WAEC & JAMB syllabus content, past questions, and university admission data, to power an AI study assistant for Nigerian students.**

`Python` `BeautifulSoup` `Scrapy` `Databricks` `PySpark` `MongoDB` `RAG` `NLP` `ChatGPT/OpenAI`

---

## The Problem

Every year, millions of Nigerian students preparing for WAEC and JAMB struggle to find syllabus content, past questions, and university admission requirements in one structured, searchable place. The information exists, but it's scattered across dozens of PDFs, forums, and outdated websites, forcing students to piece it together manually.

## What This Project Does

Sophia is a team-built project that collects and structures Nigerian secondary and tertiary education data (WAEC syllabus, JAMB syllabus, past questions, university admission info) into a queryable knowledge base, and layers a ChatGPT/OpenAI-powered retrieval system on top so students can ask questions directly, like "What topics are covered in WAEC Further Maths?" or "What's the cutoff mark for Computer Science at UNILAG?"

**My role: Data Engineering Lead.** I owned the full data pipeline, scraping, transformation, and storage, that the AI layer is built on top of. I also collaborated with the team on the RAG/retrieval layer.

**Current status:**
- ✅ Web scraping pipeline (BeautifulSoup/Scrapy) collecting WAEC/JAMB syllabus, past questions, and university data, **complete**
- ✅ Data cleaning and transformation via PySpark on Databricks, **complete**
- ✅ MongoDB storage layer for structured, queryable records, **complete**
- 🚧 RAG (Retrieval-Augmented Generation) layer, built on top of ChatGPT/OpenAI: in progress as a team effort
- 🚧 Query interface: in progress

My data engineering contribution (scraping, transform, storage) is complete and functional. The RAG/query layer was being built collaboratively with teammates.

*Screenshots of the app coming soon.*

## How It Works

1. **Scraping (`src/scraper.py`)**: Python scrapers built with BeautifulSoup and Scrapy collect raw syllabus documents, past questions, and university admission data from public sources. *(My work.)*
2. **Transform (`src/transform.py`, Databricks)**: Raw scraped data is cleaned, deduplicated, and structured using PySpark jobs on Databricks, normalizing inconsistent formatting across sources into a consistent schema. *(My work.)*
3. **Storage (`src/load_to_mongo.py`)**: Cleaned records are loaded into MongoDB, organized by exam type, subject, and year, enabling fast structured queries. *(My work.)*
4. **RAG layer (team effort)**: Structured content is converted into embeddings for semantic search, and passed as context into ChatGPT/OpenAI's API so the assistant can answer natural language questions directly. This layer was being built collaboratively with teammates alongside the data pipeline above.

See `docs/architecture-diagram.png` for the full data flow.

## Tech Stack

- **Language**: Python
- **Scraping**: BeautifulSoup, Scrapy
- **Processing**: Apache Spark (PySpark), Databricks
- **Storage**: MongoDB
- **AI Layer (in progress)**: Embeddings + vector retrieval for RAG

## What's Next

- Complete the embedding/vector retrieval layer to make the assistant fully queryable
- Add a lightweight query interface so students can test it directly
- Expand coverage beyond WAEC/JAMB to include post-UTME requirements per university
- Add automated tests for the scraping layer to handle source site changes gracefully

## Why This Project

This started from a simple observation: Nigerian students preparing for some of the most important exams of their academic lives don't have a single, reliable, structured source of truth. Sophia was our team's attempt to fix that. My contribution was building the data engineering foundation, the scraping, transformation, and storage layers, that the rest of the app was built on, applying the same practices I use professionally (large-scale scraping, Spark-based ETL, structured storage) to a problem that matters in my own community.

---

*Built by [Bolu Olajiga](https://www.linkedin.com/in/bolu-olajiga) — Senior Data Engineer specializing in large-scale scraping, ETL, and NLP pipelines.*
