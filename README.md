# MiniGlean

**Ask your company's documents a question and get an answer with the exact passage it came from.** A multi-tenant, full-stack RAG application built with .NET 10, React 19, PostgreSQL and open-weight AI models.

![CI](https://github.com/chbel/MiniGlean-AI/actions/workflows/ci.yml/badge.svg)

[Technical guide (English)](README_EN.md) · [Guide technique (français)](README_FR.md)

![An answer about trustworthy AI with numbered citations, next to the source passage](docs/screenshots/answer.png)

<sub>Every screenshot shows the running app, answering with real models from real public documents: five [NIST](https://www.nist.gov) guides and the [18F open source policy](https://github.com/18F/open-source-policy). The people and the company are fictional.</sub>

## What it does

Company knowledge sits in long PDFs that nobody has time to read. MiniGlean reads them once, then answers questions in plain language. Each claim carries a number, and clicking it opens the original text, so nobody has to take the AI's word for it.

## Feature tour

### Check any answer in one click

A citation opens the document at the right page, with the passage highlighted.

![A document open at the cited passage, which is highlighted](docs/screenshots/reader.png)

### Ask in your own language

The question below is in French and the sources are in English. The multilingual search model matches by meaning, and the answer comes back in the language of the question.

![A French question answered in French from English documents](docs/screenshots/multilingual.png)

### It says when it doesn't know

If the documents don't contain the answer, the app says so instead of guessing.

![The app explaining that no certification price appears in the documents](docs/screenshots/not-found.png)

### Deep search for harder questions

The assistant splits the question, searches, checks whether the passages are enough, and searches again for what is missing. Answers appear as they are written and can be stopped at any time.

![A deep search answer being written](docs/screenshots/deep-search.png)

### A library that organises itself

Drop in PDF, Word, text or Markdown files. Each one gets a summary and suggested questions. Collections group documents and can limit what a question searches.

![The document library with collections](docs/screenshots/library.png)

A wrong file can be deleted straight from the list. Members manage their own files, and admins manage all of them.

![Confirmation before deleting a document](docs/screenshots/delete.png)

### Find the original wording

Passage search combines meaning and exact words, and shows the source text without an AI answer.

![Passage search results for multi-factor authentication](docs/screenshots/search.png)

### Teams, roles and usage

Owners and admins invite people with single-use links and choose their role. Insights show totals only: nobody can read another person's questions.

| Team | Insights |
|---|---|
| ![Members, roles and pending invitations](docs/screenshots/team.png) | ![Usage totals and most cited documents](docs/screenshots/insights.png) |

### Made for daily use

| Dark theme | Quick search with Ctrl+K |
|---|---|
| ![An answer in the dark theme](docs/screenshots/dark.png) | ![The command palette](docs/screenshots/command-palette.png) |

| Answer on a phone | Library on a phone |
|---|---|
| <img src="docs/screenshots/mobile-answer.png" alt="An answer on a phone" width="300"> | <img src="docs/screenshots/mobile-library.png" alt="The library on a phone" width="300"> |

<details>
<summary>More screens: home page, sign-up, new question, settings</summary>

![Home page](docs/screenshots/landing.png)
![Creating a workspace](docs/screenshots/sign-up.png)
![The new question page with suggested questions](docs/screenshots/ask.png)
![Settings](docs/screenshots/settings.png)

</details>

## How it works

```mermaid
flowchart LR
  subgraph Adding a document
    A[Upload] --> B[Extract text] --> C[Split into passages] --> D[Embed with bge-m3] --> E[(PostgreSQL + pgvector)]
  end
  subgraph Answering
    Q[Question] --> P[Plan searches] --> S[Search by meaning and by words] --> M[Merge rankings] --> W[Write cited answer]
    M -. deep search .-> K[Check for gaps] -.-> S
  end
  E --> S
```

## Engineering highlights

- **Tenant isolation by design.** The workspace comes from the signed token, and a central query filter applies to every workspace-owned table. Membership is checked on each request, so removing someone works immediately.
- **Secure sessions.** Short-lived access tokens stay in memory. Refresh tokens rotate in an HttpOnly cookie, and reusing a stolen one ends the session.
- **Hybrid retrieval.** Vector and full-text results are merged with reciprocal rank fusion, in a single database.
- **Resilient AI calls.** If the main model is busy, a second one takes over. Any OpenAI-compatible host can replace Cloudflare.
- **Untrusted documents.** Prompts treat file content as data, answers never load images, and a strict Content Security Policy is set.
- **Tested for real.** API tests run on a real PostgreSQL. CI also builds the production image and starts it with 512 MB of memory.

## Technology

| Part | Choice |
|---|---|
| Website | React 19, TypeScript, Tailwind CSS 4, Vite |
| API | ASP.NET Core (.NET 10), Entity Framework Core |
| Database | PostgreSQL with pgvector: accounts, files, text and vectors |
| Answers | `gpt-oss-120b` (Apache 2.0), with `gemma-4-26b-a4b` (Apache 2.0) as fallback |
| Search vectors | `bge-m3` (MIT), multilingual |

The models are open-weight and run on Cloudflare Workers AI, which has a free daily allowance. Any OpenAI-compatible host works instead.

## Put it online for free

You need three free accounts.

1. **Database:** create a project on [Neon](https://neon.com) and copy its connection string (`postgresql://...`).
2. **AI:** on [Cloudflare](https://dash.cloudflare.com), copy your account ID and create an API token with the *Workers AI* permission.
3. **Website:** on [Render](https://render.com), choose **New > Blueprint**, select this repository and paste the three values when asked.

Render's free plan sleeps after 15 minutes without visitors, and the next visit takes about a minute to load.

## Run it on your computer

You need Node 24 and the .NET 10 SDK. The database runs inside Node, so there is nothing else to install.

```
cp .env.example .env     # then add your Cloudflare values
node tools/dev.mjs       # opens on http://localhost:5173
```

Without AI values the app still runs, but it cannot index documents or answer questions.

## Tests

```
npm start --prefix tools/dev-db -- --memory
```

Then, in another terminal:

```
export TEST_DATABASE="Host=127.0.0.1;Port=15432;Database=postgres;Username=postgres;Password=postgres;SSL Mode=Disable"
dotnet test backend/MiniGlean.slnx
npm test --prefix frontend
```

## Good to know

- Scanned PDFs without selectable text cannot be read, because there is no OCR. Tables printed sideways may lose some spaces.
- Answers use the passages that match best, so a summary of a very long document may leave parts out.
- Invite links are copied and sent by hand, because the app does not send email. There is no password reset by email either.
- Questions and the relevant passages are sent to the AI host you configure.
- `agenticrag-proj/` is the original Python prototype. Its decompose, retrieve and reflect design lives on in the API, and the app no longer uses the folder.

## Origin

MiniGlean began as a shared project, started in [Mouheeb9/MiniGlean](https://github.com/Mouheeb9/MiniGlean). This repository continues it with its full commit history. The pull requests behind merges #1 to #9 are in the [original fork](https://github.com/chbel/MiniGlean/pulls?q=is%3Apr+is%3Amerged).
