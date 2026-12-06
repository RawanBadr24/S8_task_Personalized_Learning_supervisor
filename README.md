# AI Personalized Learning Resource Discovery

A multi-agent system that discovers, evaluates, ranks, and organizes learning resources into a personalized learning roadmap.

The project uses **LangChain agents**, an **LLM-based LangGraph Supervisor**, and **Ollama** to coordinate five specialist agents. The notebook is designed to run in **Google Colab**.

## Project Overview

The system takes a learner profile and learning goal, then coordinates specialist agents to create a learning plan that considers the learner's current level, interests, preferred formats, available study time, target duration, and language.

Unlike a fixed sequential pipeline, the Supervisor uses the LLM to decide which specialist should work next based on the current request and the messages returned by the agents.

### Main Features

- Personalized resource discovery based on a learner profile.
- Searches across GitHub, Hugging Face, YouTube, and the web through Tavily.
- Resource evaluation based on relevance, learner level, preferences, and constraints.
- Resource ranking, with the most suitable resources first.
- A structured, progressive learning roadmap.
- Export of the roadmap and resource data to JSON and CSV.
- Supervisor-controlled follow-up searches when the evaluation stage identifies gaps.

## Multi-Agent Architecture

The system contains five specialist agents coordinated by one Supervisor:

| Agent | Responsibility |
|---|---|
| **Information Agent** | Analyzes the learner's goal, level, interests, preferences, available time, and constraints. Identifies prerequisites, competencies, and useful search topics. |
| **Searching Agent** | Searches the supported platforms and returns candidate resources. |
| **Evaluation Agent** | Checks whether the candidate resources are suitable for the learner. It can request additional search when the results are insufficient. |
| **Ranking Agent** | Ranks the approved resources from most to least suitable. |
| **Learning Path Agent** | Uses the ranked resources to create a progressive learning roadmap. |

### Supervisor Workflow

```text
                         ┌──────────────────────┐
                         │         User         │
                         │ Learner Profile/Goal │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │     Supervisor      │
                         │   (LLM-controlled)  │
                         └──────────┬───────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              ▼                     ▼                     ▼
       Information Agent     Searching Agent       Evaluation Agent
                                    ▲                     │
                                    │                     │
                                    └──── Supervisor ◄───┘
                                          decides whether
                                          another search is needed
              ┌─────────────────────┼─────────────────────┐
              ▼                     ▼
        Ranking Agent        Learning Path Agent
                                    │
                                    ▼
                           Personalized Roadmap
```


The Supervisor uses `output_mode="full_history"` so it can receive the worker's full message history, including tool interactions. This improves transparency.

## Technologies

- Python
- LangChain (`create_agent`)
- LangGraph
- `langgraph-supervisor` (`create_supervisor`)
- Ollama
- Llama 3.2 (`llama3.2:latest`)
- GitHub REST API
- Hugging Face API
- YouTube Data API
- Tavily Search API
- JSON and CSV

## Repository Contents

```text
.
├── Personalized_Learning_LangGraph_Ollama_Supervisor.ipynb
├── requirements.txt
└── README.md
```

The main implementation is provided as a Jupyter notebook.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/RawanBadr24/S9_task_Personalized_Learning_supervisor.git

cd S9_task_Personalized_Learning_supervisor
```

### 2. Install Python dependencies

The notebook is intended for Google Colab. Open it in Colab and run the dependency-installation cell.

To install dependencies in a local Python environment instead:

```bash
pip install -r requirements.txt
```

Use a Python version that supports the type annotations used in the notebook (Python 3.10 or newer is recommended).

### 3. Install and start Ollama

The notebook includes the Ollama installation and setup commands for its Colab/Linux environment. It installs Ollama, starts the server, and downloads the selected model:

```bash
sudo apt-get update -qq
sudo apt-get install -y -qq zstd lshw
curl -fsSL https://ollama.com/install.sh | sh

ollama serve > ollama.log 2>&1 &
sleep 5
ollama pull llama3.2
ollama list
```

The notebook uses:

```python
OLLAMA_MODEL = "llama3.2:latest"
OLLAMA_BASE_URL = "http://127.0.0.1:11434"
```


### 4. Configure optional search API keys

The system can use the following optional credentials:

| Environment variable | Used for | Required? |
|---|---|---|
| `GITHUB_TOKEN` | GitHub repository search | Optional; useful for higher API rate limits |
| `HF_TOKEN` | Hugging Face model search | Optional |
| `YOUTUBE_API_KEY` | YouTube video search | Required for YouTube results |
| `TAVILY_API_KEY` | Web search through Tavily | Required for Tavily results |

In Google Colab, add any keys you have under **Secrets** (the key icon in the left sidebar), using the exact variable names above. Enable notebook access to each secret.

## Output Files

After the workflow finishes, the notebook extracts the structured outputs and saves:

| File | Description |
|---|---|
| `learning_roadmap.json` | Structured learning roadmap, including stages and activities. |
| `resources.csv` | Resource list with platform, title, URL, description, and available evaluation fields. |
| `agent_outputs.json` | Text outputs grouped by agent. |

The notebook saves these files to:

```text
/content/learning_discovery_outputs/
```
