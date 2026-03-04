# Claude Code Agent (Python)

[![progress-banner](https://backend.codecrafters.io/progress/claude-code/e9923f01-e458-45e5-a0b1-7f61ace4b9c2)](https://app.codecrafters.io)

A simplified implementation of **Claude Code**, an AI-powered coding assistant that can interact with the filesystem and terminal using tool calls.

This project was built as part of the **CodeCrafters "Build Your Own Claude Code" Challenge**, where the goal is to implement an LLM-powered coding assistant from scratch.

---

# Overview

Claude Code is an AI coding assistant that uses **Large Language Models (LLMs)** to understand code and perform actions through tools.

In this project, the assistant can:

- Read files
- Write files
- Execute shell commands
- Interact with the system through an agent loop

The assistant communicates with the LLM using an **OpenAI-compatible API (OpenRouter)**.

---

# Features

- LLM-powered coding assistant
- OpenAI-compatible API integration
- Tool calling system
- Agent loop implementation
- File system interaction
- Terminal command execution

---

# Tools Implemented

## Read Tool

Reads the contents of a file from the filesystem.

Example:

```
Read(file_path="README.md")
```

---

## Write Tool

Creates a new file or overwrites an existing file with the provided content.

Example:

```
Write(file_path="app/config.py", content="print('Hello World')")
```

---

## Bash Tool

Executes shell commands in the local environment.

Example:

```
Bash(command="rm README_old.md")
```

---

# Agent Architecture

The assistant operates using an **agent loop**, allowing the model to repeatedly call tools until it produces a final answer.

```
User Prompt
     ↓
Send request to LLM
     ↓
LLM decides whether to call a tool
     ↓
Execute tool locally
     ↓
Send tool result back to LLM
     ↓
Repeat until final response
```

This architecture allows the assistant to perform **multi-step reasoning and actions**.

---

# Tech Stack

- Python
- OpenAI Python SDK
- OpenRouter API
- Subprocess (for shell execution)

---

# Project Structure

```
codecrafters-claude-code-python
│
├── app/
│   └── main.py        # Main agent implementation
│
├── your_program.sh    # Program entry point
├── codecrafters.yml
├── pyproject.toml
├── uv.lock
└── README.md
```

---

# Running the Project

Make sure you have Python installed and your API key configured.

Run the program:

```
./your_program.sh -p "Read README.md"
```

Example prompt:

```
./your_program.sh -p "Use README.md to determine the expiry period in months."
```

---

# Submitting to CodeCrafters

To run tests and submit your solution:

```
codecrafters submit
```

Test results will appear directly in your terminal.

---

# What I Learned

Through this challenge, I learned:

- Building LLM-powered agents
- Implementing tool calling systems
- Designing agent loops
- Integrating filesystem and terminal tools
- Working with OpenAI-compatible APIs

---

# Challenge Link

This project was completed as part of the CodeCrafters challenge:

https://codecrafters.io/challenges/claude-code

---

# License

This project is for educational purposes as part of the CodeCrafters platform.
