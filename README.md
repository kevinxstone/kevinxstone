### Hi, I'm Kevin Stone

I build and run production voice AI for small businesses. Our agents answer and return calls
for law firms (family law, estate planning, immigration), a debt settlement company, family
entertainment venues across seven locations, and a multi-location car wash. They find out
what the caller needs, then book, transfer or follow up in the business's own CRM and
calendar.

What I care about most is the part after the demo works: what happens when an API times out
halfway through a booking, when a calendar connection silently dies, or when a webhook
arrives twice. I measure before I claim, and I explain what went wrong in plain language to
the people it affected.

#### What I do

I work across four kinds of roles, often in the same week:

- **Forward deployed / solutions engineering.** I sit with a business, learn how its process
  actually runs, and build on the systems it already has: its CRM, calendar, phone numbers
  and forms. Then I stay through go-live, because that is where a real customer's data finds
  the cases a demo never did.
- **AI and voice AI engineering.** I design, test and operate LLM voice agents that talk to
  real callers. That means prompts treated like code (regression tests before a change
  ships), tool calls that are safe to retry, latency measured on the number the caller
  actually hears, and automated grading of live calls.
- **Automation and n8n.** I build and run production n8n workflows for clients: lead
  intake, booking, post-call follow-up and alerting. I know what breaks when n8n runs at
  volume, from queue mode and retries to errors that never surface.
- **Founder / fractional CTO.** I own a product end to end: architecture, deploys and
  database migrations, billing, customer onboarding, monitoring, and the incident write-up
  when something goes wrong.

#### The production work

Day to day, I build and run a multi-tenant voice AI platform for small businesses:

- **Setup without engineering work.** A business's settings (hours, staff, services, booking
  rules) are turned into a working phone agent with its own number, CRM connection and
  calendar.
- **Inbound and outbound calls.** Agents answer the business's line, and also call new web
  leads back, book consultations into the CRM, send texts and take messages for staff.
- **A dashboard staff actually use.** Call recordings, summaries and outcomes, settings, and
  a preview of what the agent will say before a change goes live.
- **Quality you can check.** Every prompt change runs against regression scenarios before
  release, live calls are graded automatically, and synthetic checks catch the failures that
  report success.
- **Engineering underneath.** Python (FastAPI), Postgres, Redis and background job queues,
  n8n, Retell voice agents and Twilio telephony, deployed on Railway. Typed throughout, with
  over 14,000 automated tests in CI and a review step that every change goes through.

#### Projects

Small, complete projects, each built to answer one question and show the numbers behind the
answer.

**[hex-nyc-311-analysis](https://github.com/kevinxstone/hex-nyc-311-analysis)**: NYC 311,
the city's non-emergency line, across 2025: when requests come in, what they are about, and
how fast each agency closes them. I build agents that answer inbound calls, so I wanted to
look at the largest public record of inbound requests I could find. It works from a
deterministic 10% sample (365,715 of about 3.66 million requests), with pandas for cleaning,
one SQL query per question and matplotlib for the charts, and is written to import into Hex.
The findings: response time depends almost entirely on which agency gets the request (police
requests close in about an hour, helicopter noise complaints take most of a year), heat
complaints follow the heating season, and residential noise comes in Bronx-heavy bursts each
winter that look like repeat reports from a limited area rather than a citywide change.
*Python, pandas, SQL (DuckDB, Hex), matplotlib.*

**[n8n-voice-receptionist](https://github.com/kevinxstone/n8n-voice-receptionist)**: a voice
receptionist for a made-up bike shop, with its tools running on self-hosted n8n in queue
mode. The voice agent is deliberately simple. The point is operating the n8n side:
duplicate-safe bookings (a database constraint, not a workflow check), retries that only
retry what can recover, error workflows, a check that alerts when a tool "succeeds" but
returns nothing, a runbook, a reproduced duplicate-booking incident, and a load test across
1, 2 and 4 workers that shows where it really saturated. Every key test also has a control
that shows it failing on purpose. *n8n, Postgres, Redis, Retell, Docker, k6.*

**[Passim](https://github.com/kevinxstone/passim)**: a free, open-source tool that builds and
checks the Table of Authorities in a legal brief. Courts require the table on appellate
briefs and most substantive motions. Building it in Word means hand-marking every citation,
including each *id.*, *supra* and short case name, which on a 40-page brief is 100 to 200
marks, redone whenever the pages shift. Passim does two things:

- **Build a table.** Upload a Word brief and it finds every citation, groups short forms
  under their parent authority, and writes Word's own Mark Citation fields at each
  occurrence. Open the file in Word, press F9, and Word builds the table with page numbers
  and *passim*. An audit report lists every authority and occurrence for the lawyer to
  check.
- **Check a table.** Upload a finished brief (Word or PDF) and it reports authorities cited
  but missing from the table, authorities tabled but never cited, and page references that
  disagree. Nothing in the document changes.

On a filed brief that was marked by hand, Passim matched all 74 authorities in the table
Word built from that marking. In check mode, every finding goes through a second pass
against the document's raw text, and the false-finding rate on the test corpus dropped from
41% to 0 of 102. The corpus has 23 briefs, and there are 197 automated tests. It covers
federal citation forms plus Oregon and California statutes, rules and constitutions. Every
result says it's computer generated and has to be checked before filing. Inspired by
Innovation Law Lab, which files a lot of briefs, and entered in the LawDroid "Build Better
Justice" hackathon. *Python, [eyecite](https://github.com/freelawproject/eyecite) (Free Law
Project), python-docx, pdfplumber, Flask, Railway. MIT license.*

**[token-race](https://github.com/kevinxstone/token-race)**: races open models side by side
on the same prompt and measures time to first token, speed, cost and failures, then load
tests them. The finding: a model's "fast" tier streamed two to five times faster once it
started, but started 6 to 8 seconds later and sometimes failed under load. For a voice agent
the caller hears the first token, so the slower tier was the better choice. A build log
records every step and bug. *Python, FastAPI, server-sent events.*

**[call-clarity](https://github.com/kevinxstone/call-clarity)**: a speech clarity coach. It
finds the words listeners struggled with in recorded meetings and turns them into a weekly
practice list with the speaker's own clip of each word. Two speech-to-text engines from
different model families are aligned, and a word is flagged where they disagree; a provided
transcript counts as a third engine, and an optional Claude pass labels speakers and catches
repeated words. Role-based access means the speaker sees only their report. *Python, FastAPI, HTMX, OpenAI speech models,
Claude, SQLite.*

**[store-dashboard](https://github.com/kevinxstone/store-dashboard)**: a business dashboard
mockup built for a real Oregon food company, with the client anonymized and every number
invented. Each section opens with one question the owner should be able to answer every
week, names the system its numbers would come from, and marks the cards that need tracking
the business does not have yet. Designed before any data pipeline is built, so the owner
agrees on the questions first. *Static HTML, CSS and JavaScript, inline SVG charts.*

#### Working with me

- Most of my code is written with an AI coding assistant, inside a process built around
  where AI fails: specs first, tests seen failing before the fix, independent review, and
  mutation testing to prove the tests can catch a bug.
- I write things down: runbooks, incident write-ups, and build logs that record what broke
  and why.
- I'd rather show a measured result with its limits than a confident claim.
