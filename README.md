# LangGraph Technical Blog Generator (with Routing & Web Research)

An autonomous, multi-agent technical blog writer built with **LangGraph**, **LangChain**, and **Pydantic**.

Given a topic, the workflow dynamically decides whether up-to-date web research is required, gathers and deduplicates sources via **Tavily**, creates a structured 5–9 section outline, drafts all sections in parallel using LangGraph's `Send` API, and assembles the final post in task order into a Markdown file.

---

## Features

- **Adaptive Research Routing (`closed_book` / `hybrid` / `open_book`)**: Automatically detects whether a topic is evergreen, needs current tooling/model examples, or requires live news synthesis.
- **Automated Web Evidence Extraction**: Runs scoped Tavily queries, extracts structured `EvidenceItem` records (`title`, `url`, `published_at`, `snippet`), and deduplicates sources by URL.
- **Structured Technical Planning**: Generates a complete `Plan` (`blog_title`, `audience`, `tone`, `blog_kind`, `constraints`, and 5–9 `Task` items) with concrete bullets, target word counts, and flags for code, research, and citations.
- **Parallel Section Generation**: Fans out all planned tasks concurrently to worker nodes using `Send`, enforcing strict grounding rules and inline Markdown citations (`([Source](URL))`) when required.
- **Deterministic Ordering & Export**: Sorts completed `(task_id, section_md)` tuples by `task.id` and saves the assembled post to `<blog_title>.md`.

---

## Architecture

```text
START
  │
  ▼
┌────────────────┐
│  router_node   │  Classifies mode (closed_book | hybrid | open_book) & builds queries
└───────┬────────┘
        │
        ├─── needs_research = True ───► ┌─────────────────┐
        │                               │  research_node  │  Tavily search + URL dedup
        │                               └────────┬────────┘
        │                                        │
        └─── needs_research = False ─────────────┤
                                                 ▼
                                       ┌───────────────────┐
                                       │ orchestrator_node │  Generates structured Plan
                                       └─────────┬─────────┘
                                                 │
                                    fanout (LangGraph Send)
                                     ┌───────────┼───────────┐
                                     ▼           ▼           ▼
                                 ┌────────┐  ┌────────┐  ┌────────┐
                                 │ worker │  │ worker │  │ worker │  Parallel section drafting
                                 └───┬────┘  └───┬────┘  └───┬────┘
                                     └───────────┼───────────┘
                                                 ▼
                                       ┌───────────────────┐
                                       │   reducer_node    │  Sorts by task.id & writes .md
                                       └─────────┬─────────┘
                                                 │
                                                 ▼
                                                END


## Project Structure

```text
.
├── blog_agent.py        # LangGraph state, Pydantic schemas, nodes, and graph runner
├── requirements.txt     # Python package dependencies
├── .env                 # Local API keys (do not commit to Git)
├── .gitignore           # Excludes virtual environments, .env, and generated .md outputs
└── README.md            # Project documentation


## Installation

Run the following commands in your terminal to clone the project, set up a virtual environment, install dependencies, and configure your API keys:

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

# 3. Install required packages
pip install -U langgraph langchain-openai langchain-community pydantic python-dotenv tavily-python

# 4. Create the .env file with your API keys
cat <<EOF> .env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
EOF
