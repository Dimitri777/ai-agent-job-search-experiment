# Methodology

How the experiment "How I Searched for a Job with an AI Agent" was designed and run, so that any reader can check the claims and, in principle, reproduce the process.

Author: Dmitry Golubev. Experiment period covered by this document: 15–17 December 2026, with one sending scheduled for 18 December 2026.

## Research question

Can an AI agent carry the mechanical majority of a senior-level job search — vacancy search, filtering, document tailoring, application sending, and record-keeping — under explicit human control, without misrepresenting the candidate?

## Setup

- **Human (author):** Dmitry Golubev — QA Lead / AQA Lead (FinTech & Banking, English C1, teams of up to 15) and information security specialist; CEO of LLC "Leaders of Technologies", Moscow. Two resume tracks were used: information security and QA.
- **Agent:** an AI assistant (Muse) with web browsing in the author's logged-in sessions where the author chose to sign in himself. The agent never received the author's passwords or one-time codes; sign-ins were performed by the author.
- **Channels tested:** hh.ru application forms (Round 1), hirify.me vacancy listings with direct Telegram contacts (Round 2), and direct email to company HR departments (Round 2, Plan B).

## Criteria, fixed before each search

Criteria were agreed in writing before any vacancies were examined. This order matters: it prevents retro-fitting the selection to whatever happens to be available.

### Round 1 — Information security, 15 December 2026

- Level: Senior specialist or Head of information security / data protection.
- Format: Moscow office, hybrid, or remote.
- Salary: floor 200,000 ₽/month, target 300,000 ₽/month.
- Preference: government structures, or employers with a short selection process rather than 3+ interview stages and a large candidate funnel.
- Deliverable: a table of 5 vacancies with companies, roles, salaries, and public decision-maker/HR contacts where available; a cover letter and a tailored resume for each.

### Round 2 — QA, 17 December 2026

- Level: Senior or Lead; QA of any type (manual, automation, fullstack).
- Format: remote accessible from Russia or globally, or hybrid in Moscow.
- Volume: 10 vacancies.
- Deliverable: a tailored resume and cover letter for each, sent to the vacancy's direct contact; a final report table (vacancy — recipient — what was sent — status).

Deviations from criteria, when they occurred, were recorded rather than silently accepted. In Round 2, three of the ten selected roles were advertised as middle/senior instead of strictly senior/lead; this is stated in the articles and the data.

## Workflow

1. **Brief.** The author states the track, criteria, volume, and channel.
2. **Search and shortlist.** The agent scans the vacancy source, filters against the criteria, and presents a shortlist with salaries, formats, and known gaps.
3. **Approval.** Nothing is sent until the author approves the specific vacancies. In Round 1 the author first approved three applications, then extended approval to all five. In Round 2 the author pre-approved sending to the selected ten without reviewing each text first — the scope of approval is always the author's explicit choice.
4. **Document tailoring.** For each vacancy the agent adapts the author's resume and writes a cover letter (rules below).
5. **Sending.** The agent submits applications through the agreed channel, at a human pace, checking for prior applications or existing conversations to avoid duplicates.
6. **Logging.** Every application is recorded in a report table: vacancy, company, channel, what was sent, time, status. Failures are logged with the same care as successes.
7. **Report.** The author receives the table and a summary that separates verified facts from unknowns.

## Honesty rules for documents

- The agent may reorder, re-emphasize, and rephrase real experience to match a vacancy.
- The agent may **not** add skills, tools, certifications, clearances, or experience that are not in the author's original resume.
- Gaps between the resume and a vacancy are named explicitly in the working notes, and never papered over in the documents. Round 1 examples: the FSTEC/FSB/Central Bank regulatory contour, hands-on SIEM/DLP/SOC work, and state-secret clearance were absent from the resume and were not claimed. Round 2 examples: a C# role was approached via the vacancy's own stated path of retraining a senior Java engineer, with the absence of C# stated openly in the letter.
- Salary expectations stated to employers are the author's decision, asked for explicitly when a form requires them.

## Human control

- The author sets criteria, volume, and channel, and approves the specific vacancies before sending (or explicitly delegates that approval, as in Round 2).
- The author performs all sign-ins himself; credentials and one-time codes are never shared with the agent.
- Changes that affect the author's public visibility — for example, switching off resume anonymity when hh.ru required it for one vacancy — are reported to the author.
- The author can stop the experiment at any point; a stop instruction ends the round immediately. This happened in Round 2: after the Telegram failures and confirmation of the account restriction, the author closed the Telegram route and chose the email Plan B himself.

## Platform limits encountered

These are findings of the experiment, not obstacles to be engineered around:

1. **hh.ru application form (Round 1).** The form does not accept an uploaded resume file; only an existing account resume can be attached. Result: all five applications carried the author's standard account resume plus a tailored cover letter; the five tailored resume files never reached the employers. One vacancy additionally required non-anonymous resume visibility.
2. **Telegram anti-spam restriction (Round 2).** First messages to strangers were rejected; the author's account was restricted until 15 January 2027. Result: 0 of 10 messages and 0 of 10 resume files delivered. The remaining eight contacts were not attempted.
3. **Missing public contacts (Round 2, Plan B).** Public HR email addresses exist for 7 of the 10 companies. For 3 companies there is no public HR email, so the email route is impossible for them; no guessed or unverified addresses are used.

Rule: when a platform limit is hit, the experiment records it and stops or reroutes with the author's approval. Limits are never circumvented — no alternate accounts, no evasion tooling, no mass unsolicited messaging.

## Data recorded

`data/applications.csv` lists all 15 vacancies across both rounds with: round, date, company, role, format, salary, channel, and status as of 17 December 2026.

Deliberately excluded: personal contacts of recruiters (no Telegram handles, no individual email addresses), the author's own contact details beyond his name, and the texts of resumes and cover letters. Companies and roles are named because they are the public subject of the experiment; individuals are not.

Statuses are point-in-time facts. "Employer replies unknown" and "email sending scheduled for 18 December 2026" describe the state on 17 December 2026; they will be updated in later commits, not rewritten retroactively.

## Reproducibility

Another senior specialist can repeat this experiment with:

1. A current resume per track, treated as the single source of truth about experience.
2. Written criteria fixed before searching (level, format, salary floor/target, preferences, volume).
3. An AI agent able to browse vacancy sources and draft documents, working in sessions the human signs into personally.
4. The honesty rules and approval gates above.
5. A log table with one row per application, updated at sending time, including failures.

Expected friction points, based on this run: application forms that cannot accept tailored files, anti-spam limits on first contact with strangers, and companies without public HR contacts. Budget for a Plan B channel from the start.

## Limitations

- Small sample: 15 applications across two tracks. No statistical claims are made.
- Outcomes (replies, interviews, offers) were unknown at first publication; the experiment so far measures process, not hiring results.
- One author, one market (Russia / remote-from-Russia), one week in December 2026. Platform rules and vacancy supply change over time.
- The agent's document quality was judged by the author, not by employers; employer feedback is a later data point.

## Disclosure

The texts in this repository were prepared with the help of an AI agent (Muse) under the author's direction and control, from the author's own records. Facts and figures are taken from those records; nothing is invented, and unknown outcomes are labeled as unknown.
