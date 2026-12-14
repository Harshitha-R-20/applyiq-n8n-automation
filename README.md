# ApplyIQ

An internship search and application assistant I built using n8n, Gemini and JavaScript.

## Why I built this

While applying for internships, I found myself doing the same things every day: checking job portals, reading job descriptions, editing my resume and looking for recruiters. I wanted to see how much of that process I could automate without losing control over what gets sent.

That idea turned into a 63-node n8n workflow.

## How it works

The workflow runs at 9 AM and 2 PM IST. It checks Gmail alerts, Adzuna and a configured list of 27 company career boards for relevant openings.

It filters duplicate and irrelevant listings, uses Gemini to assess vacancies and records the results in Google Sheets. For eligible openings, it prepares a tailored LaTeX resume, checks that the compiled PDF is one page, looks for a recruiter and creates an email draft.

I still review the draft before sending it.

```mermaid
flowchart TD
 A[Job sources] --> B[Filter and remove duplicates]
 B --> C[Gemini vacancy analysis]
 C --> D[Google Sheets tracker]
 D --> E[Resume generation]
 E --> F[PDF validation]
 F --> G[Recruiter lookup and verification]
 G --> H[Gmail draft]
```

## Problems I worked on

- **Duplicate listings:** Checking the application tracker before using AI to analyze a vacancy.
- **API limits:** Keeping a daily usage ledger so repeated runs do not unnecessarily consume API credits.
- **Resume formatting:** Using LaTeX and checking the page count before accepting a generated PDF.
- **AI output:** Using structured responses and a manual-review fallback when analysis fails.

## Tech stack

n8n · JavaScript · Google Gemini · REST APIs · Google Sheets · Gmail · Google Drive · LaTeX · Hunter · Adzuna

## Workflow

[View the 63-node workflow architecture](workflow-architecture.json)

I've shared the node layout and connections from my current workflow draft. Private configurations and personal data are removed, so this version is for inspection rather than direct execution.

To recreate it, you would need your own API credentials, Google integrations, tracking tables and PDF compilation service. The public version has not been tested as a runnable workflow.

---

Built by [Harshitha R](https://github.com/Harshitha-R-20).
