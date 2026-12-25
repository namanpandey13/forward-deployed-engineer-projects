# Forward deployed engineer projects and curriculum

15 portfolio projects ranked with a verdict on each, plus a free 12-week curriculum, from [Naman Pandey](https://www.namanpandey.me/), who works as a forward deployed engineer inside a Fortune 500 company.

- **[Which project to build first](#the-15-projects-ranked)**
- **[The 12-week curriculum](CURRICULUM.md)**
- Longer guides: [what an FDE is](https://fde.namanpandey.me/what-is-a-forward-deployed-engineer), [buyer-side vs vendor-side](https://fde.namanpandey.me/buyer-side-forward-deployed-engineer), [30 skills](https://fde.namanpandey.me/forward-deployed-engineer-skills)

## Short answer

Build the smart logistics AI system first, then natural language to SQL, then enterprise RAG with guardrails. The weakest portfolio projects end in a chat window. The strongest end in something another team can audit: a report, a ticket, a database row or an audit log.

## How the ranking works

I went through the top tutorial for each of 15 popular projects and asked one question: would a real customer pay for this? This is one practitioner's judgement, not a benchmark. The tutorials belong to their creators, who are credited in each row. I have no affiliation with them.

## The 15 projects, ranked

### Build these three first, in this order

| # | Project | Verdict | The one lesson | Tutorial |
|---|---|---|---|---|
| 1 | Smart logistics AI system (no. 9 in the video) | Build it (top pick) | Raw truck data, mostly GPS pings and cargo temperatures. The data deep dive runs from about minute 19 to past the one-hour mark. Then it builds the boring SQL Server version first, adds AI after, and ends with the business pitch. That is the actual job. If you build one project, build this one. | [Krish Naik](https://www.youtube.com/watch?v=FSZhPDzESPU) |
| 2 | Natural language to SQL (no. 12 in the video) | Build it this weekend | The shortest tutorial, 14 minutes, and the best value per minute: a text-to-SQL MCP server where the agent validates the SQL before running it. Every company has a database and a VP who cannot write SQL. | [Analytics Vidhya](https://www.youtube.com/watch?v=tiZCLoupYd0) |
| 3 | Enterprise RAG with guardrails (no. 11 in the video) | Build it | The closest thing to a real enterprise build on the list: guardrails and audit logging on top of RAG, shipped to AWS with CI/CD. Audit logs feel like overkill until compliance asks who saw what and when. They always ask. | [DSwithBappy](https://www.youtube.com/watch?v=q08xK7Jd1nM) |

### Worth building next

| # | Project | Verdict | The one lesson | Tutorial |
|---|---|---|---|---|
| 4 | Enterprise RAG chatbot (no. 1 in the video) | Build it | Store documents and chat history in Postgres. A chatbot that forgets everything on refresh is a demo; one backed by a real database is a product. Make this your first project. | [SidCode](https://www.youtube.com/watch?v=QPNxk7K7VNE) |
| 5 | Secure MCP server (no. 2 in the video) | Build it | Authorization comes first, six minutes in. The first question enterprise IT asks is who is allowed to call this thing. Do the boring auth part. | [Tech With Tim](https://www.youtube.com/watch?v=j5f2EQf5hkw) |
| 6 | Application observability (no. 8 in the video) | Build it | OpenTelemetry lets you instrument once and send data to any monitoring tool. On a customer's site that matters: they already picked their dashboard and will not switch for you. | [IBM Technology](https://www.youtube.com/watch?v=hLvwoow3XTk) |
| 7 | AI invoice processing (no. 13 in the video) | Build it | The agent extracts totals and tax, then checks the math with a plain Python tool on purpose. Do not let the model do arithmetic. That habit will save you in front of a finance team. | [AI with Muhammad Moin](https://www.youtube.com/watch?v=7o339oZ2pFc) |
| 8 | CI/CD deployment pipeline (no. 15 in the video) | Build it | Push code and it ships itself. Fix a bug at 2 p.m. and it is live by 2:15, with no ticket to another team. A great lesson in how to debug real deployments. | [Daily Code Buffer](https://www.youtube.com/watch?v=snZtITKxUBM) |

### Steal the idea, skip the build

| # | Project | Verdict | The one lesson | Tutorial |
|---|---|---|---|---|
| 9 | Real-time fraud detection (no. 3 in the video) | Steal the idea | Ask the customer how fast is fast enough. Seconds versus minutes changes the whole build. Build it only if you are targeting fintech. | [DataBeli](https://www.youtube.com/watch?v=SsE5ZfxtiOI) |
| 10 | AI compliance monitoring (no. 4 in the video) | Steal the idea | The output is a structured JSON compliance report, not a chat window. Make your AI produce a report or a ticket that an existing audit process can take in. | [Krish Naik](https://www.youtube.com/watch?v=I3CWFDgqvq8) |
| 11 | AI customer support agent (no-code) (no. 5 in the video) | Steal the idea | Built with n8n and Google Sheets, zero code. That is a real FDE move: prototype the workflow in an afternoon, put it in front of the customer, write real code only after they say yes. | [Aslam Speaks](https://www.youtube.com/watch?v=t88ikPK9piI) |
| 12 | Real-time e-commerce data pipeline (no. 6 in the video) | Steal the idea | Enterprise data already lives in a warehouse like Snowflake. Your AI app will read from it far more often than you build a fresh pipeline. Learn to query the warehouse; skip streaming for now. | [Data with Jay](https://www.youtube.com/watch?v=JCDrvXwh4BQ) |
| 13 | Enterprise document review (no. 7 in the video) | Steal the idea | The tutorial builds AI document approvals inside SharePoint, not custom Python. The best FDE solution often lives in tools the customer already pays for and already approved. | [Reza Dorrani](https://www.youtube.com/watch?v=a7iiDHEwZwo) |
| 14 | AI support ticketing system (no. 10 in the video) | Steal the idea | When the agent cannot solve a request, it creates a ticket for a human. Not glamorous, very useful. Design the failure path first. | [Pradip Nichite](https://www.youtube.com/watch?v=vsqV4u4J7Kc) |
| 15 | E-commerce AI chatbot (no. 14 in the video) | Steal the idea | Built in two hours with AI-assisted coding, but speed is not the lesson. Look for the step that verifies the customer before showing order details. Identity check before data, every time. | [MichalKu](https://www.youtube.com/watch?v=DL8l7l-rcMs) |

## Before you call a project finished

- It ends in something another team can check, not only a chat reply.
- It uses real data from a problem you, a relative or a business you know has.
- You know who is allowed to call it, and you check that before returning data.
- You have written questions with known answers, and it passes them.
- You designed what happens when it fails.
- You can explain it in two plain sentences.

## Suggest a change

Open an issue with the project, what you built and what happened when someone used it. First-hand results are more useful than another link.

## Source

The full write-up and video are at [fde.namanpandey.me/forward-deployed-engineer-projects](https://fde.namanpandey.me/forward-deployed-engineer-projects).
