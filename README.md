# LangGraph Workflow Fundamentals

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Workflow-1C3C3C)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

Practical implementations of stateful workflow orchestration using Python and LangGraph.

## Features

- Graph-based workflow orchestration
- Shared state management
- Node registration and directed edges
- TypedDict state schemas
- Graph compilation and execution
- Interactive visualization using LangGraph Studio

## Workflow Architecture

```mermaid
flowchart TD
    START --> add
    add --> sub
    sub --> mul
    mul --> END
```

Each node performs an operation and updates the shared workflow state.

## Repository Structure

| File | Description |
| --- | --- |
| `hello_agent_1.py` | Sequential graph implementation |
| `state.ipynb` | State management experiments |
| `langgraph.json` | Development server configuration |
| `pyproject.toml` | Project dependencies |
| `uv.lock` | Dependency lock file |

## Getting Started

Install dependencies:

```bash
uv sync
```

Launch the development server:

```bash
uv run langgraph dev
```

Open the Studio URL displayed in the terminal.

## Execution Example

Input:

```json
{
  "a": 5,
  "b": 3,
  "sum": null,
  "product": null,
  "diff": null
}
```

Output:

```json
{
  "a": 5,
  "b": 3,
  "sum": 8,
  "product": 15,
  "diff": 2
}
```

This workflow uses deterministic Python functions and does not require an LLM API key.

## Development Progress

- [x] Sequential workflows
- [x] Nodes and edges
- [x] Graph compilation
- [x] LangGraph Studio
- [x] TypedDict fundamentals
- [ ] Optional state fields
- [ ] Dataclass state
- [ ] Pydantic state validation

## About

An ongoing hands-on learning project focused on developing practical skills in AI agent development and stateful workflow orchestration.