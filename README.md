# ReAct Weather Agent

An AI agent that decides for itself when to search the web and when to call a weather API.

Ask it something like "Find the capital of Madhya Pradesh, then find its current weather condition" and it works through the steps: search for the capital, read the result, look up the weather there, then answer.

## How it works

The agent follows the ReAct pattern (reasoning and acting). At each step the model writes a thought, picks a tool, and reads the result before deciding what to do next.

```mermaid
flowchart TD
    Q[Question] --> T[Thought]
    T --> D{Need a tool?}
    D -->|Facts| S[Web search]
    D -->|Weather| W[Weather API]
    S --> O[Observation]
    W --> O
    O --> T
    D -->|No| A[Answer]
```

| Part | What it does | Built with |
|---|---|---|
| Search tool | Looks up facts on the web | `DuckDuckGoSearchRun` |
| Weather tool | Gets current conditions for a city | Weatherstack API |
| Prompt | Sets the Thought, Action, Observation format | `PromptTemplate` |
| Model | Reasons and chooses the next action | `gpt-6-luna` |
| Agent | Turns the model's text into tool calls | `create_react_agent` |
| Executor | Runs the loop, up to 6 steps | `AgentExecutor` |

## Tech stack

- Python and Jupyter
- LangChain (agents, tools, prompts)
- OpenAI API
- DuckDuckGo search (no key needed)
- Weatherstack API

## Getting started

You need Python 3.10 or later and two API keys:

- [OpenAI](https://platform.openai.com/api-keys). OpenAI charges for API use.
- [Weatherstack](https://weatherstack.com/)

```bash
git clone https://github.com/Ishwar-Jadhav/ReAct-Weather-Agent.git
cd ReAct-Weather-Agent
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install jupyter
jupyter notebook ReAct_Weather_Agent.ipynb
```

Run the cells in order. The first one installs the libraries, and the second asks for your keys. They are kept only for that session and are never saved in the notebook.

To ask something else, change the `input` text in the last cell.

## Changes from the tutorial

The original notebook no longer runs on current versions. This one updates:

- **API keys:** entered at run time instead of written in the code
- **Model:** `gpt-6-luna`, because the original default, `gpt-3.5-turbo`, has been shut down
- **Agent imports:** moved from `langchain` to `langchain_classic`
- **Prompt:** written in the notebook, because downloading public prompts from LangChain Hub is now disabled by default
- **Search package:** `ddgs` instead of `duckduckgo-search`
- **Safeguards:** a request timeout, a step limit, and recovery when the model's output is badly formatted

## Known limitations

- **No sample output yet.** The agent loop has been tested with simulated model and tool responses. Results from a live run will be added.
- **Weather errors aren't handled.** If Weatherstack rejects a request, the agent sees the raw error message.
- **No conversation memory.** Each question is answered on its own.
- **Older agent style.** `AgentExecutor` now lives in LangChain's legacy package. LangGraph is the newer approach.

## Roadmap

- [ ] Add output from a live run
- [ ] Handle weather API errors clearly
- [ ] Rebuild the agent with LangGraph
- [ ] Add a chat interface

## Credits

Based on [Building end-to-end AI Agent in LangChain](https://www.youtube.com/watch?v=gm_lQG8fYjI) by CampusX, part of their Generative AI using LangChain series. The original notebook is theirs.

## Author

**Ishwar Jadhav** · [LinkedIn](https://www.linkedin.com/in/ishwarj/) · [GitHub](https://github.com/Ishwar-Jadhav)
