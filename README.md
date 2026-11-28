# Job Matcher – AI-scored Vue/TypeScript job feed (n8n)

An n8n workflow that pulls new job postings every morning, scores each one against my profile with an LLM, and logs only the strong matches to a Google Sheet.

I built it to cut down the time I spend scanning job boards. It was also my first n8n workflow, so I built it node by node to understand how data moves through the platform.

![Workflow](./workflow.png)

## How it works

```
Schedule Trigger (daily 09:00, Europe/Bucharest)
  → RSS Read (vuejobs.com/feed)
  → Filter (posted in the last 24h)
  → Basic LLM Chain + OpenAI Chat Model (gpt-5-mini) + Structured Output Parser
  → Filter (score ≥ 7)
  → Edit Fields (title, link, score, reason)
  → Google Sheets (append row)
```

| Node | Purpose |
|---|---|
| **Schedule Trigger** | Runs once a day at 09:00 local time. |
| **RSS Read** | Fetches the VueJobs feed. Each posting becomes a separate item (~1000 items). |
| **Filter: last 24h** | Keeps only postings where `isoDate` is after `$now.minus({ days: 1 })`, which cuts ~1000 items down to ~10 a day. |
| **Basic LLM Chain** | Scores each posting from 1 to 10 against my profile (Vue 3, TypeScript, Node.js, remote from Romania/EU). |
| **Structured Output Parser** | Makes the model return `{ "score": number, "reason": string }` instead of free text. |
| **Filter: score ≥ 7** | Passes only the strong matches. |
| **Edit Fields** | Builds a clean record and restores `title` and `link` from the pre-LLM item via `$('Filter').item`. |
| **Google Sheets** | Appends `date, title, score, reason, link`. |

## Design decisions

**Basic LLM Chain instead of an AI Agent.**
The task is a fixed transformation: one posting in, one score out. The model doesn't need to choose tools or take multiple steps, so a chain is cheaper and more predictable, and it's easier to debug than an agent.

**Pre-filter before the LLM.**
The feed returns the full history (~1000 postings). Filtering by date first means the LLM only sees the ~10 new postings each day. This keeps cost and runtime low, and it also stops the same posting from being re-scored every day.

**Structured output.**
The parser gives a typed `score` field, so the downstream `≥ 7` filter is a plain number comparison instead of parsing text.

**Paired items to recover the original fields.**
The LLM Chain replaces each item's JSON with its own output. n8n tracks which output item came from which input item, so `$('Filter').item.json.link` resolves to the correct posting for every row.

**Location rules in the prompt.**
Many postings are onsite, US-only, or require a security clearance. The system prompt caps these at 3 regardless of tech match, because they're simply not applicable to me.

## Scoring prompt (summary)

- **9–10:** Vue 3 + TypeScript core, senior, fully remote, open to EU/Romania
- **7–8:** strong frontend match, remote, minor gaps
- **4–6:** partial match (Vue secondary, React-heavy, unclear location)
- **1–3:** onsite/hybrid, US-only, clearance required, or not frontend

## Setup

1. Import `job-matcher.json` into n8n (**Workflows → Import from file**).
2. Add credentials:
   - **OpenAI**: any chat model works; `gpt-5-mini` is enough for scoring.
   - **Google Sheets**: OAuth2. Grant all requested scopes, otherwise the document list fails with a 403 error.
3. Create a sheet with the header row `Date | Title | Score | Reason | Link` and select it in the Google Sheets node.
4. Edit the candidate profile in the Basic LLM Chain system message.
5. Publish the workflow.

## Next steps

- **Error workflow:** an Error Trigger that sends an alert when a run fails (for example, an expired credential or a feed format change).
- **Evaluations:** a small labeled set of postings with expected scores, to measure prompt accuracy before and after prompt changes.
- **Remove Duplicates** by `link`: the feed sometimes publishes the same job twice.
- **Instant notifications:** a Telegram or Gmail branch for 9–10 scores.
- **More sources:** additional job feeds merged before the 24h filter.
