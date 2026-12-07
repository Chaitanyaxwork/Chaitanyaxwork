# Chaitanya Nath

**CST undergraduate at MAIT, Delhi · Aspiring Software Engineer & AI Engineer**

I build Python backends, practical web applications, and developer tools. My projects span local code analysis, personal finance, and the foundations of retrieval-augmented AI.

[Featured projects](#featured-projects) · [Technical stack](#technical-stack) · [LinkedIn](https://www.linkedin.com/in/chaitanya-nath-8987a33a7/)

## About me

I'm studying **Computer Science and Technology at Maharaja Agrasen Institute of Technology (MAIT), Delhi**, with interests in artificial intelligence, machine learning, backend engineering, and software development.

My focus is the engineering behind a useful application: clear APIs, consistent business logic, access controls, and tests for edge cases. I'm developing that foundation through hands-on projects while learning how to integrate and evaluate AI systems.

## Featured projects

### [CodeGuard](https://github.com/Chaitanyaxwork/CodeGuard)
**Local code analysis and optional AI-assisted review**

A Python analysis engine with a React dashboard for inspecting static, security, and performance findings. Supports project and Git-diff scans, optional local inference through Ollama, and JSON, Markdown, and SARIF reports.

The engineering focus is controlled local access: authorized project roots, Host/Origin checks, and an explicit preview-and-confirm workflow for proposed fixes. Static findings and AI assessments remain review aids, with limitations documented in the repository.

`Python` · `FastAPI` · `React` · `TypeScript` · `SQLite` · `Ollama`

### [Ledgerly](https://github.com/Chaitanyaxwork/ledgerly-finance)
**Personal lending and repayment management**

A web app for tracking people, loans, repayments, interest, and due dates. A shared backend calculation layer powers both saved transactions and the what-if calculator, keeping business rules consistent across the application.

Includes account-scoped records, SQLAlchemy models, Alembic migrations, and API tests. SQLite is the default local database; PostgreSQL deployment remains a documented, unverified path.

`Python` · `FastAPI` · `SQLAlchemy` · `Alembic` · `SQLite` · `JavaScript`

### [SpendWise](https://github.com/Chaitanyaxwork/spendwise-finance)
**Personal finance tracking and analysis**

A Flask REST API connected to a responsive web interface for transactions, budgets, savings goals, and spending analysis. CSV imports validate rows and skip matches against existing transactions.

Analytics use completed months of history, expose projection assumptions, and report insufficient data rather than inventing results. The repository includes authentication, transaction, and analytics tests.

`Python` · `Flask` · `SQLAlchemy` · `pandas` · `JavaScript` · `Chart.js`

## Technical stack

Technologies used in my public projects:

- **Programming languages:** Python, JavaScript, TypeScript
- **Frontend:** React, HTML, CSS, Chart.js
- **Backend:** FastAPI, Flask, Pydantic, SQLAlchemy
- **Databases:** SQLite; PostgreSQL and pgvector integration work in the AgentDesk prototype
- **AI / Machine learning:** local LLM integration with Ollama; data analysis with pandas and NumPy
- **Developer tools:** Git, GitHub, pytest, Vitest, Vite, Alembic

Machine learning fundamentals, retrieval design, and AI evaluation are active learning areas.

## Currently exploring

- **AI engineering:** grounding model responses in retrieved context and evaluating their reliability.
- **Machine learning:** strengthening the foundations behind data preparation, modeling, and evaluation.
- **Backend architecture:** API boundaries, data ownership, migrations, and failure handling.
- **Practical reliability:** testing edge cases and making software behavior and limitations explicit.

In [Minimal RAG Engine](https://github.com/Chaitanyaxwork/minimal-rag-engine), I've implemented sentence-aware text chunking with overlap and unit tests. Vector retrieval, embedding integration, and end-to-end orchestration are the next stages.

## GitHub activity

My contribution graph and recent activity appear below this README. [Browse my public repositories](https://github.com/Chaitanyaxwork?tab=repositories) for source code, commit history, and GitHub's current language breakdowns.

<details>
<summary>Featured repository languages</summary>

GitHub language-byte statistics, checked on 6 December 2026. These describe repository contents, not proficiency or time spent.

| Repository | Largest languages |
| --- | --- |
| CodeGuard | Python 77.5% · TypeScript 9.9% · HTML 9.1% |
| Ledgerly | Python 36.3% · JavaScript 30.5% · CSS 19.0% |
| SpendWise | Python 32.4% · JavaScript 31.0% · CSS 21.6% |

</details>

## Connect with me

[LinkedIn](https://www.linkedin.com/in/chaitanya-nath-8987a33a7/) · [GitHub](https://github.com/Chaitanyaxwork)

I'd be glad to connect about software engineering, applied AI, and thoughtful project collaboration.
