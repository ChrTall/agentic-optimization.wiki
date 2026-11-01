# Design Sprint

During the early project phase, we used a Google Ventures–inspired Design Sprint to explore the problem, develop solution ideas, and gather feedback on an initial prototype.

The sprint focused on how business users could describe inventory optimization requirements and receive a suitable mathematical model and actionable recommendations. The artifacts document early proposals and feedback; they should be distinguished from the application’s current implementation.

## Problem Definition and Sprint Questions

On Monday, we defined the long-term goal: enable a business user to describe requirements, objectives, and constraints in natural language, then construct a formally correct optimization model using reusable components.

We identified several questions that could determine whether this approach would succeed:

- Can the system reliably identify a suitable model, such as EOQ, Newsvendor, or a reorder-point model?
- Can business requirements be translated into mathematical objectives and constraints?
- Which model families are needed to cover the intended use cases?
- Can constraints be reused across models?
- How can inconsistent or unrealistic model combinations be prevented?
- Which tasks should involve an LLM, and which should use deterministic rules?

The initial system map described the process from business requirements through information extraction and model selection to optimization and recommendations.

We prioritized reliable requirement extraction and model selection, with reusable constraints as a further design concern.

## Exploring Solution Ideas

The Tuesday materials explored different approaches to user interaction, workflow coordination, and mathematical modeling.

Matthias’s sketch proposed combining structured questions with a natural-language problem description. Structured inputs would help classify the inventory problem, while the free text would provide additional requirements. Missing or contradictory information would lead to targeted clarification questions. Model construction would then use modular, rule-based components.

Noah’s notebook explored LangGraph, orchestration patterns, specialized agent roles, and validation loops. It also outlined possible interfaces ranging from a chatbot to forms and a hybrid approach. These were candidate designs for the prototype, rather than a finalized architecture.

Together, these materials highlighted the need for understandable user input, structured intermediate representations, and explicit validation before optimization.

## Prototype Presentation and Feedback

The Friday feedback document records a positive response to the PowerPoint prototype and recommends narrowing the initial problem scope.

The suggested focus was:

- Optimal order quantity.
- Optimal order timing.
- Cost minimization as an initial objective.

The feedback also identified document-based input as a possible future extension. Supplier contracts, PDFs, terms and conditions, and ERP exports could provide information that users would otherwise need to enter manually.

These suggestions helped define a manageable initial scope while identifying opportunities for later development.

## Relationship to the Current Application

The sprint provides background for the project’s focus on guided requirement collection, clarification questions, reusable optimization components, and validation.

The current implementation is documented separately in [Application architecture](Application-architecture) and [Model selection](Model-selection). For example, the application also includes a profit-oriented Newsvendor use case, extending beyond the cost-minimization focus suggested in the sprint feedback.

## Sprint Artifacts

| Stage | Artifact |
| --- | --- |
| Monday: goals, risks, and system map | [Goals, questions, and system map](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Monday-goals-questions-system-map.pdf) |
| Tuesday: individual solution sketches | [Christian’s sketch](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Tuesday-sketch-christian.pdf), [Matthias’s sketch](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Tuesday-sketch-matthias.pdf), [Noah’s notebook](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Tuesday-sketch-noah.ipynb) |
| Thursday: prototype | [PowerPoint prototype](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Thursday-prototype.pptx) |
| Friday: presentation feedback | [Presentation and feedback](https://github.com/ChrTall/agentic-optimization/blob/main/gv-sprint/GV-Friday-Presentation-Feedback.md) |

## Related Pages

- [Application architecture](Application-architecture)
- [Model selection](Model-selection)
- [Demo use cases](Demo-use-cases)