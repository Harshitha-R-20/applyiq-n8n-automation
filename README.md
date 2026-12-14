# ApplyIQ — AI-powered internship discovery & application automation

A 63-node n8n workflow designed to reduce repetitive internship discovery, screening and application preparation. Built by Harshitha R.

## Architecture

```mermaid
flowchart TD
 A[Scheduled trigger] --> B[Gmail alerts and public career APIs]
 B --> C[Normalize and deduplicate]
 C --> D[Prioritize fresh vacancies]
 D --> E[Gemini structured analysis]
 E --> F[Google Sheets tracker]
 F --> G[Generate tailored ATS resume]
 G --> H[Compile and verify one-page PDF]
 H --> I[Recruiter discovery and verification]
 I --> J[Generate application email]
 J --> K[Gmail draft for human review]
```

## Features
- Twice-daily scheduling at 9 AM and 2 PM IST.
- Configured list of 27 company career boards across Greenhouse, Lever, Ashby and SmartRecruiters, plus Gmail and Adzuna. RSS is configured but disabled.
- Vacancy normalization, relevance filtering, freshness prioritization and duplicate checks.
- Gemini structured output and manual-review fallback.
- Google Sheets application tracking and n8n data-table quota accounting.
- Tailored LaTeX resume generation, PDF compilation and one-page validation.
- Recruiter discovery and verification with Hunter; Gmail draft creation rather than automatic sending.

## Repository contents
- `workflow-architecture.json`: actual node names, types, layout and connections from the 63-node draft workflow. All parameters are omitted and nodes disabled deliberately; this is an architecture reference, not a runnable export.

## Setup considerations
A functional deployment requires n8n, Google OAuth credentials, Gemini, Adzuna, Hunter, a PDF compilation service, an application tracker and API quota tables. Configure these privately, restore node parameters and test with synthetic data before enabling schedules.

## Privacy and limitations
No credentials, private resource identifiers, personal resume content, execution records or application data are published. The architecture represents the current draft, which may differ from the published version. Features describe configured workflow logic, not measured outcomes or guaranteed API availability. No end-to-end execution was performed for this repository release.
