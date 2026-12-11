# Agent Engineering

Coursework for an agent engineering class at BYU. Over the semester I built a small command-line AI agent on the OpenAI Responses API, step by step: first a single prompt, then a chatbot with memory, then an agent that calls tools on my computer. Each assignment has a written report on what I tried and what I found as I explored the limitations and capabilities of LLMs.

## What the agent does

- **Chats with memory.** Each message and response is added to the history and sent with the next request.
- **Streams responses** to the terminal as they arrive.
- **Uses tools.** It can run bash commands, read files, write files and edit files. Tool calls run in a loop until the model gives a final answer.
- **Reports cost.** After each session it prints token usage and an estimated cost per model.
- **Saves transcripts.** When output is redirected to a file, both `USER:` and `AGENT:` messages are written to it.

## Files

| Path | What it is |
| --- | --- |
| `agent.py` | The agent: chat loop, streaming, tool-call loop and command-line options |
| `tools.py` | `ToolBox`, a decorator that turns typed Python functions into OpenAI function tools |
| `usage.py` | Token counting and cost estimates from a per-model price table |
| `prompts/` | System prompts used in the experiments |
| `agent_outputs/` | Saved transcripts and generated code from the experiments |
| `reports/` | One report per assignment |
| `zips/` | Packaged assignment submissions |

## Running it

Requires Python 3.13 and an OpenAI API key.

```bash
python -m venv .venv
source .venv/bin/activate
pip install openai python-dotenv
echo "OPENAI_API_KEY=your-key" > .env
```

Start a chat:

```bash
python agent.py
```

Start with a system prompt from a file, choosing the model and reasoning effort:

```bash
python agent.py prompts/1e/logic_prompt.md --model gpt-5.6-terra --reasoning high
```

Save a transcript:

```bash
python agent.py prompts/prompt3.md > agent_outputs/other/output.md
```

Type `exit` or press Enter on an empty line to end the session.

> **Note:** the agent's `bash`, `write` and `edit` tools act on your real file system with no approval step. Run it in a folder you don't mind it changing.

## Reports

| Report | Topic |
| --- | --- |
| [1a](reports/1a-report.md) | First agent: prompts, models and cost tracking |
| [1b](reports/1b-report.md) | Controlling output format (JSON summaries), zero-shot versus few-shot prompts |
| [1c](reports/1c-report.md) | Chat history and a hidden-instruction game prompt |
| [1d](reports/1d-report.md) | Reflection on AI use and AI persuasion |
| [1e](reports/1e-report.md) | Reasoning effort on math and logic puzzles |
| [1f](reports/1f-report.md) | First tool calls: random numbers, web fetch, a conference talk index |
| [1g](reports/1g-report.md) | File and shell tools: read, write, edit, bash |
| [1h](reports/1h-report.md) | Reflection, plus how the number of tools affects a model |
| [2a](reports/2a-report.md) | Building [WeekFeed](https://github.com/kdb82/WeekFeed) with a coding agent |
| [2b](reports/2b-report.md) | Building [Page Breaker](https://github.com/kdb82/page-breaker) with a multi-agent [harness](https://github.com/kdb82/page-breaker-harness) |
