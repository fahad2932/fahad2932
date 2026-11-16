## Fahad Iqbal

AI engineer. I build LLM agents for banks' anti-money laundering teams, and the evaluation and
serving around them: LangGraph, MCP, open-source models on Kubernetes with vLLM.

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
