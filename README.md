# Hi, I'm Aditya Kumar

### Applied AI Engineer | MS Software Engineering, Arizona State University (May 2026)

I build LLM agents and the evals that show whether they work, from the first customer conversation to production. I started in test automation, and I do the same thing for LLM systems now: golden test sets, checks written in code, and LLM judges that get tested themselves.

**Open to full-time roles** in Applied AI, AI Engineering and Forward Deployed Engineering. Based in Tempe, AZ and happy to relocate.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-kumar15/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aditya1151999@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-ff4d00?style=for-the-badge&logo=firefox&logoColor=white)](https://portfolio-lovat-eta-81.vercel.app/)

---

### What I've been working on

**Seeds of Success (KARA)** · AI Engineer (part-time), Jul 2026 to present
- Lead a 3-person team building internal AI tools for a child welfare nonprofit, working with the CEO and Director of Engineering on what to build.
- Built a read-only MCP server that keeps restricted files out of an agent's context, and an outreach workflow where a person approves each message.
- Caught 22 defects before launch, three of them critical, with 169 automated tests.

**ReceiptsHQ** · AI Engineer (contract), Sep to Nov 2026
- Only engineer at a 3-person startup, working directly with the founders who ran our clients' ad accounts. Shipped a platform to production that recommends ad budget changes to Shopify brands, with a person approving every change.
- **Evals:** 28-scenario golden test set replayed against both models. Any answer that cites a number missing from the data is rejected.
- **Safety:** names and account IDs are replaced before any prompt, and a test proves an injected instruction in a campaign name never reaches the model. Every decision goes into a tamper-evident audit log.
- **MCP:** launched a [public MCP server](https://mcp.receiptshq.ai/) with 7 e-commerce tools for Claude and ChatGPT and about 100 installs.

**ARIA, ASU capstone** · Lead AI Engineer, Jan to Apr 2026
- Led a 6-person team through 35 sponsor review cycles, building a voice assistant for at-home dementia screening.
- Built the speech analysis service, which ends in a summary a nurse can read.

**First Advantage** · Software Engineer, Oct 2021 to Jul 2024
- Took automated coverage from 0% to 80% across 1,200+ test cases and cut regression runs from 3 hours to 45 minutes.

---

### Featured projects

| Project | What it does | Stack |
|---|---|---|
| **Campaign Budget Agent** | Writes budget plans for 500 marketing requests. Code decides every dollar, and a separate evaluator checks each plan with its own SQL and an LLM judge that I tested on deliberately broken plans. *Solo build, code not public* | Python, Claude API, Gemini, SQLite, pytest |
| [**Reductoken**](https://github.com/akuma496/Reductoken) | Shared memory layer for multi-agent systems. Hybrid vector and BM25 search with reranking cut prompt tokens by 77% against full-history context in an A/B test. *2nd place, VillageHacks 2026* | TypeScript, Python, pgvector, Redis, MCP, Docker |
| [**RxRefactor**](https://github.com/RushadW/FourBytes-RxRefactor) | Answers drug coverage questions with sources, from 101 policy documents across 5 insurers. Claude Sonnet extracts the rules and Haiku writes the answers. *2nd place, Innovation Hacks 2.0* | FastAPI, Claude API, ChromaDB, Next.js, Cloud Run |
| [**Job Comp Checker**](https://github.com/akuma496/Job_comp_checker) | Finds jobs on company boards, extracts the requirements with Claude, and scores them against my resume. I use it for my own job search. | Python, Claude API, Streamlit, SQLite |

---

### Tech I use

**Evals and reliability:** golden datasets, LLM-as-judge, regression testing, grounding checks, prompt-injection testing, OpenTelemetry tracing, cost tracking

**Agents and LLMs:** tool calling, MCP, RAG, hybrid search, Claude API, Gemini, OpenAI API, Amazon Bedrock, LangChain, LangGraph

**Backend and data:** Python, FastAPI, Flask, TypeScript, Node.js, SQL, PostgreSQL, pgvector, Supabase, Redis, ChromaDB, SQLite

**Frontend:** React, Next.js, Tailwind CSS

**Cloud and tooling:** AWS (Lambda, SQS, DynamoDB, KMS), Google Cloud Run, Docker, Kubernetes, Jenkins, GitHub Actions

**AI coding tools:** Claude Code, Cursor, GitHub Copilot

**Testing:** pytest, Selenium, WebdriverIO, Cucumber, Java

---

### Awards

- 1st place, Hacks for Humanity 2025 (ASU)
- 2nd place, VillageHacks 2026
- 2nd place, Innovation Hacks 2.0 (AntonRx Track)
- 3rd place, HackASU 2025 (DeFi Track)
