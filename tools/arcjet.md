---
name: Arcjet
problem-areas: [security, ai-agent-infra]
ring: assess
ring-reasoning: "A free tier with 10,000 requests/month (hard cap) and self-serve Individual plan at $25/month make it easy to try; docs are written for individual developers, and the SDK proves its value on a single small app."
summary: "Developer-first security SDK that runs inline in your application code, providing rate limiting, bot detection, WAF, email validation, and AI prompt-injection protection."
source: scraped
discovered-via: https://t3.gg/sponsors
first-seen: 2026-05-21
last-researched: 2026-12-14
managed: auto
homepage: https://arcjet.com
pricing: https://arcjet.com/pricing
---

# Arcjet

**What it is:** A developer-first security SDK that runs inline in your application code, providing rate limiting, bot detection, a WAF, email validation, PII detection, and AI prompt-injection protection.

**Problem it solves:** Lets a solo developer add rate limits, signup spam protection, and AI-endpoint cost controls as plain rules in their route handlers, instead of configuring a separate WAF console or proxy.

**When I'd reach for it:**

- An AI feature whose token costs need a per-user budget and protection from automated abuse.
- A signup or trial flow getting hit by bots and disposable-email spam.
- A JavaScript, TypeScript, or Python app where security rules should live in code and ship through normal code review.

**When I wouldn't:**

- A pure hobby project where any paid security spend is hard to justify.
- A legacy or non-JS/Python stack, since Arcjet only has SDKs for modern JS/TS and Python frameworks.

**Pricing posture:** Free tier (after a 15-day trial): 10,000 requests/month as a hard cap with no overage billing. Individual: $25/month per app (1 team member, 24-hour log retention, $0.50/M web requests above free, $50/M agent requests). Startup: $299/month (more team members, 30-day log retention). Enterprise: custom. The free-tier hard cap means no surprise bills, but 10K requests is tight for real production traffic.

**Reality check:** Arcjet's rules-as-code model remains its standout trait: security logic lives in your codebase alongside the routes it protects, with DRY_RUN mode for safe testing and a local WebAssembly engine that fails open (a service outage will not block your traffic). An MCP server for remote rule configuration was added in 2026. The main limitations are still language coverage (JS/TS and Python only) and the pricing tier gap: the free hard-cap at 10K requests is a demo, while Startup jumps to $299/month. G2 reviewers rate setup as requiring integration work, but integration is by design — rules belong in your code, not a separate dashboard.

**Links:** [Homepage](https://arcjet.com) and [Pricing](https://arcjet.com/pricing)

**Last researched:** 2026-12-14
