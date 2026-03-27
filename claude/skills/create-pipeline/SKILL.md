---
name: create-pipeline
description: This skill should be used when wiring nodes into a pipeline or DAG using the tidydag Orchestrator, such as "create a pipeline that does X", "run these nodes in order", "build a workflow", or "orchestrate nodes". Covers building, running, and resuming pipelines.
version: 1.0.0
---

# Building a tidydag Pipeline with Orchestrator

## The Pattern

```python
from dataclasses import dataclass
from tidydag.orchestrator import Orchestrator

@dataclass
class MyState:
    results: list = None

orchestrator = Orchestrator()
orchestrator.add_node(node_a)
orchestrator.add_node(node_b)   # node_b declares parents=node_a internally
orchestrator.add_node(node_c)

result = orchestrator.run_sync(state=MyState())

if result.success:
    print(result.ctx.state.results)
else:
    print(f"Failed at {result.failed_node.name}: {result.reason}")
```

## Key rules

- `add_node` reads `node.parents` automatically — no need to pass edges separately.
- Node order passed to `add_node` does not matter; topology is resolved from `parents`.
- Nodes with no unsatisfied parents run concurrently in the same batch.
- A single node failure sets `orchestrator.stop = True` — no downstream nodes execute.
- Use `run_sync` for synchronous contexts, `await orchestrator.run(...)` inside async code.

## State and dependencies

```python
# State: mutable, shared across all nodes via ctx.state
@dataclass
class PipelineState:
    query: str
    answer: str | None = None

# Deps: read-only services injected at run time
@dataclass
class PipelineDeps:
    search_client: SearchClient
    llm_client: LLMClient

result = orchestrator.run_sync(state=PipelineState(query="tidydag"), deps=PipelineDeps(...))
```

## Resuming after failure

The orchestrator records every successfully completed node in `ctx.metadata.executed`. Pass the same `ctx` to a new `Orchestrator` to skip already-done nodes:

```python
# First run fails at node_c
result = await orchestrator.run(state=state)

# Fix the issue, then resume
resume = Orchestrator(ctx=orchestrator.ctx)
for node in all_nodes:
    resume.add_node(node)
await resume.run()   # node_a and node_b are skipped automatically
```

## Testing pattern

```python
import pytest
from dataclasses import dataclass
from tidydag.orchestrator import Orchestrator

@dataclass
class MockState:
    flow: tuple = tuple([])

@pytest.mark.asyncio
async def test_pipeline_runs_in_order():
    node_a = MyNode(name="a")
    node_b = MyNode(name="b", parents=node_a)
    node_c = MyNode(name="c", parents=node_a)
    node_d = MyNode(name="d", parents=[node_b, node_c])

    orchestrator = Orchestrator()
    for node in [node_a, node_b, node_c, node_d]:
        orchestrator.add_node(node)

    state = MockState()
    result = await orchestrator.run(state=state)

    assert result.success
    flow = {name: i for i, name in enumerate(state.flow)}
    assert flow["a"] < flow["b"] < flow["d"]
    assert flow["a"] < flow["c"] < flow["d"]


@pytest.mark.asyncio
async def test_pipeline_stops_on_failure():
    node_a = MyNode(name="a")
    node_b = MyNode(name="b", parents=node_a, fail=True)
    node_c = MyNode(name="c", parents=node_b)

    orchestrator = Orchestrator()
    for node in [node_a, node_b, node_c]:
        orchestrator.add_node(node)

    result = await orchestrator.run(state=MockState())

    assert not result.success
    assert result.failed_node.name == "b"
    assert "c" not in {n for n in state.flow}
```

## Checklist before finishing

1. Every node is added via `add_node` — parent wiring comes from the nodes themselves.
2. `state` holds mutable output; `deps` holds read-only services.
3. Tests verify: correct execution order, failure halts downstream nodes, and (if relevant) resume skips completed nodes.
