<html><head></head><body><h1>Extending the Application</h1>
<p>This page explains how to add an optimization model, an objective or constraint component, an LLM provider, or a change to the interface. It assumes familiarity with the wiki page <em>Application architecture</em>, in particular the model specification and the registries.</p>
<p>Most of the application is generated from the registries. A new core model or component automatically appears in the forms, is asked for by the chat assistant, is checked by the validator and is offered to the LLM through the model cards. In most cases, an extension therefore consists of <strong>implementing the mathematics, registering it and adding translations and tests</strong>.</p>
<h2>Adding an optimization model</h2>
<p>As a worked example, we outline a <strong>periodic-review (R,S) policy</strong>: every $R$ days, the inventory position is raised to an order-up-to level $S$. The application already asks whether inventory is reviewed continuously or periodically (<code>inventory_review</code>), but currently reports periodic review as unsupported.</p>
<h3>1. Definition, assumptions, required inputs and output quantities</h3>
<p>Create a module, e.g. <code>agentic_optimization/models/periodic_review/core.py</code>, with a <code>CORE_DEFINITION</code> of type <code>ModelCoreDefinition</code> (<code>models/types.py</code>):</p>

Element | Content in the example
-- | --
core_id | periodic_review_r_s
Name, description, decision | Name shown to users; what is decided (review interval and order-up-to level)
Assumptions | Statements the user may need to confirm, e.g. "Inventory is reviewed at fixed intervals."
Required forecast fields | Expected demand, forecast horizon, quantiles
Required facts | e.g. ordering cost, holding cost, shortage cost, lead time
Required objective components | Cost components that must always be part of the objective
Provided model quantities | Quantities that components can refer to, e.g. order_up_to_level


<p>For changes that affect model selection, a new core model, changed prompts or a new LLM, also run the model-selection evaluation with a real API key:</p>
<pre><code class="language-bash">uv run python -m agentic_optimization.evaluation.model_selection --repeats 3 --output report.json
</code></pre>
<p>It runs the descriptions in <code>evals/model_selection_cases.json</code> through the business intake and reports how often an accepted result is reached. Results and their interpretation are documented on the wiki page <em>Testing and evaluation</em>.</p></body></html># Extending the Application

This page explains how to add an optimization model, an objective or constraint component, an LLM provider, or a change to the interface. It assumes familiarity with the wiki page *Application architecture*, in particular the model specification and the registries.

Most of the application is generated from the registries. A new core model or component automatically appears in the forms, is asked for by the chat assistant, is checked by the validator and is offered to the LLM through the model cards. In most cases, an extension therefore consists of **implementing the mathematics, registering it and adding translations and tests**.

## Adding an optimization model

As a worked example, we outline a **periodic-review (R,S) policy**: every $R$ days, the inventory position is raised to an order-up-to level $S$. The application already asks whether inventory is reviewed continuously or periodically (`inventory_review`), but currently reports periodic review as unsupported.

### 1. Definition, assumptions, required inputs and output quantities

Create a module, e.g. `agentic_optimization/models/periodic_review/core.py`, with a `CORE_DEFINITION` of type `ModelCoreDefinition` (`models/types.py`):

| Element | Content in the example |
| --- | --- |
| `core_id` | `periodic_review_r_s` |
| Name, description, decision | Name shown to users; what is decided (review interval and order-up-to level) |
| Assumptions | Statements the user may need to confirm, e.g. "Inventory is reviewed at fixed intervals." |
| Required forecast fields | Expected demand, forecast horizon, quantiles |
| Required facts | e.g. ordering cost, holding cost, shortage cost, lead time |
| Required objective components | Cost components that must always be part of the objective |
| Provided model quantities | Quantities that components can refer to, e.g. `order_up_to_level` |

The model card for the LLM (`models/core_model_cards.py`) is generated from this definition, so the LLM learns about the new model without prompt changes.

### 2. Executor and validation

In the same module, implement:

- `execute_periodic_review_r_s(specification) -> OptimizationExecutionResult`: reads the facts and forecast, calculates the policy and returns decisions, metrics, objective value and status (see `models/reorder_point/core.py` for a numerical example and `models/eoq/core.py` for an analytical one).
- A **forecast validator** and a **semantic validator** that return a list of user-facing error messages, e.g. "The review interval must be positive."
- Forecast preparation, if needed, in `models/forecast_adapter.py` (the (Q,r) model, for example, derives the standard deviation of lead-time demand from the quantiles).

