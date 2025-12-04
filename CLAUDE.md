# CLAUDE.md - AI Assistant Guide

## Project Overview

This is an educational repository for a **Hands-On LLM Engineering Workshop** focused on Agentic AI. The project demonstrates building a multi-agent framework that finds deals on products by:

1. Scraping RSS feeds for product deals
2. Estimating true product values using RAG + Frontier models and fine-tuned LLMs
3. Identifying deals where the price is significantly below estimated value
4. Sending push notifications for compelling deals

**Author**: Ed Donner (ed@edwarddonner.com)

## Repository Structure

```
agentic/
├── intro/                      # Introductory labs
│   ├── lab1.ipynb             # LLM API basics (OpenAI, Claude, Gemini)
│   └── lab2.ipynb             # Additional intro exercises
├── workshop/                   # Main agent workshop
│   ├── agents/                # Agent implementations
│   │   ├── agent.py           # Base Agent class with logging
│   │   ├── scanner_agent.py   # RSS feed scraping + deal extraction
│   │   ├── frontier_agent.py  # RAG-based price estimation
│   │   ├── specialist_agent.py # Fine-tuned LLM price estimation
│   │   ├── messaging_agent.py # Push notification via Pushover
│   │   ├── planning_agent.py  # Orchestration agent
│   │   ├── autonomous_planning_agent.py # Tool-use autonomous agent
│   │   └── deals.py           # Data models (ScrapedDeal, Deal, Opportunity)
│   ├── agent1-5.ipynb         # Workshop notebooks (progressive)
│   ├── deal_agent_framework.py # Main entry point
│   ├── items.py               # Data preparation for fine-tuning
│   ├── testing.py             # Model evaluation framework
│   ├── pricer_service.py      # Modal serverless deployment
│   ├── memory.json            # Persistent deal memory
│   └── log_utils.py           # Logging utilities
├── diagnostics.py             # System health checks
├── troubleshooting.ipynb      # Debugging guide
├── Guide to Jupyter.ipynb     # Jupyter tutorial
├── Intermediate Python.ipynb  # Python refresher
├── requirements.txt           # pip dependencies
└── environment.yml            # Conda environment
```

## Technology Stack

### LLM Providers
- **OpenAI**: GPT-4o-mini for deal scanning and price estimation
- **Anthropic Claude**: Claude 3.5 Sonnet for message crafting
- **Google Gemini**: Alternative frontier model
- **Ollama**: Local inference with Llama 3.2, Gemma2, Qwen2.5, Phi4

### Key Libraries
- `openai` - OpenAI API client
- `anthropic` - Anthropic API client
- `google-generativeai` - Google Gemini API
- `ollama` - Local model inference
- `chromadb` - Vector database for RAG
- `sentence-transformers` - Embeddings (all-MiniLM-L6-v2)
- `transformers` - Hugging Face models
- `modal` - Serverless GPU deployment
- `feedparser` - RSS feed parsing
- `pydantic` - Data validation
- `gradio` - Web UI (optional)

## Agent Architecture

### Base Agent (`agents/agent.py`)
All agents inherit from `Agent` class providing:
- Color-coded console logging
- Agent identification

### ScannerAgent (`agents/scanner_agent.py`)
- **Model**: GPT-4o-mini
- **Purpose**: Scrape RSS feeds, extract deals with structured output
- **Input**: RSS feeds from DealNews (Electronics, Computers, Smart Home)
- **Output**: `DealSelection` with parsed deals including descriptions, prices, URLs

### FrontierAgent (`agents/frontier_agent.py`)
- **Models**: Llama 3.2 (preprocessing) + GPT-4o-mini (estimation)
- **Purpose**: RAG-based price estimation
- **Process**:
  1. Preprocess description with local Llama 3.2
  2. Vectorize using sentence-transformers
  3. Find 5 similar products in ChromaDB
  4. Ask GPT-4o-mini to estimate price with context

### SpecialistAgent (`agents/specialist_agent.py`)
- **Model**: Fine-tuned Llama 3.1-8B on Modal
- **Purpose**: Specialized price estimation
- **Deployment**: Modal serverless GPU (T4)

### MessagingAgent (`agents/messaging_agent.py`)
- **Model**: Claude 3.5 Sonnet
- **Purpose**: Craft and send deal notifications
- **Integration**: Pushover push notifications

