# Assignment 1: The Autonomous IT Support Agent

An Interview Kickstart assignment. You build a small LLM agent that acts as a **Level 1 IT Incident Responder**. It uses OpenAI-style function calling, sent through [OpenRouter](https://openrouter.ai), to look into server problems and decide what to do about them.

When a user reports an issue, the agent:

1. **Investigates** by checking the server's CPU and memory, then reading its recent logs.
2. **Acts** by restarting the service when CPU or memory is above 90%.
3. **Escalates** to a human engineer when a restart won't fix the problem, such as a dependency that can't be reached.

All the work is in [Assignment_template.ipynb](Assignment_template.ipynb).

---

## Project layout

```
Assignment1/
├── Assignment_template.ipynb   # The assignment notebook (tools, schema, agent loop, tests)
├── .venv/                      # Local Python 3.14 virtual environment
└── README.md
```

## Setup

### 1. Python environment

The project uses a local virtual environment:

```bash
cd Assignment1
source .venv/bin/activate
pip install openai jupyter
```

The first code cell also runs `%pip install -q openai`, so the SDK gets installed into whichever kernel is active. In VS Code, select the `.venv` interpreter as the notebook kernel.

### 2. OpenRouter API key

The notebook uses the regular `openai` SDK and points it at OpenRouter:

```python
client = OpenAI(api_key=api_key, base_url="https://openrouter.ai/api/v1")
```

- **Locally (VS Code / Jupyter):** when the first cell runs, `getpass` asks for your key. Paste it into the prompt.
- **Google Colab:** add a notebook secret named `OPENROUTER_APIKEY` and give the notebook access to it. Then use `from google.colab import userdata` and `userdata.get('OPENROUTER_APIKEY')`.

> ⚠️ **Never hard-code your API key in the notebook.** If a key has been saved in a cell (including inside a prompt string), revoke it in the OpenRouter dashboard, then create a new one. The `_LocalUserData` shim returns the key you typed into `getpass`, so `userdata.get(...)` should get the secret's *name*, never the key itself.

### 3. Model

The agent loop calls `openai/gpt-6-luna`, a cheap model on OpenRouter. To use a different model, change the `model=` argument in `run_it_agent`. Any OpenRouter model that supports tool calling will work (for example `openai/gpt-5.4-nano` or `anthropic/claude-haiku-5.5`).

---

## How it works

### Part 1: Tools (business logic)

These Python functions return mock data, so nothing touches a real server.

| Function | Purpose | Provided / TODO |
|---|---|---|
| `get_server_health(server_id)` | Returns CPU, memory and status as JSON | Provided |
| `fetch_recent_logs(server_id, lines=5)` | Returns the last N log lines | Provided |
| `restart_service(server_id)` | Simulates a restart and returns a success JSON | **Task 1** |
| `escalate_to_engineer(summary)` | Simulates opening a ticket and returns a ticket JSON | **Task 2** |

`AVAILABLE_FUNCTIONS` maps each tool name the model can call to its Python function.

### Part 2: Agent schema

`tools_schema` describes every tool in JSON Schema, in the OpenAI `tools` format, so the model knows what each tool does and what arguments it takes.

- **Task 3:** schema for `restart_service`, with a required `server_id` string.
- **Task 4:** schema for `escalate_to_engineer`, with a required `summary` string.

### Part 3: Agent execution loop

`run_it_agent(user_issue)` repeats these steps:

1. Sends the conversation and `tools_schema` to the model.
2. If the model asks for tool calls, runs each one and adds the result as a `tool` message.
3. If the model replies with no tool calls, prints `[FINAL RESPONSE]` and stops.

- **Task 5:** add each tool result to `messages` with `role: "tool"` and the matching `tool_call_id`. The API rejects the next request if a tool call has no matching result.

### Part 4: Test scenarios

| Scenario | Server | Mock state | Expected agent behavior |
|---|---|---|---|
| A | `payment-server-01` | CPU 98%, process hung | **Restart** |
| B | `db-node-02` | Healthy, clean logs | Report healthy (comment says escalate, but nothing in the data justifies it) |
| C | `auth-service-03` | Memory 95%, `OutOfMemoryError` | **Restart** |
| D | `search-index-09` | Low usage, `Connection refused` to Elasticsearch | **Escalate** |
| E | `frontend-node-04` | Healthy, 200 OK logs | No action, report healthy |

A server ID that isn't in the mock data returns `{"error": "Server not found. Check the ID."}`.

---

## Running

1. Open `Assignment_template.ipynb` and select the `.venv` kernel.
2. Run the setup cell and enter your OpenRouter key when prompted.
3. Run every cell from top to bottom. Each scenario cell prints the tool calls (`-> TOOL: ...`) and the agent's final response.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401 Unauthorized` / `No auth credentials found` | Missing or invalid key, or `userdata.get()` returned `None` |
| `400 ... tool_call_id ... must be followed by tool messages` | Task 5 is missing, or a tool result wasn't added |
| `KeyError` / unexpected keyword argument | The schema's parameter names don't match the Python function's arguments |
| Agent loops forever | The model keeps calling tools. Add a maximum iteration count to the `while True` loop |
| `model not found` | That model ID isn't available on OpenRouter. Pick another tool-capable model |
