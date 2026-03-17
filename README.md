# Agent

A domain-specific AI customer service agent for robot vacuum and vacuum-mop products, built with Python, Streamlit, LangChain-style agent orchestration, and Retrieval-Augmented Generation (RAG).

This project is designed for intelligent customer support in the robot cleaning appliance domain. It can answer product usage questions, retrieve knowledge base content, simulate environment-aware recommendations such as weather-based advice, and generate personalized monthly usage reports through tool calling and prompt switching.

## Demo Scenario

This system is built around a Chinese smart customer service use case called **“智扫通机器人智能客服”**.  
The current app provides a chat interface where users can:

- ask product usage and troubleshooting questions
- retrieve knowledge from a local vector database
- get environment-aware suggestions
- generate monthly user usage reports

The Streamlit entry file initializes a chat interface and streams agent responses in real time. The app title in the current implementation is **“智扫通机器人智能客服”**. :contentReference[oaicite:1]{index=1}

---

## Key Features

### 1. ReAct-style tool-calling agent
The core agent is implemented in `agent/react_agent.py` and created through `create_agent(...)`.  
It is configured with a system prompt, multiple tools, and middleware, so the model can reason about whether it should answer directly or call tools first. :contentReference[oaicite:2]{index=2}

### 2. RAG for domain knowledge retrieval
The project includes a dedicated RAG pipeline in `rag/rag_service.py` and `rag/vector_store.py`.  
When the user asks a professional product question, the system retrieves relevant knowledge from a Chroma vector store, formats the retrieved documents into context, and asks the model to summarize strictly based on those materials. :contentReference[oaicite:3]{index=3}

### 3. Vector database with local persistence
The vector store is implemented with **Chroma** and uses a local persistent directory configured through YAML.  
Documents are split with `RecursiveCharacterTextSplitter`, embedded with DashScope embeddings, and then stored for semantic retrieval. :contentReference[oaicite:4]{index=4}

### 4. Prompt management and dynamic prompt switching
The project separates prompt files into the `prompts/` directory and loads them through helper functions in `utils/prompt_loader.py`.  
It supports dynamic prompt switching through middleware, so the agent can use one prompt for normal customer service and another prompt for report generation scenarios. :contentReference[oaicite:5]{index=5}

### 5. Personalized report generation flow
The agent includes a report-oriented workflow that uses several tools in sequence, including user ID lookup, current month lookup, context injection, and external data fetching.  
The main system prompt explicitly requires a strict execution order for report generation requests. :contentReference[oaicite:6]{index=6}

### 6. Knowledge base deduplication with MD5
When loading files into the vector store, the system computes file MD5 hashes and stores processed hashes to avoid duplicate ingestion.  
This makes repeated indexing runs safer and more efficient. :contentReference[oaicite:7]{index=7}

### 7. Middleware-based observability
The agent middleware logs tool calls, logs messages before model execution, and flips runtime context when the report-preparation tool is invoked.  
This keeps the system easier to debug and makes prompt routing explicit. :contentReference[oaicite:8]{index=8}

---

## Tech Stack

- **Python**
- **Streamlit** for the chat UI :contentReference[oaicite:9]{index=9}
- **LangChain agent tooling** for tool orchestration and prompt-driven reasoning :contentReference[oaicite:10]{index=10}
- **Chroma** for vector storage and retrieval :contentReference[oaicite:11]{index=11}
- **DashScope Embeddings** for document embeddings :contentReference[oaicite:12]{index=12}
- **ChatTongyi / Tongyi model** for chat generation :contentReference[oaicite:13]{index=13}
- **YAML configuration files** for model, prompt, agent, and vector store settings :contentReference[oaicite:14]{index=14}

---

## Project Structure

```text
Agent/
├── agent/
│   ├── react_agent.py          # Core agent construction
│   └── tools/
│       ├── agent_tools.py      # Domain tools exposed to the agent
│       └── middleware.py       # Logging, monitoring, dynamic prompt switch
├── rag/
│   ├── rag_service.py          # Retrieval + summarization chain
│   └── vector_store.py         # Chroma ingestion and retriever setup
├── model/
│   └── factory.py              # Chat model and embedding model factory
├── prompts/
│   ├── main_prompt.txt         # Main customer service system prompt
│   ├── rag_summarize.txt       # RAG summarization prompt
│   └── report_prompt.txt       # Report generation prompt
├── config/                     # YAML configuration files
├── data/                       # Source knowledge files
├── chroma_db/                  # Local persisted vector database
├── logs/                       # Runtime logs
├── utils/                      # Config, path, prompt, logger, file helpers
├── app.py                      # Streamlit entry point
└── md5.text                    # Processed file hash storage
