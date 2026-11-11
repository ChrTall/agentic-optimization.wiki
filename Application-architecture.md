<html><head></head><body><h1>Application Architecture</h1>
<h2>Overview</h2>
<p>The application uses Streamlit for its user interface and LangGraph
to coordinate the optimization workflow. Business requirements are
translated into structured model specifications, validated, and
executed through registered optimization models.</p>
<p>The architecture follows one guiding principle: <strong>the LLM proposes,
deterministic code validates and calculates.</strong> Language models are used
to understand the user's description, ask follow-up questions, suggest
model components and explain results. They never generate formulas or
solver code, and they never calculate the recommendation themselves
(see <a href="https://claude.ai/chat/Model-Scope-and-Prototype-Evolution">Model scope and prototype evolution</a>).</p>
<pre><code class="language-mermaid">flowchart TB
    UI["&lt;b&gt;User interface&lt;/b&gt; (Streamlit)&lt;br/&gt;app.py, agentic_optimization/ui/&lt;br/&gt;chat assistant + forms"]
    WF["&lt;b&gt;Workflow&lt;/b&gt; (LangGraph)&lt;br/&gt;graph.py, state.py&lt;br/&gt;event-routed state graph"]
    AG["&lt;b&gt;LLM-assisted steps&lt;/b&gt;&lt;br/&gt;agentic_optimization/agents/&lt;br/&gt;profile, core candidates, facts, components, explanations"]
    MD["&lt;b&gt;Deterministic model layer&lt;/b&gt;&lt;br/&gt;agentic_optimization/models/&lt;br/&gt;registries, validation, model building, execution"]
    UI --&gt;|event + state| WF
    WF --&gt; AG
    WF --&gt; MD
    AG --&gt;|structured proposals with evidence| MD
    MD --&gt;|validated specification / result| UI
</code></pre>
<h2>Python package structure</h2>

Location | Responsibility
-- | --
app.py | Application entry point, session handling, and UI/workflow coordination.
agentic_optimization/ui/ | Streamlit pages, forms, chat interface, and presentation builders.
agentic_optimization/agents/ | LLM-assisted processing and workflow nodes.
agentic_optimization/graph.py | LangGraph construction and event-based routing.
agentic_optimization/state.py | Shared workflow state, events, statuses, and invalidation.
agentic_optimization/models/ | Model definitions, registries, validation, compilation, and execution.
agentic_optimization/configuration/ | Application configuration loading.
agentic_optimization/llm/ | Model creation, response processing, evidence handling, and errors.
agentic_optimization/i18n/ | Translation support.
agentic_optimization/evaluation/ | Model-selection evaluation.
tests/ | Automated tests.


<p><strong>Current limitations</strong></p>
<ul>
<li>Only the three registered core models are supported. Other situations are recognized as unsupported rather than approximated.</li>
<li>Constraints for EOQ and (Q,r) must be implemented separately in each executor. Registering compatibility alone does not add the mathematics.</li>
<li>Several LLM steps run one after another during intake and model preparation, which leads to waiting times of several seconds.</li>
<li>The deterministic mapping rules rely on German and English keywords and therefore do not cover every phrasing.</li>
<li>The state lives in the Streamlit session. There is no persistence across sessions.</li>
</ul>
<h2>References</h2>
<p>LangChain (n.d.). <em>LangGraph overview</em>. <a href="https://docs.langchain.com/oss/python/langgraph/overview">https://docs.langchain.com/oss/python/langgraph/overview</a></p>
<p>Mitchell, S., O'Sullivan, M. and Dunning, I. (2011). <em>PuLP: A Linear Programming Toolkit for Python</em>. The University of Auckland. <a href="https://optimization-online.org/2011/09/3178/">https://optimization-online.org/2011/09/3178/</a></p>
<p>Streamlit (n.d.). <em>Streamlit documentation</em>. <a href="https://docs.streamlit.io/">https://docs.streamlit.io</a></p>
<h2>Related Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/Extending-the-application">Extending the application</a></li>
<li><a href="https://claude.ai/chat/Chat-assistant">Chat assistant</a></li>
<li><a href="https://claude.ai/chat/Optimization-models-and-theory">Optimization models and theory</a></li>
<li><a href="https://claude.ai/chat/Model-Scope-and-Prototype-Evolution">Model scope and prototype evolution</a></li>
</ul></body></html># Application Architecture

