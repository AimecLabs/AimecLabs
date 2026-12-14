# Five calls, four tasks, three usable answers

**An offline exercise in measuring agent work.** A batch costs 45 cents. Dividing by the five calls gives nine cents. If you have to deliver three accepted results, each one actually absorbs 15 cents of that batch. Which denominator should you use for a quote?

This lab implements the [cost per accepted task calculation](https://aimec.io/ai-cost-per-task/) with synthetic data. It uses only Python's standard library, needs no keys and makes no network calls. Copy the block into `measure.py` and run `python3 measure.py` with Python 3.9 or newer.

## Decide what counts before measuring

A task is one requested outcome. An attempt is one try at that outcome. Imagine four requests to extract the amount and date from a sample invoice. Accept a result only if both fields match an answer key. A parseable response can still fail.

| Task | Attempt | Result | Variable cost | Seconds |
| --- | ---: | --- | ---: | ---: |
| A | 1 | Accepted | 8¢ | 4 |
| B | 1 | Retry | 7¢ | 4 |
| B | 2 | Accepted | 8¢ | 6 |
| C | 1 | Rejected | 12¢ | 5 |
| D | 1 | Accepted | 10¢ | 5 |

Each task's attempts are ordered and sequential. The example excludes queues, backoff, human time and fixed costs. Its cents are illustrative. No model or provider was benchmarked.

## Reproduce the arithmetic

```python
from collections import defaultdict
from decimal import Decimal

# (logical task, attempt outcome, variable cost in cents, elapsed seconds)
rows = [
    ("A", "accepted", 8, 4),
    ("B", "retry", 7, 4),
    ("B", "accepted", 8, 6),
    ("C", "rejected", 12, 5),
    ("D", "accepted", 10, 5),
]


def summarize(attempts):
    groups = defaultdict(list)
    cents = 0
    for task, outcome, cost, seconds in attempts:
        if outcome not in {"accepted", "rejected", "retry"}:
            raise ValueError("Unknown outcome")
        if not task or cost < 0 or seconds < 0:
            raise ValueError("Invalid task ID, cost or time")
        if groups[task] and groups[task][-1][0] != "retry":
            raise ValueError(f"{task} already closed")
        groups[task].append((outcome, seconds))
        cents += cost

    elapsed = []
    for task, events in groups.items():
        final = events[-1][0]
        if final == "retry":
            raise ValueError(f"{task} has no final outcome")
        if final == "accepted":
            elapsed.append(sum(t for _, t in events))

    return {
        "attempts": sum(map(len, groups.values())),
        "tasks": len(groups),
        "accepted": len(elapsed),
        "total_cents": cents,
        "cents_per_accepted": Decimal(cents) / len(elapsed) if elapsed else None,
        "accepted_seconds": sorted(elapsed),
    }


if __name__ == "__main__":
    report = summarize(rows)
    assert report["cents_per_accepted"] == 15
    assert report["accepted_seconds"] == [4, 5, 10]
    assert summarize([("E", "rejected", 3, 1)])["cents_per_accepted"] is None
    print(report)
```

## Interpret the output

- **Coverage:** three of four tasks passed. Counting the retry as a fifth customer request would misstate the acceptance rate.
- **Cost:** (8 + 7 + 8 + 12 + 10) / 3 = 15 cents. Removing the rejected task from the numerator would hide the cost of failure. With no accepted tasks the ratio is undefined.
- **Time:** the accepted tasks took 4, 5 and 10 seconds. B includes both attempts. Replacing B's time with its last call alone would hide four seconds.

## Change one condition at a time

1. Change C's outcome to `accepted` and update the assertions to expect 11.25 cents and `[4, 5, 5, 10]`. Total spend stays fixed. Acceptance changes the unit cost.
2. Restore C. Remove B's second row. The program should reject an unfinished batch. Keep open tasks separate when comparing two snapshots.
3. Restore B. Suppose a reviewer spends 30 seconds on each of the four tasks at 18 currency units per hour. Review adds 60 cents to the batch. Fully loaded cost, before fixed overhead, is now (45 + 60) / 3 = 35 cents per accepted result.

## Move from an example to a real measurement

When instrumenting a workflow, preserve the logical task ID across retries and store the final review outcome separately from the transport status. See [tracing agent workflows](https://aimec.io/ai-agent-observability-in-production/) for the event context to capture. Keep prompts, customer identifiers and credentials out of a shared worksheet.

If comparing local runtimes, measure the complete task interval separately from token generation. [AIMEC's Ollama and llama.cpp experiment](https://aimec.io/ollama-vs-llama-cpp/) illustrates how repeated prompts can complicate warm timing comparisons. For parallel branches use wall-clock timestamps rather than adding overlapping durations.

For a runnable example of following a submitted job, use the [WebMCP tracing walkthrough](https://github.com/AimecLabs/aimec-webmcp-demo/blob/main/docs/TRACE_A_JOB.md). A completed job establishes execution. Apply the answer key separately to establish acceptance.