For a model solved as a linear program, also provide a `builder` that creates the base LP model. Components then add their terms through their `linear_builder` (see the newsvendor in `models/newsvendor/single_period.py`).

### 3. Registration in CORE_REGISTRY

Add an entry in `models/core_registry.py`:

```python
CORE_REGISTRY = {
    ...,
    PERIODIC_REVIEW_R_S_DEFINITION["core_id"]: {
        "definition": PERIODIC_REVIEW_R_S_DEFINITION,
        "solution_method": "numerical",          # or "analytical", "linear_programming"
        "semantic_validator": validate_periodic_review_semantics,
        "executor": execute_periodic_review_r_s,
        "forecast_validator": validate_periodic_review_forecast,
        # "builder": ...                         # only for linear programs
    },
}
```

`execute_model_specification()` dispatches through this registry, so no further changes to the execution code are needed.

### 4. Selection rules, applicability conditions and clarification questions

The model must become selectable from the user's description:

| File | What to add |
| --- | --- |
| `models/core_selection_catalog.py` | A rule in `CORE_SELECTION_RULES` with the compatible profile values, e.g. `procurement_pattern = recurring` and `inventory_review = periodic`. Only models whose rules match the profile are offered to the LLM as candidates. |
| `models/core_applicability.py` | The model's assumptions as conditions in `CORE_CONDITIONS`, their wording in `CONDITION_LABELS` and `CONDITION_GUIDANCE`, and in `PROFILE_CONDITIONS` which profile answers already confirm a condition. |
| `ui/business_problem_form.py` | A question in `APPLICABILITY_QUESTION_PROMPTS` for each new condition. It is asked when the description neither supports nor contradicts the condition. |

The question planner (`models/core_question_planner.py`) then decides automatically when a question is needed to distinguish the new model from the others.

### 5. Compatible objective and constraint components

