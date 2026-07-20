# 1. Lab Title

## LLM Wiki: Build a Searchable Knowledge Base from Documents

# What is an LLM Wiki?

An **LLM Wiki** is a knowledge base created by using a **Large Language Model (LLM)** to automatically extract, organize, and structure information from raw documents. Instead of manually writing and maintaining wiki entries, you feed your documents to an LLM that identifies key facts, definitions, and relationships, then stores them in a structured format.

This approach matters because organizations accumulate vast amounts of unstructured text—technical docs, meeting notes, research papers—that are hard to search and maintain. An **LLM Wiki** solves this by transforming scattered documents into a coherent, queryable knowledge repository. The LLM acts as an intelligent extraction engine, understanding context and meaning rather than just pattern matching.

Think of it like having a diligent research assistant who reads all your documents, extracts the important information, and organizes it into a structured encyclopedia you can search instantly.

# 2. Problem Statement / Use Case Overview

How can we automatically transform raw technical documents into a structured, searchable wiki without manual effort?

The pipeline works in three stages:

1. **Chunk documents** — Split raw documentation into smaller pieces that fit within the LLM's context window.
2. **Extract with LLM** — Send each chunk to Claude on AWS Bedrock with a structured prompt to extract wiki entries.
3. **Store and query** — Organize extracted entries into a searchable dictionary and query by keyword.

This is especially useful for:
- API documentation
- Internal knowledge bases
- Technical runbooks and playbooks
- Any structured text where you want fast, searchable answers

# 3. Input Data

| Item | Detail |
|------|--------|
| API Documentation Snippets | 5 mock documents describing REST endpoints |
| Document Metadata | Title and content for each document |
| Chunking Configuration | Maximum chunk size (500 characters) with 50-character overlap |
| AWS Bedrock Credentials | Access Key ID, Secret Access Key, and Region — required to authenticate requests to the Claude model on AWS Bedrock |

# 4. Processing

### Overall Workflow

