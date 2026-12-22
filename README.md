<div align="center">

# Idea Match Studio

**AI recruiting and operations platform for outstaffing and recruiting agencies, built and run by IdeaTeam.**

[Try it](https://idea-match.studio) · [IdeaTeam](https://ideateam.dev) · [Contact](#contact)

![Status](https://img.shields.io/badge/status-in_production-2ea44f?style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Claude](https://img.shields.io/badge/Anthropic_Claude-191919?style=flat-square&logo=anthropic&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

> **This is a showcase repository.** It describes the product and how it is built. The source code is private.

---

## What it is

Idea Match Studio is one place for an agency to keep its candidates, match them to roles, produce client-ready CVs,
run interviews, sell, and report back to clients, with AI doing the routine work and a person making every decision.
We built it inside IdeaTeam for our own recruiters and use it every day on a live talent base of 3,400+ specialists. It runs in
production at [idea-match.studio](https://idea-match.studio), with a Ukrainian and an English interface, and is
offered to other agencies on subscription plans.

---

## Features

### ATS: candidates, vacancies, matching

- **Candidate database**: filters by role, level, location and rate, saved filter sets, priority and blacklist flags,
  NDA mark, notes, field-level change history with one-click restore, duplicate search and merge.
- **Import**: CV files, Excel/CSV lists, an API key for pushing candidates in, external ATS connections, and a
  Chrome extension that reads a Djinni search page or profile only when the user presses its button.
- **Vacancies**: create from a job-post link, custom fields and sections, statuses, one-click publishing to the
  company's careers page.
- **AI Matcher**: a plain-language request (stack, level, English, domain, budget, availability) returns candidates
  from your pool ranked by fit, with matches and gaps highlighted. Search outside the pool from the same window.
- **Project scoping**: paste a project description; AI proposes phases, roles, allocation and stack, and suggests
  people from your pool for each role.
- **Comparison and sharing**: side-by-side comparison, client shortlists with client feedback, presentation packs,
  and bench links the client opens without an account.

### Screening agent

- Talks to a candidate right after they apply on your site: compares the CV with the vacancy, asks your questions
  and your own technical and language tests, checks whether answers were written by AI, and offers an interview slot.
- **It never rejects anyone.** Below the threshold it thanks the candidate; the recruiter decides.

### CV Builder and AI adaptation

- AI parses a CV file without losing roles, dates or achievements, and drafts a role-specific CV from the vacancy.
- Company templates, an AI template builder from a reference or PDF, Blind CV mode, export to PDF and DOCX.
- **AI coach** with an ATS score against a vacancy, found and missing keywords, and a chat that can edit the open CV.
- **Adaptation never weakens a CV.** It only reorders and rephrases what is already there; every job and every date
  stays. To strengthen a CV for a role, the coach asks whether the person really had a given experience, and adds a
  line only after the recruiter confirms it.

### Interviews, scorecards, offers

- Scheduling with Google, Microsoft and Zoom calendars; candidate self-booking in the recruiter's free hours.
- AI interview questions per candidate and role, each with what to listen for.
- Recording from the browser tab or upload, transcript and summary, an in-depth report of which requirements the
  candidate confirmed, and a live interview copilot.
- **Scorecards**: each interviewer rates 1–5 per criterion; side-by-side table with average and spread.
- Pipeline stages with candidate emails, stalled-candidate reminders, test tasks and offers.

### CRM with an AI lead agent

- Deals by pipeline and stage, contacts and companies, loss reasons, reminders, automations, sales analytics,
  import from HubSpot, Pipedrive, Bitrix24 or Excel.
- **Lead agent**: you describe what you sell, to whom and what you do not take on; on a schedule the agent reads
  sources such as Freelancer, public Telegram channels, X, Threads, Hacker News and web search, scores every lead
  against your description, and adds the good ones to the CRM as deals, optionally posting each to a Slack channel.
- Client reports in one link or PDF: vacancies and funnel, presented candidates and client feedback.

### HR (in internal use at IdeaTeam)

- Employees, contractors and org structure; onboarding and offboarding checklists; HR orders.
- Absences: requests, approvals, calendar and yearly limits.
- Time tracking by project and task, approval and month close, monthly timesheet handed to the accountant,
  client hour reports.
- Payroll calculated from the approved timesheet.

### Finance (in internal use at IdeaTeam)

- Invoices and acts numbered per legal entity, PDF generation, corrections, payment schedules.
- Payments allocated to invoices, debts and overdue alerts, expenses.
- Profitability (P&L) and a monthly cash-flow report.
- Ukrainian sole-proprietor (ФОП, single tax, group 3) tax book: quarterly income, single tax, military levy,
  social contribution, deadlines and paid marks.
- Export of documents for the Vchasno e-signature service.

> HR and Finance run IdeaTeam's own operations today and are not yet available to other organisations.

### AI assistant

- A personal assistant in the Studio and in Telegram, with one memory and the same permissions as its owner.
- Searches the database, spots what is stuck, drafts emails, works with Gmail or Outlook and the calendar,
  sets tasks and reminders, reads photos and files, and sends a manager's morning brief.
- Notifications go to the app, email, Telegram or Slack, as each user chooses.
- In-app support: the assistant answers questions from the product guide and hands harder cases to a person.

---

## Architecture

```mermaid
flowchart LR
    U[Recruiters, managers, admins<br/>browser] --> APP
    C[Candidates and clients<br/>public links, careers page] --> APP
    EXT[Chrome extension] --> APP

    subgraph Vercel
        APP[Next.js app<br/>UI + API routes]
        CRON[Scheduled jobs<br/>screening, lead agent, reminders,<br/>GDPR sweep, security guard]
    end

    subgraph Supabase
        DB[(Postgres<br/>row-level security on)]
        AUTH[Auth<br/>password + second factor]
        ST[(Private file storage<br/>CVs, recordings)]
    end

    APP --> DB
    APP --> AUTH
    APP --> ST
    CRON --> DB

    APP --> LLM[Claude models<br/>Anthropic API]
    CRON --> LLM
    APP --> STT[Speech-to-text<br/>for interview recordings]

    APP <--> TG[Telegram bot]
    APP --> SL[Slack]
    APP <--> MAIL[Gmail / Outlook<br/>Google, Microsoft, Zoom calendars]
```

- **One Next.js application** on Vercel serves the interface and the API. Every API route resolves who is calling,
  which organisation they belong to, their plan and their rights, and scopes every query to that organisation.
- **Supabase**: Postgres for data, Supabase Auth for sign-in, private storage for files with time-limited links.
- **AI**: Claude models through the Anthropic API by default; an organisation can pick another model for its AI tasks.
  AI usage is metered per organisation against a monthly budget.
- **Background jobs**: scheduled routes handle the screening agent, the lead agent, reminders, client reports,
  data-retention sweeps and the security guard.
- **Integrations**: Telegram (assistant and notifications), Slack (lead and reminder channels, personal
  notifications), Gmail and Outlook, Google / Microsoft / Zoom calendars.

---

## Security and privacy

- **Organisation isolation.** Row-level security is enabled on the database, so the browser cannot read tables
  directly; every server route filters by the caller's organisation. Automated tests fail the build if a route
  skips the caller check or a permission check.
- **Roles and per-module rights.** Access is granted per module; staff, HR and finance rights take effect only in a
  session confirmed with a second factor.
- **Second factor.** Passkeys (Windows Hello, Face ID, Touch ID) and authenticator apps; mandatory for organisation
  admins. Only the device's public key is stored.
- **Sealed personal data.** Identity documents, tax numbers, addresses and phone numbers of staff are stored
  encrypted, shown masked, and every reveal or change is written to a log without the values themselves. They never
  reach the assistant, agents, messages or exports.
- **Audit journal.** Admin actions, exports, sign-ins on behalf of an organisation and permission changes are logged.
- **Support access by permission.** IdeaTeam support can open a workspace only while the organisation's admin has
  opened a 72-hour window; outside it, every request is refused and logged.
- **Automatic attack guard.** Every 5 minutes a guard checks failed passwords and second-factor codes, briefly
  freezes sign-in to an account under brute force, switches on the hosting provider's attack challenge mode during a
  flood, and alerts the platform owner.
- **GDPR tools.** Retention periods, a scheduled sweep that asks candidates whether to keep their data, deletion
  requests, Art. 14 processing notices, data export, restriction of processing, and full deletion.
- **AI never decides about people.** The screening agent does not reject candidates; the CV coach does not add
  experience a person does not have.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Next.js API routes on Vercel, scheduled jobs (Vercel Cron) |
| Database and auth | Supabase: Postgres, Auth, Storage |
| AI | Anthropic Claude models; speech-to-text for interview recordings |
| Second factor | WebAuthn passkeys and TOTP |
| Integrations | Telegram, Slack, Gmail, Outlook, Google / Microsoft / Zoom calendars, Chrome extension |
| Quality | TypeScript checks, an automated test suite with build-failing access-control guards, CI on GitHub Actions |

---

## Status

- **In production** at [idea-match.studio](https://idea-match.studio).
- **Used internally** by IdeaTeam every day for recruiting, sales, HR and finance.
- **Offered to agencies**: recruiting, outstaffing and outsourcing companies and in-house HR teams. Plans and the
  free trial are on the website.

---

## Contact

- Website: **[ideateam.dev](https://ideateam.dev)**
- Upwork: **[Upwork profile](https://www.upwork.com/freelancers/~01a3b8632ae9ff238f)**
- LinkedIn: **[IdeaTeam on LinkedIn](https://www.linkedin.com/company/idea-team-dev/)**
- Product: **[idea-match.studio](https://idea-match.studio)**
- Email: **[sales@ideateam.dev](mailto:sales@ideateam.dev)**

Want something like this built for your business? This product is an example of our work: a production SaaS with
LLM features, background agents, third-party integrations and a security model we can walk you through.

<sub>© IdeaTeam. All rights reserved. See [LICENSE](LICENSE).</sub>
