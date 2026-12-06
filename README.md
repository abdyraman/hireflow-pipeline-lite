# HireFlow Pipeline Lite

A job-search assistant for Claude. It sets up a Google Sheets job tracker and an improved master resume in your own Google Drive, finds and scores new Indeed and ZipRecruiter postings every day, and tailors your resume for the jobs you mark Interested. You review every job and submit every application yourself: HireFlow never applies to jobs for you.

## Skills

| Skill | What it does | Say |
| --- | --- | --- |
| hireflow-setup | Interviews you, improves your resume, creates your HireFlow folder, tracker and config; later changes your settings | "Set up HireFlow", "Change my HireFlow filters" |
| hireflow-job-search | Searches Indeed (any country) and ZipRecruiter (Canada and the United States), scores new jobs, adds them to the Jobs tab; can run daily as a scheduled task | "Find new jobs" |
| hireflow-resume | Tailors your master resume for each Interested job in Follow-up and links it in the tracker | "Build my resumes" |

## Get started

1. Add HireFlow Pipeline Lite from the plugin directory in Claude (Customize → Plugins → Discover) and make sure it is turned on.
2. Connect Google Drive, Google Docs, Google Sheets, Indeed and (optionally) ZipRecruiter under Customize → Connectors.
3. Start a new chat and say "Set up HireFlow". Setup takes about 30 minutes, including two short steps in your browser.

## Requirements

- A paid Claude plan (Pro, Max, Team or Enterprise). Plugins and scheduled tasks are not available on the Free plan.
- Connectors: Google Drive, Google Docs, Google Sheets, Indeed; ZipRecruiter optional (Canada and United States only).
- A Google account and your current resume (Google Doc, .docx or .pdf).

## Files it creates in your Drive

- Folder "HireFlow <First> <Last>" with your "Job Openings" tracker and the "HireFlow Lite Config" doc (the settings every skill reads).
- Subfolder "Resumes <First> <Last>" with your master resume, Work Samples doc and tailored resumes.

## What the plugin reads, writes and connects to

- **Google Drive, Docs and Sheets (your account):** reads your resume, your config doc and your tracker; creates the folders and docs listed above; writes new job rows to the Jobs tab and resume links to the Follow-up tab. It never deletes, moves or overwrites your files, and never edits your original resume.
- **Indeed (Indeed connector):** searches job postings and reads their descriptions. It does not apply, save jobs or change anything on your Indeed account.
- **ZipRecruiter (ZipRecruiter connector, optional):** searches job postings in Canada and the United States, and opens each job's public posting page to read the description. It uses only the search tool: it never applies, uploads your resume or changes your ZipRecruiter profile.
- **Tracker template:** setup gives you a link to make your own copy of a public, view-only Google Sheet template ("Job Openings Free Version"). You make the copy yourself in your browser. The copy contains an Apps Script ("HireFlow scripts") that runs only inside your own sheet: it moves reviewed rows between tabs, archives old listings and marks applications with no response after 30 days. You switch it on once in Extensions → Apps Script, and Google asks you to approve it.
- **Scheduled task (optional):** a daily job search that runs in your Claude account and sends a short summary as a notification.
- The plugin sends no data to any other service, has no server of its own, and does not send emails or messages on your behalf.

## Privacy

Your resume, tracker and settings stay in your own Google Drive and Claude account. The plugin author has no access to them.

## License

Copyright (c) 2026 Zhibek Abdyramanova. All rights reserved. See [LICENSE](LICENSE). You may install and use the plugin for your own job search; copying, modifying or redistributing it requires written permission.
