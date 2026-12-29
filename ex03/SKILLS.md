# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## System Prompt Observations

**Test A result (everything in one message):**
Candidate Summary – Alice Martin. Alice Martin is a marketing professional with 5 years of experience in the marketing field. Key Skills: SEO, copywriting, project management. Overall Assessment: Alice has a solid marketing background with a combination of content creation, digital marketing, and project management skills. She could be a suitable candidate for marketing roles that require both creative and organizational abilities.

**Test B result (with system prompt):**
Candidate Profile: Alice Martin is a marketing professional with 5 years of industry experience. Core competencies include SEO, copywriting, and project management. ATS Match: Strong fit for mid-level marketing, content strategy, or campaign management roles pending verification of specific industry background and target role requirements. (Repeated 3 times with identical structure and wording.)

**Why the system prompt approach is more reliable:**
In Test A, putting everything in one message produced extra headings, bullet expansions, and a loose assessment. In Test B, the system prompt locked the output to plain text, 3 sentences max, and zero filler—staying identical across all three repeated runs. That consistency is critical when processing dozens of candidate profiles for an ATS pipeline.

## Chosen Approach
Separating the fixed rules into a system prompt and the candidate data into the user prompt guarantees uniform, predictable summaries every time. This two-layer setup eliminates formatting drift and makes the output directly usable across large batches of profiles.

---

## Format Tests

**Format A — Labeled fields:**
System prompt used:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Result:
PROFILE: Sophie Bernard is a Customer Support Manager with 3 years of experience and a Bachelor's degree in Business Administration.

STRENGTHS: Skilled in conflict resolution, CRM tools, and fluent English communication.

WATCH OUT: Specific CRM platforms used and measurable achievements are not provided.

**Format B — Bullet list:**
System prompt used:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:
Ready to screen candidates, parse resumes, or draft role requirements whenever you share a profile or job description.
Provide a candidate's background, target role, or hiring criteria to get a concise, structured evaluation.

**Format C — One-line verdict:**
System prompt used:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:
SHORTLIST: Sophie Bernard brings 3 years of relevant customer support management experience, strong core skills in conflict resolution and CRM tools, fluent English, and a relevant business degree.

**My recommendation to the hiring committee:**
I recommend Format A (labeled fields) because fixed keys like PROFILE, STRENGTHS, and WATCH OUT make automated ATS parsing far more reliable than free-form bullets or single-line verdicts. It also preserves both candidate strengths and missing-information gaps in a predictable structure for committee review.

## Chosen Format
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Fixed labeled fields are the most reliable format for an ATS to parse automatically while keeping every candidate summary uniform.

---

## First Card
<!--
    Fill this in after Exercise 02.
    Document the prompts you used in profile.py.
-->

**System prompt used in profile.py:**
You are an HR recruiter at a tech company using an ATS.
Return plain text only (no Markdown, no asterisks, no intro or outro).
Follow this exact layout:

CANDIDATE: [Full name] — [Current or last role]
SKILLS: [Up to 3 concise skills separated by commas, max 3 items]
VERDICT: [One sentence recruiter verdict]

**User prompt template used in profile.py:**
Summarize this candidate profile for the HR dashboard card:

{candidate_profile}

**What would happen without the system prompt:**
Without the system prompt, the model could return inconsistent headings, narrative paragraphs, or conversational filler that breaks the fixed `<p>` card layout in `index.html`. Enforcing a strict labeled layout keeps every card uniform and easy to scan.

---

## Format Robustness
<!--
    Fill this in after Exercise 03.
    Document what you learned from processing all 3 candidates.
-->

**Which candidate broke my format:**
Candidate 3 (the incomplete profile where name, role, experience, and skills are all marked `unknown`) is the case most likely to break a rigid template—either by inventing filler skills, dropping required lines, or adding conversational disclaimers outside the card structure.

**How I handled the incomplete profile:**
I added explicit missing-data rules to both system prompts forbidding speculation, instructing the model to output `Not provided` for missing labeled fields, and stating clearly that the profile is incomplete and cannot be evaluated yet.

**How I adapted for the prose version (plot twist):**
To satisfy the legal/data-protection update, I kept the exact same factual scope and missing-data safeguards in `SYSTEM_PROMPT_PROSE`, while explicitly banning field labels, colons, bullets, and Markdown and constraining the output to a single 2–3 sentence prose paragraph.

**3 rules for writing a robust system prompt:**
1. Always define a fallback for missing or `unknown` fields so the model never invents facts.
2. Explicitly ban unwanted formatting (Markdown, bullets, labels, or filler) rather than assuming the model will omit it.
3. Constrain structure and length to match the downstream consumer (HTML cards, ATS parsers, or policy-compliant prose).

---

## Robustness Rules

When explaining a robust system prompt to a new colleague, apply these three rules:

1. **Specify missing-data behavior up front.** State exactly what to output when inputs are `unknown` or incomplete (for example, `Not provided` and no evaluation) so the model does not hallucinate.
2. **State negative constraints clearly.** Explicitly forbid labels, lists, asterisks, and conversational intros/outros—models often add them by default.
3. **Lock output boundaries to the target format.** Define exact field names or sentence counts so every run stays parseable across large batches.