```mermaid
flowchart TD
    A(["User has raw documents"]) --> B["Load documents into memory"]
    B --> C["Chunk documents into\nsmaller segments"]
    C --> D["Send chunks to LLM\n(AWS Bedrock Claude)"]
    D --> E["Parse LLM response\ninto wiki entries"]
    E --> F["Store entries in\nsearchable dictionary"]
    F --> G(["Query wiki by keyword"])

    style A fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style B fill:#f5f5f5,stroke:#616161,color:#212121
    style C fill:#f5f5f5,stroke:#616161,color:#212121
    style D fill:#fff3e0,stroke:#e65100,color:#bf360c
    style E fill:#fff3e0,stroke:#e65100,color:#bf360c
    style F fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style G fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

### How LLM Extraction Works

```mermaid
flowchart LR
    A["Raw document\nchunk"] --> B["Extraction prompt\n(with JSON schema)"]
    B --> C["Claude on\nAWS Bedrock"]
    C --> D["Structured JSON\nresponse"]
    D --> E["Wiki entry\nwith title,\ndescription,\nparameters"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style B fill:#f5f5f5,stroke:#616161,color:#212121
    style C fill:#fff3e0,stroke:#e65100,color:#bf360c
    style D fill:#f5f5f5,stroke:#616161,color:#212121
    style E fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

1. **Load documents** — Read API documentation snippets into a list of dictionaries with title and content.
2. **Chunk documents** — Split long documents into overlapping segments (max 500 chars) so they fit within the LLM's context window.
3. **Extract with LLM** — Send each chunk to Claude with a prompt asking for structured JSON output (title, endpoint, description, parameters, example).
4. **Parse response** — Parse the LLM's JSON response and handle cases where the LLM returns invalid JSON or the chunk doesn't contain API info.
5. **Store entries** — Organize valid wiki entries in a dictionary keyed by title, deduplicating as we go.
6. **Query wiki** — Search the wiki by matching keywords against title, description, and endpoint fields.

# 5. Output

A structured wiki entry extracted from a document by the LLM:

> **Title**: Get User Profile
> **Endpoint**: GET /api/users/{id}
> **Description**: Retrieves a user's profile information by their unique identifier.
> **Parameters**: id (path, required) — The unique user identifier
> **Example**: curl https://api.example.com/users/123

# 6. Tech Stack

| Layer | Technology |
|------|------------|
| LLM | Anthropic Claude Sonnet on AWS Bedrock |
| Language | Python 3.11 |
| AWS SDK | `boto3` for Bedrock runtime |
| LangChain | `langchain-aws` for LLM integration |
| Data Processing | Standard library (`json`, `re`) |
| Runtime | Jupyter Notebook |

# 7. Underlying Concepts

- **Context Window** — The maximum amount of text an LLM can process in a single request.
- **Chunking** — Splitting long documents into smaller pieces so they fit within an LLM's context window while preserving meaning.
- **Structured Extraction** — Using an LLM to pull specific, organized information from unstructured text based on a defined schema.
- **Wiki Entry** — A structured record containing title, description, parameters, examples, and metadata for a single concept or endpoint.

# 8. Pre-requisites

- Basic Python knowledge (variables, functions, loops, dictionaries)
- Familiarity with JSON data structures
- **AWS Bedrock credentials** (Access Key ID, Secret Access Key, and Region) — provided in the lab environment
- High-level understanding of what an LLM is and what a "context window" means

# 9. Environment / Dependencies Setup

| Package | Purpose |
|---------|---------|
| `boto3` | AWS SDK for Python — used to connect to the Bedrock runtime |
| `langchain-aws` | LangChain integration for AWS Bedrock models |
| `jupyter` | Running the notebook |

Run this cell first — it only needs to be run once per session.

```python
!pip install -q boto3 langchain-aws
```

## Import Libraries

```python
import json
import boto3
from langchain_aws import ChatBedrockConverse
```

## Set Up AWS Bedrock Credentials

Paste your AWS Bedrock credentials below. The cell creates a `boto3` Bedrock Runtime client that will be used for all LLM calls.

```python
ACCESS_KEY_ID = "Your Access Key ID"
SECRET_ACCESS_KEY = "Your Secret Access Key"
REGION = "Your Region"

bedrock_client = boto3.client(
    service_name="bedrock-runtime",
    region_name=REGION,
    aws_access_key_id=ACCESS_KEY_ID,
    aws_secret_access_key=SECRET_ACCESS_KEY
)

llm = ChatBedrockConverse(
    client=bedrock_client,
    model_id="anthropic.claude-sonnet-4-20250514-v1:0",
    temperature=0,
)

print("AWS Bedrock client created successfully.")
```

---

## Step 1 — Load Documents

Load mock API documentation snippets into memory.

```python
documents = [
    {"title": "User API - Get Profile", "content": """GET /api/users/{id}
Retrieves a user's profile by ID.
Parameters: id (path, required)
Returns: User object with id, name, email, created_at
Example: curl https://api.example.com/users/123"""},
    {"title": "User API - Create User", "content": """POST /api/users
Creates a new user account.
Body: {name: string, email: string, password: string}
Returns: Created user with generated id"""},
    # ... more documents
]

print(f"Loaded {len(documents)} documents")
```

---

## Step 2 — Chunk Documents

Split long documents into overlapping segments so they fit within the LLM's context window.

```python
def chunk_document(content: str, max_size: int = 500) -> list:
    chunks = []
    start = 0
    while start < len(content):
        chunks.append(content[start:start + max_size])
        start += max_size - 50  # 50-char overlap
    return chunks

all_chunks = []
for doc in documents:
    for chunk in chunk_document(doc["content"]):
        all_chunks.append({"title": doc["title"], "content": chunk})

print(f"Created {len(all_chunks)} chunks")
```

---

## Step 3 — Extract Wiki Entries with LLM

Send each chunk to Claude on AWS Bedrock with a structured extraction prompt.

### Define Extraction Prompt

```python
EXTRACTION_PROMPT = """Extract a wiki entry from this API documentation.

Return ONLY valid JSON with these fields:
- title: Short descriptive title
- endpoint: HTTP method and path
- description: One-sentence summary
- parameters: List with name, type, description
- example: One example request

If the documentation doesn't contain API endpoint info, return null.

Documentation:
{content}"""
```

### Extract Entries

```python
def extract_wiki_entry(chunk: dict) -> dict:
    prompt = EXTRACTION_PROMPT.format(content=chunk["content"])
    response = llm.invoke(prompt)

    try:
        text = response.content.strip()
        if text.startswith("{"):
            return json.loads(text)
    except json.JSONDecodeError:
        pass
    return None
```

### Process All Chunks

```python
wiki = {}
for chunk in all_chunks:
    entry = extract_wiki_entry(chunk)
    if entry and "title" in entry and entry["title"] not in wiki:
        wiki[entry["title"]] = entry
        print(f"Extracted: {entry['title']}")

print(f"\nTotal entries: {len(wiki)}")
```

---

## Step 4 — Search Wiki

Query the wiki by matching keywords against title, description, and endpoint.

```python
def search_wiki(query: str) -> list:
    results = []
    for entry in wiki.values():
        searchable = f"{entry.get('title', '')} {entry.get('description', '')} {entry.get('endpoint', '')}".lower()
        if any(word in searchable for word in query.lower().split()):
            results.append(entry)
    return results
```

### Run Queries

```python
for result in search_wiki("user profile"):
    print(f"\n{'━' * 50}")
    print(f"Title: {result.get('title')}")
    print(f"Endpoint: {result.get('endpoint')}")
    print(f"Description: {result.get('description')}")
    for p in result.get('parameters', []):
        print(f"  - {p.get('name')} ({p.get('type')}): {p.get('description')}")
    print(f"Example: {result.get('example')}")
    print(f"{'━' * 50}")
```
