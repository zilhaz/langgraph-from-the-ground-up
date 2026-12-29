# LangGraph from the Ground Up — Companion Code

Companion Jupyter notebooks for the book ***LangGraph from the Ground Up*** by **Zilhaz Chowdhury**.

Using a single running example — four friends (Ana, Ben, Cara, and Dan) deciding where to eat dinner — the notebooks build a LangGraph agent step by step from shared state to human-in-the-loop review.

The full explanations, mental models, and diagrams are in the book [*LangGraph from the Ground Up*](https://leanpub.com/langgraph-ground-up), which is pay what you want, including free. More from the author at [zilhaz.com](https://zilhaz.com).

## Chapters

| # | Notebook | What You Build | Colab |
|---|---|---|---|
| 01 | [Start with State](notebooks/01-start-with-state.ipynb) | State definitions with TypedDict, reducers, Dataclass, Pydantic, and MessagesState | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/01-start-with-state.ipynb) |
| 02 | [Nodes, Edges and Your First Graph](notebooks/02-nodes-edges-first-graph.ipynb) | First runnable LangGraph dinner-vote graph | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/02-nodes-edges-first-graph.ipynb) |
| 03 | [Conditional Edges, Command and the Next Node](notebooks/03-conditional-edges-command.ipynb) | Tiebreak routing with conditional edges and Command | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/03-conditional-edges-command.ipynb) |
| 04 | [Messages in the LLM Node and in the State](notebooks/04-messages-llm-node-state.ipynb) | LLM nodes with System, Human, and AI messages | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/04-messages-llm-node-state.ipynb) |
| 05 | [Tools and the Agent Loop](notebooks/05-tools-agent-loop.ipynb) | Tool calling with @tool, ToolNode, and the agent loop | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/05-tools-agent-loop.ipynb) |
| 06 | [Structured Output and LLM Answers in a Fixed Shape](notebooks/06-structured-output.ipynb) | Pydantic schemas with with_structured_output() | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/06-structured-output.ipynb) |
| 07 | [Memory and What Your Graph Should Remember](notebooks/07-memory-checkpointers-threads.ipynb) | InMemorySaver, threads, Overwrite, and SqliteSaver | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/07-memory-checkpointers-threads.ipynb) |
| 08 | [Human-in-the-Loop and Where a Person Should Step In](notebooks/08-human-in-the-loop.ipynb) | Pausing with interrupt() and resuming with Command(resume=...) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zilhaz/langgraph-from-the-ground-up/blob/main/notebooks/08-human-in-the-loop.ipynb) |

## How to Run

### Option 1: Google Colab (Recommended)
Click any **Open In Colab** badge above to open the chapter notebook directly in Google Colab.

- **Chapters 1–3** run with plain Python and LangGraph only — no API key required.
- **Chapters 4–8** call Google's Gemini models (`google_genai:gemini-3.5-flash-lite`) and read your API key from Colab Secrets under the name `GEMINI_API_KEY`:
  1. Get a Gemini API key from Google AI Studio.
  2. In Colab, open the **Secrets** panel (key icon in the left sidebar), add a secret named `GEMINI_API_KEY`, and enable notebook access.

### Option 2: Local Environment
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

For Chapters 4–8 locally, set `GEMINI_API_KEY` in your environment (or replace the Colab `userdata.get("GEMINI_API_KEY")` line with `os.environ["GEMINI_API_KEY"]`).

> **Version note:** The original chapters were tested with LangGraph `1.2.24` (early chapters) through `1.3.5` (later chapters).

## License

The code examples in this repository are released under the [MIT License](LICENSE).

---

*Author: Zilhaz Chowdhury — [zilhaz.com](https://zilhaz.com)*
