# Research Agent with Custom ReAct Loop

Research Agent is an interactive command-line assistant that explores user questions,
searches the web, reads relevant pages, gathers findings, and produces structured Markdown reports.

This version uses a custom ReAct loop instead of a framework-managed agent executor.
The agent handles tool calling, tool execution, iteration control, and conversation memory directly.

## Features

- Interactive CLI workflow
- Custom ReAct loop
- Tool calling through JSON Schema definitions
- Web search with DuckDuckGo
- Web page reading and content extraction
- Markdown report generation
- In-session memory through message history
- Console logging for each tool call
- Error handling and iteration limits

## How It Works

The agent follows a reasoning-and-action workflow:

1. Receive a user question
2. Send conversation history and available tools to the model
3. Inspect the model response for tool calls
4. Execute the requested tool locally
5. Add tool results back into the conversation
6. Repeat until the model returns a final answer

This makes the agent logic explicit and easier to inspect and improve.

## Tools

The agent uses three core tools:

- **web_search(query)** — Searches the web and returns a short list of relevant results.
- **read_url(url)** — Downloads a web page and extracts the main readable text.
- **write_report(filename, content)** — Saves a Markdown report to the `example_output/` directory.

## Project Structure

\```text
research-agent-react-loop/
├── main.py
├── agent.py
├── tools.py
├── config.py
├── requirements.txt
├── example_output/   # Generated reports are saved here
└── README.md
\```

## Setup and Run

1. Create a virtual environment:
```
   python -m venv .venv
```

2. Activate it:
```
   source .venv/bin/activate
```

3. Install dependencies:
```
   pip install -r requirements.txt
```

4. Create a `.env` file in the project root:
```
   ANTHROPIC_API_KEY=your_key_here
   MODEL_NAME=claude-opus-4-5
```

5. Run the agent:
```
   python main.py
```
