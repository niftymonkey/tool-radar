---
name: Clerk
problem-areas: [auth, ui-components]
ring: assess
ring-reasoning: "Free up to 50K monthly retained users (since February 2026) with self-serve signup and a $25/month Pro tier, docs aimed squarely at individual developers, and value obvious at small scale."
summary: "Hosted authentication and user management service with drop-in React UI components for sign-in, profiles, and organization switching."
source: scraped
discovered-via: https://t3.gg/sponsors
first-seen: 2026-05-21
last-researched: 2026-12-14
managed: auto
homepage: https://clerk.com
pricing: https://clerk.com/pricing
---

# Clerk

**What it is:** A hosted authentication and user management service that ships drop-in React UI components for sign-in, profiles, and organization switching alongside backend session handling.

**Problem it solves:** Gets production-grade auth (social login, magic links, MFA, org and team management) working in a Next.js or React side project in under an hour, with no login forms to design or session logic to write.

**When I'd reach for it:**

- A Next.js or React side project that needs polished auth shipped this weekend.
- A B2C or small-team app where pre-built profile and organization UI saves real days of work.

**When I wouldn't:**

- A project with EU data residency or GDPR sensitivity, since Clerk stores user data in the US only with no self-hosting.
- An app expecting to blow well past 50K MRU, where $0.02 per extra user adds up fast.

**Pricing posture:** Hobby plan is free up to 50K monthly retained users (MRU) per app, no credit card required, 3 dashboard seats — Clerk bills MRU (users who return at least one day after signing up), a narrower unit than the MAU most competitors meter. Pro is $25/month (or $20/month billed annually), adds MFA and branding removal, then $0.02 per user above 50K in the 50K–100K band. Business is $300/month. Directory Sync connections become billable starting January 1, 2027: connections 2–15 at $75/month each, connections 16–100 at $60/month each (1 connection included on paid plans).

**Reality check:** Reviewers love the developer experience but warn it is a thin foundation: US-only data residency, no self-hosting, and Clerk has changed pricing twice in three years (most recently February 2026, when the free tier jumped from 10K to 50K MRU). The MRU vs. MAU distinction means your free headroom may be less than it appears if users are more active than average. Some teams now recommend Better Auth or Supabase Auth for new SaaS to keep the user table in their own database and avoid vendor dependency. The upcoming January 2027 Directory Sync billing change is worth noting for apps with enterprise SSO needs.

**Links:** [Homepage](https://clerk.com) and [Pricing](https://clerk.com/pricing)

**Last researched:** 2026-12-14
