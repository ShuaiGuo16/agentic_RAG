# Agentic RAG Policy Demo

This repo contains a minimal notebook case study for agentic RAG.

The demo uses a small synthetic internal policy corpus and an OpenAI Agents SDK agent with three document tools:

- `list_docs()`
- `search_docs(query)`
- `read_doc(doc_name)`

The agent answers one realistic question about booking an official conference hotel in Berlin when the nightly rate is above the normal hotel cap. The point is not the policy itself, but the retrieval pattern: the model can decide what to search, which source to open, and whether it has enough evidence to answer.

## Setup

Create a virtual environment and install dependencies:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python -m ipykernel install --user --name agentic-rag-policy-demo
```

Create a `.env` file from `.env.example` and fill in your Azure OpenAI values:

```env
OPENAI_API_BASE=
OPENAI_API_KEY=
OPENAI_API_VERSION=
```

Then open:

```text
notebooks/agentic_rag_policy_case_study.ipynb
```

## Notes

This demo intentionally avoids embeddings, vector databases, shell access, code execution, and MCP. The corpus is small so the retrieval behavior is easy to inspect. In a production system, the same tool pattern can sit on top of a larger search index, hybrid retrieval, permissioned documents, or enterprise APIs.
