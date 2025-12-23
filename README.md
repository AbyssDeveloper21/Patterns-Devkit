<p align="center">
  <img width="800" src="assets/logo.svg" alt="Patterns Devkit Logo">
</p>

<p align="center">
  <em>Build data systems from reusable SQL and Python components</em>
</p>

---

## 🚀 Patterns Devkit

**Patterns Devkit** is a CLI and lightweight SDK for building, versioning, and deploying **data graphs** composed of reusable **SQL and Python nodes**. It enables teams to create modular, composable data workflows that are easy to develop locally and run remotely on the Patterns platform.


---

## ✨ Key Capabilities

* Scaffold data apps (graphs) and nodes in seconds
* Define graph topology declaratively using `graph.yml`
* Build nodes in **Python**, **SQL**, or as **subgraphs**
* Manage secrets, authentication, and configuration
* Upload, version, trigger, and inspect graphs remotely
* Keep data pipelines modular, testable, and reusable

---

## 🧩 Core Features

* CLI-based creation of graphs and nodes
* Declarative graph wiring via `graph.yml`
* Node development using:

  * `patterns.Table`
  * `patterns.Parameter`
  * `patterns.State`
* Secure secrets and credential management
* Remote execution and observability through the Patterns platform

---

## 📦 Installation

```bash
pip install patterns-devkit
```

---

## ⚡ Quickstart: Leads Ingestion & Scoring Graph

This example demonstrates a simple two-node data graph:

1. Ingest raw leads
2. Score leads based on email domain

---

### 1️⃣ Create a Graph (App)

```bash
patterns create app my-leads-app
cd my-leads-app
```

Generated structure:

```text
my-leads-app/
  graph.yml
```

---

### 2️⃣ Add Python Nodes

```bash
patterns create node --title "Ingest Leads" ingest_leads.py
patterns create node --title "Score Leads" score_leads.py
```

Updated structure:

```text
my-leads-app/
  graph.yml
  ingest_leads.py
  score_leads.py
```

---

### 3️⃣ Define the Graph Topology

Edit `graph.yml`:

```yaml
title: Leads Scoring

stores:
  - table: raw_leads
  - table: scored_leads

functions:
  - node_file: ingest_leads.py
    title: Ingest Leads
    trigger: manual
    outputs:
      leads: raw_leads

  - node_file: score_leads.py
    title: Score Leads
    inputs:
      leads: raw_leads
    outputs:
      scored: scored_leads
```

---

### 4️⃣ Implement Node Logic

#### `ingest_leads.py`

```python
from patterns import Table, Parameter

def run():
    source = Parameter(
        "leads_source",
        description="Lead source label",
        type=str,
        default="marketing_form",
    )

    raw_leads = Table("raw_leads", mode="w", description="Raw inbound leads")
    raw_leads.init(
        schema={
            "id": "Text",
            "email": "Text",
            "source": "Text",
            "created_at": "Datetime",
        },
        unique_on="id",
        add_created="created_at",
    )

    sample = [
        {"id": "L-001", "email": "user1@example.com", "source": source},
        {"id": "L-002", "email": "user2@corp.com", "source": source},
        {"id": "L-003", "email": "ceo@enterprise.com", "source": source},
    ]

    raw_leads.upsert(sample)
```

---

#### `score_leads.py`

```python
from patterns import Table

def lead_score(email: str) -> float:
    domain = email.split("@")[-1].lower()
    if domain.endswith("enterprise.com"):
        return 0.95
    if domain.endswith("corp.com"):
        return 0.8
    return 0.4

def run():
    raw = Table("raw_leads")
    scored = Table("scored_leads", "w")

    scored.init(
        schema={
            "id": "Text",
            "email": "Text",
            "score": "Float",
            "created_at": "Datetime",
        },
        unique_on="id",
        add_created="created_at",
    )

    rows = raw.read()
    for row in rows:
        row["score"] = lead_score(row["email"])

    scored.upsert(rows)
```

---

### 5️⃣ Graph Visualization

```mermaid
flowchart TD
  A["Ingest Leads (Python)"] -->|raw_leads| B["Score Leads (Python)"]
  B -->|scored_leads| C[(scored_leads)]
```

---

### 6️⃣ Authenticate & Upload

1. Sign in at [https://studio.patterns.app](https://studio.patterns.app)
2. Authenticate the CLI:

```bash
patterns login
```

3. Upload your graph:

```bash
patterns upload
```

---

### 7️⃣ Trigger Graph Runs

```bash
patterns trigger node "Ingest Leads"
patterns trigger node "Score Leads"
```

---

## 🧪 CLI Command Reference

* `patterns create app <dir>` – Scaffold a new graph
* `patterns create node <file.py|file.sql|graph.yml>` – Add a node
* `patterns create node --type table <table>` – Add a table store
* `patterns create secret <name> <value>` – Create a secret
* `patterns upload` – Upload graph to the platform
* `patterns list apps|nodes|versions|webhooks`
* `patterns trigger node <title|id>`
* `patterns download <app>`
* `patterns update`
* `patterns delete <resource>`
* `patterns config --json`
* `patterns login` / `patterns logout`

Full help:

```bash
patterns --help
```

---

## 🧠 Node Development API (Python)

Available SDK components during runtime:

### `Table`

* `init(schema, unique_on, add_created, add_monotonic_id)`
* `read(as_format="records" | "dataframe", chunksize=None)`
* `read_sql(sql)`
* `append(records)`
* `upsert(records)`
* `replace(records)`
* `truncate()`
* `flush()`

### `Parameter`

Declare runtime parameters for reusable nodes.

### `State`

Lightweight key–value store for iterative or long-running jobs.

📖 Docs:
[https://docs.patterns.app/docs/node-development/python/](https://docs.patterns.app/docs/node-development/python/)

---

## 💡 Best Practices

* Always define explicit schemas for write tables
* Use `unique_on` + `upsert` for safe deduplication
* Add `created_at` or monotonic IDs for downstream streaming
* Keep nodes small, composable, and parameterized

---