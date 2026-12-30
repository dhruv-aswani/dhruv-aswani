# Dhruv Aswani

**I find the work teams keep doing by hand and build software that takes it off their plate.**

At EY India, I work with the people doing the reviews, trace where they lose time, and own the solution from the first prototype through testing and handoff.

## What I’ve automated

**Privacy reviews across 9+ platforms**

A single build could take roughly three analysts up to 16 hours to review. **I cut that to minutes** by building a Python tool that automates the repeated checks and reporting. The team adopted it across 9+ mobile and smart TV platforms.

**Consent management**

I built a multi-tenant FastAPI platform to automate cookie scanning and consent configuration. I designed the backend around tenant isolation and three access roles, with 148 endpoints and 400+ automated tests covering API and browser workflows.

## [Enterprise RAG Copilot](https://github.com/dhruv-aswani/enterprise-rag-copilot)

**When should a policy search service decline to answer?**

I built this independent project to test retrieval against synthetic policies. When I asked who could delete audit logs, the service cited the right document and gave me the retention period. The policy never specified deletion rights.

I tested five retrieval thresholds. A stricter cutoff prevented three unsupported answers at the cost of eight previously correct ones. I kept the default and documented where the approach breaks down.

[Read the evaluation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/docs/REFUSAL_STUDY.md) · [Run the API](https://github.com/dhruv-aswani/enterprise-rag-copilot#quickstart) · [Inspect the implementation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/app/engine.py)

---

Mumbai, India · [LinkedIn](https://www.linkedin.com/in/dhruvaswani) · [Email](mailto:dhruvaswani4@gmail.com)
