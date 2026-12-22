# AI Engineering Books & System Design Guides

Public educational companion to four technical books by **Dr. Sagar Khatri (Dr. SK)**.

**[Explore the companion website](https://sagar1008kc.github.io/ai-engineering-books/)** · [Author GitHub profile](https://github.com/sagar1008kc)

Learn production AI system design, forward deployed engineering, agentic workflows, software engineering with AI, and cybersecurity. The resources below are newly written learning summaries and scenarios; the full manuscripts are not included.

## Books

| Book | Technical focus | Full book |
| --- | --- | --- |
| [AI Forward Deployed Engineering](docs/books/ai-forward-deployed-engineering/index.html) | Customer discovery, Enterprise RAG, MCP & A2A, Agentic systems | [Amazon](https://www.amazon.com/dp/B0HFDRCFGW) |
| [Load-Bearing AI Agents](docs/books/load-bearing-ai-agents/index.html) | Agent harnesses, Budgets & breakers, Trajectory evals, Observability | [Amazon](https://www.amazon.com/dp/B0HX4MN6CJ) |
| [The AI-Powered Software Engineer](docs/books/ai-powered-software-engineer/index.html) | AI-assisted coding, Specification, Tests, Code review | [Amazon](https://www.amazon.com/dp/B0F5NSJJBH) |
| [Cybersecurity Interview Handbook](docs/books/cybersecurity-interview-handbook/index.html) | Zero Trust, Cloud security, SIEM & SOAR, Incident response | [Amazon](https://www.amazon.com/dp/B0F4NS4LK6) |

## Free technical learning guides

- [Forward deployed engineer interview: a system design walkthrough](https://sagar1008kc.github.io/ai-engineering-books/resources/forward-deployed-engineer-interview/) — A practical approach to scoping customer AI problems, designing an MVP, and discussing production trade-offs in an FDE interview.
- [Enterprise RAG architecture: permissions, hybrid retrieval and citations](https://sagar1008kc.github.io/ai-engineering-books/resources/enterprise-rag-architecture/) — Design an access-aware retrieval-augmented generation system for enterprise documents, with secure indexing and grounded answers.
- [Production AI agent harness: loops, budgets and safe tool calls](https://sagar1008kc.github.io/ai-engineering-books/resources/production-agent-harness/) — A bounded agent-control architecture using structured tool requests, authorization, state, retries and stop conditions.
- [AI-assisted software development: from specification to tested code](https://sagar1008kc.github.io/ai-engineering-books/resources/ai-assisted-software-development/) — A practical, engineering-first workflow for coding tools, small diffs, tests, security review and code ownership.
- [Cybersecurity interview preparation: SIEM, Zero Trust and AI security](https://sagar1008kc.github.io/ai-engineering-books/resources/cybersecurity-interview-preparation/) — Practice an evidence-led approach to security scenarios, authorization, SIEM triage and LLM application risk.
- [MCP vs A2A: when to use each in an AI system design](https://sagar1008kc.github.io/ai-engineering-books/resources/mcp-vs-a2a-ai-system-design/) — Understand tool and context interoperability versus agent-to-agent collaboration, with concrete architecture boundaries and trade-offs.
- [Agent evaluation and observability: testing trajectories in production](https://sagar1008kc.github.io/ai-engineering-books/resources/agent-evaluation-and-observability/) — Create a repeatable agent evaluation suite, quality gates and privacy-conscious traces that reveal workflow failures.
- [AI agent cost and latency: optimize per successful task](https://sagar1008kc.github.io/ai-engineering-books/resources/agent-inference-cost-latency/) — Reason about model and tool costs, sequential latency, budget limits and the trade-offs behind inference efficiency.
- [AI-powered software engineer interview: how to demonstrate engineering judgment](https://sagar1008kc.github.io/ai-engineering-books/resources/ai-coding-agent-interview/) — Prepare for AI-era coding interviews with specification, tool supervision, verification, and principled communication.
- [Cloud security interview: identity, logging and shared responsibility](https://sagar1008kc.github.io/ai-engineering-books/resources/cloud-security-interview/) — Explain identity-first cloud security, data protection, monitoring, and practical incident response trade-offs for interview scenarios.


## Repository layout

- `docs/`: static GitHub Pages site, with individual book and resource pages.
- `docs/assets/covers/`: original author-provided book cover artwork.
- `docs/sitemap.xml`: canonical URLs for search engine discovery.

## Publish on GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/docs`, then Save.
4. Check the deployment in **Actions** and open the Pages link once it succeeds.
5. In Google Search Console, add the URL-prefix property `https://sagar1008kc.github.io/ai-engineering-books/`. When prompted, place the provided verification HTML file in `docs/` and commit it, then click Verify.
6. Submit `sitemap.xml` under Sitemaps. Inspect key URLs using URL Inspection and request indexing when available.

Google indexing and search placement depend on many factors; neither GitHub Pages nor a sitemap guarantees ranking. Share useful guides in relevant communities, link them from your author profiles, and expand the collection with original technical examples over time.

## Usage and rights

The companion guides and cover artwork are provided for personal educational reading. Original book text, cover art, and full manuscripts are reserved by the author. This repository does not distribute complete books or grant rights to republish them. Examples are illustrative and should be validated for real deployments. Product names are used for identification; no affiliation or endorsement is implied.
