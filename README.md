# Job alerts for Slack and Google Sheets

Track new vacancies at companies you choose. Start with one career page, check the results, then pick a workflow.

| Goal | Setup | File |
|---|---|---|
| Get a daily Slack digest of new jobs | [n8n and Slack](n8n-new-jobs-to-slack/) | [Import workflow](n8n-new-jobs-to-slack/workflow.json) |
| Track weekly hiring by company and keep a list of roles | [n8n and Google Sheets](n8n-weekly-hiring-signals-to-sheets/) | [Import workflow](n8n-weekly-hiring-signals-to-sheets/workflow.json) |
| Append new jobs to a spreadsheet without n8n | [Make and Google Sheets](make-new-jobs-to-sheets/) | Step-by-step guide |

## Try one Personio board

These templates use the [Personio Jobs Scraper on Apify](https://apify.com/improved_gravity_qb7/greenhouse-lever-ashby-personio-jobs-scraper), built and sold by the template publisher. The Actor charges per job returned. At $0.003 per job, five results cost $0.015 in Actor fees. Check your plan and automation costs before running or scheduling anything.

Open the Actor, switch the input to JSON and replace the example with this five-job test.

```json
{
  "companies": ["https://westwing.jobs.personio.de/"],
  "useDirectory": false,
  "maxJobs": 5,
  "includeDescription": false,
  "newJobsOnly": false
}
```

Check the output for a title, location and application URL. Here is one row from a local read of the public feed on 16 December 2026. Openings change.

| Company | Title | Location | Country |
|---|---|---|---|
| Westwing GmbH | (Senior) B2B Account Manager CEE (all genders) | Munich Office | DE |

Replace the URL with a board from the [488-company directory](https://github.com/7bshiup/ats-career-boards). The Actor also handles Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable and Recruitee.

## Before scheduling

- For daily alerts, save one Apify task and reuse it. The task remembers which jobs it has returned. A new task starts with an empty history.
- The weekly report reads a rolling seven-day window. Running it twice can return the same roles and append another summary.
- Store tokens in the platform's credential manager. Import the workflow, connect your accounts and review its result limit before activating the schedule.

To check the downloaded templates offline, run `python3 validate.py` from the repository root. This checks file structure, connections, credential references and Actor input names. It does not start a paid run.
