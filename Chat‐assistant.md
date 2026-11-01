# Chat Assistant

When the application starts, a chat assistant is available in the left sidebar. It guides users through the information required for optimization, step by step.

The assistant provides an alternative to the forms. Users can switch between chat and forms at any time or combine both approaches.

## Interaction

- **Interview:** The assistant asks for the next missing piece of information, such as a clarification, product information, or a numerical value. Users can also provide several details in a single message.
- **Help:** The assistant explains unfamiliar terms and helps users estimate values. Estimated values are only applied after confirmation.
- **Review and results:** The assistant answers questions during review and when viewing results. The calculation starts only after explicit confirmation.

## Integration with the Workflow

Values entered through the chat pass through the same validation and trigger the same workflow events as values entered through the forms.

## Relevant Source Files

| File | Responsibility |
| --- | --- |
| `agentic_optimization/agents/chat_assistant_agent.py` | Calls the LLM and processes its response. |
| `agentic_optimization/ui/chat_assistant_builder.py` | Determines question order, prepares context for each step, and maps values extracted from chat messages independently of Streamlit rendering. |
| `agentic_optimization/ui/chat_assistant_panel.py` | Renders the chat interface in the Streamlit sidebar. |

## Related Pages

- [Model selection](Model-selection)
- [Demo use cases](Demo-use-cases)
- [Application architecture](Application-architecture)