---
name: Bolt.new
problem-areas: [ai-coding-agents, hosting-deploy, dev-workflow]
ring: assess
ring-reasoning: "A real free tier and a $25 Pro plan with self-serve signup make it cheap to try, but a documented low success rate on complex apps and insecure backend defaults mean it cannot be trusted past prototypes."
summary: "In-browser AI full-stack app builder by StackBlitz that generates, runs, and deploys web apps from prompts inside WebContainers; Bolt Cloud adds databases, auth, and edge functions."
source: scraped
discovered-via: https://t3.gg/sponsors
first-seen: 2026-05-21
last-researched: 2026-12-14
managed: auto
homepage: https://bolt.new
pricing: https://bolt.new/pricing
---

# Bolt.new

**What it is:** An in-browser AI full-stack app builder by StackBlitz that generates, runs, and deploys web apps from natural-language prompts inside WebContainers, with no local setup. Bolt Cloud (built with Netlify and Supabase) adds built-in databases, auth, file storage, serverless functions, and hosting at a .bolt.host domain.

**Problem it solves:** Turns a side-project idea into a clickable, deployed full-stack web app in an afternoon, with no terminal, IDE, or DevOps work.

**When I'd reach for it:**

- Spinning up an investor demo or user-testing prototype where speed to a working build is the whole point.
- Validating a project idea before committing real engineering time, while it stays under roughly 10K lines.
- Building an internal tool or dashboard for a handful of known users without enterprise security needs.

**When I wouldn't:**

- Anything with paying users, payments, or regulated data, where the generated backend still needs a hardening pass first.
- Long-running projects past initial validation, where token-based pricing inverts and every fix costs tokens.

**Pricing posture:** Free tier with 1M monthly tokens (300K daily cap), public and private projects, tokens do not roll over. Pro is $25/month with 10M tokens, no daily limit, and tokens roll over for up to two months. Teams is $30/month per paid seat. Yearly billing saves up to 28%.

**Reality check:** Bolt Cloud adds legitimate backend infrastructure (Netlify hosting, Supabase databases and auth), narrowing the gap to production-grade tools. However, practitioners still report a quality cliff: the AI hallucinates signatures, regenerates working code, and projects lack rollback for database state. Security concerns persist — generated apps can ship with weak auth rules or exposed keys without a review pass. Token consumption is unpredictable and cost-spirals remain the top churn reason. Treat it as an excellent prototyper; evaluate Bolt Cloud's backend for production use case by case with a security review.

**Links:** [Homepage](https://bolt.new) and [Pricing](https://bolt.new/pricing)

**Last researched:** 2026-12-14
