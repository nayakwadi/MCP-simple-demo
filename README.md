# MCP Wikipedia Agent — Simple Demo

A minimal end-to-end example of a **Model Context Protocol (MCP)** server and client. The MCP server exposes Wikipedia search tools; the client wires those tools into a LangGraph agent powered by Claude.

## Architecture

```
client.py  ──stdio──►  server.py
   │                      │
LangGraph agent         FastMCP server
Claude (claude-sonnet)  Wikipedia tools
```

**server.py** — FastMCP server with three tools:

| Tool | Description |
|---|---|
| `fetch_wikipedia_info` | Search Wikipedia and return title, summary, and URL |
| `list_wikipedia_sections` | List all section headings of a Wikipedia page |
| `get_section_content` | Return the content of a specific section |

**client.py** — LangGraph `ReAct`-style agent that:
1. Launches `server.py` as a subprocess over stdio
2. Loads the MCP tools via `langchain-mcp-adapters`
3. Binds them to Claude and runs an interactive chat loop with memory

## Prerequisites

- Python 3.11+
- An [Anthropic API key](https://console.anthropic.com/)

## Setup

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd MCPServer_SimpleDemo

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure your API key
cp .env.example .env
# Edit .env and replace the placeholder with your real Anthropic API key
```

## Usage

```bash
python client.py
```

The agent starts an interactive loop. Type any question — it will search Wikipedia as needed.

```
Wikipedia MCP agent is ready.

You: What is the MCP protocol?
AI: ...

You: Tell me about its history section
AI: ...

You: exit
```

Type `exit`, `quit`, or `q` to stop.

## Project Structure

```
MCPServer_SimpleDemo/
├── server.py          # MCP server (Wikipedia tools)
├── client.py          # LangGraph agent + MCP client
├── requirements.txt   # Python dependencies
├── .env.example       # API key template
└── .gitignore
```

## How It Works

1. `client.py` uses `mcp.client.stdio` to spawn `server.py` as a subprocess.
2. An MCP `ClientSession` is established over stdin/stdout.
3. `load_mcp_tools` converts the server's tools into LangChain-compatible tools.
4. A `StateGraph` with `tools_condition` routes between the LLM and the tool executor automatically.
5. `MemorySaver` keeps conversation history across turns within the same session.

## Dependencies

| Package | Purpose |
|---|---|
| `mcp` | MCP protocol client & server |
| `fastmcp` | FastMCP server framework (included in `mcp`) |
| `langchain-mcp-adapters` | Bridge between MCP tools and LangChain |
| `langgraph` | Agent graph execution |
| `langchain-anthropic` | Claude LLM integration |
| `wikipedia` | Wikipedia Python API |
| `python-dotenv` | Load `.env` file |
