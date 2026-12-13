# Jobe_Found: Project Report

**An automated job feed and networking layer built on top of the open-source JobSync job tracker. It pulls software and internship openings from 87 Turkish and global companies into one feed, scores them against your CV, and helps you reach the right people before you apply.**

*Built together by Mustafa Şenoğlu and Alperen Sümeroğlu · May 2026*

> This repository is a **project report**; the project source code is private.
>
> **Credit first:** Jobe_Found is a fork of [JobSync](https://github.com/Gsync/jobsync) by Khuram Niaz (MIT License), an open-source app for tracking job applications. The job tracker, resume tools, AI resume review and automation features come from JobSync. This report describes **the features we added on top of it**.

## At a glance

| | |
|---|---|
| **Base** | JobSync: Next.js job-application tracker with resumes, activities and AI review (upstream, MIT) |
| **What we added** | Automated multi-source **Job Feed**, a **Network** module for personal connections, recruiter discovery, and **Groq** as an AI provider |
| **Size of our change** | 41 files, about 2,600 lines added |
| **Coverage** | 87 companies: Turkish tech, banks, fintech, aviation and retail, plus global companies such as Microsoft, IBM, SAP and Cisco |
| **Stack** | Next.js (App Router, server actions), TypeScript, Prisma + SQLite, Tailwind + shadcn/ui, node-cron, Vercel AI SDK |

## The problem

Students and junior developers in Turkey usually look for internships one company at a time: open the careers page, search, repeat for dozens of companies. Postings appear and disappear without notice. And a cold application rarely works as well as a message to someone you already know at the company.

Our goal: **one feed** with fresh openings from the companies that matter, a quick signal of how well each one fits your CV, and a nudge to use your network before you apply.

## What we built

### 1. Automated Job Feed

```mermaid
flowchart LR
  C[("GlobalCompany<br/>87 companies, ATS type and board slug")] --> O
  T["node-cron<br/>every 3 hours"] --> O["Job Feed orchestrator"]
  O --> G["Greenhouse<br/>public board API"]
  O --> L["Lever<br/>public postings API"]
  O --> W["Workable<br/>public jobs API"]
  O --> J["JSearch<br/>LinkedIn and job-board discovery"]
  G & L & W -. "error or 0 jobs" .-> J
  G & L & W & J --> N["Normalized job:<br/>id · title · location · department · url · date · source"]
  N --> U[("ExternalJob<br/>upsert per company + external id")]
  U --> UI["Job Feed page<br/>filters · AI match · networking"]
```

- **One adapter per source.** Greenhouse, Lever, Workable and JSearch each have a small service. Each one converts that source's response into the same normalized job shape, so adding a new source does not touch the rest of the pipeline.
- **Data-driven company list.** Each company has an applicant tracking system type and a board slug: 7 Greenhouse, 15 Lever, 1 Workable, and 64 found through JSearch for companies without a public board API.
- **Smart fallback.** When a company's own board fails or returns no openings, the orchestrator retries through JSearch discovery instead of showing an empty company.
- **Idempotent sync.** Jobs are upserted on (company, external id), so repeated runs never create duplicates. Postings that disappear from a source are marked inactive rather than deleted, and each company records when it was last fetched.
- **Polite fetching.** Requests are rate-limited between companies and use timeouts. The full refresh runs every three hours in the background.

### 2. Job Feed page

- Search, plus filters by country (Turkey or global), category and company.
- **AI match analysis.** Pick one of your resumes and score any posting against it. This reuses JobSync's AI job-match flow, with Groq available as a fast provider.
- **One-click recruiter discovery.** Each posting links to a LinkedIn people search for recruiters at that company, and an AI-drafted outreach message is generated for the role.

### 3. Network module

- A **NetworkConnection** model stores name, LinkedIn profile, how you met and a closeness score from 1 to 10. A connection can be linked to a tracked company or to a company in the feed.
- Create, read, update and delete actions are **scoped to the signed-in user**.
- When you open a job, the app shows **"You know people at this company"** with your connections, so you can reach out before applying.

### 4. Groq as an AI provider

Groq was added to the AI provider registry next to OpenAI, Gemini, DeepSeek, OpenRouter and Ollama. It covers API-key configuration and model discovery (Llama and Mixtral models), and it can be selected for the AI features.

## The base app (JobSync)

![JobSync dashboard, the upstream base application](assets/jobsync-base-dashboard.png)

*Screenshot from the upstream JobSync project, showing the base application our features build on.*

## Engineering decisions

**Adapters behind one normalized type.** Every source returns different fields: Greenhouse departments, Lever categories, Workable shortcodes. Mapping each response into one `FetchedJob` shape at the edge keeps the orchestrator, database and UI independent of any single source.

**Upsert and soft-deactivate instead of delete-and-reload.** A scheduled sync that runs every few hours must be safe to repeat. Keying jobs on (company, external id) and flipping `isActive` keeps history and avoids duplicates. A partial failure for one company never wipes the others.

**Degrade gracefully.** Many large Turkish employers have no public board API. Treating LinkedIn and job-board discovery as a fallback, rather than the main path, gives broad coverage while preferring first-party data where it exists.

## Limits and next steps

- The HTML careers-page and Kariyer.net adapters are declared but not implemented yet.
- JSearch discovery needs an API key. Its listings use the posting URL as the identifier, so they are less stable than first-party board ids.
- The new feed and network code needs its own automated tests. The upstream JobSync test suite covers the base app.
- Roadmap: browser extension for one-click saving, deeper support for more applicant tracking systems, and salary and funnel analytics.

## Credits and license

- **JobSync**, Copyright (c) 2024 gsync (maintainer: Khuram Niaz), [Gsync/jobsync](https://github.com/Gsync/jobsync), MIT License. All base functionality comes from the upstream project.
- Job Feed, Network, recruiter discovery and Groq integration: built together by **Mustafa Şenoğlu** and **Alperen Sümeroğlu**.
- Job listings come from public company job boards and the JSearch API. All rights to the listings belong to the respective companies.
