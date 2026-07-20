# 1. Lab Title

## LLM Wiki: Build a Searchable Knowledge Base from Documents

# What is an LLM Wiki?

An **LLM Wiki** is a knowledge base created by using a **Large Language Model (LLM)** to automatically extract, organize, and structure information from raw documents. Instead of manually writing and maintaining wiki entries, you feed your documents to an LLM that identifies key facts, definitions, and relationships, then stores them in a structured format.

This approach matters because organizations accumulate vast amounts of unstructured text—technical docs, meeting notes, research papers—that are hard to search and maintain. An **LLM Wiki** solves this by transforming scattered documents into a coherent, queryable knowledge repository. The LLM acts as an intelligent extraction engine, understanding context and meaning rather than just pattern matching.

Think of it like having a diligent research assistant who reads all your documents, extracts the important information, and organizes it into a structured encyclopedia you can search instantly.

# 2. Problem Statement / Use Case Overview

How can we automatically transform raw technical documents into a structured, searchable wiki without manual effort?

One concrete example: you have a collection of internal API documentation snippets, and you want to build a knowledge base where developers can quickly look up what each endpoint does, its parameters, and usage examples. The LLM reads each document, extracts the relevant details, and creates structured wiki entries that can be searched and queried.

# 3. Input Data

| Item | Detail |
| --- | --- |
| API Documentation Snippets | 5 mock documents describing REST endpoints |
| Document Metadata | Title, source file, and timestamps for each document |
| Chunking Configuration | Maximum chunk size (500 characters) with 50-character overlap |
| AWS Bedrock Credentials | Access Key ID, Secret Access Key, and Region — required to authenticate requests to the Claude model on AWS Bedrock |

# 4. Processing

```
Load Raw Documents
    │
    ▼
Chunk Documents into Segments
    │
    ▼
Send Chunks to LLM (AWS Bedrock) for Extraction
    │
    ▼
Parse LLM Response into Wiki Entries
    │
    ▼
Store Entries in Wiki Structure
    │
    ▼
Query Wiki with Natural Language
    │
    ▼
Return Relevant Wiki Entries
```

1. **Load Raw Documents**: Ingest the collection of API documentation snippets into memory
2. **Chunk Documents into Segments**: Split long documents into smaller, LLM-friendly pieces that fit within context windows
3. **Send Chunks to LLM for Extraction**: Process each chunk through Claude on AWS Bedrock with a structured extraction prompt
4. **Parse LLM Response into Wiki Entries**: Transform the LLM's free-form output into structured wiki data
5. **Store Entries in Wiki Structure**: Organize entries in a searchable dictionary
6. **Query Wiki with Natural Language**: Accept user questions and find matching wiki entries
7. **Return Relevant Wiki Entries**: Display the most relevant results based on the query

# 5. Output

A structured wiki entry extracted from a document by the LLM:

> **Title**: Get User Profile
> **Endpoint**: GET /api/users/{id}
> **Description**: Retrieves a user's profile information by their unique identifier.
> **Parameters**: id (path, required) — The unique user identifier
> **Example**: curl https://api.example.com/users/123

# 6. Tech Stack

| Layer | Technology |
| --- | --- |
| LLM | Anthropic Claude Sonnet on AWS Bedrock |
| Language | Python 3.11 |
| AWS SDK | `boto3` for Bedrock runtime |
| Data Processing | Standard library (`json`, `re`) |
| Runtime | Jupyter Notebook |

# 7. Underlying Concepts

- **Context Window** — The maximum amount of text an LLM can process in a single request.
- **Chunking** — Splitting long documents into smaller pieces so they fit within an LLM's context window while preserving meaning.
- **Structured Extraction** — Using an LLM to pull specific, organized information from unstructured text based on a defined schema.
- **Wiki Entry** — A structured record containing title, description, parameters, examples, and metadata for a single concept or endpoint.
- **Semantic Search** — Finding relevant information based on meaning rather than just keyword matching.

# 8. Pre-requisites

- Basic Python knowledge (variables, functions, loops, dictionaries)
- Familiarity with JSON data structures
- **AWS Bedrock credentials** (Access Key ID, Secret Access Key, and Region) — provided in the lab environment
- High-level understanding of what an LLM is and what a "context window" means

# 9. Environment / Dependencies Setup

| Package | Purpose |
| --- | --- |
| `boto3` | AWS SDK for Python — used to connect to the Bedrock runtime |
| `langchain-aws` | LangChain integration for AWS Bedrock models |
| `jupyter` | Running the notebook |

Run this cell first — it only needs to be run once per session.

```bash
pip install boto3 langchain-aws jupyter
```

### Set up your AWS Bedrock Credentials

To communicate with the Claude model on AWS Bedrock, you need your AWS credentials. Paste them into the cell below:

- **Access Key ID**
- **Secret Access Key**
- **Region**

The cell creates a `boto3` Bedrock Runtime client that will be used for all LLM calls.
