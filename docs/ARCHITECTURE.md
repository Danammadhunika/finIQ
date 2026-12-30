# Architecture

_Work in progress. Sections are filled in as each part is built._

## 1. The 30-second picture

One diagram, five to seven boxes. A non-technical person should follow it.

```
(diagram here: User -> Streamlit UI -> FastAPI -> LangGraph agent -> [RAG tool | Loan calculator tool] -> answer with page citations)
```

## 2. The two main flows, step by step

### 2a. Ingestion (offline: documents in)
1. ...

### 2b. Question answering (online: question in, cited answer out)
1. ...

### 2c. Paydown simulation (calculator does maths, AI explains)
1. ...

## 3. Components

For each box: what it does, why it exists, what it talks to, which folder it lives in.

| Component | Job | Folder | Talks to |
|---|---|---|---|
| | | | |

## 4. Guardrails

- No proof, no answer: how it is enforced.
- AI never does maths: how it is enforced.

## 5. Evaluation and observability

What we measure, where it is logged, how we compare runs.

## 6. Scaling to 250,000 documents

What changes at 100x the data: ingestion pipeline, index sharding / namespaces, metadata filters, caching, cost.

## 7. Known limits and next steps (v2)
