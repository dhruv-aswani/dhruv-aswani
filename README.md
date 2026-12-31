# Dhruv Aswani

**Forward Deployed Engineering · Applied AI · Enterprise Automation**

At EY India, I look for problems that keep coming up across my team’s projects. I work alongside the analysts doing the reviews, build tools to take repetitive checks off their plate and refine them as the team uses them.

## Open Source Contributions

**Sarvam AI · [sarvam-mcp #198](https://github.com/sarvamai/sarvam-mcp/pull/198)** · Open

I reproduced a bug where the MCP server counted a missing translation as a success and wrote a blank to the output. My patch validates API responses, keeps completed translations and preserves the original text for unfinished entries. I added 12 regression test cases.

## Tools I built for my team

### Privacy reviews from hours to minutes

With every release, analysts had to answer a familiar question. **Which data fields are new, and which have we already reviewed?**

I built a Python tool that reads network captures, removes duplicate observations and checks them against the existing inventory. Analysts get an Excel report that separates unfamiliar fields for review. A process that took up to 16 hours per build now takes minutes across 9+ mobile and smart TV platforms.

### End-to-end Consent Management Platform (CMP)

I built a multi-tenant platform for managing consent across web, AMP, Android and iOS. Privacy teams can configure regional rules, preview banners and preference centers, and publish approved changes with version history and rollback.

The platform records consent, provides receipts and enforces visitor choices across scripts and embedded content. I also built Playwright checks to catch a subtle failure. A banner can show that someone opted out while tracking cookies remain in the browser.

**Engineering scope** · 148 FastAPI endpoints · 400+ automated tests · Android and iOS SDK modules

## Applied AI · [Enterprise RAG Copilot](https://github.com/dhruv-aswani/enterprise-rag-copilot)

**When should a policy search service decline to answer?**

I built an independent retrieval service using synthetic policies. When I asked who could delete audit logs, it cited the right document but gave me the retention period. The policy never specified deletion rights.

I tested five thresholds. Raising the cutoff from 0.45 to 0.75 prevented three unsupported answers but lost eight correct ones. I kept the default and documented the trade-off so others can reproduce it.

[Read the evaluation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/docs/REFUSAL_STUDY.md) · [Run the API](https://github.com/dhruv-aswani/enterprise-rag-copilot#quickstart) · [Inspect the implementation](https://github.com/dhruv-aswani/enterprise-rag-copilot/blob/main/app/engine.py)

---

Mumbai, India · [LinkedIn](https://www.linkedin.com/in/dhruvaswani) · [Email](mailto:dhruvaswani4@gmail.com)
