# Day 1 labs: LLM foundations, tool calling, LangChain and RAG basics

Setup: Python 3.11+, a virtual environment, then:
```
pip install openai pydantic python-dotenv langchain langchain-openai langchain-community \
  langchain-text-splitters langchain-huggingface sentence-transformers faiss-cpu
```
`.env` (read by common.py):
```
AZURE_AI_ENDPOINT=https://<resource>.openai.azure.com/openai/v1/
AZURE_AI_API_KEY=<your key>
AZURE_AI_API_VERSION=2025-12-11
AZURE_AI_DEPLOYMENT=gpt-5.2-1
```
`common.py` gives `get_client()` (plain OpenAI SDK, Modules 1–3) and `get_llm()` (LangChain, Module 4 onwards). No `temperature` anywhere: GPT-5 deployments reject it.

| Module | File | What it shows |
|---|---|---|
| 1 | `module1_first_call.py` | `ask()` helper; a vague and a specific prompt; token usage |
| 2 | `module2_structured_output.py` | Pydantic `TicketTriage`, JSON mode, validation errors sent back to the model, 3-attempt limit, a forced failure |
| 3 | `module3_tool_calling.py` | A safe calculator (no `eval`), the tool loop, 5 prompts: does the model call the tool? |
| 4 | `module4_agent.py` | Milestone 1: `create_agent` with two tools, an `OrderAnswer` structured response, the streamed trace, and ORD-9999 → not_found |
| 5 | `module5_simple.py` | Chunk, embed (`BAAI/bge-small-en-v1.5`), index in FAISS, save and load, search |
| 6 | `module6_rag_citations.py` | Cited RAG: distance gate, context budget, numbered sources, an exact abstention |

Modules 1–4 were tested here against a local stand-in endpoint; Modules 5–6 are the versions you already ran.
