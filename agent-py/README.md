# AI Todo Agent - Python Backend

A LangGraph-powered AI agent for managing todos, built with FastAPI and CopilotKit integration.

## 🚀 Features

- **LangGraph Agent**: Intelligent todo management using LangGraph state machine
- **FastAPI Backend**: High-performance async API server
- **CopilotKit Integration**: Seamless integration with CopilotKit frontend
- **GitHub Models**: Powered by OpenAI-compatible GitHub AI models
- **CORS Enabled**: Ready for cross-origin requests from frontend

## 📋 Prerequisites

- Python 3.10-3.12
- Conda (recommended) or Poetry
- GitHub Personal Access Token (for GitHub Models)

## 🛠️ Installation

### Option 1: Using Conda (Recommended)

1. **Create the environment:**
   ```bash
   conda env create -f environment.yml
   ```

2. **Activate the environment:**
   ```bash
   conda activate agent-py
   ```

3. **Install Poetry in the environment:**
   ```bash
   conda install -c conda-forge poetry
   ```

4. **Install dependencies:**
   ```bash
   poetry install
   ```

### Option 2: Using Poetry Only

1. **Install dependencies:**
   ```bash
   poetry install
   ```

2. **Activate the virtual environment:**
   ```bash
   poetry shell
   ```

## ⚙️ Configuration

Create a `.env` file in the `agent-py` directory:

```bash
# GitHub Token for AI Models
LLM_API_KEY=your_github_personal_access_token

# Model Configuration
LLM_BASE_URL=https://models.inference.ai.azure.com
MODEL_PROVIDER=openai
LLM_MODEL_ID=gpt-4o-mini

# Server Configuration
PORT=8000
```

### Getting a GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Generate a new token (classic)
3. No specific scopes needed for using GitHub Models
4. Copy the token to your `.env` file

## 🚀 Running the Server

### Using Poetry

```bash
poetry run start
```

### Using Conda + Poetry

```bash
conda activate agent-py
poetry run start
```

### Direct Python

```bash
conda run -n agent-py python -c "from app.api import main; main()"
```

The server will start on `http://localhost:8000`

## 📁 Project Structure

```
agent-py/
├── app/
│   ├── __init__.py
│   ├── agent.py          # LangGraph agent definition
│   ├── api.py            # FastAPI application
│   └── __pycache__/
├── .env                  # Environment variables (create this)
├── environment.yml       # Conda environment specification
├── pyproject.toml        # Poetry dependencies and project config
└── README.md
```

## �� API Endpoints

### Health Check
```bash
GET /
```

### CopilotKit Endpoint
```bash
POST /copilotkit
```
Main endpoint for CopilotKit frontend integration.

## 🧪 Testing the API

Test the agent endpoint:

```bash
curl -X POST http://localhost:8000/copilotkit \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [],
    "actions": []
  }'
```

## 📚 Key Dependencies

- **FastAPI** - Modern web framework
- **LangGraph** - State machine for AI agents
- **LangChain** - LLM framework
- **CopilotKit** - AI copilot integration
- **Uvicorn** - ASGI server

## 🔍 Agent Capabilities

The agent is configured with:
- **Custom State Management** - Extends CopilotKitState
- **Tool Integration** - Example weather tool included
- **ReAct Pattern** - Reasoning and acting design pattern
- **Streaming Support** - Real-time responses

## 🛡️ Security Notes

- The CORS configuration currently allows all origins (`*`) for development
- **For production**: Update CORS settings in `app/api.py` to specific domains
- **Never commit** your `.env` file with real tokens
- Regenerate tokens if accidentally exposed

## 🐛 Troubleshooting

### Import Errors
```bash
poetry install
```

### Port Already in Use
```bash
# Kill process on port 8000
lsof -ti:8000 | xargs kill -9
```

### LangGraph Agent Errors
Ensure your `.env` has the correct:
- `LLM_API_KEY` (GitHub token)
- `LLM_BASE_URL` (https://models.inference.ai.azure.com)
- `LLM_MODEL_ID` (e.g., gpt-4o-mini)

## 📄 License

MIT

## 👥 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 🔗 Related

- [CopilotKit Documentation](https://docs.copilotkit.ai)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph)
- [GitHub Models](https://github.com/marketplace/models)
