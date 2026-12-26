<div align="center">
<img src="./assets/engineering-profile.svg" width="960" alt="Harshit Shah — AI engineering and open source; reliable AI, reproducible engineering." />
</div>

<p align="center"><b>B.Tech Computer Science & Engineering · India · Class of 2027</b><br/>
<a href="https://harshitshah.dev">Portfolio ↗</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/harshit-shah--">LinkedIn ↗</a> &nbsp;·&nbsp; <a href="mailto:harshit840hs@gmail.com">Contact ↗</a></p>

I build AI-enabled software with an interest in agent reliability, retrieval, developer tooling and testable systems.

**[Follow @tashudev on GitHub](https://github.com/tashudev)** for reproducible AI-engineering experiments, practical agent-reliability tests, and open-source contribution updates.

---

## Featured project &nbsp; / &nbsp; Agent Reliability Lab

**[Explore the runnable lab ↗](https://github.com/tashudev/ai-engineering-toolkit/tree/main/reliability-lab)** · [![Agent Reliability Lab CI](https://github.com/tashudev/ai-engineering-toolkit/actions/workflows/agent-reliability-lab.yml/badge.svg?branch=main)](https://github.com/tashudev/ai-engineering-toolkit/actions/workflows/agent-reliability-lab.yml) · [Verified CI run ↗](https://github.com/tashudev/ai-engineering-toolkit/actions/runs/51766199611)

A dependency-free Python fault-injection harness for agent tool calls: replay and deduplication, timeouts, cancellation, bounded retry, malformed responses, and uncertain side effects.

**[Interactive Incident Workbench →](https://github.com/tashudev/ai-engineering-toolkit/tree/main/reliability-lab#interactive-incident-workbench)** &nbsp;·&nbsp; [Standalone evidence replay HTML ↓](https://github.com/tashudev/ai-engineering-toolkit/blob/main/reliability-lab/replay.html) (download and open locally)

| 14 scenarios | 34 regression &amp; API tests | 140 repeated invariant checks |
| :---: | :---: | :---: |
| Offline failure simulation | Python 3.11 &amp; 3.12 CI passed | Per runtime |

All scenarios use synthetic, local transports, not live MCP or LLM providers.

**[Technical article: A timeout is not a failed transaction →](./articles/reliable-ai-tool-calls.md)**  
A reproducible case study in retry safety, operation identity and uncertain tool outcomes. [Read verification details ↗](https://github.com/tashudev/ai-engineering-toolkit/tree/main/reliability-lab#what-is-measured)

---

## 01 &nbsp; / &nbsp; Open-source engineering

**Anarlog / Voice infrastructure** · **Merged upstream via [PR #9308 ↗](https://github.com/fastrepl/anarlog/pull/9308)**  
_Added Gemini Transcribe 1 model support, generation-specific live/recorded pairing and regression coverage._ The merged successor explicitly credits my work from [original PR #9244](https://github.com/fastrepl/anarlog/pull/9244). [Companion catalog PR #9](https://github.com/fastrepl/model-catalog/pull/9) remains open with both review findings resolved; 21/21 tests, schema validation and build passed. Release availability is not yet confirmed.

**ClickHouse / Loom** · [Draft PR #6928 ↗](https://github.com/ClickHouse/loom/pull/6928)  
_Bounded memory-search queries that preserve code anchors._

- 97 focused tests; two regressions reproduced on the baseline.
- **1,078 → 41 tokens** on a synthetic long prompt, measured with the actual BGE tokenizer.

**TencentDB / Agent Memory** · [Draft PR #2256 ↗](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/2256)  
_Bounded concurrent ingestion with deterministic ordering and failure isolation._

- **3,314 → 2,237 ms** in a controlled loopback fixture with unchanged call count and peak concurrency. Real-model benchmark pending.

**DVARA AI Gateway** · [PR #549 ↗](https://github.com/dvarahq/dvara-ai-gateway/pull/549) · Open, awaiting review  
_Locale-independent A2A repository searches in Java._ Six failing regressions reproduced under Turkish locale; after the fix, 614 tests passed and one skipped across the requested Maven reactor. Hosted CI requires maintainer action; no merge claimed.

**Technical proposals awaiting maintainer feedback** (not merged work):
- [LiteLLM #61602](https://github.com/BerriAI/litellm/issues/61602) — capacity-aware routing and opt-in quota reserves.
- [Pydantic AI #20058](https://github.com/pydantic/pydantic-ai/issues/20058) — prevent rejected tool calls from resurfacing in model history.
- [Pydantic AI #20297](https://github.com/pydantic/pydantic-ai/issues/20297) — transcript responsiveness around delegated tool execution.
- [Semantic Kernel #15129](https://github.com/microsoft/semantic-kernel/issues/15129) — bounded handling of mid-session MCP authorization failure.

**More proposed fixes:** [System Design Primer · cache contract #1467](https://github.com/donnemartin/system-design-primer/pull/1467) · [cc-hooks · diagnostics redaction #25](https://github.com/basitalisandhu/cc-hooks/pull/25)

> [**Read the engineering case notes →**](./ENGINEERING.md)  
> Problem, architecture diagrams, regression strategy, measured evidence and limitations.

<sub>Status as of December 26, 2026: Anarlog successor #9308 merged into main; the original PR #9244 was closed in favor of the merged successor; companion catalog PR #9 and other listed proposals are open or draft. Benchmarks use controlled fixtures, not production traffic. Selected work developed with AI assistance; see linked PRs for full verification and disclosures.</sub>

---

## 02 &nbsp; / &nbsp; Products

**[Assist Ledger ↗](https://assist-ledger-app.vercel.app/)**  
Delivery evidence, software telemetry and release verification workflows.

**[AI / ML Model Lab ↗](https://aimlmodel.vercel.app/)**  
Structured extraction, NLP, agent workflows and interactive AI experiments.

**[NIU Connect ↗](https://niucampus.org/)**  
Campus collaboration, events, study materials and student assistance.

<sub>Application repositories are private; public demos are linked above.</sub>

## 03 &nbsp; / &nbsp; Research &amp; learning

**Published research:** [Adaptive Hybrid Intelligence Framework for Proactive Cross-Border Fraud Detection in Electronic Transaction Ecosystems](https://www.jsiar.com/JSIAR-O-25-10250.html) · JSIAR, October 2025 · Co-author (second author).

I am studying reliable AI systems through reproducible experiments: retrieval quality, structured outputs, model evaluation, failure recovery, and asynchronous API contracts. I keep the scope and limitations visible alongside any measured results.

## 04 &nbsp; / &nbsp; Engineering resources

- [**AI Engineering Toolkit**](https://github.com/tashudev/ai-engineering-toolkit) — model selection, architecture, evaluation and example recipes.
- [**AI Engineering Interview Notes**](https://github.com/tashudev/ai-engineering-interview-notes) — visual notebooks on LLMs, agents and system design.

## 05 &nbsp; / &nbsp; Technical focus

`Python` &nbsp; `TypeScript` &nbsp; `React` &nbsp; `Node.js` &nbsp; `SQL`

Tool calling · RAG · Structured outputs · Regression testing · Bounded concurrency · API contracts · CI · Reproducible evaluation

Interested in AI infrastructure and reliable agent systems. Open to focused code review, engineering discussions, mentorship, and remote part-time AI/software engineering opportunities.

<p align="center"><sub>BUILD THOUGHTFULLY &nbsp; / &nbsp; VERIFY BEHAVIOR &nbsp; / &nbsp; DOCUMENT EVIDENCE</sub></p>
