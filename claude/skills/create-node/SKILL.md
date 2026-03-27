---
name: create-node
description: This skill should be used when implementing a new tidydag Node, such as "create a web search node", "implement a node that does X", or "add a new node to the DAG". Provides the pattern for subclassing Node and writing its test.
version: 1.0.0
---

# Creating a tidydag Node

## The Contract

Every node is an async class that subclasses `Node` and implements `execute`. The method receives an `OrchestratorContext` and must return a `NodeState`.

```python
from tidydag import Node
from tidydag.node.base import OrchestratorContext, NodeState, SuccessState, ErrorState

class WebSearchNode(Node):
    def __init__(self, query: str, parents=None):
        super().__init__(name="web_search", parents=parents)
        self.query = query

    async def execute(self, ctx: OrchestratorContext) -> NodeState:
        try:
            # do the work using ctx.state, ctx.deps, or instance attributes
            results = await some_search_api(self.query)
            ctx.state.results = results
            return SuccessState()
        except Exception as e:
            return ErrorState(reason=str(e))
```

## Key rules

- `__init__` must call `super().__init__(name=..., parents=...)`.
- `parents` can be a single `Node`, an iterable of `Node`s, or `None` (root node).
- Return `SuccessState()` on success, `ErrorState(reason=...)` on failure.
- Use `ctx.state` to read/write shared DAG state, `ctx.deps` for injected dependencies.
- The `profile` method is optional — override it only if the node needs custom profiling data.

## Testing pattern

```python
import pytest
from tidydag import Node
from tidydag.node.base import OrchestratorContext, OrchestratorMetadata

class MockState:
    results = None

@pytest.mark.asyncio
async def test_web_search_node_success():
    # Arrange
    node = WebSearchNode(query="tidydag")
    ctx = OrchestratorContext(state=MockState(), deps=None)

    # Act
    result = await node.execute(ctx)

    # Assert
    assert result.success is True
    assert ctx.state.results is not None


def test_web_search_node_has_correct_parents():
    parent = WebSearchNode(query="first")
    child = WebSearchNode(query="second", parents=parent)

    assert parent in child.parents


def test_web_search_node_rejects_invalid_parents():
    with pytest.raises(ValueError):
        WebSearchNode(query="x", parents="not-a-node")
```

## Checklist before finishing

1. `execute` is `async` and returns a `NodeState`.
2. Happy path returns `SuccessState()`, errors return `ErrorState(reason=...)`.
3. Tests cover: success path, failure path, parent wiring, and invalid parent rejection.