In `models/component_registry.py`, add the new `core_id` to `compatible_core_ids` of every component the model supports. For models that are **not** solved as linear programs, the executor must also implement each supported constraint itself (see [[Adding an objective or constraint component](https://claude.ai/chat/2b3f24a9-5f6e-4ca3-912a-3032303af862?artifact=3e9d33aa-e793-4386-ab82-19a783775e89#adding-an-objective-or-constraint-component)](#adding-an-objective-or-constraint-component)).

### 6. Result presentation, tests and documentation

- `ui/modular_result_builder.py`: labels for the objective value (`OBJECTIVE_LABELS_BY_CORE`) and any new metrics (`METRIC_LABELS`).
- `i18n/en.py`: English translations of all new German texts (definition, assumptions, questions, errors, labels).
- Tests under `tests/models/<model>/` for the executor and the validators, and a test that selects the model from a profile.
- New descriptions in `evals/model_selection_cases.json` so that the [[model-selection evaluation](https://claude.ai/chat/2b3f24a9-5f6e-4ca3-912a-3032303af862?artifact=3e9d33aa-e793-4386-ab82-19a783775e89#verifying-an-extension)](#verifying-an-extension) covers the model.
- Documentation of theory and assumptions on the wiki page *Optimization models and theory*.

## Adding an objective or constraint component

Components add a term to the objective function or a constraint to a core model. They are defined in `models/component_registry.py`, in `OBJECTIVE_COMPONENTS` and `CONSTRAINT_COMPONENTS`.

### Component definition

| Key | Meaning |
| --- | --- |
| `component_id` | Unique identifier, used in the model specification |
| `name` | Name shown in the forms and the review (German, translated via `i18n/en.py`) |
| `scope` | Constraints only: `per_product` (one constraint per product) or `global` (e.g. a shared budget) |
| `compatible_core_ids` | Core models the component may be combined with |
| `required_model_quantities` | Model quantities the component refers to, e.g. `order_quantity` |
| `required_product_facts`, `required_global_facts` | Field definitions (name, label, type, unit, range, help) of facts the component needs |
| `parameters` | Constraints only: field definitions of the constraint parameters, e.g. the maximum quantity |
| `selection_guidance` | Optional hint for the LLM on when to select the component |
| `linear_builder` | Function that adds the term or constraint to a linear program |

The required facts and parameters automatically become input fields in form 3. The chat assistant asks for them, and they are validated like every other input.

### Worked example: minimum order value

A supplier only delivers if the purchase value of an order reaches a minimum amount ("Der Großhändler liefert erst ab 2.000 €").

**Linear builder:**

```python
def build_minimum_order_value(
    specification: ModelSpecification,
    context: ModelBuildContext,
    constraint: ConstraintSpecification,
    constraint_index: int,
) -> None:
    """The purchase value of the order must reach the minimum order value."""

    product_id = constraint["product_id"]
    product = next(
        p for p in specification["products"] if p["product_id"] == product_id
    )
    unit_cost = float(product["facts"]["purchase_cost"])
    minimum_value = float(constraint["parameters"]["value"])
    order_quantity = context.get_quantity("order_quantity", product_id)

    context.model += (
        unit_cost * order_quantity >= minimum_value,
        f"minimum_order_value_{constraint_index}",
    )
```

**Registry entry** in `CONSTRAINT_COMPONENTS`:

```python
"minimum_order_value": {
    "component_id": "minimum_order_value",
    "name": "Mindestbestellwert",
    "scope": "per_product",
    "compatible_core_ids": ["single_period_newsvendor"],
    "required_model_quantities": ["order_quantity"],
    "required_product_facts": [
        {"name": "purchase_cost", "label": "Einkaufskosten pro Einheit",
         "type": "number", "required": True, "min_value": 0.0,
         "unit": "€ pro Einheit", "help": "Kosten für den Einkauf einer Einheit."},
    ],
    "required_global_facts": [],
    "parameters": [
        {"name": "value", "label": "Mindestbestellwert", "type": "number",
         "required": True, "min_value": 0.0, "unit": "€",
         "help": "Mindestwert einer Bestellung beim Lieferanten."},
    ],
    "selection_guidance": "Select if the supplier only delivers above a minimum order value.",
    "linear_builder": build_minimum_order_value,
},
```

With the inputs of the Christmas-tree example on the wiki page *Demo use cases* (selling price 25 €, purchase cost 10 €, salvage value 3 €, without the maximum order quantity), the prototype recommends about 323 trees with an expected profit of 3,514.22 €. With a minimum order value of 3,500 €, the solver returns 350 trees ($3{,}500 / 10$) and an expected profit of 3,448.75 €. The constraint is binding and lowers the expected profit, as expected.

### Linear builders versus analytical and numerical executors

Only the newsvendor model is solved as a linear program. EOQ and (Q,r) are solved with a formula and an integer search. They **do not** call `linear_builder`. Instead, their executors read the active constraints from the specification and apply them directly. For example, the EOQ executor restricts the candidate order quantities to the allowed range and multiples (see the handling of `maximum_order_quantity` in `models/eoq/core.py`).

Registering compatibility alone does not implement the mathematics for every executor. Add a `core_id` to `compatible_core_ids` only once the corresponding executor actually enforces the constraint.

### Recognizing the component in the chat

The LLM selects components based on `selection_guidance`. In addition, `ui/chat_mentions.py` contains deterministic rules (`_COMPONENT_RULES`) that detect explicitly named constraints such as "Höchstbestellmenge von 250", enable the component and fill in the value. To make a new constraint equally reliable in the chat, add a rule there with German and English patterns. Add the field's typical terms to `FIELD_TERMS` so that values mentioned with other terms are not mapped to it.

## Adding an LLM provider

The application currently supports OpenAI, Anthropic and Groq through LangChain.

| Step | File | What to do |
| --- | --- | --- |
| Configuration validation | `configuration/llm_config.py` | Add the provider name to `VALID_LLM_PROVIDERS`. `load_llm_configuration()` rejects unknown providers with a clear message. |
| Model creation | `llm/factory.py` | `create_chat_model()` uses LangChain's `init_chat_model(model, model_provider, api_key, …)`. Check that the provider is supported by `init_chat_model` and whether provider-specific options are needed (e.g. `reasoning_effort` is only passed to OpenAI and Groq). |
| Dependencies | `pyproject.toml` | Add the LangChain integration package, e.g. `uv add langchain-mistralai`, and commit `uv.lock`. |
| Error handling | `llm/errors.py` | Add the provider SDK's module name to `_load_provider_errors()`. Its exceptions (rate limit, authentication, timeout, connection, model not found) are then shown as readable messages instead of a traceback. |
| Configuration example | `example.env`, README | Document `LLM_PROVIDER`, `LLM_MODEL` and any special options. |
| Tests | `tests/configuration/test_llm_config.py`, `tests/llm/test_errors.py` | Test that the provider is accepted, that options are passed correctly (mock `init_chat_model`) and that its errors are classified. |

Using another model of an existing provider requires no code change. Only `LLM_MODEL` in the `.env` changes. All prompts expect JSON responses. A new model should be checked with the [[model-selection evaluation](https://claude.ai/chat/2b3f24a9-5f6e-4ca3-912a-3032303af862?artifact=3e9d33aa-e793-4386-ab82-19a783775e89#verifying-an-extension)](#verifying-an-extension) before it is used.

## Extending the interface

### UI builders and rendering

Each step of the interface is split into a **builder**, which prepares the data and is independent of Streamlit, and a **page**, which renders it:

| Step | Builder | Page |
| --- | --- | --- |
| Description and clarification (forms 1–2) | `business_intake_view_builder.py`, `business_problem_form.py` | `business_intake_page.py`, `business_clarification_page.py` |
| Product list | `modular_product_list.py`, `modular_table_builder.py` | `modular_product_list_page.py` |
| Model inputs (form 3) | `modular_input_builder.py`, `field_renderer.py`, `modular_form_parser.py` | `modular_input_page.py` |
| Review (form 4) | `modular_review_builder.py` | `modular_review_page.py` |
| Result (form 5) | `modular_result_builder.py` | `modular_result_page.py` |
| Chat assistant | `chat_assistant_builder.py`, `chat_mentions.py` | `chat_assistant_panel.py` |
| Recognized requirements | – | `requirements_panel.py` |

New logic should go into the builder so it can be unit-tested. Pages should only display data and return the user's action.

### Shared workflow events

Pages do not call agents or models directly. They return an action that a handler in `app.py` turns into a workflow event (see the wiki page *Application architecture*). A new user action therefore needs:

1. A handler function in `app.py` that calls `invoke_event()` with an existing or new event.
2. For a new event: a constant in `state.py`, a node in `graph.py` and a branch in `route_workflow()`.
3. If the action changes inputs or components: a call to `invalidate_optimization_state()` so that earlier results are discarded.

### Chat and form integration

The chat assistant calls the same handlers through `ChatWorkflowHandlers` in `chat_assistant_panel.py`. If a new action should also be available in the chat:

- Add the handler to `ChatWorkflowHandlers` and pass it in from `app.py`.
- Describe the new option in the context the assistant receives for the respective step (`build_chat_context()` in `chat_assistant_builder.py`) and add the action to the allowed outputs.
- Extend the response validation in `agents/chat_assistant_agent.py` so that only the new, allowed action is accepted.

Values from the chat must always go through `resolve_input_submissions()`. It applies the same validation as the forms.

### Translations

All visible text is written in German and wrapped in `t("…")`, with named placeholders: `t("Noch {count} Angaben offen", count=n)`. Add the English translation to `i18n/en.py`. The test `tests/i18n/test_translations.py` collects all `t()` texts and registry labels and fails if a translation is missing or the placeholders differ. Prompts for LLM steps that answer the user append `language_instruction()` so the answer follows the selected interface language.

## Verifying an extension

Run the complete test suite before every commit:

```bash
uv run pytest -q
```

The tests run without an API key. LLM calls are replaced by a simulated model that answers based on the system prompt.

| Change | Relevant tests |
| --- | --- |
| Core model | `tests/models/<model>/` (executor, validators), `tests/models/test_core_selection_catalog.py`, `tests/models/test_core_applicability.py`, `tests/models/test_core_question_planner.py` |
| Component | `tests/models/test_component_catalog.py`, builder tests under `tests/models/newsvendor/`, executor tests for EOQ/(Q,r) if supported |
| Registry consistency | `tests/models/test_registry_validator.py` |
| Agents and prompts | `tests/agents/` (response validation, evidence checks) |
| Interface and chat | `tests/ui/`, including `test_chat_mentions.py` for mapping rules |
| End-to-end workflow | `tests/workflow/` (complete runs with Streamlit's `AppTest`) |
| Translations | `tests/i18n/` |
| LLM provider | `tests/configuration/`, `tests/llm/` |

For changes that affect model selection, a new core model, changed prompts or a new LLM, also run the model-selection evaluation with a real API key:

```bash
uv run python -m agentic_optimization.evaluation.model_selection --repeats 3 --output report.json
```

It runs the descriptions in `evals/model_selection_cases.json` through the business intake and reports how often an accepted result is reached. Results and their interpretation are documented on the wiki page *Testing and evaluation*.