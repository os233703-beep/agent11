# Exercise 01 — Format as a Constraint

## System Prompt Observations

### Test A Result (everything in one message)
Candidate Summary – Alice Martin

Alice Martin is a marketing professional with 5 years of experience in the marketing field.

Key Skills:

    SEO: Search engine optimization and improving online visibility.

    Copywriting: Creating engaging and effective marketing content.

    Project Management: Planning, organizing, and managing marketing projects.

Overall Assessment:

Alice has a solid marketing background with a combination of content creation, digital marketing, and project management skills. She could be a suitable candidate for marketing roles that require both creative and organizational abilities.

### Test B Result (with system prompt)
Run 1:
Candidate Profile: Alice Martin is a marketing professional with 5 years of industry experience. Core competencies include SEO, copywriting, and project management. ATS Match: Strong fit for mid-level marketing, content strategy, or campaign management roles pending verification of specific industry background and target role requirements.

Run 2:
Candidate Profile: Alice Martin is a marketing professional with 5 years of industry experience. Core competencies include SEO, copywriting, and project management. ATS Match: Strong fit for mid-level marketing, content strategy, or campaign management roles pending verification of specific industry background and target role requirements.

Run 3:
Candidate Profile: Alice Martin is a marketing professional with 5 years of industry experience. Core competencies include SEO, copywriting, and project management. ATS Match: Strong fit for mid-level marketing, content strategy, or campaign management roles pending verification of specific industry background and target role requirements.

---

## Format Tests

### Format A — Labeled fields (ATS-friendly)
**System prompt:**
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

**Result:**
PROFILE: Sophie Bernard is a Customer Support Manager with 3 years of experience and a Bachelor's degree in Business Administration.

STRENGTHS: Skilled in conflict resolution, CRM tools, and fluent English communication.

WATCH OUT: Specific CRM platforms used and measurable achievements are not provided.

### Format B — Bullet list
**System prompt:**
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

**Result:**
Ready to screen candidates, parse resumes, or draft role requirements whenever you share a profile or job description.
Provide a candidate's background, target role, or hiring criteria to get a concise, structured evaluation.

*(Observation: In this run, the browser model returned two generic sentences without bullet markers or candidate-specific details, showing that loose formatting constraints are less reliable than labeled fields.)*

### Format C — One-line verdict
**System prompt:**
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**
SHORTLIST: Sophie Bernard brings 3 years of relevant customer support management experience, strong core skills in conflict resolution and CRM tools, fluent English, and a relevant business degree.

**Recommendation to the hiring committee:**
I recommend Format A (labeled fields) because fixed keys like PROFILE, STRENGTHS, and WATCH OUT make automated ATS parsing far more reliable than free-form bullets or single-line verdicts. It also preserves both candidate strengths and missing-information gaps in a predictable structure for committee review.