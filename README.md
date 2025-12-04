# 🌐 Multi-Agent Customer Service System (MCP + A2A)

This project demonstrates a fully working **multi-agent customer service platform** powered by:

- ✔ Model Context Protocol (MCP) for structured database access  
- ✔ Multiple specialized A2A agents (Router, Data, Support, Billing)  
- ✔ JSON-RPC communication across independently running agent servers  
- ✔ LangGraph-based orchestration for multi-step workflows  
- ✔ A demo runner for real end-to-end task routing  

## 📁 Project Structure

```
/mcp_server          # MCP server (FastAPI) with tools/list, tools/call, SSE support
/agents/router       # LangGraph router agent (A2A server)
/agents/data         # Customer Data Agent (talks to MCP server)
/agents/support      # Support Agent for general issues
/agents/billing      # Billing Agent (optional escalation handler)
/shared              # Utilities (SQLite + A2A RPC helpers)
requirements.txt     # Python dependencies
```

## 🔧 Requirements

- Python **3.11+**
- Install dependencies:

```bash
pip install -r requirements.txt
```

## 🚀 Running All Services

Open separate terminals for each service:

```bash
uvicorn mcp_server.app:app --port 8000 --reload
uvicorn agents.data.main:app --port 8011 --reload
uvicorn agents.support.main:app --port 8012 --reload
uvicorn agents.billing.main:app --port 8013 --reload
uvicorn agents.router.main:app --port 8010 --reload
```

## ▶️ Demo Script

```bash
python demo.py "Need the history for customer 1"
```

## 🔌 MCP Protocol Support

- **GET /tools/list**  
- **POST /tools/call**  
- **GET /events/stream**

## 🤖 Agent-to-Agent (A2A)

Each agent exposes:

- `/.well-known/agent.json`  
- `/rpc` JSON-RPC endpoint  
- LangGraph reasoning (router agent)

## 🧪 Test Scenarios

1. "Get customer information for ID 5"  
2. "I'm customer 12345 and need help upgrading my account"  
3. "Show me all active customers who have open tickets"  
4. "I've been charged twice, please refund immediately!"  
5. "Update my email and show my ticket history"

## ⚙️ Environment Variables

- MCP_SERVER_URL  
- DATA_AGENT_RPC  
- SUPPORT_AGENT_RPC  
- BILLING_AGENT_RPC  