### PlanningAgent (`agents/planning_agent.py`)
- **Purpose**: Hard-coded workflow orchestration
- **Threshold**: $50 discount minimum for notifications
- **Flow**: Scan → Estimate (both agents) → Average → Notify if discount > threshold

### AutonomousPlanningAgent (`agents/autonomous_planning_agent.py`)
- **Model**: GPT-4o-mini with function calling
- **Purpose**: LLM-driven autonomous planning
- **Tools**:
  - `scan_the_internet_for_bargains`
  - `estimate_true_value`
  - `notify_user_of_deal`

## Data Models

```python
# From agents/deals.py
class ScrapedDeal:    # Raw RSS feed entry
class Deal:           # product_description, price, url
class DealSelection:  # List of Deal objects
class Opportunity:    # Deal + estimate + discount
```

## Development Setup

### Environment Setup (Conda - Recommended)
```bash
conda env create -f environment.yml
conda activate agentic
```

### Environment Setup (pip)
```bash
pip install -r requirements.txt
```

### Required API Keys
Create a `.env` file in the project root:
```
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...
PUSHOVER_USER=...        # Optional: for push notifications
PUSHOVER_TOKEN=...       # Optional: for push notifications
```

### Ollama Setup (Local Models)
```bash
ollama pull llama3.2
ollama pull gemma2:2b
ollama pull qwen2.5:14b
ollama pull phi4
```

## Running the Code

### Run Diagnostics
```bash
python diagnostics.py
```

### Run the Agent Framework
```bash
cd workshop
python deal_agent_framework.py
```

### Workshop Notebooks (Jupyter)
```bash
jupyter lab
# Navigate to workshop/agent1.ipynb through agent5.ipynb
```

### Deploy Fine-tuned Model to Modal
```bash
modal deploy workshop/pricer_service.py
```

## Key Conventions

### Code Style
- Python 3.11 target
- Type hints used throughout
- Pydantic for data validation
- Logging with color-coded agent identification

### LLM API Patterns
```python
# OpenAI standard format
messages = [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."}
]
response = openai.chat.completions.create(model=MODEL, messages=messages)

# Anthropic format (system separate)
message = claude.messages.create(
    model=MODEL,
    system="...",
    messages=[{"role": "user", "content": "..."}],
    max_tokens=200
)

# Ollama via OpenAI client
ollama_client = OpenAI(base_url='http://localhost:11434/v1', api_key='ollama')
```

### Structured Outputs
- Use `response_format={"type": "json_object"}` for JSON responses
- Use `openai.beta.chat.completions.parse()` with Pydantic models

### Vector Database (ChromaDB)
- Collection: `products`
- Path: `workshop/products_vectorstore/`
- Embeddings: `sentence-transformers/all-MiniLM-L6-v2`

## Testing

### Tester Class (`workshop/testing.py`)
```python
from testing import Tester
Tester.test(predictor_function, test_data)
```
- Visualizes predictions vs ground truth
- Color-coded accuracy (green/orange/red)
- Reports MSE, R2, hit rate

## Important Notes

### Cost Management
- Workshop uses GPT-4o-mini (cheap) by default
- Frontier models can be replaced with Ollama for free local inference:
```python
openai = OpenAI(base_url='http://localhost:11434/v1', api_key='ollama')
```

### Data Sources
- RSS feeds from DealNews.com
- Product embeddings from Amazon reviews dataset

### Modal Deployment
- Fine-tuned model: `ed-donner/pricer-2024-09-13_13.04.39`
- Base model: `meta-llama/Meta-Llama-3.1-8B`
- Update `HF_USER` in `pricer_service.py` if using your own fine-tuned model

## Troubleshooting

1. **API Key Issues**: Run `python diagnostics.py`
2. **Ollama Not Running**: Start with `ollama serve`
3. **Import Errors**: Ensure conda environment is activated
4. **ChromaDB Errors**: Vector database may need rebuilding (see agent2.ipynb)

## Workshop Progression

1. **agent1.ipynb** - ScannerAgent: RSS scraping, structured outputs
2. **agent2.ipynb** - FrontierAgent: RAG, embeddings, ChromaDB
3. **agent3.ipynb** - SpecialistAgent: Fine-tuned model integration
4. **agent4.ipynb** - MessagingAgent: Notifications with Claude
5. **agent5.ipynb** - PlanningAgent & AutonomousPlanningAgent: Orchestration
