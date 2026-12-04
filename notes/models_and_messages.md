# LangChain Agent

## React Agent

- **ReAct:** Synergizing Reasoning and Acting in Language Models
  - Reason
  - Action
  - Observation

- **Built with LangGraph:**
  - Persistence
  - Streaming
  - Interrupts (Human-In-The-Loop)
  - Tracing (LangSmith Observability & Evals)
  - Deployment (LangSmith Deployment)

- **Quick to build:**

```mermaid
flowchart TD
    START([request]) --> Model{model}
    Model --> |action| Tool[tools]
    Model --> Result([result])
    Tool -->  |observation| Model
```
