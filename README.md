# FinIQ

> A finance assistant, designed for bank employees, that answers questions from public documents **with page-number sources**, and explains loan paydown plans where **a calculator does the maths and the AI only explains**.

**Rule:** no proof, no answer. If FinIQ cannot find a page that supports the answer, it says so.

_Status: in design. Application code comes next._

## What it does

1. **Ask the documents.** Questions over loan agreements, SEC 10-K / 10-Q filings and CFPB guides. Every answer cites document + page.
2. **Loan paydown helper.** "What if I pay $200 extra a month?" A tested Python calculator computes the numbers. The AI explains them in plain English.

## Demo

_Coming with v1._

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack

Choices and reasons are recorded in [docs/DECISIONS.md](docs/DECISIONS.md).

## Results (evaluation)

_Planned metrics: retrieval hit rate, faithfulness, average latency, cost per question._

## Run it locally

_Coming with the first module._

## Project docs

- [Decisions](docs/DECISIONS.md) · [Architecture](docs/ARCHITECTURE.md)

## Data sources

All documents are public. Not financial advice.
