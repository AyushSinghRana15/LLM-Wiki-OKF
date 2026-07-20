# 1. Lab Title

## OKF Bundle Builder: Create Portable Knowledge Packages with LLM Extraction

# What is OKF (Open Knowledge Format)?

**OKF** (Open Knowledge Format) is an open specification for representing knowledge as a directory of **markdown files** with **YAML frontmatter**. Each file describes a single concept—a table, API, metric, playbook, or any knowledge unit—and the directory structure forms a portable **knowledge bundle**.

OKF matters because AI agents and humans need structured, portable knowledge to work effectively. Instead of scattering knowledge across proprietary systems or unstructured docs, OKF provides a minimal, vendor-neutral format: just markdown files with a small YAML header. As the spec says: "If you can `cat` a file, you can read OKF; if you can `git clone` a repo, you can ship it."

Think of OKF like a well-organized filing cabinet. Each folder contains concept files with standardized labels (the frontmatter), making it easy for anyone—or any AI agent—to find, understand, and use the knowledge inside.

# 2. Problem Statement / Use Case Overview

How do you create a structured, machine-readable knowledge base that both humans and AI agents can easily consume and exchange?

The pipeline works in three stages:

1. **Extract with LLM** — Send raw documentation to Claude on AWS Bedrock to generate OKF-formatted concept files with proper frontmatter.
2. **Build bundle** — Write concept files to disk, create index.md files for progressive disclosure, and add log.md for history.
3. **Validate and query** — Check bundle conformance against OKF v0.1 rules and query concepts by type or keyword.

This is especially useful for:
- API documentation bundles
- Dataset catalogs
- Operational runbooks and playbooks
- Any knowledge that needs to be portable and machine-readable

# 3. Input Data

| Item | Detail |
|------|--------|
| API Concepts | 3 endpoints to document (get-user, create-user, search-products) |
| Bundle Structure | Directory layout with APIs folder, index files, and log |
| AWS Bedrock Credentials | Access Key ID, Secret Access Key, and Region — required to authenticate requests to the Claude model on AWS Bedrock |

# 4. Processing

### Overall Workflow

