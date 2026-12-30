# Decisions log

One entry per technical choice. Newest at the bottom. Never delete an old entry: if you change your mind, add a new entry that says "replaces D-00X".

**Why keep this?** So anyone reading the code can see why each choice was made, not only what was chosen.

## Template (copy this for each new decision)

```
## D-00X: <short title>
- Date:
- Status: proposed | accepted | replaced by D-00Y
- Problem: what we need to decide, in one sentence
- Options considered:
  1. ...
  2. ...
- Decision: ...
- Why: 2-3 reasons, in plain English
- Trade-off we accept: what we lose by this choice
- How we will know it was wrong: a signal that would make us revisit
```

---

## D-001: Repo layout
- Date: 2026-12-09
- Status: proposed
- Problem: how to organise folders so each part has one clear home.
- Options considered:
  1. Flat: all `.py` files in the root.
  2. One repo, `src/finiq/` package with one folder per job (calculator, ingestion, retrieval, rag, agents, api, observability).
  3. Separate repos per microservice.
- Decision: option 2.
- Why: easy to navigate; tests import the real package; can still be split into services later.
- Trade-off we accept: a little more setup than a flat folder.
- How we will know it was wrong: if two parts need to be deployed and scaled separately, split them then.

## D-002: Git branching
- Date: 2026-12-09
- Status: proposed
- Problem: how to change code safely.
- Options considered:
  1. Commit straight to `main`.
  2. Short-lived feature branches + pull requests into `main` ("GitHub flow").
  3. Git-flow (develop, release, hotfix branches).
- Decision: option 2.
- Why: simple for one person; every change gets a PR with a description of what changed and why.
- Trade-off we accept: a few extra minutes per change.
- How we will know it was wrong: n/a for a solo project.

_Stack decisions (LLM provider, vector DB, framework, UI, hosting) follow from D-003 onward._
