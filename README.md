markdown
# 🤖 AI Large Model & Agent Development Project

An AI agent application built on large language models, integrating Retrieval-Augmented Generation (RAG), tool calling, and external data interaction capabilities to support user behavior analysis and report generation.

---

## ✨ Project Overview
This project is a modular, scalable AI agent development framework with core capabilities including:
- Customizable tool calling (e.g., external data query, report generation mode switching)
- Integration with ChromaDB vector database for RAG knowledge retrieval
- Multi-turn dialogue and context management
- Support for local large model deployment to reduce development and deployment costs

---

## 📁 Project Structure
.
├── agent/ # Core agent module
│ ├── chroma_db/ # Vector database related
│ ├── tools/ # Tool definitions and implementations
│ │ ├── agent_tools.py # Agent tools (fetch_external_data, etc.)
│ │ └── middleware.py # Middleware
│ └── react_agent.py # ReAct agent implementation
├── config/ # Configuration files
├── data/ # Data file directory
├── logs/ # Log file directory
├── model/ # Model related (factory pattern encapsulation)
│ └── factory.py
├── prompts/ # Prompt templates
├── rag/ # RAG retrieval-augmented generation module
│ ├── chroma_db/
│ ├── rag_service.py # RAG service
│ └── vector_store.py # Vector store encapsulation
├── utils/ # Utility functions
├── .env # Environment variable configuration
├── app.py # Application entry point
├── main.py # Main program
└── md5.text # Auxiliary file
plaintext

---

## 🛠️ Tech Stack
- **Language**: Python 3.10+
- **Core Framework**: LangChain / LangGraph (Agent development)
- **Vector Database**: ChromaDB
- **External Interaction**: Custom tool calling (user data query, report generation)
- **Logging & Configuration**: Python logging, python-dotenv

---

## 🚀 Quick Start

### 1. Environment Setup
```bash
# Clone the repository
git clone https://github.com/your-username/your-project-name.git
cd your-project-name

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# For Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
2. Configure Environment Variables
Copy .env.example to .env and update the configurations:
bash
运行
cp .env.example .env
# Edit .env file to add model paths, API keys, etc.
3. Run the Example
python
运行
# Test the external data query tool
python main.py
# This executes fetch_external_data("1001", "2025-01") and returns the result
🧩 Core Module Description
1. Agent Tools
Key tools implemented in the project:
fetch_external_data(user_id: str, month: str) -> str
Retrieves user usage records from external systems, returns as a string; returns an empty string if no data is found.
fill_context_for_report() -> str
Marks the current state as report generation mode to provide context for subsequent report generation.
2. RAG Retrieval Module
rag_service.py: Implements retrieval-augmented generation based on vector databases
vector_store.py: Encapsulates ChromaDB vector database operations
Supports document loading, vector storage, and similarity search
3. Model Factory
model/factory.py provides a unified entry point for model instantiation, making it easy to switch between different large models (e.g., Ollama local models, API-based models).
📌 Extension & Development
Adding Custom Tools
Use the @tool decorator in agent/tools/agent_tools.py to quickly define new tools:
python
运行
from langchain.tools import tool

@tool(description="Description of your tool's functionality for the LLM")
def your_new_tool(param1: str, param2: int) -> str:
    # Implement your tool logic here
    return "Tool result"
⚠️ Notes
Ensure the .env file contains necessary environment variables (e.g., model paths, API keys) and add it to .gitignore to avoid leaking sensitive information.
Adjust the persistent directory of the ChromaDB vector database according to your actual deployment environment.
Place external data files (e.g., user record data) in the format specified by the project, otherwise fetch_external_data may fail to read them.
📜 License
This project is licensed under the MIT License.
