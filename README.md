# Autonomous AI Code Performance & Debugging Analyst

A multi-agent AI system that finds bugs, security issues and slow code in Python, writes an optimized version, and **only accepts the fix if it is measurably faster and produces identical output**.

![Screenshot of the analysis results](tests/screenshots/test4_custom_results.png)

## Result

On a 2,000-record sales-analysis program, the pipeline applied six algorithmic rewrites and cut runtime from **1,942.8 ms to 449.2 ms (77.1% faster)**, with byte-identical output, verified in a Docker sandbox.

## How it works

1. **Architect agent** runs AST static analysis (functions, complexity, structure).
2. **Security agent** scans for common vulnerabilities and scores the code.
3. **Bug detector** asks an LLM for bugs and parses the answer into typed Pydantic models.
4. **Performance analyzer** runs the code in a Docker sandbox and measures time and memory.
5. **Optimizer** uses all earlier reports, plus similar past fixes retrieved from ChromaDB (RAG), to generate improved code.
6. **Validator** runs original and optimized code 3 times each in Docker and approves only if output matches and speedup is at least 5%.
7. **Self-healing:** if the validator rejects a fix, the pipeline retries with a different strategy (3 strategies).

Approved fixes are saved back to ChromaDB, so the system learns from past optimizations.

## Tech stack

Python, FastAPI (streaming results over SSE), Pydantic, ChromaDB, sentence-transformers, Gemini / GPT-4o-mini, Docker, React + Vite, Supabase auth, Streamlit, pytest, Playwright.

## Run it

```bash
cp .env.example .env        # add your own API key
pip install -r requirements.txt
python main.py server       # API on http://localhost:8000
python main.py ui           # web interface
python main.py test         # tests
```

## Team

Graduation project, OSTİM Technical University, 2026.

| Member | Role |
| --- | --- |
| Asaad Suliman | System architect and Scrum Master: orchestrator, validator, schemas |
| Omar Abdulkadir | Performance analyzer and Docker sandbox |
| Abdulkadir Khalif | Frontend and FastAPI integration |
| Ibrahim Abdu Sutota | AI engineer: bug detector, optimizer, prompts |

## My role (Ibrahim Abdu Sutota)

- Owned the **bug detector** and **optimizer** agents and the prompt layer (`core/prompts.py`): real LLM calls, prompt design, and handling of malformed JSON responses.
- Designed the **self-healing pipeline**: when validation rejects a fix, it retries with one of 3 alternative strategies.
- Added **streaming analysis**, folder upload and the **security-aware optimizer**.
- Wired the FastAPI app as the main server with session persistence.
