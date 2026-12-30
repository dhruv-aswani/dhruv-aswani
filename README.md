# Dhruv Aswani

**Forward Deployed Engineering · Applied AI · Enterprise Automation**

At EY India, I work directly with client teams to find where manual work slows them down. I map the workflow with the people doing it, build and demo a working solution, and take it through testing and handoff.

## From client requirements to working software

### Privacy reviews from hours to minutes

Each release meant another round of manual checks and reporting. A single build could take up to 16 hours of work across roughly three analysts. I built a Python tool that automated those steps and **cut review time to minutes**. The team adopted it across 9+ mobile and smart TV platforms.

### Consent management across tenants

I translated consent requirements into a FastAPI platform that automates cookie scanning and consent configuration. Different teams needed different access, so I separated tenants and implemented three permission levels. The platform has 148 API endpoints and 400+ automated tests across backend and browser workflows.

## Applied AI · [Enterprise RAG Copilot](https://github.com/dhruv-aswani/enterprise-rag-copilot)

**When should a policy search service decline to answer?**

I built an independent retrieval service using synthetic policies. When I asked who could delete audit logs, it cited the right document but gave me the retention period. The policy never specified deletion rights.

I tested five thresholds. Raising the cutoff from 0.45 to 0.75 prevented three unsupported answers but lost eight correct ones. I kept the default and documented the trade-off so others can reproduce it.

[Read the evaluation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/docs/REFUSAL_STUDY.md) · [Run the API](https://github.com/dhruv-aswani/enterprise-rag-copilot#quickstart) · [Inspect the implementation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/app/engine.py)

---

Mumbai, India · [LinkedIn](https://www.linkedin.com/in/dhruvaswani) · [Email](mailto:dhruvaswani4@gmail.com)