## Overview

The application uses Streamlit for its user interface and LangGraph
to coordinate the optimization workflow. Business requirements are
translated into structured model specifications, validated, and
executed through registered optimization models.

The architecture follows one guiding principle: **the LLM proposes,
deterministic code validates and calculates.** Language models are used
to understand the user's description, ask follow-up questions, suggest
model components and explain results. They never generate formulas or
solver code, and they never calculate the recommendation themselves
(see [[Model scope and prototype evolution](https://claude.ai/chat/Model-Scope-and-Prototype-Evolution)](Model-Scope-and-Prototype-Evolution)).

```mermaid
flowchart TB
    UI["<b>User interface</b> (Streamlit)<br/>app.py, agentic_optimization/ui/<br/>chat assistant + forms"]
    WF["<b>Workflow</b> (LangGraph)<br/>graph.py, state.py<br/>event-routed state graph"]
    AG["<b>LLM-assisted steps</b><br/>agentic_optimization/agents/<br/>profile, core candidates, facts, components, explanations"]
    MD["<b>Deterministic model layer</b><br/>agentic_optimization/models/<br/>registries, validation, model building, execution"]
    UI -->|event + state| WF
    WF --> AG
    WF --> MD
    AG -->|structured proposals with evidence| MD
    MD -->|validated specification / result| UI
```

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

Within these packages, the most important files are:

| File | Responsibility |
| --- | --- |
| `agents/business_intake_nodes.py` | Business intake: profile analysis, core candidates, applicability checks, clarification questions, product name. |
| `agents/modular_model_agent.py` | Model preparation chain: fact extraction → component selection → integrity check (an optional coverage audit exists but is disabled in the application workflow). |
| `agents/modular_workflow_nodes.py` | Graph nodes for preparing, editing, filling in and executing the model specification. |
| `agents/chat_assistant_agent.py` | Chat assistant and recall of earlier statements. |
| `models/core_registry.py` | `CORE_REGISTRY`: the registered core models (EOQ, newsvendor, (Q,r)). |
| `models/component_registry.py` | `OBJECTIVE_COMPONENTS` and `CONSTRAINT_COMPONENTS`: registered objective terms and constraints. |
| `models/validator.py` | Validates a model specification and lists the inputs that are still missing. |
| `models/execution.py` | Dispatches a specification to the registered executor. |
| `ui/chat_mentions.py` | Deterministic rules that check the mapping between chat statements and form fields. |

**Conventions**

- Logic that can be tested without Streamlit lives in `models/` and in the `*_builder.py` files in `ui/`. The `*_page.py` and `*_panel.py` files only render and forward user actions.
- `models/` does not import from `agents/` or `ui/`. The mathematical layer therefore works independently of the LLM.
- All user-facing text is written in German and wrapped in `t("…")`. English translations live in `i18n/en.py`.

## Workflow and state transitions

### From user action to graph run

Every user action is turned into a **workflow event**. The forms and the chat assistant call the same handler functions in `app.py`, so both paths trigger identical events. A handler sets the event in the `control` section of the state and invokes the compiled graph (`invoke_event()` in `app.py`):

```python
result_state = workflow.invoke({
    **graph_state,
    "control": {**graph_state.get("control", {}), "event": event},
})
```

`route_workflow()` in `graph.py` reads the event and jumps directly to the matching node. Each graph run is short: it processes one event and ends. The application does not keep a long-running agent loop. The state between runs is stored in `st.session_state.graph_state`.

```mermaid
flowchart LR
    A["Form or chat action"] --> H["Handler in app.py"]
    H -->|"control.event"| G["route_workflow()"]
    G --> N["Workflow node"]
    N -->|"control.workflow_status"| R["route_ui_from_graph_state()"]
    R --> P["Next UI step"]
```

### Events and graph nodes

| Event | Graph node | Triggered by |
| --- | --- | --- |
| `business_intake_requested` | `business_intake` → (if a core was selected) `initialize_business_modular_core` | Problem description, answers to clarification questions, corrections in the requirements panel |
| `modular_product_schema_requested` | `prepare_modular_product_schema` | Core selected, several products without names yet |
| `modular_model_preparation_requested` | `prepare_modular_model` | Core selected and products known |
| `modular_inputs_submitted` | `apply_modular_model_inputs` | Values entered in the forms or extracted from the chat |
| `modular_specification_edited` | `apply_modular_specification_edits` | Optional components enabled or disabled, product renamed |
| `modular_requirement_exclusions_confirmed` | `confirm_modular_requirement_exclusions` | User confirms that an unsupported requirement is not part of the calculation |
| `modular_review_explanation_requested` | `prepare_modular_review_explanation` | Explanation requested in the review step |
| `modular_optimization_requested` | `execute_modular_model` | Calculation started after review |
| `modular_result_explanation_requested` | `prepare_modular_result_explanation` | Explanation of the result requested |

`business_intake` is the only node with a conditional successor (`route_after_business_intake()`). All other nodes end the run.

### From workflow status to UI step

Each node ends by setting `control.workflow_status`. The UI translates this status into the next page (`route_ui_from_graph_state()` and `advance_after_business_intake()` in `app.py`):

| Workflow status | UI step |
| --- | --- |
| `needs_business_profile_input` | Clarification questions (form 2) |
| `business_core_selected` | Triggers model preparation automatically, then continues below |
| `business_case_unsupported`, `business_profile_analysis_failed` | Problem description (form 1) with a message |
| `product_table_ready` | Product list (several products) |
| `needs_model_specific_inputs`, `model_inputs_invalid` | Model inputs (form 3) |
| `ready_for_review` | Form 3 until the user clicks *Weiter zur Überprüfung*, then review (form 4) |
| `optimization_completed`, `optimization_failed` | Result (form 5) |
| `model_unsupported` | Message that the situation cannot be modeled |

The switch from form 3 to the review is not a separate event. The UI sets the flag `modular_model.inputs_confirmed` and routes to the review once the specification is complete.

### Invalidation

Whenever inputs or active components change, `invalidate_optimization_state()` in `state.py` resets everything that depends on them: review confirmation, input confirmation, optimization result and explanations. A result can therefore never belong to inputs that have since changed.

## Data structures

All structures are `TypedDict`s, so they can be stored in the Streamlit session and in the LangGraph state without conversion.

### GraphState

The shared state of the workflow (`state.py`) has three main sections:

| Section | Type | Content |
| --- | --- | --- |
| `control` | `ControlState` | `event` that started the current run and the resulting `workflow_status` |
| `business_intake` | `BusinessIntakeState` | Business profile, open and answered clarification questions, core candidates, applicability findings, chosen core, product name, user corrections (`profile_overrides`) |
| `modular_model` | `ModularModelState` | Selected core, component proposal, **model specification**, validation result, confirmation flags, optimization result, explanations |

`raw_input` additionally holds the user's description.

### BusinessProblemProfile

The model-neutral description of the business situation (`models/problem_profile.py`). Each field is a `ProfileField` with a value, a knowledge status and its evidence:

```json
{
  "procurement_pattern": {
    "value": "one_time",
    "status": "inferred",
    "evidence": [{"source_id": "raw_input", "source_type": "free_text",
                  "excerpt": "einmal vor Saisonbeginn"}]
  }
}
```

The fields are `recommendation`, `procurement_pattern`, `replenishment_during_period`, `inventory_review`, `product_scope`, `product_ids`, `primary_goal` and `forecasts`. The status is one of `missing`, `user_unknown`, `inferred`, `confirmed`, `ambiguous` or `conflict`. An LLM may only set `inferred` and must provide a verbatim excerpt from the user's text as evidence. `confirmed` is only set by explicit user answers.

### ModelSpecification

The complete, solver-independent description of what is calculated (`models/specification.py`):

```json
{
  "core_id": "single_period_newsvendor",
  "products": [{
    "product_id": "Nordmanntanne",
    "forecast": {
      "expected_value": 280,
      "horizon_days": 24,
      "quantiles": [{"level": 0.1, "value": 200},
                    {"level": 0.5, "value": 280},
                    {"level": 0.9, "value": 350}]
    },
    "facts": {"selling_price": 39, "purchase_cost": 18, "salvage_value": 5}
  }],
  "global_facts": {},
  "objective": {"sense": "maximize",
                "component_ids": ["sales_revenue", "purchase_cost", "salvage_revenue"]},
  "constraints": [{"component_id": "maximum_order_quantity",
                   "product_id": "Nordmanntanne",
                   "parameters": {"quantity": 260}}]
}
```

The required fields are derived from the registries: the core model declares its forecast fields and facts, and each active component declares its own facts and parameters. `validate_model_specification()` in `models/validator.py` returns a `SpecificationValidationResult` with `is_valid`, `errors` and the list of `missing_inputs`. The input form and the chat assistant ask for exactly these missing inputs.

### OptimizationExecutionResult

The solver-independent result (`models/execution.py`):

| Field | Content |
| --- | --- |
| `status` | Execution status: `optimal`, `feasible`, `infeasible`, `unbounded`, `iteration_limit` or `failed` |
| `solution_method` | `linear_programming`, `analytical` or `numerical` |
| `objective_value` | Expected profit or expected annual cost |
| `decisions` | Decision values, e.g. order quantity per product, reorder point |
| `metrics` | Further key figures, e.g. expected sales, leftover inventory, shortage |
| `technical_representation` | Optional technical model view (e.g. LP formulation) |
| `errors`, `warnings` | Messages for the user |

`ui/modular_result_builder.py` translates the result into readable labels such as *Erwarteter Gewinn* or *Bestellmenge*.

## LLM and deterministic processing

| Step | LLM-assisted | Deterministic |
| --- | --- | --- |
| Business profile | Extracts profile values with verbatim evidence | Evidence check (`llm/evidence.py`), allowed values, user corrections take precedence |
| Core selection | Proposes plausible core candidates | `select_model_core()` checks candidates against the profile and the selection catalog; `plan_next_core_question()` decides which clarification question is needed |
| Applicability | Finds statements that support or contradict model assumptions | Unclear assumptions are asked as questions or shown for confirmation in the review |
| Facts | Extracts numerical values from the text | Same field validation as form inputs (types, ranges, increasing quantiles) |
| Components | Proposes objective terms and constraints | Only registered components compatible with the core are accepted; an integrity check corrects inconsistent selections |
| Chat assistant | Interprets messages, maps values to open fields, explains | Keyword and unit checks (`ui/chat_mentions.py`), same validation as forms, same workflow events |
| Model building and solving | – | Registered builders and executors, PuLP/CBC for linear programs |
| Explanations | Explains review and results in plain language | Numbers are taken from the result, not generated |

Every LLM response is expected as JSON and is validated before it enters the state. Invalid responses are rejected or retried with a correction prompt. The user can see and correct every recognized value: in the requirements panel, in the forms and in the review before the calculation.

## Model execution

The registered solution methods currently include linear programming
for Newsvendor, an analytical method for EOQ, and a numerical method
for continuous-review (Q,R).

### Dispatch through CORE_REGISTRY

Each entry of `CORE_REGISTRY` (`models/core_registry.py`) bundles everything the application needs for one core model:

| Key | Purpose |
| --- | --- |
| `definition` | Name, description, decision, assumptions, required forecast fields and facts, required objective components, provided model quantities (e.g. `order_quantity`) |
| `solution_method` | `linear_programming`, `analytical` or `numerical` |
| `builder` | Only for linear programs: creates the base LP model to which components add their terms |
| `executor` | `execute_<model>(specification) -> OptimizationExecutionResult` |
| `semantic_validator`, `forecast_validator` | Model-specific checks of facts and forecasts |

`execute_model_specification()` looks up the `core_id` and calls the registered executor:

```python
registered_core = CORE_REGISTRY.get(specification["core_id"])
return registered_core["executor"](specification)
```

For the **newsvendor**, the executor builds a scenario-based linear program: the base builder creates the decision variables and the scenario balance constraints, and each active component adds its objective term or constraint through its `linear_builder`. The model is solved with PuLP and the CBC solver. **EOQ** and **(Q,r)** do not use linear programming. Their executors evaluate supported constraints directly in the analytical formula or the integer search (see [[Optimization models and theory](https://claude.ai/chat/Optimization-models-and-theory)](Optimization-models-and-theory)).

### How results reach the UI

`execute_modular_model` stores the result in `modular_model.optimization_result` and sets `optimization_completed` or `optimization_failed`. The UI then shows the result page. `modular_result_builder.py` turns the result into labeled metrics, and the result explanation agent can describe it in plain language on request.

## Design decisions and limitations

| Decision | Reason | Alternative not chosen |
| --- | --- | --- |
| Registered core models and components instead of LLM-generated formulations | Every possible model is implemented and tested in advance; no silent modeling errors (see [[Model scope and prototype evolution](https://claude.ai/chat/Model-Scope-and-Prototype-Evolution)](Model-Scope-and-Prototype-Evolution)) | Free generation of formulas or solver code by the LLM |
| Several narrow LLM steps instead of one general agent | Small tasks with a fixed JSON format are more reliable and can be validated and tested individually | One agent with tool access for the whole process |
| Event-routed graph with short runs | Every step is explicit and can be interrupted for a clarification question; the state is serializable and testable | A long-running autonomous agent loop |
| Verbatim evidence for every recognized value | Prevents the LLM from adding information the user did not provide; makes recognitions transparent | Accepting LLM output without evidence |
| Forms and chat share handlers, events and validation | No duplicated logic; chat input cannot bypass validation; users can always check and correct values in the forms | Separate chat and form workflows |
| Explicit review and confirmation before calculation | The user remains responsible for the decision; unconfirmed assumptions become visible | Calculating automatically once all inputs are present |
| Deterministic mapping rules in addition to the LLM | Covers observed error patterns (e.g. a selling price stored as purchase cost) reliably and testably | Relying on the prompt alone |
| Provider-independent LLM access via LangChain | Model and provider can be changed in `.env` (OpenAI, Anthropic, Groq) | Binding to one provider's SDK |

**Current limitations**

- Only the three registered core models are supported. Other situations are recognized as unsupported rather than approximated.
- Constraints for EOQ and (Q,r) must be implemented separately in each executor. Registering compatibility alone does not add the mathematics.
- Several LLM steps run one after another during intake and model preparation, which leads to waiting times of several seconds.
- The deterministic mapping rules rely on German and English keywords and therefore do not cover every phrasing.
- The state lives in the Streamlit session. There is no persistence across sessions.

## References

LangChain (n.d.). *LangGraph overview*. [https://docs.langchain.com/oss/python/langgraph/overview](https://docs.langchain.com/oss/python/langgraph/overview)

Mitchell, S., O'Sullivan, M. and Dunning, I. (2011). *PuLP: A Linear Programming Toolkit for Python*. The University of Auckland. [https://optimization-online.org/2011/09/3178/](https://optimization-online.org/2011/09/3178/)

Streamlit (n.d.). *Streamlit documentation*. [https://docs.streamlit.io/](https://docs.streamlit.io)

## Related Pages

- [[Extending the application](https://claude.ai/chat/Extending-the-application)](Extending-the-application)
- [[Chat assistant](https://claude.ai/chat/Chat-assistant)](Chat-assistant)
- [[Optimization models and theory](https://claude.ai/chat/Optimization-models-and-theory)](Optimization-models-and-theory)
- [[Model scope and prototype evolution](https://claude.ai/chat/Model-Scope-and-Prototype-Evolution)](Model-Scope-and-Prototype-Evolution)