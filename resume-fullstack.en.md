# Saki

**Looking for:** Python Full-stack Developer

Beijing · 000-000-0000 · demo@example.com · Available: Within one week

[GitHub](https://github.com/Christinaper)

## Summary



- Write APIs with FastAPI + sqlite3, backed by 10 pytest cases covering validation, idempotent writes and data surviving a restart
- Reproduce before fixing: documented a failure where a schema change left the old database unmigrated and a leaked connection locked it
- Front end in React + TypeScript + MDX; comfortable reading English technical documentation; bilingual Chinese and English

## Projects

### Engineering Notes: a personal handbook (Personal project)

- Front end: React + TypeScript + MDX, content managed by frontmatter, sequence diagrams that jump to the matching code lines
- Back end: FastAPI + Pydantic + sqlite3 with 10 pytest cases covering validation, idempotent writes and data surviving a restart
- Reproduced and documented a "schema changed but old database not migrated" failure: a leaked connection locked the database, then factored out one place for connections and transactions

Stack: React 19, TypeScript, MDX, Vite, FastAPI, SQLite, pytest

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

## Skills

- **Backend:** Python, FastAPI, Pydantic, sqlite3, pytest
- **Frontend:** React / JavaScript / TypeScript / Vue / TailwindCSS
- **Runtime & Deployment:** Linux / WSL2 / systemd / Git

## Experience

### Example Technology · Front-end Developer (2023.09 - 2024.09)

- Developed product interfaces and interactive components with React, integrating APIs and implementing business features.

### Galavani Capital · Python Developer (2024.08 - 2025.06)

- test

## Education

**Example University** · Communications Engineering · B.Eng. (2019.09 - 2023.06)
