# Application Architecture

## Overview

The application uses Streamlit for its user interface and LangGraph
to coordinate the optimization workflow. Business requirements are
translated into structured model specifications, validated, and
executed through registered optimization models.

## Python package structure

| Location | Responsibility |
| --- | --- |
| `app.py` | Application entry point, session handling, and UI/workflow coordination. |
| `agentic_optimization/ui/` | Streamlit pages, forms, chat interface, and presentation builders. |
| `agentic_optimization/agents/` | LLM-assisted processing and workflow nodes. |
| `agentic_optimization/graph.py` | LangGraph construction and event-based routing. |
| `agentic_optimization/state.py` | Shared workflow state, events, statuses, and invalidation. |
| `agentic_optimization/models/` | Model definitions, registries, validation, compilation, and execution. |
| `agentic_optimization/configuration/` | Application configuration loading. |
| `agentic_optimization/llm/` | Model creation, response processing, evidence handling, and errors. |
| `agentic_optimization/i18n/` | Translation support. |
| `agentic_optimization/evaluation/` | Model-selection evaluation. |
| `tests/` | Automated tests. |

## Workflow and state transitions

TODO: Explain how UI actions create events, how the graph processes
them, and how workflow statuses determine the next UI page.

## Data structures

TODO: Describe GraphState, BusinessProblemProfile, ModelSpecification,
and OptimizationExecutionResult, with a small example.

## LLM and deterministic processing

TODO: Identify which decisions involve an LLM and which validations,
model construction steps, and calculations are deterministic.

## Model execution

The registered solution methods currently include linear programming
for Newsvendor, an analytical method for EOQ, and a numerical method
for continuous-review (Q,R).

TODO: Explain dispatch through CORE_REGISTRY and how results reach the UI.

## Design decisions and limitations

TODO: Document architectural choices, alternatives, and current limits.