# Building a Simple LLM Wiki: Turn Documents into a Searchable Knowledge Base

# What is an LLM Wiki?

An **LLM Wiki** is a knowledge base created by using a **Large Language Model (LLM)** to automatically extract, organize, and structure information from raw documents. Instead of manually writing and maintaining wiki entries, you feed your documents to an LLM that identifies key facts, definitions, and relationships, then stores them in a structured format.

This approach matters because organizations accumulate vast amounts of unstructured text—technical docs, meeting notes, research papers—that are hard to search and maintain. An LLM Wiki solves this by transforming scattered documents into a coherent, queryable knowledge repository.

Think of it like having a diligent research assistant who reads all your documents, extracts the important information, and organizes it into a structured encyclopedia you can search instantly.

# Problem Statement / Use Case Overview

**Problem**: How can we automatically transform raw technical documents into a structured, searchable wiki without manual effort?

**Example scenario**: You have a collection of internal API documentation snippets, and you want to build a knowledge base where developers can quickly look up what each endpoint does, its parameters, and usage examples.

# Input Data

| Item | Detail |
|------|--------|
| API Documentation Snippets | 5 mock documents describing REST endpoints |
| Document Metadata | Title, source file, and timestamps for each document |
| Chunking Configuration | Maximum chunk size (500 characters) with 50-character overlap |
| LLM Prompt Template | Instruction template for extracting structured wiki entries |

# Processing

```mermaid
flowchart TD
    A[Load Raw Documents] --> B[Chunk Documents into Segments]
    B --> C[Send Chunks to LLM for Extraction]
    C --> D[Parse LLM Response into Wiki Entries]
    D --> E[Store Entries in Wiki Structure]
    E --> F[Query Wiki with Natural Language]
    F --> G[Return Relevant Wiki Entries]
```

1. **Load Raw Documents**: Ingest the collection of API documentation snippets into memory
2. **Chunk Documents into Segments**: Split long documents into smaller, LLM-friendly pieces that fit within context windows
3. **Send Chunks to LLM for Extraction**: Process each chunk through an LLM with a structured extraction prompt
4. **Parse LLM Response into Wiki Entries**: Transform the LLM's free-form output into structured wiki data
5. **Store Entries in Wiki Structure**: Organize entries in a searchable dictionary or database
6. **Query Wiki with Natural Language**: Accept user questions and find matching wiki entries
7. **Return Relevant Wiki Entries**: Display the most relevant results based on the query

# Output

```
Wiki Entry Found:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Title: Get User Profile
Endpoint: GET /api/users/{id}
Description: Retrieves a user's profile information by their unique identifier.
Parameters: 
  - id (path, required): The unique user identifier
Returns: User object with id, name, email, and created_at fields
Example: curl https://api.example.com/users/123
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

# Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python 3.9+ |
| LLM Interface | OpenAI API (or mock for this lab) |
| Data Processing | Standard library (json, re) |
| Notebook | Jupyter Notebook |

# Underlying Concepts

- **Chunking**: Splitting long documents into smaller pieces so they fit within an LLM's context window while preserving meaning
- **Structured Extraction**: Using an LLM to pull specific, organized information from unstructured text based on a defined schema
- **Wiki Entry**: A structured record containing title, description, parameters, examples, and metadata for a single concept or endpoint
- **Semantic Search**: Finding relevant information based on meaning rather than just keyword matching
- **Context Window**: The maximum amount of text an LLM can process in a single request

# Pre-requisites

- Basic Python knowledge (variables, functions, loops, dictionaries)
- Familiarity with JSON data structures
- No API keys required for this lab (uses mock LLM responses)
- Jupyter Notebook installed (`pip install notebook`)

# Environment / Dependencies Setup

| Package | Purpose |
|---------|---------|
| jupyter | Running the notebook |
| openai | LLM API client (optional, lab works with mocks) |

Run this command to install dependencies:

```bash
pip install jupyter openai
```
