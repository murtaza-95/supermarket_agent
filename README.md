# Campus Mart Assistant — HCCDA-AI Final NAVTTC Lab 2

**Name:** Murtaza Mehmood
**Roll number:** YOUR ROLL NUMBER
**Class:** Morning A

An AI customer assistant for Campus Mart supermarket, built with LangChain.

- `search_policy` — RAG tool over `data/store_policy.txt` (300-char chunks, 50 overlap, in-memory vector store, top 3 results)
- `check_stock` — MCP tool served by `stock_server.py` (FastMCP, stdio)
- The agent picks the right tool, both tools, or no tool. If the tools can't answer, it replies: *I don't know. Please ask at the customer counter.*

## Run

```bash
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai
ollama pull nomic-embed-text
ollama pull qwen3.5:4b
python agent.py
```

## Screenshots

Output for the 5 test questions is in the `screenshots/` folder.
