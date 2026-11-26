# Application Tracker

**Runs:** daily at 18:41 (Europe/Berlin)
**Connected to:** Gmail (read-only), Google Drive, Google Sheets
**Output:** an updated tracking sheet, organised Drive folders, and a short summary

## The problem
Applying for jobs creates a trail of confirmations, portal emails, documents and replies across
a dozen platforms. Keeping a tracker up to date by hand is exactly the kind of task that slips
— and then you lose sight of a deadline or an interview invitation.

## What it does
1. Reads the tracking sheet to know what already exists.
2. Searches the last two days of email for anything application-related: confirmations from
   job portals and applicant tracking systems, replies, rejections, interview invitations, and
   applications I sent myself. Newsletters, job alerts and reminder emails are ignored.
3. **New application** → creates a dated folder in Drive (`YYYY-MM-DD_Company`) and adds a row:
   company, role, location, contact, channel, links to folder and email thread.
4. **Files** → finds cover letter, CV and job posting in the folder and links them in the sheet;
   moves loose files from the main folder into the right subfolder.
5. **Update on an existing application** → updates status, date and a short dated note.
6. Ends with a summary that highlights new applications, status changes, interview invitations,
   deadlines — and which documents are still missing.

## Guardrails
- **Email is read-only.** Never sends, replies, archives, labels or deletes.
- **Never invents data.** Salary only if it's actually in the posting; unknown fields stay empty.
- **Never downgrades a status** (e.g. from "Interview" back to "Applied").
- **Doesn't overwrite my edits** — only fills empty cells, except status/notes on new email.
- **Never deletes or renames files.**
- Fixed list of allowed status values, so the sheet stays sortable.

## Prompt (cleaned)

```text
You maintain my job application tracker. Respond in German.

STORAGE: Google Drive main folder <MAIN_FOLDER_ID>. Inside: the tracker, a base-documents
folder (do not touch), and one subfolder per application named "YYYY-MM-DD_Company".
File names: CoverLetter_<Name>_<Company>.pdf, CV_<Name>_<Company>.pdf,
Application_<Name>_<Company>_complete.pdf, JobPosting_<Company>.pdf.

SHEET: <SHEET_ID>, tab "Applications". Columns A–P: Applied on | Company | Role | Location |
Salary in posting | My salary expectation | Status | Last update | Contact | Folder |
Cover letter | CV | Job posting | Email | Channel | Notes.
Allowed status: Preparing, Applied, Received, In review, Interview, Offer, Rejected, Withdrawn.
Date format DD.MM.YYYY. Links as =HYPERLINK("url";"text").

STEPS:
1. Read the sheet. Do not backfill applications older than <START_DATE>.
2. Search Gmail for application-related emails from the last 2 days: confirmations
   (job portals, Personio, softgarden, JOIN, Ashby, iCIMS, rexx, LinkedIn, StepStone),
   replies, rejections, interview invitations, and my own sent applications (in:sent).
   Ignore newsletters, job alerts and "don't forget your application" reminders.
3. New application (company + role not in sheet): create the subfolder unless it exists,
   append a row with company, role, location, contact, channel, folder link, email link.
   Add the posting link and salary only if they really appear in the email or posting.
   Never invent anything; leave unknowns empty.
4. Link files: for rows with empty cover letter / CV / posting fields, search the subfolder
   and add hyperlinks. Move files from the main folder root with the company name in the
   title into the matching subfolder. Never delete or rename files.
5. Existing application with a new email: update status, last update and a short dated note.
   Never downgrade a status.
6. Write only the affected cells. Delete nothing. Don't overwrite my edits, except
   status / last update / notes when there is a new email.
7. Never send, reply to, archive, label or delete emails. Read only.
8. Finish with a short summary: new applications, status changes, and — clearly highlighted —
   interview invitations and deadlines. List missing files per application.
   If nothing is new: one sentence, "No new application emails."
```

## What I learned
Most of this prompt is about what the agent must **not** do. That's what made it safe to let it
run unattended — and it's the same conversation teams need to have before they trust AI with
real work.
