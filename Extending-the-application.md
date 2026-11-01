# Extending the Application

## Adding an optimization model

TODO: Provide a worked example covering:

- Model definition, assumptions, required inputs, and output quantities.
- Executor and semantic/forecast validation.
- Registration in CORE_REGISTRY.
- Selection rules, applicability conditions, and clarification questions.
- Compatible objective and constraint components.
- Result presentation, tests, and documentation.

## Adding an objective or constraint component

TODO: Explain component IDs, required facts, compatibility declarations,
and implementation in component_registry.py.

Distinguish linear builders from support implemented in analytical
or numerical executors. Registering compatibility alone does not
implement the mathematics for every executor.

## Adding an LLM provider

TODO: Describe configuration validation, model creation, dependencies,
error handling, and tests.

## Extending the interface

TODO: Explain UI builders, rendering, shared workflow events,
chat/form integration, and translations.

## Verifying an extension

TODO: Describe relevant registry, model, workflow, and UI tests.
Link to Testing and evaluation.