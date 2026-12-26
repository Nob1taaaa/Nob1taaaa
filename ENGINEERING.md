# Engineering case notes

This is a guide to reviewing my selected public contributions. Every case links to its upstream PR so reviewers can inspect the actual changes, test instructions, limitations and current status. The Anarlog successor PR #9308 merged into upstream main with explicit credit for my original contribution. Other cases remain proposed changes under review; none of these notes claim production impact. Dates and status: December 25, 2026.

## 01 — ClickHouse Loom: long-query retrieval

[Upstream draft PR #6928](https://github.com/ClickHouse/loom/pull/6928) · [Issue #6379](https://github.com/ClickHouse/loom/issues/6379)

**Failure.** Long task prompts can dilute lexical overlap and push code identifiers past the embedding input window.

**Approach.** Bound lexical and embedding inputs deterministically while retaining code anchors (paths, identifiers, flags and quoted literals). Preserve the raw question for exact matching, intent, filters and reranking. Short-query behavior stays unchanged.

```mermaid
flowchart LR
  Q[Original task prompt] --> A[Extract code anchors]
  A --> B[Select bounded search terms]
  B --> C[Lexical and embedding retrieval]
  Q --> D[Intent, filters and reranking]
  C --> D
  D --> E[Ranked evidence]
```

**Evidence.** Two new regressions fail on the original baseline. The short-query case passes before and after. The draft reports 97 focused tests. The actual BGE tokenizer measured 366 → 41 and 1,078 → 41 tokens on two synthetic long prompts. These are controlled token counts, not live retrieval quality or latency. See the PR for exact commands and wider-check limitations.

## 02 — TencentDB Agent Memory: bounded ingestion

[Upstream draft PR #2256](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/2256) · [Issue #2255](https://github.com/TencentCloud/TencentDB-Agent-Memory/issues/2255)

**Failure.** One long source can keep a worker busy serially while other worker slots are idle.

**Approach.** Schedule chunks within existing global and per-wiki concurrency limits. Keep analysis → generation sequential within each chunk. Collect results in source order; drain running work on failures; publish indexes atomically.

```mermaid
flowchart LR
  S[Source documents] --> Q[Bounded chunk queue]
  Q --> A[Worker 1]
  Q --> B[Worker 2]
  Q --> C[Worker 3]
  A --> M[Deterministic source-order collection]
  B --> M
  C --> M
  M --> I[Atomic publication]
```

**Evidence.** Deterministic loopback OpenAI-compatible fixture: 3,314 → 2,237 ms median time-to-ready on the long-source workload, 55 model calls in both versions, peak concurrency 3. No paid provider used; real-model latency and output quality remain unverified. See the PR for raw timings, test commands and full limitations.

## 03 — Anarlog: model pairing and catalog

[Original app PR #9244](https://github.com/fastrepl/anarlog/pull/9244) · [Merged credited successor PR #9308](https://github.com/fastrepl/anarlog/pull/9308) · [Catalog PR #9](https://github.com/fastrepl/model-catalog/pull/9)

**Problem.** Introduce new transcription models without accidentally pairing a new live model with an older recorded fallback.

**Approach.** Define model generation-specific pairing, preserve existing defaults and legacy entries, and validate changes through the catalog manifest build.

**Evidence.** The catalog PR's two source URL review findings were corrected and marked resolved on December 25; 21/21 npm tests, catalog validation (60 providers, 636 models) and manifest build passed after the correction. The successor app PR #9308 merged into main on December 25, 2026, and explicitly credits the original model support, generation pairing and tests to my former GitHub username, Nob1taaaa (now [tashudev](https://github.com/tashudev)). It also adds other maintainers' work; I do not claim that independent work. The original PR #9244 is closed in favor of the merged successor; companion catalog PR #9 is open and release availability is not yet confirmed. Live-provider and full native app validation were not performed for the original contribution.

## Review principles

- Reproduce the issue before proposing a patch.
- Prefer focused regression tests with deterministic fixtures.
- Preserve documented behavior and existing defaults unless change is agreed.
- Clearly label synthetic benchmarks and unverified integrations.
- Disclose AI assistance where used, and respect each repository's contribution requirements.

These project notes are independent summaries of publicly visible PR descriptions, not endorsements by their maintainers.