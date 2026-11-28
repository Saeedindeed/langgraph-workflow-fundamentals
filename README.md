\# LangGraph Workflow Fundamentals



Hands-on implementations of stateful workflow orchestration and graph-based execution using Python and LangGraph.



\## Project Overview



This repository explores the fundamental components of LangGraph, focusing on shared state, node execution, workflow transitions, and graph visualization.



The objective is to build a practical foundation for developing stateful AI agent workflows.



\## Repository Structure



| File | Purpose |

|---|---|

| `hello\_agent\_1.py` | Sequential workflow implementation |

| `state.ipynb` | Exploration of state schemas and TypedDict |

| `langgraph.json` | LangGraph development server configuration |

| `pyproject.toml` | Project dependencies |

| `uv.lock` | Reproducible dependency management |



\## Workflow Architecture



```mermaid

flowchart TD

&#x20;   START --> add

&#x20;   add --> sub

&#x20;   sub --> mul

&#x20;   mul --> END

```



The workflow demonstrates how multiple nodes operate on a shared state and execute in a predefined sequence.



\## Implemented Concepts



\- StateGraph initialization

\- Node definition and registration

\- Directed edges and execution flow

\- Shared state management

\- TypedDict schemas

\- Graph compilation

\- Workflow execution and visualization



\## Technology Stack



\- Python 3.13

\- LangGraph

\- LangGraph Studio

\- Jupyter Notebook

\- uv

\- Visual Studio Code



\## Getting Started



Install project dependencies:



```bash

uv sync

```



Launch the LangGraph development server:



```bash

uv run langgraph dev

```



Open the Studio URL displayed in the terminal to visualize and execute the workflow.



\## Execution Example



For input values `a = 5` and `b = 3`, the workflow produces:



| Operation | Result |

|---|---|

| Addition | 8 |

| Subtraction | 2 |

| Multiplication | 15 |



The initial workflow uses deterministic Python functions and does not require an LLM or API credentials.



\## Project Status



This repository is an ongoing technical learning project.



Current implementations focus on sequential graph execution and TypedDict-based state management. Dataclasses, Pydantic validation, and more advanced workflow patterns are planned as the coursework progresses.



\## Acknowledgements



The implementations are based on guided coursework from the \[GenAI Development Agentic AI repository].



This repository documents my hands-on implementation, experimentation, and technical understanding of LangGraph fundamentals.

