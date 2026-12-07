### Hi, I'm Kevin Stone

I build and run production voice AI for small businesses. Our agents answer and return
calls for law firms (family law, estate planning, immigration), a debt settlement company,
family entertainment venues across seven locations, and a multi-location car wash. They find out what the caller needs,
then book, transfer or follow up in the business's own CRM and calendar. My focus is the
platform underneath: a Python backend that turns a firm's setup into a working agent, and
the failure handling that keeps bookings right when something upstream breaks. The stack is
FastAPI, Postgres, Redis, background job queues, n8n workflows, Retell voice agents and
Railway.

What I care about most is the part after the demo works: what happens when an API times
out halfway through a booking, when a calendar connection silently dies, or when a webhook
arrives twice. I measure before I claim, and I explain what went wrong in plain language to
the people it affected.

#### Projects

| Project | What it is | What it shows |
|---|---|---|
| [**n8n-voice-receptionist**](https://github.com/kevinxstone/n8n-voice-receptionist) | A voice receptionist for a made-up bike shop, with its tools running on self-hosted n8n in queue mode | Duplicate-safe bookings, retries that only retry what can recover, error workflows, a "succeeded but empty" check, and a load test across 1, 2 and 4 workers |
| [**passim**](https://github.com/kevinxstone/passim) | Marks every citation in a Word legal brief so Word can build the Table of Authorities | Matched 74 of 74 authorities against the table Word built from a lawyer's hand-marked brief. Python, eyecite, Word field codes |
| [**token-race**](https://github.com/kevinxstone/token-race) | Races open models side by side on the same prompt | Time to first token, speed, cost and failures, plus a p50/p95 load test. The "fast" tier was the slowest to start talking |
| [**call-clarity**](https://github.com/kevinxstone/call-clarity) | A speech clarity coach: finds the words listeners struggled with in recorded meetings and turns them into a weekly practice list | Speech-to-text from two engines, scoring where they disagree, and role-based access so the speaker sees only their report |
| [**store-dashboard**](https://github.com/kevinxstone/store-dashboard) | A business dashboard mockup built for a real Oregon food company, anonymized | One owner question per section, every data source named, and clear "needs data" markers |

#### Working with me

- Most of my code is written with an AI coding assistant, inside a process built around
  where AI fails: specs first, tests seen failing before the fix, independent review, and
  mutation testing to prove the tests can catch a bug.
- I write things down: runbooks, incident write-ups, and build logs that record what broke
  and why.
