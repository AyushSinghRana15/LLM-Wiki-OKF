# 1. Lab Title

## OKF Bundle Builder: Create Portable Knowledge Packages with LLM Extraction

# What is OKF (Open Knowledge Format)?

**OKF** (Open Knowledge Format) is an open specification for representing knowledge as a directory of **markdown files** with **YAML frontmatter**. Each file describes a single concept—a table, API, metric, playbook, or any knowledge unit—and the directory structure forms a portable **knowledge bundle**.

OKF matters because AI agents and humans need structured, portable knowledge to work effectively. Instead of scattering knowledge across proprietary systems or unstructured docs, OKF provides a minimal, vendor-neutral format: just markdown files with a small YAML header. As the spec says: "If you can `cat` a file, you can read OKF; if you can `git clone` a repo, you can ship it."

Think of OKF like a well-organized filing cabinet. Each folder contains concept files with standardized labels (the frontmatter), making it easy for anyone—or any AI agent—to find, understand, and use the knowledge inside.

# 2. Problem Statement / Use Case Overview

How do you create a structured, machine-readable knowledge base that both humans and AI agents can easily consume and exchange?

One concrete example: you're documenting a small e-commerce API and want to package the knowledge as an OKF bundle that agents can ingest, humans can browse on GitHub, and other teams can reuse. An LLM reads your raw documentation and generates properly formatted OKF concept files with the correct frontmatter structure.

# 3. Input Data

| Item | Detail |
| --- | --- |
| API Concepts | 5 endpoints to document (users, products, orders, auth) |
| Dataset Schema | One sample table schema (orders) |
| Playbook | One operational runbook for error handling |
| Bundle Structure | Directory layout with folders and index files |
| AWS Bedrock Credentials | Access Key ID, Secret Access Key, and Region — required to authenticate requests to the Claude model on AWS Bedrock |

# 4. Processing

```
Define Bundle Structure
    │
    ▼
Send Raw Docs to LLM (AWS Bedrock) for OKF Extraction
    │
    ▼
Parse LLM Response into Concept Files with Frontmatter
    │
    ▼
Create index.md Files for Progressive Disclosure
    │
    ▼
Add log.md for Change History
    │
    ▼
Validate Bundle Conformance
    │
    ▼
Bundle Ready for Sharing
```

1. **Define Bundle Structure**: Set up the folder structure for your knowledge bundle
2. **Send Raw Docs to LLM for OKF Extraction**: Process documentation through Claude on AWS Bedrock to generate OKF-formatted concept files
3. **Parse LLM Response into Concept Files**: Transform the LLM's output into markdown files with proper YAML frontmatter
4. **Create index.md Files**: Add directory listings so agents can scan contents without opening every file
5. **Add log.md**: Record when concepts were created or updated
6. **Validate Bundle Conformance**: Check that the bundle follows OKF v0.1 rules
7. **Bundle Ready for Sharing**: The bundle can be shared via git, archive, or filesystem

# 5. Output

A complete OKF bundle structure:

```
okf-bundle/
├── index.md                    # Root index with bundle version
├── log.md                      # Change history
├── APIs/
│   ├── index.md                # API directory listing
│   ├── get-user.md             # GET /api/users/{id}
│   └── create-user.md          # POST /api/users
└── datasets/
    └── orders-table.md         # Orders table schema
```

Each concept file contains YAML frontmatter with `type`, `title`, `description`, and `tags`, followed by a markdown body with schema, examples, and cross-links.

# 6. Tech Stack

| Layer | Technology |
| --- | --- |
| LLM | Anthropic Claude Sonnet on AWS Bedrock |
| Language | Python 3.11 |
| AWS SDK | `boto3` for Bedrock runtime |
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
| --- | --- |
| `boto3` | AWS SDK for Python — used to connect to the Bedrock runtime |
| `langchain-aws` | LangChain integration for AWS Bedrock models |
| `pyyaml` | Parsing and generating YAML frontmatter |
| `jupyter` | Running the notebook |

Run this cell first — it only needs to be run once per session.

```bash
pip install boto3 langchain-aws pyyaml jupyter
```

### Set up your AWS Bedrock Credentials

To communicate with the Claude model on AWS Bedrock, you need your AWS credentials. Paste them into the cell below:

- **Access Key ID**
- **Secret Access Key**
- **Region**

The cell creates a `boto3` Bedrock Runtime client that will be used for all LLM calls.
