# JD Resume Fit Analyzer

## Problem Statement

Job seekers waste time applying to mismatched roles. This n8n workflow takes a job description and resume, extracts skills using AI, scores the match deterministically, and produces a personalized gap analysis or application advice.

## Target User

Job seekers and placement teams.

## Workflow Steps

The workflow is composed of 7 nodes:

1. **Form Trigger** — Collects user input via a public web form: the job description text and the candidate's resume text.
2. **Gemini: Extract JD Skills** — Sends the job description to Google Gemini 2.5 Flash with a structured prompt to extract a JSON list of required skills, must-haves, and nice-to-haves.
3. **Gemini: Extract Resume Skills** — Sends the resume to Gemini 2.5 Flash with a structured prompt to extract a JSON list of the candidate's demonstrated skills and experience areas.
4. **Code: Score Match** — A deterministic JavaScript node that compares the two skill sets, computes a match percentage, identifies overlapping skills, and lists missing skills.
5. **IF: Route by Score** — Branches the workflow based on the score threshold (e.g., >= 70% is a strong fit, < 70% is a weak fit).
6. **Gemini: Generate Advice** — Based on the route, calls Gemini again with a different persona: either an *application coach* (strong fit → tailor application advice) or a *gap analyst* (weak fit → upskilling roadmap).
7. **Respond to Form / Output** — Returns the final structured report (score, matched skills, missing skills, personalized advice) back to the user.

## AI vs Deterministic Steps

| Step | Type | Reason |
| --- | --- | --- |
| Extract JD Skills | **AI (Gemini)** | Free-form text → structured taxonomy requires language understanding. |
| Extract Resume Skills | **AI (Gemini)** | Same — resumes vary wildly in format and phrasing. |
| Score Match | **Deterministic (Code node)** | Scoring must be reproducible, auditable, and unbiased. A pure JS function over two arrays is the right tool. |
| Route by Score | **Deterministic (IF node)** | A threshold check should never hallucinate. |
| Generate Advice | **AI (Gemini)** | Personalized, context-aware writing is exactly where LLMs add value. |

The principle: **use AI where ambiguity lives (extraction, generation), use code where correctness matters (scoring, routing).**

## Agentic Practices Used

- **Structured JSON outputs** — Both extraction calls force Gemini to return strict JSON schemas (skills, levels, categories), making downstream code-node parsing reliable.
- **Branching / routing** — The IF node routes execution conditionally, so the workflow behaves differently for strong vs weak fits instead of producing one generic response.
- **Two distinct AI roles** — The same model is prompted in two different personas: a *neutral skill extractor* (low temperature, schema-constrained) and a *personalized advisor* (higher creativity, persona-driven). Separation of concerns at the prompt level.
- **Tool use via Form Trigger** — The workflow is exposed as a callable tool through the n8n Form Trigger, letting external users invoke it without needing to touch n8n internals.

## Sample Input and Output

### Input

```text
Job Description:
"We are hiring a Backend Engineer with strong experience in Node.js,
PostgreSQL, and AWS. Familiarity with Docker and CI/CD pipelines is a plus."

Resume:
"3 years of experience building REST APIs in Node.js and Express.
Worked with MongoDB and MySQL. Deployed services on Heroku.
Familiar with Git and GitHub Actions."
```

### Output

```json
{
  "fit_score": 55,
  "verdict": "Weak Fit",
  "matched_skills": ["Node.js", "REST APIs", "CI/CD (GitHub Actions)"],
  "missing_skills": ["PostgreSQL", "AWS", "Docker"],
  "advice": {
    "type": "gap_analysis",
    "summary": "You're a solid Node.js engineer but the role's infrastructure stack is different from your background.",
    "recommended_next_steps": [
      "Complete a hands-on PostgreSQL course — your MySQL experience will transfer in ~1 week.",
      "Build one project deployed on AWS (EC2 + RDS) to replace the Heroku experience on your resume.",
      "Containerize an existing project with Docker before applying."
    ]
  }
}
```

## Tech Stack

- **n8n** — workflow orchestration
- **Google Gemini 2.5 Flash** — skill extraction and advice generation

## How to Run

### Prerequisites

- Node.js (LTS)
- A Google AI Studio API key for Gemini

### Steps

1. **Install n8n globally:**
   ```bash
   npm install -g n8n
   ```

2. **Start n8n:**
   ```bash
   n8n start
   ```
   The editor will be available at http://localhost:5678.

3. **Add Gemini credentials in n8n:**
   - Open the n8n editor.
   - Go to **Credentials → New → Google Gemini (PaLM) API**.
   - Paste your API key from https://aistudio.google.com/apikey.

4. **Import the workflow:**
   - In the n8n editor, click **Workflows → Import from File**.
   - Select the workflow JSON from the `workflow/` directory of this repo.

5. **Activate the workflow** using the toggle in the top-right of the editor.

6. **Open the Form Trigger URL** shown on the Form Trigger node, paste a job description and resume, and submit. The workflow will return the structured fit report.


7. Demo Video : https://drive.google.com/drive/folders/1tIChDOW5X3IuGMhVWP5zkwXEtlY824nG?usp=drive_link
