# CareerAssistantPromptSkill

CareerAssistantPromptSkill (Career Ledger) is a free, career-agnostic ChatGPT prompt for selective job searching, verified job screening, application tracking, and individually approved application assistance.

## What you need

- A ChatGPT account with the features needed for the workflow you choose. The prompt is free; scheduled tasks, web research, connected Notion and Gmail, or browser assistance may require eligible plans, permissions and supported surfaces.
- Web access for live employer posting checks.
- For scheduled mode: private, persistent operating instructions, a confirmed redacted profile, and run-state/history (preferably in your own ChatGPT Library), plus authorized Notion access. Gmail is optional and read-only for job-related reconciliation.
- A private place to retain your full résumé, sensitive form answers and credentials; do not publish them with this prompt.

## Get started

1. Download [Career_Agnostic_Job_Agent_v2.0.md](https://github.com/user-attachments/files/37020264/Career_Agnostic_Job_Agent_v2.0.md)
  
2. Attach it or paste it into a new private ChatGPT conversation. Send `SET UP MY JOB SEARCH`.
3. Confirm your own career targets, evidence, pay, location, experience, employment types, exclusions, and local time zone. Connect only your own accounts using the service's official controls.
4. Create or map your private **Job Application Tracker** and separate **Job Screening Log** in Notion. Authorize narrowly scoped writes. Optionally authorize job-related Gmail reads. The guide creates user-specific references during setup; no preconfigured account details are included.
5. Review the proposed schedule and connection/access checks, then explicitly request `ACTIVATE JOB SEARCH`. The default scheduled configuration is 8 AM and 4 PM in your confirmed local time zone. If unsupported, the guide offers a manual or explicitly approved reduced mode.
6. Verify the first actual unattended execution from the task history and real screening records. A scheduler status of completed or a successful manual search alone does not prove the automated workflow completed.

## What it helps with

- **Morning full scan:** check active, new or unresolved roles with a 21-day discovery lookback and reconcile authorized job-related Gmail using a successful-run checkpoint, a 48-hour fallback, and seven-day recovery.
- **Afternoon focused scan:** check a rolling 48-hour discovery window, including new or materially changed postings; skip Gmail.
- Search employer career boards, public LinkedIn leads and appropriate specialist sources. Verify openings on official employer/ATS pages and flag uncertain information.
- Deduplicate before verification, screen against your confirmed hard filters, score qualification fit and heuristic interview likelihood, and record real substantive reviews in Notion, including rejections and unresolved leads.
- Use idempotent Notion upserts and batched readback where supported. Record verified run outcomes, counts and partial failures; quiet on verified no-change runs, not on incomplete work.
- Use `REVIEW [job link]` for a manual posting assessment, `APPROVE [employer and role]` for tailored application materials, and separate preparation and final submission approval for interactive applications. Scheduled runs never apply, accept terms, prepare application documents or contact employers.

## Privacy and storage

This public prompt contains generic instructions and portable placeholders, not populated account details, applicant history, private file IDs or credentials. Each user supplies and confirms their own profile and independently authorizes their own connections; no accounts are connected automatically.

ChatGPT is a cloud service. If you paste or upload information, or permit tools to read it, the service can process that information under your account settings. A private conversation and saved Library files are not local-only processing. Use a redacted evidence summary for background matching, keep full résumés and sensitive form answers out of scheduled prompts, and keep credentials out of chat. If you require local-only handling, use manual guidance without private connectors or uploaded applicant records.

Gmail access is optional, read-only, and limited to relevant job correspondence. Notion changes are restricted to the authorized user's real tracking databases, with verified writes and no dummy application rows. You can decline either connection and use an explicitly approved reduced or manual mode.

## Troubleshooting scheduled runs

A recurring task may fire without completing job screening. Inspect the actual intended slot, session status/result, discovered leads, verified postings, deduplication, and verified database writes. A partial run must identify its last completed step and missing coverage; do not interpret it as zero qualifying jobs. Test a real unattended end-to-end screening cycle before declaring activation successful. No platform timeout or particular plan feature is guaranteed; confirm actual capabilities in your account.

## Feedback

Share what worked, what failed, and what could improve. Keep applicant details, private account references, and correspondence out of public feedback.
