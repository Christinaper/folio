# Saki

**Looking for:** AI Agent Engineer (Python)

Beijing · 000-000-0000 · demo@example.com · Available: Within one week

[GitHub](https://github.com/Christinaper)

## Summary

Wrote an agent harness on my own, focused on everything around the model: permissions, error handling, logging and sandboxing.

- Implemented the tool-calling loop in about 350 lines of Python: permission checks in code, a JSONL log written before each action, errors returned to the model as observations
- Commands run in a bubblewrap sandbox that refuses to start if its self-check fails; timeouts kill the whole process group
- Used tool calling with the DeepSeek API, and built a Discord AI assistant with conversation memory and knowledge-base retrieval

## Projects

### harness-lab: an agent harness (Personal project)

- Implemented the tool-calling loop: the model proposes a call, code executes it, the result returns as an observation
- Permission checks live in code, not in the prompt; every action is written to a JSONL log before it runs
- Tool errors and malformed arguments become observations instead of crashing the loop; timeouts kill the whole process group
- Long output is truncated head-and-tail; usage is counted per turn; commands run in a bubblewrap sandbox that refuses to start if its self-check fails

Stack: Python, DeepSeek API, bubblewrap, JSONL

### Confettia: a Discord AI bot (Personal project)

- Built and deployed a private Discord AI assistant with conversation memory and knowledge-base retrieval
- Familiar with Discord servers, permissions and bot interaction; understand what LLM products can and cannot do

Stack: Python, Discord, LLM

### Engineering Notes: a personal handbook (Personal project)

- Front end: React + TypeScript + MDX, content managed by frontmatter, sequence diagrams that jump to the matching code lines
- Back end: FastAPI + Pydantic + sqlite3 with 10 pytest cases covering validation, idempotent writes and data surviving a restart
- Reproduced and documented a "schema changed but old database not migrated" failure: a leaked connection locked the database, then factored out one place for connections and transactions

Stack: React 19, TypeScript, MDX, Vite, FastAPI, SQLite, pytest

## Skills

- **Agents:** Tool calling, permissions and sandboxing, logging and usage accounting, DeepSeek API
- **Backend:** Python, FastAPI, sqlite3, pytest
- **Tools:** Linux / WSL2, Git / GitHub, AI coding tools

## Experience

### Example Technology · Front-end Developer (2023.09 - 2024.09)

- Developed product interfaces and interactive components with React, integrating APIs and implementing business features.

### Galavani Capital · Python Developer (2024.08 - 2025.06)

- test

### Part-time Content Project · WeChat Channels Content Operations Assistant (待补充)

- Published short-form videos for a teacher-led personal brand account on WeChat Channels.
- Supported the publishing and distribution of AIGC and code-driven video content.
- Executed livestream promotion according to predefined plans to support paid traffic acquisition.

## Education

**Example University** · Communications Engineering · B.Eng. (2019.09 - 2023.06)
