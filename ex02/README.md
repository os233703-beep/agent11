# Exercise 02 — First Card in Code

## Overview

This exercise connects `profile.py` to the Groq API to process the first candidate profile in `candidates.txt` and generate a structured card in `index.html` using a two-layer prompt setup (`SYSTEM_PROMPT` and `USER_PROMPT_TEMPLATE`).

## Template Architecture

Unlike `USER_PROMPT` in `article.py`, which was hardcoded for one static input, `USER_PROMPT_TEMPLATE` uses the `{candidate_profile}` placeholder so Python can inject each candidate's raw text dynamically at runtime. That makes it possible to apply the exact same rules across multiple applicants without rewriting the script per candidate.

## How to Run

1. Make sure `.env` contains a valid `GROQ_API_KEY` (in `agent1/` or `ex02/`).
2. Confirm `GROQ_MODEL` is set to an active model available on your key (e.g., `openai/gpt-oss-120b`).
3. Run:
   ```bash
   python3 profile.py