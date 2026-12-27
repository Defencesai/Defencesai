[![Defences.ai: Intelligence is the ultimate defence](assets/banner.png)](https://defences.ai)

We build guardrails for AI agents, honest tests for those guardrails, and free tools that help people spot scams. We show our working, including what we don't know yet.

| Start here | What it is |
| --- | --- |
| [agent-guardrails](https://github.com/Defencesai/agent-guardrails) | Spending and action rules that sit outside the AI model |
| [agent-guardrail-bench](https://github.com/Defencesai/agent-guardrail-bench) | 36 scenarios to test any guardrail, ours included |
| [precision-tolerance-tools](https://github.com/Defencesai/precision-tolerance-tools) | Will the parts fit, and can you prove it? |

| Publishing here next | What it is |
| --- | --- |
| **research** | The questions we are working on |

### How our guard decides

```mermaid
flowchart LR
  A[AI agent proposes an action] --> B{Policy}
  B -->|inside the rules| C[Allow]
  B -->|needs a person| D[Ask a human]
  B -->|over a hard limit| E[Deny]
  B -->|malformed| F[Invalid]
```

**Available today at [defences.ai](https://defences.ai):** nine free guardians, two assessments and the Agent Security Lab.

**In development:** 18 products for organisations. See the [roadmap](https://defences.ai/roadmap).

**Break our guard.** If you find a request it should have stopped, open an issue on [agent-guardrail-bench](https://github.com/Defencesai/agent-guardrail-bench/issues). That is the most useful thing you can give us.

[Website](https://defences.ai) · [Agent Security Lab](https://defences.ai/enterprise/lab) · [Responsible disclosure](https://defences.ai/responsible-disclosure) · info@defences.ai
