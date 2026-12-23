# Citation Checker

An AI agent that checks whether the citations in a paper or thesis draft exist, and whether they support the claims they are attached to.

Built for [Future AGI Hacks](https://spaces.geekroom.co.in/hackathons/future-agi-hacks), Track 05: Research and knowledge work.

> **Status:** planning. No code yet. This README describes the intended design.

## Problem

AI writing tools can invent references, or cite real papers that do not say what the text claims. Checking each citation by hand is slow, so mistakes reach supervisors, reviewers and readers.

**Intended users:** students, lecturers and journal reviewers.

## Planned workflow

1. The user uploads a draft.
2. **Extractor** lists each claim and its citation.
3. **Finder** looks up each cited paper in Crossref, OpenAlex and arXiv.
4. **Checker** finds the passage that supports or contradicts the claim.
5. **Verifier** confirms with plain code that the quoted passage exists in the source.
6. The user reviews the report and approves or rejects each suggested fix.

Each claim gets one status:

| Status | Meaning |
|---|---|
| Supported | A passage in the source backs the claim |
| Contradicted | The source says something different |
| Not found | No matching paper was found in the databases searched |
| Cannot verify | The paper exists, but its full text is not available |

## How it avoids hallucinating

- A quote is shown only if the Verifier finds it in the source text. This check does not use an LLM.
- When evidence is missing, the agent reports "Cannot verify" instead of guessing.
- The source passage is shown next to each result, because a model can still misread a real quote.
- No change is made to the draft without the user's approval.

## Planned stack

- **Agent and API:** Python, FastAPI
- **Web app:** Next.js
- **Storage:** SQLite
- **Tracing and evals:** Future AGI `traceAI` and `ai-evaluation`

## Setup

Setup steps will be added with the first working version.
