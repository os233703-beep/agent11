# Exercise 03 — Three Profiles, One Format

## Overview

This exercise extends `profile.py` to process all three candidate profiles from `candidates.txt` using a two-layer prompt structure (`SYSTEM_PROMPT_*` + `USER_PROMPT_TEMPLATE` with `{candidate_profile}`) and renders both **Labeled Format** and **Plain Prose Format** cards into `index.html`.

## Format Robustness

**Which candidate broke my format:**
Candidate 3 (the incomplete profile where name, role, experience, and skills are all marked `unknown`) is the edge case most likely to break a rigid template—either by inventing filler skills, dropping required lines, or adding conversational disclaimers outside the card layout.

**How I handled the incomplete profile:**
I added explicit missing-data rules to both `SYSTEM_PROMPT_LABELED` and `SYSTEM_PROMPT_PROSE` forbidding speculation, instructing the model to output `Not provided` for missing labeled fields, and stating clearly that the profile cannot be evaluated until complete information arrives.

**How I adapted my system prompt for the prose version:**
To comply with the legal and data-protection update, I kept the exact same factual scope and missing-data safeguards as the labeled version, while explicitly banning field labels, colons, bullets, and Markdown and constraining the output to a single 2–3 sentence prose paragraph.

## How to Run

1. Make sure `.env` contains a valid `GROQ_API_KEY` (in `agent1/` or `ex03/`).
2. Confirm `GROQ_MODEL` is set to an active model available on your key (e.g., `openai/gpt-oss-120b`).
3. Run:
   ```bash
   python3 profile.py