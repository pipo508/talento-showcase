<div align="center">

<img src="images/logo.svg" width="96" alt="Talento logo">

# Talento

**The AI recruiting platform that shows its evidence.**

Turn a pile of résumés into a talent base you can search in plain language,<br>with every match backed by a quote from the résumé.

[Demo](#demo) · [Features](#features) · [How it works](#how-it-works) · [Architecture](#architecture) · [Engineering decisions](#engineering-decisions) · [Results](#results)

<img src="https://img.shields.io/badge/status-in_production-2ea44f" alt="status: in production"> <img src="https://img.shields.io/badge/AI-runs_locally-5b4fd6" alt="AI: runs locally"> <img src="https://img.shields.io/badge/source-private-555555" alt="source: private">

<img src="https://img.shields.io/badge/React-TypeScript-3a31a8?logo=react&logoColor=white" alt="React: TypeScript"> <img src="https://img.shields.io/badge/Node.js-Express-3a31a8?logo=nodedotjs&logoColor=white" alt="Node.js: Express"> <img src="https://img.shields.io/badge/PostgreSQL-pgvector-3a31a8?logo=postgresql&logoColor=white" alt="PostgreSQL: pgvector"> <img src="https://img.shields.io/badge/Python-AI_worker-3a31a8?logo=python&logoColor=white" alt="Python: AI worker"> <img src="https://img.shields.io/badge/Ollama-local_LLMs-3a31a8?logo=ollama&logoColor=white" alt="Ollama: local LLMs">

**English** | [Español](README.es.md)

</div>

## Demo

https://github.com/user-attachments/assets/fd4964fb-522e-4705-ada4-4d7e58dd2a6b

> [!NOTE]
> This is a showcase repository: the source code is private. The screens come from the real system running on fictional data, so every person, company and résumé is invented. AI waiting times are shortened in the video. The interface is in Spanish.

## Why Talento

Résumés pile up as PDFs, many of them scanned. When a position opens, someone has to remember who applied, open files one by one and compare them by eye. Good candidates get lost, and it is hard to explain why one person was chosen over another.

Talento reads every résumé once, keeps it searchable, and answers the question that matters: **who fits this position, and how do we know?**

## Features

- **From PDF to profile.** Digital or scanned, each résumé becomes a structured profile with experience, education, licenses, skills and a summary.
- **Search the way you talk.** "Driver with a professional license and cold chain experience" is a complete query. No filters or exact keywords required.
- **Evidence, not just a score.** Every must-have is marked as met or not, next to the line of the résumé that proves it.
- **Finalists, side by side.** Compare a shortlist and get a podium with strengths, weaknesses and the reason for each position.
- **Ask the résumé.** An AI assistant answers questions about a candidate and quotes its source.
- **Private by design.** The models run on local hardware, so résumés are never sent to an external AI service.

| From PDF to profile | Search with evidence |
|:---:|:---:|
| ![Candidate profile built from a PDF](images/profile.jpg) | ![Search results with quotes from the résumé](images/search.jpg) |
| **Finalists compared** | **Ask the résumé** |
| ![Podium with the reason for each position](images/podium.jpg) | ![Assistant answering with quotes](images/assistant.jpg) |

## How it works

1. **Upload** one or many PDFs. Scanned files go through OCR.
2. **Extract.** A local model builds the profile and its embeddings.
3. **Search.** The request is read as a role plus its must-haves. Vector similarity finds the candidates and the model reorders the best ones.
4. **Verify.** Each must-have is checked against the résumé, with a quote.
5. **Decide.** Compare the finalists, ask follow-up questions, and choose. The decision always belongs to a person.

## Architecture

```mermaid
flowchart LR
  U["Browser<br/>React"] --> A["API<br/>Node.js + Express"]
  A --> D[("PostgreSQL<br/>data · vectors · job queue")]
  W["AI worker<br/>Python"] --> D
  W --> M["Local models<br/>text · embeddings · OCR"]
```

The API owns users, permissions, auditing and the database schema. The worker owns everything that touches AI. They only talk through the database.

## Engineering decisions

| Decision | Why |
|---|---|
| **A quote has to exist** | The model must copy the sentence that proves a requirement. Code, not the model, checks that the sentence is really in the résumé. If it is not, the result is downgraded to "needs review". |
| **The job queue lives in PostgreSQL** | The GPU handles one request at a time. `FOR UPDATE SKIP LOCKED` with priorities lets a person at the screen go ahead of a bulk upload, and an expired lease lets another worker recover a lost job. For hundreds of jobs a day, running Redis as well was not worth it. |
| **A résumé and its job are saved together** | Both go in the same transaction, so no document is ever left without being processed. |
| **TypeScript platform, Python AI** | The AI logic was already written and measured in Python. Rewriting it would have meant measuring its quality all over again. |
| **AI changes are measured** | A new model or prompt runs against a reference set before it ships. |

## Results

Measured in this demo: 60 fictional résumés on local hardware. One run, not a benchmark.

| Step | Time |
|---|---:|
| Read a résumé and build its profile | ~20 s |
| Find 10 candidates among 60 | 18 s |
| Check those 10 against the must-haves | 79 s |
| Compare 3 finalists | 16 s |
| Answer a question about a résumé | ~2.4 s |

**Known limit.** Two steps can judge the same résumé differently. In this demo, one candidate meets every must-have in the search, and the in-depth comparison then questions their cold chain experience. That is why the evidence is always on screen.

## Author

Designed and built by **Jesús Verdini**, Technical Product Manager and Product Engineer, from the first conversations with its users to production.

[GitHub profile](https://github.com/pipo508)

<sub>© 2026. All rights reserved. No license is granted to copy or reuse the contents of this repository.</sub>
