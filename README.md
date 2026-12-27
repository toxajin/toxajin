# Hi, I'm Anton Shiriaev 👋

**Senior full-stack software engineer · Calgary, Canada · 9+ years in software development**

I co-founded [Knota](https://knota.ca/), where I lead engineering across four products. I build tools that help accountants check invoices against deliveries, let callers book appointments by phone and help editors publish in multiple languages. I work mainly in TypeScript, React, Node.js and Python.

At KLS Earthworks, I built the employee portal, rolled out live dispatch, automated driver timekeeping and mentored two developers.

[Portfolio](https://knota.ca/) · [Try an invoice review](https://knota.io/product/) · [Milepost source](https://github.com/toxajin/milepost) · [LinkedIn](https://www.linkedin.com/in/anton-shiriaev-287043249/) · [Email](mailto:anton.v.shiriaev@gmail.com)

## Knota

**Co-founder & Lead Engineer** · December 2025 to present · Calgary, AB

### [Knota Docs](https://knota.io/) · Construction accounts payable

I took Knota Docs from planning through launch. I built email intake with Microsoft Graph, AI extraction in Python and a React and TypeScript review workspace. An accountant can click a quantity or rate to see it on the original invoice, check it against the purchase order and delivery record, and decide whether to approve the invoice.

- **Approvals and accounting.** I tied each approval to a specific version. A revised invoice goes back for review while the earlier decision stays on record. I built QuickBooks and Viewpoint Vista connectors on a shared queue and an API that lets IT staff retrieve the original export response by batch ID.
- **Extraction and evaluation.** I used invoice tables to guide prompts and generated a JSON schema from the requested fields. My LLM evaluations check for missing lines and values that lack source evidence. A regression test verifies that the system withholds incomplete results if a retry still misses lines.
- **AI assistants.** I shipped an OAuth-protected MCP integration. Users grant access by company and action. An assistant can compare supplier prices with links to the invoices or draft a purchase order for human review. I tested that revoking access blocks subsequent requests.
- **Search.** Based on customer feedback, I added supplier lookup by accounting number alongside name search. I built PostgreSQL search for documents and suppliers with permission checks before each query and again before returning results.
- **Frontend performance.** Loading spreadsheet export code on demand reduced the uncompressed JavaScript chunk for the document list route from about **942 KB to 72 KB**.
- **Releases and monitoring.** I added GitHub Actions checks for data isolation between companies and automated Docker releases with health checks and rollback. I used Python and boto3 to set up database backup monitoring with AWS Lambda, IAM and CloudWatch. I tested alerts for stale backups, missed check-ins and low disk space.
- **Local Kafka tests.** I implemented Kafka delivery and recovery for the document queue. Eight isolated integration scenarios passed locally, including a burst of 2,000 synthetic notifications.

### [Knota Voice](https://voice.knota.ca/) · Multilingual AI phone assistant

Callers can check live availability and book an appointment during the conversation. I built the assistant with Twilio and ElevenLabs, plus a React console where staff can filter calls by receptionist and see status and duration. With caller consent, staff can review recordings alongside timestamped transcripts that identify each speaker.

### [SKI Immigration](https://skiimmigration.com/) · Consultation booking and payments

I built the multilingual intake and booking portal. Clients can choose a time in their own time zone, pay through Stripe Checkout and receive a Zoom link for eligible consultations. If a client returns before the payment webhook arrives, the portal checks with Stripe directly.

I extended the booking API and added calendar search by client, consultant or order number. Staff can review intake forms, reassign consultants and issue refunds. I also built publishing tools that let editors review multilingual drafts created with Claude on Amazon Bedrock.

### [NEGMA Immigration](https://negmaimmigration.com/) · Editorial workspace

I built NEGMA’s English, French and Russian website and React publishing workspace. Editors can switch languages without losing unsaved changes, compare revisions and restore a previous version. I added a check that prevents a restore from overwriting newer edits.

## KLS Earthworks & Environmental

**In-house engineering** · August 2022 to February 2026 · Calgary, AB

I joined as an Information Systems Technician and was promoted to Senior Software Engineer in August 2024.

**Driver timekeeping.** I built the system that calculated drivers’ payable hours. Employees used GoCanvas to report activities such as clearing snow and training coworkers. I combined those reports with Geotab vehicle records and checked for overlap so the same working time counted only once.

### Senior Software Engineer · August 2024 to February 2026

- **Live dispatch.** I used Node.js and Socket.IO rooms to send daily job assignments and live updates to devices in the relevant dispatch group. I ran GoCanvas and portal emails in parallel during rollout so crews could flag missed assignments before the switch.
- **Rentals and work orders.** I built rental tracking so staff could check equipment status, record transfers and notify the affected groups by SMS or email. I added live parts and labour costs to work orders and automated trucking time entry.
- **Viewpoint and Corfix.** I built a scheduled integration to sync records from Viewpoint to Corfix. Operations staff could preview field mappings, inspect errors for each run and set email alerts.
- **Releases and mentoring.** I introduced blue-green frontend releases and preview environments where operations staff could try changes before rollout. I automated Docker deployments with GitHub Actions and Azure Container Registry and mentored two developers through code review.

### Information Systems Technician · August 2022 to August 2024

- **Employee portal.** I built a React workspace for dispatch, leave requests, performance tracking, company goals and work orders. Staff could receive parts, assign them to work orders, record mechanics’ hours and approve time. I added role-based access for administrators.
- **Accounting and job costs.** I automated data extraction from scanned supplier invoices. My Python and SQL integration attached the original PDF to each Viewpoint Vista entry and selected an open accounting period. I helped integrate HeavyJob for employee time, budgets and job costs.
- **Fleet reporting.** I built Geotab reports for load counts, gate-to-gate time and site visits. I wrote a SQL view comparing vehicle timestamps with hours reported in GoCanvas so staff could investigate discrepancies.

### Calgary Aggregate Recycling · Customer portal

I built a separate portal where customers can see scale tickets in real time and download PDFs generated by my Python scripts. I also developed a disposal application workflow with file uploads to AWS S3.

## Earlier experience

### Kancelyarka · Co-owner & Information Systems Technician

**July 2017 to June 2022**

I started building software in 2017 for the office supply business I co-owned. I handled purchasing, customized 1C ERP and automated inventory ordering. I built JavaScript tools with Tampermonkey and IndexedDB to compare market prices before placing orders or setting our own prices.

I built our website, wrote VBA tools for business documents and supplier reports, and managed budgets, hiring, training and daily operations through the sale of the business in 2022.

### RESO-Garantia · Assistant Account Executive

**May 2014 to July 2017**

I managed client accounts, prepared underwriting applications and supported policy renewals for individuals and businesses.

## Public code

### [Milepost](https://github.com/toxajin/milepost) · Independent interview project

I built a fleet mileage application with fictional trips. Reviewers can resolve ambiguous driver matches, investigate distance discrepancies and approve eligible trips. The import logic checks trip IDs and versions so replaying a report leaves the trip count unchanged.

The full app uses a Next.js frontend, a NestJS API, PostgreSQL transactions, Redis and BullMQ workers. The repository includes a Docker setup, a guided code tour, architecture notes, GitHub Actions and tests with Vitest and Playwright.

## Technical skills

- **Applications** · TypeScript, JavaScript, HTML, CSS, React, Node.js, Express, Next.js, Python, FastAPI, SQL, React Native, Expo
- **Applied AI** · OpenAI, Google Document AI, LangChain, structured outputs, LLM evaluations, MCP, Amazon Bedrock
- **Integrations** · REST APIs, OAuth, Microsoft Graph, Stripe webhooks, Socket.IO, Geotab, GoCanvas
- **Data and infrastructure** · PostgreSQL, SQL Server, MySQL, MongoDB, Redis, IndexedDB, Docker, AWS, Azure
- **Testing and delivery** · Vitest, pytest, Supertest, Git, GitHub Actions, release previews and rollback
- **Development tools** · I use Claude Code and Codex daily and experiment with local models in Ollama.

**Education** · MEPhI, Bachelor’s degree in Economics and Financial Management, 2017

[Portfolio](https://knota.ca/) · [LinkedIn](https://www.linkedin.com/in/anton-shiriaev-287043249/) · [anton.v.shiriaev@gmail.com](mailto:anton.v.shiriaev@gmail.com)
