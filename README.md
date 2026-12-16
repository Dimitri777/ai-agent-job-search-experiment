# How I Searched for a Job with an AI Agent

**An honest, documented experiment in delegating a real job search to an AI agent — with a human in control of every send.**

By **Dmitry Golubev** — QA Lead / AQA Lead (FinTech & Banking, English C1, teams of up to 15), information security specialist, and CEO of LLC "Leaders of Technologies", Moscow.

Status as of **17 December 2026**. This repository is updated as the experiment progresses; results that are not yet known are marked as such, never guessed.

## The hypothesis

A modern AI agent can take over the mechanical majority of a senior-level job search — scanning vacancies, filtering them against explicit criteria, tailoring a resume and cover letter to each role, sending applications, and keeping an auditable log — while the human sets the criteria, approves every application, and handles the conversations that follow.

The experiment tests where that hypothesis holds, and where platforms and reality push back.

## Method in brief

Two rounds, run under the same rules (full details in [docs/methodology.md](docs/methodology.md)):

1. **Criteria before search.** Level, format, salary floor, and preferences are fixed in writing before any vacancy is looked at.
2. **Nothing is sent without the author's approval** of the specific vacancies.
3. **No resume inflation.** The agent may re-emphasize real experience; it may not invent skills, tools, clearances, or experience. Gaps against a vacancy are named explicitly.
4. **Full accounting.** Every application is logged in a table: vacancy — recipient channel — what was sent — status.
5. **Platform limits are respected, not circumvented.** When a platform blocks automation or first contact with strangers, the experiment stops and records the failure instead of working around it.

## Results so far

| Round | Date | Track | Vacancies selected | Documents prepared | Delivered | Status |
|---|---|---|---|---|---|---|
| 1 | 15 Dec 2026 | Information security (Senior / Head) | 5 | 5 cover letters, 5 tailored resumes, 1 comparison table | 5 of 5 applications via hh.ru | Employer replies unknown as of 17 Dec 2026 |
| 2 | 17 Dec 2026 (night) | QA (Senior / Lead) | 10 | 10 cover letters, 10 tailored resumes, 1 report table | 0 of 10 via Telegram (anti-spam account restriction until 15 Jan 2027) | Plan B: direct email to HR at 7 companies, scheduled 18 Dec 2026 from 10:00 MSK; 3 companies have no public HR email |

### Round 1 — Information security (15 December 2026)

Criteria: Senior or Head of information security; Moscow office, hybrid, or remote; salary floor 200,000 ₽/month, target 300,000 ₽; preference for government structures and employers with a short selection process.

The agent found five matching vacancies, built a comparison table, and prepared a tailored resume and cover letter for each — without claiming skills absent from the original resume. Known gaps were recorded honestly: the FSTEC/FSB/Central Bank regulatory contour, hands-on SIEM/DLP/SOC work, and state-secret clearance.

| Company | Role level | Format | Salary |
|---|---|---|---|
| ANO "Directorate of the World Youth Festival" | Head of Information Security | Moscow, office | from 250,000 ₽ net |
| CDNvideo | Information Security Specialist | Moscow, hybrid | 200,000–300,000 ₽ gross |
| AAA Capital Management | Lead Information Security Specialist | Moscow, office | 300,000–350,000 ₽ net |
| RedLab | Senior Information Security Specialist | Moscow, hybrid (bank project, civil contract) | 300,000–340,000 ₽ gross |
| NPO Lavochkina | Lead Information Security Specialist (monitoring) | Khimki, office, 2/2 shifts | from 230,000 ₽ gross |

All five applications were submitted on hh.ru on 15 December 2026, each with its cover letter. Two platform constraints surfaced and are part of the findings:

- hh.ru does not allow uploading a tailored resume file in the application form; the existing account resume had to be used, so the tailored versions never reached the employers.
- One vacancy required non-anonymous resume visibility, so anonymity had to be switched off for that application.

Employer replies were unknown as of 17 December 2026.

### Round 2 — QA (17 December 2026, night)

Criteria: QA of any type at Senior/Lead level; remote accessible from Russia (or globally) or hybrid in Moscow.

The agent selected 10 vacancies on hirify.me, obtained the direct Telegram contacts shown to the logged-in author, and prepared 10 tailored resumes and 10 cover letters. Salary ranges in the selection reached 380,000–425,000 ₽ gross and up to $4,500; three of the ten roles were advertised as middle/senior rather than strictly senior/lead — a deviation from the criteria, recorded as such rather than hidden.

Sending via Telegram failed completely: the first two messages were rejected by an anti-spam restriction on the author's account (in force until 15 January 2027), 0 of 10 messages were delivered, and the remaining eight contacts were not attempted, in line with the rule of not circumventing platform limits.

**Plan B:** send the same cover letters and tailored resumes by email directly to the HR departments. Public HR email addresses were found for 7 of the 10 companies; sending is scheduled for 18 December 2026 from 10:00 MSK. As of this writing, that sending is **planned, not yet performed**. For the remaining 3 companies no public HR email exists, so no email application is possible.

## What the agent is good at, and where it stops

**Works well:** searching and filtering large vacancy flows against explicit criteria; tailoring documents to each vacancy without inventing experience; naming gaps honestly; keeping a complete, checkable log of what was sent where and with what status.

**Stops at platform walls:** hh.ru's application form cannot accept a tailored resume file; Telegram blocks first messages to strangers under anti-spam restrictions. The agent cannot — and in this experiment must not — bypass those limits.

**Open hypothesis:** writing directly to a company's HR email may outperform the hh.ru application funnel, where a senior candidate competes with a very large number of applicants. Round 2's Plan B is the test.

**Non-negotiable:** human control. Criteria, approvals, and every consequential decision stayed with the author; the agent executed and reported.

## Contents

- [articles/ru-tenchat.md](articles/ru-tenchat.md) — the story in Russian, written for TenChat.
- [articles/en-linkedin.md](articles/en-linkedin.md) — the story in English, adapted for LinkedIn.
- [docs/methodology.md](docs/methodology.md) — criteria, workflow, honesty rules, human control, platform limits, reproducibility.
- [data/applications.csv](data/applications.csv) — all 15 vacancies from both rounds: round, date, company, role, format, salary, channel, status. No personal contacts of recruiters are included.

## Disclosure

The texts in this repository were prepared with the help of an AI agent (Muse) working under the author's direction and control, based on the author's own records of the experiment. Every fact, figure, and status reported here comes from those records; unknown outcomes are stated as unknown. The author reviewed and approved the content before publication.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Dmitry Golubev.
