# A timeout is not a failed transaction

### What a lost acknowledgment teaches us about building reliable AI agents

**Dec 25, 2026 · Engineering field note · Harshit Shah**

Suppose an AI agent is asked to reserve two units of a product. It sends a tool call. The service commits the reservation, but the acknowledgment never reaches the agent.

If the agent treats the absence of a response as proof that nothing happened, it may retry with a new operation and reserve two more units. That is not a language-model accuracy problem. It is a distributed-systems correctness problem.

I built an offline [AI Agent Reliability Lab](https://github.com/Nob1taaaa/ai-engineering-toolkit/tree/main/reliability-lab) to make problems like this reproducible. The goal is to test the behavior surrounding an AI model, rather than rely on persuasive final text.

## 01 — The dangerous window

```mermaid
sequenceDiagram
    participant A as Agent runtime
    participant T as Tool adapter
    participant S as Business state
    A->>T: reserve(qty=2, operation ID)
    T->>S: Commit effect and receipt
    S-->>T: Reservation committed
    Note over T,A: Acknowledgment is lost
    A->>T: Retry with same operation ID
    T->>S: Look up prior receipt
    S-->>T: Original receipt
    T-->>A: Return prior outcome
    Note over S: One committed reservation
```

The critical distinction is between **execution** and **observation**. A tool request can be delivered, execute, and change business state even when the caller receives an error or times out.

A timeout only establishes that the caller stopped waiting successfully for a response. It doesn't establish that the operation did not happen.

## 02 — Three controls, not a larger model

| Control | What it prevents | Remaining assumption |
| :--- | :--- | :--- |
| Stable operation key | Repeating the same state-changing operation on a safe retry | The backend must deduplicate the key with the effect |
| Call-ID fingerprint and cached result | A model replaying a call or reusing an ID for different arguments | Scope the identity to the right invocation and tenant |
| Bounded retry and deadlines | Unbounded waits, repeat attempts and runaway agent turns | The transport and handler have to cooperate with cancellation |

The lab's simulated inventory stores an effect and a receipt together without an intervening await. On a later attempt with that same key, the receipt is returned instead of applying the effect again.

The runtime uses a hash of a unique invocation ID, model call ID and canonical tool name plus arguments. This makes retries stable in one run and prevents two independent runs from accidentally sharing the same key. It also checks model actions against the allowed schema and validates tool arguments before invoking the function.

**There is an important distinction:** if a tool cannot guarantee replay safety, the runtime refuses automatic retry and reports `outcome_unknown`. An identical repeat from the model receives the cached uncertain result. It is not silently turned into success.

## 03 — Actual verified evidence

This is the result of the checked-in local fixture, not a claim about any external payment provider or production service.

| Fault (10 independent runs each) | Handler attempts | Committed effects | What happened |
| :--- | ---: | ---: | :--- |
| Normal | 10 | 10 | One handler attempt and one effect per run |
| Lost acknowledgment | 20 | 10 | Safe retry recovered the original receipt |
| Repeated model call | 10 | 10 | Cached response prevented a second invocation |
| Unsafe lost acknowledgment | 10 | 10 | No automatic retry; outcome remained unknown |
| Stalled tool | 20 | 0 | Two bounded attempts canceled per run |
| Stalled model | 0 | 0 | Model wait canceled before a tool ran |

**The key invariant:** two handler attempts may correspond to only one business effect. For the lost acknowledgment fixture, each independent run left stock at eight units, not six.

The [local verification report](https://github.com/Nob1taaaa/ai-engineering-toolkit/blob/main/reliability-lab/RESULTS.md) documents all 14 scenarios and 140 repeated invariant checks. The [GitHub Actions run](https://github.com/Nob1taaaa/ai-engineering-toolkit/actions/runs/51764258619) passed all 22 regression tests and the benchmark on Python 3.11 and 3.12.

The other edge cases include invalid model actions, unknown tools, malformed arguments and results, conflicting call IDs, exception-message redaction, and an exhausted turn budget.

Notice what the table does **not** measure: production latency, LLM intelligence, real-provider accuracy, or operational guarantees. The scripted model takes a final turn in some failure cases. Its status of `completed` does not mean that the preceding tool succeeded. The tool error and business effect must be inspected independently.

## 04 — Reproduce it in about a minute

**Interactive workbench:** download [the standalone evidence replay](https://github.com/Nob1taaaa/ai-engineering-toolkit/blob/main/reliability-lab/replay.html) and open it in a browser, or run `python demo.py --serve` in the lab directory to execute each scenario again on localhost. The extended [CI verification](https://github.com/Nob1taaaa/ai-engineering-toolkit/actions/runs/51766199611) passed 34 tests on Python 3.11 and 3.12, plus exact replay regeneration and 140 repeated invariant checks per version. The workbench distinguishes recorded evidence from fresh local execution.

Requires Python 3.11 or newer; no API keys, model downloads or dependencies.

```bash
git clone https://github.com/Nob1taaaa/ai-engineering-toolkit.git
cd ai-engineering-toolkit/reliability-lab
python -m unittest -v
python agentlab.py
python benchmark.py --repeat 10
```

To examine the particularly revealing pair of scenarios on their own:

```bash
python - <<'PY'
import asyncio
from agentlab import scenario, summarize

async def main():
    for name in ("lost_ack", "unsafe_lost_ack", "duplicate", "tool_timeout"):
        row = summarize(name, await scenario(name))
        print(name, {k: row[k] for k in
                     ("attempts", "effects", "stock", "last_tool_error")})

asyncio.run(main())
PY
```

Expected invariant values:

```text
lost_ack         attempts=2 effects=1 stock=8 last_tool_error=None
unsafe_lost_ack  attempts=1 effects=1 stock=8 last_tool_error=outcome_unknown
duplicate        attempts=1 effects=1 stock=8 last_tool_error=None
tool_timeout     attempts=2 effects=0 stock=10 last_tool_error=tool_timeout
```

For source-level review, start with [`Agent.run` and the simulated inventory](https://github.com/Nob1taaaa/ai-engineering-toolkit/blob/main/reliability-lab/agentlab.py), then read the [regressions](https://github.com/Nob1taaaa/ai-engineering-toolkit/blob/main/reliability-lab/test_agentlab.py). The commands and expected output are independent of a language model.

## 05 — What changes outside the lab?

This is an educational single-process, cooperative asyncio simulator. A real system needs durable, tenant-scoped operation IDs and transactional storage surviving a crash after commit. It also needs an explicit process to reconcile unknown outcomes, bounded end-to-end execution, admission control, lifecycle management, observability and provider-specific adapter tests.

No wrapper can make an arbitrary external mutation exactly-once simply by giving it an ID. The remote business operation has to implement the relevant contract. Non-cooperative code may not respect an asyncio deadline, so a production runtime needs suitable isolation and cancellation behavior.

What's next? Add a durable backend, test restart and crash windows, and compare the resulting behavior against real protocol adapters only under controlled, authorized conditions.

## Takeaway

AI engineering is not only prompting the model to make the right tool call. It is ensuring that when the tool call fails, hangs, or repeats, the system still preserves its invariants.

The project is [public and runnable](https://github.com/Nob1taaaa/ai-engineering-toolkit/tree/main/reliability-lab). I welcome focused feedback on the state machine, the failure scenarios and the test contracts.

*Development and writing involved AI assistance. The reported evidence comes from reproducible synthetic fixtures and verified CI, not a live MCP server or production service.*