```mermaid
flowchart TD
    A(["User has raw documentation"]) --> B["Define bundle\ndirectory structure"]
    B --> C["Send docs to LLM\n(AWS Bedrock Claude)"]
    C --> D["Parse LLM response\ninto concept files"]
    D --> E["Write concept files\nwith YAML frontmatter"]
    E --> F["Create index.md\nfor progressive disclosure"]
    F --> G["Add log.md\nfor change history"]
    G --> H(["Bundle ready\nfor sharing"])

    style A fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style B fill:#f5f5f5,stroke:#616161,color:#212121
    style C fill:#fff3e0,stroke:#e65100,color:#bf360c
    style D fill:#fff3e0,stroke:#e65100,color:#bf360c
    style E fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style F fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style G fill:#f5f5f5,stroke:#616161,color:#212121
    style H fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

### OKF Concept File Structure

```mermaid
flowchart LR
    A["Raw API\ndocumentation"] --> B["Claude on\nAWS Bedrock"]
    B --> C["JSON response\nwith type, title,\ndescription, body"]
    C --> D["YAML frontmatter\n+ markdown body"]
    D --> E["Concept file\non disk"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style B fill:#fff3e0,stroke:#e65100,color:#bf360c
    style C fill:#f5f5f5,stroke:#616161,color:#212121
    style D fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style E fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

1. **Define bundle structure** — Create the directory layout: `okf-bundle/APIs/`, `okf-bundle/datasets/`, etc.
2. **Extract with LLM** — Send each raw document to Claude with a prompt asking for OKF-formatted JSON (type, title, description, tags, body).
3. **Parse response** — Parse the LLM's JSON response and handle invalid JSON or missing fields.
4. **Write concept files** — Convert JSON to YAML frontmatter + markdown body and write to disk.
5. **Create index.md** — Add directory listing files so agents can scan contents without opening every file.
6. **Add log.md** — Record change history with ISO 8601 dates.
7. **Validate** — Check that every concept file has parseable YAML frontmatter with a non-empty `type` field.

# 5. Output

A complete OKF bundle structure:

```
okf-bundle/
├── index.md                    # Root index with bundle version
├── log.md                      # Change history
├── APIs/
│   ├── index.md                # API directory listing
│   ├── get-user.md             # GET /api/users/{id}
│   ├── create-user.md          # POST /api/users
│   └── search-products.md      # GET /api/products/search
```

Each concept file contains YAML frontmatter with `type`, `title`, `description`, and `tags`, followed by a markdown body with endpoint details, parameters table, and examples.

# 6. Tech Stack

| Layer | Technology |
|------|------------|
| LLM | Anthropic Claude Sonnet on AWS Bedrock |
| Language | Python 3.11 |
| AWS SDK | `boto3` for Bedrock runtime |
| LangChain | `langchain-aws` for LLM integration |
| YAML Parsing | `pyyaml` |
| File Operations | Standard library (`pathlib`) |
| Runtime | Jupyter Notebook |

# 7. Underlying Concepts

- **Bundle** — A self-contained directory of OKF concept files that forms the unit of distribution.
- **Concept Document** — A single markdown file with YAML frontmatter describing one knowledge unit.
- **Frontmatter** — The YAML metadata block at the top of a concept file, delimited by `---`.
- **Type** — The only required frontmatter field, identifying the kind of concept (e.g., "API Endpoint", "Dataset").
- **Progressive Disclosure** — Using `index.md` files to let readers scan directory contents without opening every file.
- **Cross-linking** — Connecting concepts using standard markdown links with bundle-relative paths.

# 8. Pre-requisites

- Basic Python knowledge (files, dictionaries, string formatting)
- Familiarity with markdown syntax
- Understanding of YAML basics (key-value pairs)
- **AWS Bedrock credentials** (Access Key ID, Secret Access Key, and Region) — provided in the lab environment
- High-level understanding of what an LLM is and what a "context window" means

# 9. Environment / Dependencies Setup

| Package | Purpose |
|---------|---------|
| `boto3` | AWS SDK for Python — used to connect to the Bedrock runtime |
| `langchain-aws` | LangChain integration for AWS Bedrock models |
| `pyyaml` | Parsing and generating YAML frontmatter |
| `jupyter` | Running the notebook |

Run this cell first — it only needs to be run once per session.

```python
!pip install -q boto3 langchain-aws pyyaml
```

## Import Libraries

```python
import json
import yaml
import boto3
from pathlib import Path
from datetime import datetime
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

## Step 1 — Create Bundle Directory

```python
BUNDLE_ROOT = Path("okf-bundle")
for d in ["", "APIs", "datasets", "playbooks"]:
    (BUNDLE_ROOT / d).mkdir(parents=True, exist_ok=True)
    print(f"Created: {BUNDLE_ROOT / d or BUNDLE_ROOT}")
```

---

## Step 2 — Extract OKF Concepts with LLM

### Define OKF Extraction Prompt

```python
OKF_PROMPT = """Convert this API documentation into an OKF concept file.

Return ONLY valid JSON with:
- type: "API Endpoint"
- title: Short descriptive title
- description: One-sentence summary
- tags: List of relevant tags
- body: Markdown body with ## Endpoint, ## Parameters table, ## Examples

Documentation:
{content}"""
```

### Extract Concepts

```python
def extract_okf_concept(doc: dict) -> dict:
    """Send document to Claude and parse the OKF JSON response."""
    prompt = OKF_PROMPT.format(content=doc["content"])
    response = llm.invoke(prompt)

    try:
        text = response.content.strip()
        if text.startswith("{"):
            return json.loads(text)
    except json.JSONDecodeError:
        pass
    return None
```

### Process All Documents

```python
raw_docs = [
    {"name": "get-user.md", "content": """GET /api/users/{id}
Retrieves a user's profile by ID.
Parameters: id (path, required) - The unique user identifier
Returns: User object with id, name, email, created_at
Example: curl https://api.example.com/users/123"""},
    {"name": "create-user.md", "content": """POST /api/users
Creates a new user account.
Body: {name: string, email: string, password: string}
Returns: Created user with generated id
Example: curl -X POST https://api.example.com/users"""},
    {"name": "search-products.md", "content": """GET /api/products/search
Search products by keyword, category, or price.
Params: q (search term), category (filter), min_price, max_price
Returns: Array of matching products
Example: curl https://api.example.com/products/search?q=laptop"""}
]

concepts = []
for doc in raw_docs:
    concept = extract_okf_concept(doc)
    if concept and "title" in concept:
        concept["filename"] = doc["name"]
        concepts.append(concept)
        print(f"Extracted: {concept['title']}")

print(f"\nTotal concepts: {len(concepts)}")
```

---

## Step 3 — Write Concept Files

```python
for concept in concepts:
    # Build YAML frontmatter
    fm = {
        "type": concept.get("type", "API Endpoint"),
        "title": concept.get("title"),
        "description": concept.get("description"),
        "tags": concept.get("tags", []),
        "timestamp": datetime.now().isoformat()
    }
    yaml_header = yaml.dump(fm, default_flow_style=False, sort_keys=False)
    body = concept.get("body", "")

    # Write concept file: frontmatter + body
    filepath = BUNDLE_ROOT / "APIs" / concept["filename"]
    filepath.write_text(f"---\n{yaml_header}---\n\n{body}")
    print(f"Created: {filepath.name}")
```

---

## Step 4 — Create Index and Log Files

### Root index.md

```python
(BUNDLE_ROOT / "index.md").write_text("""---
okf_version: "0.1"
---

# E-Commerce Knowledge Bundle

## APIs
- [get-user.md](/APIs/get-user.md) - Retrieves a user's profile by ID.
- [create-user.md](/APIs/create-user.md) - Creates a new user account.
- [search-products.md](/APIs/search-products.md) - Search products by keyword.
""")
print("Created root index.md")
```

### Directory index.md and log.md

```python
# APIs directory index (no frontmatter)
(BUNDLE_ROOT / "APIs" / "index.md").write_text("""# APIs
- [get-user.md](get-user.md) - Retrieves a user's profile by ID.
- [create-user.md](create-user.md) - Creates a new user account.
- [search-products.md](search-products.md) - Search products by keyword.
""")

# Change history log
today = datetime.now().strftime("%Y-%m-%d")
(BUNDLE_ROOT / "log.md").write_text(f"""# Update Log

## {today}
**Creation** - Initial bundle with API endpoints.
""")
print("Created index.md and log.md")
```

---

## Step 5 — View Bundle Structure

```python
for md in sorted(BUNDLE_ROOT.rglob("*.md")):
    print(f"  {md.relative_to(BUNDLE_ROOT)}")
```

---

## Step 6 — Validate Bundle

```python
errors = []
concept_count = 0

for md_file in BUNDLE_ROOT.rglob("*.md"):
    if md_file.name in ["index.md", "log.md"]:
        continue
    concept_count += 1
    content = md_file.read_text()

    # Check for frontmatter
    if not content.startswith("---"):
        errors.append(f"{md_file.name}: Missing frontmatter")
        continue

    # Parse YAML
    parts = content.split("---", 2)
    if len(parts) < 3:
        errors.append(f"{md_file.name}: Malformed frontmatter")
        continue

    fm = yaml.safe_load(parts[1])
    if not fm or "type" not in fm:
        errors.append(f"{md_file.name}: Missing 'type' field")

print(f"Concepts: {concept_count}")
print(f"Errors: {len(errors)}")
for e in errors:
    print(f"  ✗ {e}")
if not errors:
    print("✓ Bundle is conformant!")
```

---

## Step 7 — Query Concepts

```python
# Load all concepts from disk
loaded_concepts = []
for md_file in BUNDLE_ROOT.rglob("*.md"):
    if md_file.name in ["index.md", "log.md"]:
        continue
    content = md_file.read_text()
    if content.startswith("---"):
        parts = content.split("---", 2)
        if len(parts) >= 3:
            fm = yaml.safe_load(parts[1])
            if fm and "type" in fm:
                loaded_concepts.append({"path": str(md_file.relative_to(BUNDLE_ROOT)), "frontmatter": fm})

print(f"Loaded {len(loaded_concepts)} concepts:\n")
for c in loaded_concepts:
    fm = c["frontmatter"]
    print(f"  [{fm['type']}] {fm.get('title')} - {c['path']}")
```

### Filter by Type

```python
api_concepts = [c for c in loaded_concepts if c["frontmatter"]["type"] == "API Endpoint"]

print(f"Found {len(api_concepts)} API Endpoints:\n")
for c in api_concepts:
    fm = c["frontmatter"]
    print(f"{'━' * 50}")
    print(f"Title: {fm.get('title')}")
    print(f"Description: {fm.get('description')}")
    print(f"Tags: {', '.join(fm.get('tags', []))}")
    print(f"{'━' * 50}")
```
