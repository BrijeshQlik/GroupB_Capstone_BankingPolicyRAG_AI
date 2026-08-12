# Smartseas AI — Project Templates

Two production-ready RAG (Retrieval-Augmented Generation) templates. Pick the one that fits your use case, set your API key, and run. Every concept is explained inside the code comments — no prior AI/ML experience required.

---

## Which Template Should I Use?

| | Template 1 — LangChain RAG | Template 2 — LangGraph Agentic RAG |
|---|---|---|
| **Best for** | Standard Q&A over documents | Complex tasks needing reasoning loops |
| **How it works** | Fixed pipeline: load → chunk → embed → retrieve → answer | Agent decides whether to search, grades results, rewrites bad queries |
| **Memory** | Buffer / Window / Summary (single conversation) | Short-term (per session) + Long-term (across sessions) via middleware |
| **Complexity** | Simpler, easier to debug | More powerful, handles edge cases |
| **Frontend** | Streamlit (upload + chat) | Streamlit (upload + chat via middleware) |

---

## Prerequisites

- Python 3.10 or higher
- An [OpenAI API key](https://platform.openai.com/api-keys)
- `pip` (comes with Python)

---

## Quick Start (Both Templates)

### Step 1 — Set up your API key

Inside the template folder you want to use, copy the example env file:

```bash
# For Template 1
cd "template_langchain_rag"
cp .env.example .env

# For Template 2
cd "template_langgraph_agentic_rag"
cp .env.example .env
```

Open the `.env` file and replace `your_openai_api_key_here` with your actual key:

```
OPENAI_API_KEY=sk-...your-key-here...
```

### Step 2 — Create a virtual environment (recommended)

```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Run the app

```bash
# Launch the Streamlit web UI
streamlit run app.py

# OR run the command-line demo
python main.py
```

The Streamlit app will open automatically in your browser at `http://localhost:8501`.

---

## Template 1 — LangChain RAG

**Folder:** `template_langchain_rag/`

### What it does

Builds a conversational Q&A system over your documents. You upload files, they are split into chunks, each chunk is turned into an embedding (a list of numbers representing meaning), stored in a FAISS vector database, and when you ask a question the most relevant chunks are retrieved and passed to GPT-4o to generate an answer.

### Project Structure

```
template_langchain_rag/
├── .env.example              ← copy to .env, add your API key
├── requirements.txt          ← all Python packages needed
├── config/
│   └── settings.py           ← THE ONLY FILE YOU NEED TO EDIT
├── data_ingestion/
│   └── loader.py             ← loads PDF, TXT, CSV, web URLs
├── chunking/
│   └── chunkers.py           ← splits documents into smaller pieces
├── embeddings/
│   └── embedder.py           ← converts text to vectors (OpenAI)
├── vectorstore/
│   └── store.py              ← stores and searches embeddings (FAISS)
├── retrieval/
│   └── retriever.py          ← finds relevant chunks for a question
├── memory/
│   └── memory.py             ← remembers the conversation history
├── prompts/
│   └── prompt_templates.py   ← instructions given to the LLM
├── chains/
│   └── rag_chain.py          ← connects all pieces into one pipeline
├── agents/
│   └── agent.py              ← ReAct agent with tools (retriever + calculator)
├── app.py                    ← Streamlit web UI
└── main.py                   ← command-line demo
```

### Configuration — `config/settings.py`

This is the **only file you need to change**. Everything else reads from it automatically.

```python
# ── Chunking: how documents are split ───────────────────────────────────────
CHUNKING_STRATEGY = "recursive_character"   # options below ↓
#   "fixed_size"          — equal-length pieces, fast
#   "recursive_character" — smart splitting on paragraphs/sentences (recommended)
#   "token_based"         — splits on exact token count (best for token-limited models)
#   "semantic"            — groups text by meaning

CHUNK_SIZE    = 1000   # maximum characters per chunk
CHUNK_OVERLAP = 200    # characters shared between adjacent chunks

# ── Retrieval: how relevant chunks are found ────────────────────────────────
RETRIEVAL_METHOD = "similarity_with_score"  # options below ↓
#   "similarity"            — return top-k most similar chunks
#   "similarity_with_score" — same + filter out chunks below threshold score
#   "mmr"                   — Max Marginal Relevance: avoids duplicate results
#   "threshold"             — only return chunks above minimum similarity score

RETRIEVAL_TOP_K     = 4    # how many chunks to return
RETRIEVAL_THRESHOLD = 0.7  # minimum similarity score (0.0–1.0), used by threshold/similarity_with_score
RETRIEVAL_FETCH_K   = 20   # candidate pool size for MMR
RETRIEVAL_LAMBDA_MULT = 0.5  # MMR diversity (0=max diversity, 1=max relevance)

# ── Memory: how much conversation history to keep ───────────────────────────
MEMORY_TYPE     = "buffer"   # options below ↓
#   "buffer"  — keeps every message (good for short conversations)
#   "window"  — keeps only last K turns (good for long conversations)
#   "summary" — LLM compresses old turns into a summary (saves the most tokens)

MEMORY_WINDOW_K = 5   # only used when MEMORY_TYPE = "window"
```

### How to Run

```bash
cd "template_langchain_rag"

# Web UI (recommended)
(semantic_api) karthickrams@Karthicks-Mac-mini template_langchain_rag % streamlit run app.py       

  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.1.3:8501

────────────────────────── Traceback (most recent call last) ───────────────────────────
  /opt/anaconda3/envs/semantic_api/lib/python3.12/site-packages/streamlit/runtime/scri  
  ptrunner/exec_code.py:121 in exec_func_with_error_handling                            
                                                                                        
  /opt/anaconda3/envs/semantic_api/lib/python3.12/site-packages/streamlit/runtime/scri  
  ptrunner/script_runner.py:645 in code_to_exec                                         
                                                                                        
  /Users/karthickrams/Documents/Smartseas AI/Project                                    
  template/template_langchain_rag/app.py:47 in <module>                                 
                                                                                        
     44 from chunking.chunkers import Chunker                                           
     45 from vectorstore.store import VectorStore                                       
     46 from retrieval.retriever import Retriever                                       
  ❱  47 from memory.memory import MemoryManager                                         
     48 from chains.rag_chain import RAGChain                                           
     49 from agents.agent import AgentManager                                           
     50                                                                                 
                                                                                        
  /Users/karthickrams/Documents/Smartseas AI/Project                                    
  template/template_langchain_rag/memory/memory.py:53 in <module>                       
                                                                                        
     50 import logging                                                                  
     51                                                                                 
     52 # ── LangChain memory classes ────────────────────────────────────────────────  
  ❱  53 from langchain.memory import (                                                  
     54 │   ConversationBufferMemory,       # Keeps ALL messages.                       
     55 │   ConversationBufferWindowMemory, # Keeps last K messages.                    
     56 │   ConversationSummaryMemory,      # Summarises the conversation after each t  
                                                                                        
  /opt/anaconda3/envs/semantic_api/lib/python3.12/site-packages/langchain/memory/__ini  
  t__.py:33 in <module>                                                                 
                                                                                        
     30 from typing import TYPE_CHECKING, Any                                           
     31                                                                                 
     32 from langchain._api import create_importer                                      
  ❱  33 from langchain.memory.buffer import (                                           
     34 │   ConversationBufferMemory,                                                   
     35 │   ConversationStringBufferMemory,                                             
     36 )                                                                               
                                                                                        
  /opt/anaconda3/envs/semantic_api/lib/python3.12/site-packages/langchain/memory/buffe  
  r.py:7 in <module>                                                                    
                                                                                        
      4 from langchain_core.messages import BaseMessage, get_buffer_string              
      5 from langchain_core.utils import pre_init                                       
      6                                                                                 
  ❱   7 from langchain.memory.chat_memory import BaseChatMemory, BaseMemory             
      8 from langchain.memory.utils import get_prompt_input_key                         
      9                                                                                 
     10                                                                                 
                                                                                        
  /opt/anaconda3/envs/semantic_api/lib/python3.12/site-packages/langchain/memory/chat_  
  memory.py:10 in <module>                                                              
                                                                                        
     7 │   BaseChatMessageHistory,                                                      
     8 │   InMemoryChatMessageHistory,                                                  
     9 )                                                                                
  ❱ 10 from langchain_core.memory import BaseMemory                                     
    11 from langchain_core.messages import AIMessage, HumanMessage                      
    12 from pydantic import Field                                                       
    13                                                                                  
────────────────────────────────────────────────────────────────────────────────────────
ModuleNotFoundError: No module named 'langchain_core.memory'


# Command-line demo
python main.py
python main.py --file path/to/document.pdf
python main.py --url https://example.com/article
python main.py --file doc.pdf --no-save   # don't save vector index to disk
```

### Using the Web UI

1. **Upload Section** — drag and drop PDF/TXT/CSV files or paste a URL. Click **Process Documents** and wait for the progress steps to complete.
2. **Chat Section** — type a question. The answer appears with source citations in an expandable panel below. Click **Clear Chat** to start a fresh conversation.

> To change chunking strategy, retrieval method, memory type, or any other settings, edit `config/settings.py` and restart the app.

---

## Template 2 — LangGraph Agentic RAG

**Folder:** `template_langgraph_agentic_rag/`

### What it does

A smarter RAG system where an AI agent decides *how* to answer rather than following a fixed script. The agent can:
- Answer directly without searching if it already knows
- Search the vector store and grade each result for relevance
- Rewrite a bad query and try again (up to 2 retries)
- Remember facts about you across multiple sessions (long-term memory)

### Project Structure

```
template_langgraph_agentic_rag/
├── .env.example              ← copy to .env, add your API key
├── requirements.txt
├── config/
│   └── settings.py           ← THE ONLY FILE YOU NEED TO EDIT
├── data_ingestion/
│   └── loader.py             ← same loaders as Template 1
├── chunking/
│   └── chunkers.py           ← same strategies as Template 1
├── embeddings/
│   └── embedder.py           ← OpenAI embeddings
├── vectorstore/
│   └── store.py              ← FAISS vector store
├── tools/
│   └── retriever_tool.py     ← retriever wrapped as an agent tool
├── middleware/
│   └── memory_middleware.py  ← sits between UI and graph; manages memory
├── graph/
│   ├── state.py              ← AgentState: what the agent tracks at each step
│   ├── nodes.py              ← the 6 processing steps (nodes)
│   ├── edges.py              ← routing logic between steps
│   └── graph.py              ← assembles all nodes and edges into a graph
├── prompts/
│   └── prompt_templates.py   ← prompts for grading, rewriting, generating
├── app.py                    ← Streamlit web UI
└── main.py                   ← command-line demo
```

### How the Agent Graph Works

```
[START]
   │
   ▼
[memory_inject]          ← injects long-term memories into context
   │
   ▼
[generate_query_or_respond]  ← LLM decides: answer directly OR search
   │
   ├── answered directly ──────────────────────► [END]
   │
   └── decided to search
           │
           ▼
       [retrieve]             ← fetches top-k chunks from vector store
           │
           ▼
       [grade_documents]      ← LLM grades each chunk: relevant or not?
           │
           ├── relevant docs found ──► [generate_answer] ──► [END]
           │
           └── no relevant docs
                   │
                   ├── tried twice already ─────────────────► [END]
                   │
                   └── [rewrite_question] ──► [generate_query_or_respond]
```

### Memory Architecture

```
Streamlit UI
     │
     │  only calls middleware.chat()
     ▼
MemoryMiddleware  ←── the only entry point from the UI
     │
     ├── Short-term memory (MemorySaver)
     │   • Saves full graph state after every step
     │   • Keyed by session/thread ID
     │   • Cleared when you click "New Conversation"
     │
     └── Long-term memory (InMemoryStore)
         • Stores key facts extracted from each conversation
         • Persists across sessions for the same user
         • Injected at the start of every new session
         • Survives "New Conversation" resets
```

### Configuration — `config/settings.py`

Same options as Template 1 for chunking and retrieval, plus:

```python
# ── LangGraph-specific ───────────────────────────────────────────────────────
GRAPH_RECURSION_LIMIT = 10   # max graph cycles before stopping (prevents infinite loops)
ENABLE_LONG_TERM_MEMORY = True  # set False to disable cross-session memory
```

### How to Run

```bash
cd "template_langgraph_agentic_rag"

# Web UI (recommended)
streamlit run app.py

# Command-line demo (shows which graph nodes fire for each question)
python main.py
```

### Using the Web UI

1. **Upload Section** — upload files or enter a URL. Click **Process Documents**.
2. **Chat Section** — ask a question. The answer streams back. Sources appear in an expander.
   - **New Conversation** — starts a fresh session (short-term memory cleared, long-term preserved).
   - **Clear History** — clears the current session's chat display.

> To change chunking strategy, retrieval method, or any other settings, edit `config/settings.py` and restart the app.

---

## Switching Between Strategies — Quick Reference

Edit `config/settings.py` in whichever template you are using:

| What to change | Setting | Options |
|---|---|---|
| How documents are split | `CHUNKING_STRATEGY` | `fixed_size`, `recursive_character`, `token_based`, `semantic` |
| How chunks are found | `RETRIEVAL_METHOD` | `similarity`, `similarity_with_score`, `mmr`, `threshold` |
| How many chunks returned | `RETRIEVAL_TOP_K` | any integer, e.g. `4` |
| Minimum relevance score | `RETRIEVAL_THRESHOLD` | `0.0` – `1.0`, e.g. `0.7` |
| Conversation memory style | `MEMORY_TYPE` | `buffer`, `window`, `summary` (Template 1 only) |
| LLM model | `LLM_MODEL` | `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo` |

---

## Supported Document Types

| Format | Extension |
|---|---|
| PDF | `.pdf` |
| Plain text | `.txt` |
| CSV spreadsheet | `.csv` |
| Web page | paste a URL |

---

## Common Issues

**`OPENAI_API_KEY` not found**
Make sure you copied `.env.example` to `.env` and filled in your key. Do not add quotes around the key value.

**`ModuleNotFoundError`**
Run `pip install -r requirements.txt` from inside the template folder with your virtual environment activated.

**Streamlit shows blank page**
Hard-refresh the browser (`Cmd+Shift+R` on Mac, `Ctrl+Shift+R` on Windows).

**Answers say "I don't know"**
The retrieved chunks may not contain the answer. Try lowering `RETRIEVAL_THRESHOLD` (e.g. to `0.5`) or increasing `RETRIEVAL_TOP_K` (e.g. to `8`) in `config/settings.py`.

**Slow first response**
The first question triggers embedding computation. Subsequent questions are faster. If you used `save()` previously, set `VECTORSTORE_PATH` to the saved folder to skip re-embedding on restart.

---

## File You Should Never Need to Edit

Once `config/settings.py` is set, these files should not need changes for standard use:

- `data_ingestion/loader.py` — unless you need a new file format
- `chunking/chunkers.py` — all strategies are already implemented
- `embeddings/embedder.py` — model is driven by config
- `vectorstore/store.py` — driven by config
- `retrieval/retriever.py` — all methods are already implemented
- `memory/memory.py` — all types are already implemented
- `graph/` files — graph logic is complete
- `middleware/memory_middleware.py` — middleware is complete
