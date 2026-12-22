# Job Search Automation

A Make.com automation that finds jobs for you. You fill in a Google Form with the work you want, and it searches for matching jobs in Islamabad and Lahore, gives each one a match score with AI, and saves the results in a Google Sheet.

![The scenario in Make.com](scenario.png)

## The problem

Job boards only match the exact words you type. If you write "something with AI and automation", you get poor results, and you still have to read every post to see if it fits you. This automation turns your own words into real job titles first, then scores each job against your skills.

## How it works

```mermaid
flowchart LR
    A[Google Form] --> B[Groq: find job titles]
    B --> C[SerpApi: search Google Jobs]
    C --> D[Date filter]
    D --> E[Groq: score each job]
    E --> F[Duplicate check]
    F --> G[Google Sheet]
```

1. **Google Form:** you enter your work preferences, years of experience and skills.
2. **Groq (Llama 3.3 70B):** turns your answers into 4 real, searchable job titles and a clean skills list.
3. **SerpApi:** searches Google Jobs for each title in Islamabad and Lahore.
4. **Date filter:** meant to keep only jobs from the last 7 days.
5. **Groq again:** gives each job a score from 0 to 100 and a one-line reason.
6. **Google Sheets:** checks for duplicates, then adds the job as a new row.

There is a 5 second wait before each scoring call to slow down requests to Groq.

## Tools used

Make.com, Groq API, SerpApi, Google Forms, Google Sheets

## Files

| File | What it is |
| --- | --- |
| `job-search-automation.blueprint.json` | The full scenario, ready to import into Make.com |
| `scenario.png` | Screenshot of the scenario |

API keys, account details and Google file IDs have been replaced with placeholders.

## Setup

1. Create a Google Form with three questions: the kind of work you want, your years of experience, and your skills.
2. Create a Google Sheet with these columns in this order: Company, Job URL, Date Posted, Location, Match Score, Reason, Source.
3. In Make.com, create a new scenario, open the three-dot menu and choose **Import blueprint**.
4. Connect your own Google account in the Google Forms and Google Sheets modules, then pick your form and sheet.
5. Put your own keys in the three HTTP modules, in place of `YOUR_GROQ_API_KEY` (two modules) and `YOUR_SERPAPI_KEY` (one module).
6. In the first Groq module, map the three answers again, because every form has its own question IDs.
7. Create these data structures in your account if Make.com asks for them:

| Data structure | Fields |
| --- | --- |
| `groq_envelope` | `choices[]` with `message.content` (text) |
| `groq_response` | `job_titles[]` (text), `normalized_skills[]` (text) |
| `Groq Scoring Body` | `model` (text), `messages[]` with `role` and `content` (text) |
| `Groq Scoring Output` | `score` (number), `reason` (text) |

8. Submit the form once and click **Run once** to test.

## Known limits and next steps

- **Duplicate check:** it compares the match score with the Job URL column, so it does not catch repeats yet. It should compare the job link.
- **Date filter:** `parseNumber` is saved as plain text in the filter, so it needs to be rebuilt as a real function.
- **Job title:** the title is not saved in the sheet yet.
- **Experience filter:** jobs that ask for more years than you have are not blocked yet.
- **Cities:** Islamabad and Lahore are fixed in the scenario. They could come from the form.

## Author

Mobeen Nisar: [GitHub](https://github.com/mobeennisar5-boop) | [LinkedIn](https://www.linkedin.com/in/mobeen-nisar-05133227b)
