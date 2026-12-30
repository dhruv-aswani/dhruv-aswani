# Dhruv Aswani

**Forward Deployed Engineering · Applied AI · Enterprise Automation**

At EY India, I work directly with client teams to find where manual work slows them down. I map the workflow with the people doing it, build and demo a working solution, and take it through testing and handoff.

## From client requirements to working software

### Privacy reviews from hours to minutes

With every release, analysts had to answer a familiar question. **Which data fields are new, and which have we already reviewed?**

I built a Python tool that reads network captures, removes duplicate observations and checks them against the existing inventory. Analysts get an Excel report that separates unfamiliar fields for review. A process that took up to 16 hours per build now takes minutes across 9+ mobile and smart TV platforms.

### Testing what happens after a visitor withdraws consent

A banner can show the right choice while tracking cookies remain in the browser. I built Playwright checks that follow a visitor through acceptance and withdrawal, then inspect which cookies remain. Teams can also compare scans to see what changed between releases.

These checks are part of a multi-tenant consent platform I built with FastAPI. It includes 148 endpoints, three access roles and 400+ automated tests across API and browser workflows.

## Applied AI · [Enterprise RAG Copilot](https://github.com/dhruv-aswani/enterprise-rag-copilot)

**When should a policy search service decline to answer?**

I built an independent retrieval service using synthetic policies. When I asked who could delete audit logs, it cited the right document but gave me the retention period. The policy never specified deletion rights.

I tested five thresholds. Raising the cutoff from 0.45 to 0.75 prevented three unsupported answers but lost eight correct ones. I kept the default and documented the trade-off so others can reproduce it.

[Read the evaluation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/docs/REFUSAL_STUDY.md) · [Run the API](https://github.com/dhruv-aswani/enterprise-rag-copilot#quickstart) · [Inspect the implementation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/app/engine.py)

---

Mumbai, India · [LinkedIn](https://www.linkedin.com/in/dhruvaswani) · [Email](mailto:dhruvaswani4@gmail.com)
