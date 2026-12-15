# AI Coding Agent

A lightweight AI coding agent built with Python and Google's Gemini 2.5 Flash. The agent interprets natural-language instructions, determines which tools are needed, and interacts with a local Python project by listing files, reading and writing code, and executing Python scripts.

The project demonstrates the fundamentals of AI agent development, including LLM integration, function calling, tool execution, iterative reasoning, and controlled access to a local working directory.

# Project Objectives

- Build an AI agent capable of interpreting and executing coding-related instructions.
- Integrate Google's Gemini API to process natural-language requests.
- Implement function calling to allow the LLM to interact with external Python functions.
- Create a tool-execution loop that allows the agent to perform multiple operations before generating a final response.
- Implement basic file-access restrictions to limit operations to a designated working directory.
- Explore the architecture and fundamental components of an AI-powered coding assistant.

# Key Features

**File System Interaction**

The agent can interact with files and directories through four available tools:

- `get_files_info`: Lists files and directories, including file sizes and directory status.
- `get_file_content`: Reads file contents, with a maximum reading limit of 10,000 characters.
- `write_file`: Creates or overwrites files and automatically creates parent directories when necessary.
- `run_python_file`: Executes Python scripts with optional command-line arguments and captures standard output and errors. Execution has a 30-second timeout.

**LLM Integration and Function Calling**

- Uses Google's Gemini 2.5 Flash model.
- Provides the LLM with function declarations and descriptions through the Google GenAI SDK.
- Allows the model to select and invoke tools based on the user's instructions.
- Returns tool execution results to the model so it can incorporate them into subsequent steps.

**Iterative Agent Execution**

- Implements an agent loop that processes model responses and executes requested function calls.
- Supports multiple consecutive tool calls within a single user request.
- Limits execution to 20 iterations to prevent indefinite loops.
- Generates a final natural-language response once no additional function calls are required.

**Execution Monitoring**

An optional `--verbose` flag displays additional information, including:
- User prompts.
- Function calls and their arguments.
- Function execution results.
- Prompt and response token counts.

# Architecture & Project Structure

The project separates the agent's execution logic, tool implementations, configuration, and supporting calculator application.

```text
ai-agent/
│
├── main.py
├── prompts.py
├── config.py
├── pyproject.toml
├── uv.lock
│
├── functions/
│   ├── call_function.py
│   ├── get_files_info.py
│   ├── get_file_content.py
│   ├── run_python_file.py
│   └── write_file.py
│
├── calculator/
│   ├── main.py
│   ├── tests.py
│   ├── lorem.txt
│   └── pkg/
│       ├── calculator.py
│       ├── render.py
│       └── morelorem.txt
│
├── test_get_file_content.py
├── test_get_files_info.py
├── test_run_python_file.py
└── test_write_file.py
```

**Core components**

- `main.py`: Entry point of the application. Handles command-line arguments, initializes the Gemini client, manages conversation messages, and runs the agent execution loop.
- `prompts.py`: Defines the system prompt, instructing the LLM to behave as a coding agent and describing its available operations.
- `config.py`: Stores configuration parameters, including the maximum number of characters returned when reading files.
- `functions/call_function.py`: Defines the tools available to Gemini, maps function names to their Python implementations, executes function calls, and returns results to the model.

**Tool implementations**

- `get_files_info.py`: Lists files and directories within the permitted working directory.
- `get_file_content.py`: Reads file contents while enforcing the character limit.
- `run_python_file.py`: Executes Python scripts in a subprocess, capturing their output and enforcing a timeout.
- `write_file.py`: Creates or overwrites files within the permitted working directory.

**Calculator application**

The `calculator/` directory provides a sample Python project that the agent can inspect, modify, and execute.

It includes:
- An arithmetic calculator supporting addition, subtraction, multiplication, and division.
- An expression evaluator that respects operator precedence.
- JSON-formatted output for calculation results.
- Unit tests covering arithmetic operations and invalid expressions.

# How It Works

The agent follows an iterative tool-calling workflow:

1. **User input:** The user submits a natural-language instruction through the command line.
2. **LLM processing:** The application sends the prompt, conversation history, system instructions, and available function declarations to Gemini.
3. **Tool selection:** Gemini determines whether it needs to invoke one or more functions to fulfill the request.
4. **Function execution:** The application identifies the requested function, validates the function name, and executes the corresponding Python implementation.
5. **Tool feedback:** The execution results are returned to the model as part of the conversation.
6. **Iteration:** Gemini can use the returned information to decide whether additional operations are necessary.
7. **Final response:** Once no further tool calls are required, the agent returns its final response to the user.

The process repeats until a final response is generated or the maximum iteration limit is reached.

# Example Usage

The agent accepts a natural-language prompt as a positional command-line argument.

**Example 1: Inspect a project**

```bash
uv run python main.py "List all files in the project and explain their purpose"
```

**Example 2: Read a file**

```bash
uv run python main.py "Read the contents of pkg/calculator.py"
```

**Example 3: Execute a Python script**

```bash
uv run python main.py "Run main.py with the expression 3 + 5"
```

**Example 4: Modify a file**

```bash
uv run python main.py "Create a file called hello.py that prints Hello World"
```

**Enable verbose output**

Add the `--verbose` flag to inspect the agent's execution process:

```bash
uv run python main.py "Inspect the calculator project" --verbose
```

# Tools & Technologies

- **Programming language:** Python 3.13+
- **LLM:** Google Gemini 2.5 Flash
- **LLM integration:** Google GenAI SDK (`google-genai`)
- **Environment management:** python-dotenv
- **Dependency management:** uv
- **CLI:** argparse
- **Process execution:** subprocess
- **Testing:** Python unittest

# Installation & Setup

**Prerequisites**

- Python 3.13 or higher.
- [uv](https://docs.astral.sh/uv/) package manager.
- A Google Gemini API key.

**1. Clone the repository**

```bash
git clone https://github.com/salvarezbasto-dev/ai-agent.git
cd ai-agent
```

**2. Install dependencies**

```bash
uv sync
```

**3. Configure environment variables**

Create a `.env` file in the project root and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

You can obtain an API key through [Google AI Studio](https://aistudio.google.com/apikey).

**4. Run the agent**

```bash
uv run python main.py "List the files in the project"
```

# Testing

The repository includes tests for the individual tools and the calculator application.

Run the calculator unit tests:

```bash
cd calculator
python tests.py
```

The root-level test scripts demonstrate the behavior of the individual file-system tools:

```bash
uv run python test_get_files_info.py
uv run python test_get_file_content.py
uv run python test_run_python_file.py
uv run python test_write_file.py
```

# Security Considerations

The agent implements basic working-directory restrictions to prevent file operations outside its designated workspace.

- File listing, reading, writing, and execution functions validate paths before performing operations.
- File reading is limited to 10,000 characters.
- Python script execution has a 30-second timeout.
- API credentials are loaded from environment variables rather than hardcoded into the source code.

**Important:** These are basic safeguards, not a complete security sandbox. Executing Python code can have broader system-level effects, so the agent should only be used with trusted code and in an appropriately isolated environment.

# Future Improvements

Potential areas for further development include:

- Supporting additional tools and integrations.
- Implementing stronger execution isolation and permission controls.
- Adding conversation memory and persistent context across sessions.
- Improving error handling and tool-call validation.
- Expanding automated test coverage.
- Supporting more complex multi-step coding workflows.
