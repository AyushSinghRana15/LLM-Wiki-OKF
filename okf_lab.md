# Creating an OKF Bundle: Package Knowledge as Portable Markdown

# What is OKF (Open Knowledge Format)?

**OKF** (Open Knowledge Format) is an open specification for representing knowledge as a directory of **markdown files** with **YAML frontmatter**. Each file describes a single concept—a table, API, metric, playbook, or any knowledge unit—and the directory structure forms a portable **knowledge bundle**.

OKF matters because AI agents and humans need structured, portable knowledge to work effectively. Instead of scattering knowledge across proprietary systems or unstructured docs, OKF provides a minimal, vendor-neutral format: just markdown files with a small YAML header. As the spec says: "If you can `cat` a file, you can read OKF; if you can `git clone` a repo, you can ship it."

Think of OKF like a well-organized filing cabinet. Each folder contains concept files with standardized labels (the frontmatter), making it easy for anyone—or any AI agent—to find, understand, and use the knowledge inside.

# Problem Statement / Use Case Overview

**Problem**: How do you create a structured, machine-readable knowledge base that both humans and AI agents can easily consume and exchange?

**Example scenario**: You're documenting a small e-commerce API and want to package the knowledge as an OKF bundle that agents can ingest, humans can browse on GitHub, and other teams can reuse.

# Input Data

| Item | Detail |
|------|--------|
| API Concepts | 5 endpoints to document (users, products, orders, auth) |
| Dataset Schema | One sample table schema (orders) |
| Playbook | One operational runbook for error handling |
| Bundle Structure | Directory layout with folders and index files |

# Processing

```mermaid
flowchart TD
    A[Create Bundle Directory] --> B[Write Concept Files with Frontmatter]
    B --> C[Add Cross-links Between Concepts]
    C --> D[Create index.md for Progressive Disclosure]
    D --> E[Add log.md for Change History]
    E --> F[Validate Bundle Conformance]
    F --> G[Bundle Ready for Sharing]
```

1. **Create Bundle Directory**: Set up the folder structure for your knowledge bundle
2. **Write Concept Files with Frontmatter**: Create markdown files with YAML headers containing required `type` and optional metadata
3. **Add Cross-links Between Concepts**: Use markdown links to connect related concepts
4. **Create index.md for Progressive Disclosure**: Add directory listings so agents can scan contents
5. **Add log.md for Change History**: Record when concepts were created or updated
6. **Validate Bundle Conformance**: Check that the bundle follows OKF v0.1 rules
7. **Bundle Ready for Sharing**: The bundle can be shared via git, archive, or filesystem

# Output

```
okf-bundle/
├── index.md                    # Root index with bundle version
├── log.md                      # Change history
├── APIs/
│   ├── index.md                # API directory listing
│   ├── get-user.md             # GET /api/users/{id}
│   ├── create-user.md          # POST /api/users
│   └── search-products.md      # GET /api/products/search
├── datasets/
│   ├── index.md                # Datasets directory listing
│   └── orders-table.md         # Orders table schema
└── playbooks/
    ├── index.md                # Playbooks directory listing
    └── error-handling.md       # Error handling runbook
```

# Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python 3.9+ |
| YAML Parsing | PyYAML |
| File Operations | Standard library (os, pathlib) |
| Validation | Custom validator script |
| Notebook | Jupyter Notebook |

# Underlying Concepts

- **Bundle**: A self-contained directory of OKF concept files that forms the unit of distribution
- **Concept Document**: A single markdown file with YAML frontmatter describing one knowledge unit
- **Frontmatter**: The YAML metadata block at the top of a concept file, delimited by `---`
- **Type**: The only required frontmatter field, identifying the kind of concept (e.g., "API Endpoint", "Dataset")
- **Progressive Disclosure**: Using `index.md` files to let readers scan directory contents without opening every file
- **Cross-linking**: Connecting concepts using standard markdown links with bundle-relative paths

# Pre-requisites

- Basic Python knowledge (files, dictionaries, string formatting)
- Familiarity with markdown syntax
- Understanding of YAML basics (key-value pairs)
- Jupyter Notebook installed (`pip install notebook`)

# Environment / Dependencies Setup

| Package | Purpose |
|---------|---------|
| jupyter | Running the notebook |
| pyyaml | Parsing and generating YAML frontmatter |

Run this command to install dependencies:

```bash
pip install jupyter pyyaml
```
