---
name: QA Wolf
problem-areas:
  - ci-cd
  - dev-workflow
ring: hold
ring-reasoning: No free tier; self-serve Platform starts at $50/month billed annually ($65/month billed monthly) for Pup (250 credits/month) with no ongoing free allowance; Coverage as a Service is quoted per scope (Vendr median ~$83K/year); priced and positioned for engineering organizations, not solo side projects.
summary: "AI-native E2E testing platform providing self-serve Playwright/Appium infrastructure or a fully managed service that writes and maintains your entire test suite."
pricing-note: "Pup $50/mo annual ($65/mo monthly, 250 credits); Pack $150/mo annual ($200/mo monthly, 1,500 credits); Enterprise custom; Coverage as a Service quoted per scope"
source: scraped
discovered-via: t3-sponsors
first-seen: 2026-08-31
last-researched: 2026-11-30
managed: auto
homepage: https://www.qawolf.com
pricing: "Pup $50/month billed annually ($65/month billed monthly), 250 credits/month (1 credit per 5-min block of web run time; mobile/desktop = 2 credits per 5-min block); Pack $150/month billed annually ($200/month billed monthly), 1,500 credits/month (adds mobile and desktop, up to 10 parallel runs); Enterprise custom; Coverage as a Service: quoted per scope (Vendr-reported median ~$83K/year). AI is unlimited and unmetered on all plans."
---

# QA Wolf

**What it is:** An AI-native E2E testing platform that provides self-serve Playwright/Appium test infrastructure, or a fully managed service (Coverage as a Service) that writes, runs, and maintains your entire test suite with dedicated QA engineers.

**Problem it solves:** Getting meaningful end-to-end test coverage on web and mobile apps without the multi-month engineering investment to build and maintain the suite yourself.

**When I'd reach for it:**
- Leading an engineering team that needs 80%+ E2E coverage fast and has budget for a managed service
- Running the self-serve Platform when you want Playwright infrastructure without managing runners and parallelization yourself

**When I wouldn't:**
- Building a solo side project — Platform starts at $50/month (annual) or $65/month (monthly) with no ongoing free allowance; Coverage as a Service is team-contract-scale
- When Playwright or Cypress run on CI already covers your needs at no added cost

**Pricing posture:** Pricing model changed in 2026: AI is now unlimited and unmetered; usage is billed in credits per 5-minute block of run time (1 credit/block for web; 2 credits/block for mobile and desktop). Pup ($50/month annual, $65/month monthly) gives 250 credits/month; Pack ($150/month annual, $200/month monthly) gives 1,500 credits/month with mobile/desktop; Enterprise is custom. Coverage as a Service is quoted per scope with no published list price (Vendr median ~$83K/year).

**Reality check:** Reviewers consistently praise execution quality and how quickly QA Wolf achieves high coverage; the main gotcha is knowledge lock-in — when QA Wolf maintains all tests, internal testing expertise atrophies. Renewal pressure is real: mid-size teams without a champion find it hard to justify at renewal on cost alone. QA Wolf now offers an MCP server for integration with Claude Code, Codex, and Cursor. Self-reported eval: QA Wolf 93% vs Claude Code 78% and Codex 74% (vendor-run, treat with appropriate skepticism). Alternatives for smaller teams: open Playwright/Cypress on CI, or Mabl for lighter managed options.

**Links:**
- [Homepage](https://www.qawolf.com)
- [Pricing](https://www.qawolf.com/pricing)

**Last researched:** 2026-11-30
