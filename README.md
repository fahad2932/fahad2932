## Fahad Iqbal

AI engineer. I build LLM agents for banks' anti-money laundering teams, and the evaluation and
serving around them: LangGraph, MCP, open-source models on Kubernetes with vLLM.

### Open source

| Project | Merged | What I fixed |
| :-- | :-- | :-- |
| <img src="https://github.com/langchain-ai.png?size=40" width="20" align="top"> **[LangChain deepagents](https://github.com/langchain-ai/deepagents)** | [#7938](https://github.com/langchain-ai/deepagents/pull/7938) | The coding agent had no project context on Windows, because its detection script used Bash syntax that cmd.exe cannot run |
| <img src="https://github.com/PostHog.png?size=40" width="20" align="top"> **[PostHog Python SDK](https://github.com/PostHog/posthog-python)** | [#1266](https://github.com/PostHog/posthog-python/pull/1266) | OpenTelemetry spans copied for PostHog context lost their dropped attribute, event and link counts |
| <img src="https://github.com/PostHog.png?size=40" width="20" align="top"> **[PostHog Python SDK](https://github.com/PostHog/posthog-python)** | [#1300](https://github.com/PostHog/posthog-python/pull/1300) | Spans redacted for privacy mode and MCP credentials reported those counts as 0 |

[All my merged pull requests](https://github.com/search?q=author%3Afahad2932+is%3Apr+is%3Amerged+-user%3Afahad2932&type=pullrequests)

### Projects

**[aml-case-agent](https://github.com/fahad2932/aml-case-agent)**: an agent that investigates
anti-money laundering alerts and checks every sentence of its report against the bank's records
before an analyst sees it. Claims that cannot be traced are sent back or removed.

```mermaid
flowchart LR
    A[Alert] --> B[Agent: LangGraph]
    B <--> T[Read-only tools over MCP]
    B --> V{Verifier: no model}
    V -- claim not traceable --> B
    V -- every claim backed --> R[Case report]
```

**[floorplan-captioner](https://github.com/fahad2932/floorplan-captioner)**: a small vision-language
model fine-tuned in three stages to caption floor plans, then used to label 10,965 unlabelled images.

![Floor plans with captions written by the model](https://huggingface.co/FahadIqbal5188/git-base-captionV3-FINAL/resolve/main/samples.png)

### Stack

Python, LangGraph, LangChain, MCP, vLLM, Kubernetes, Docker, FastAPI, PyTorch, Hugging Face,
PostgreSQL, ClickHouse, Airflow

[LinkedIn](https://linkedin.com/in/fahad-iqbal-1347b1247) · [Hugging Face](https://huggingface.co/FahadIqbal5188) · connectwithfahad@outlook.com
