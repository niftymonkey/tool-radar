---
name: Blacksmith
problem-areas: [ci-cd]
ring: assess
ring-reasoning: "A 3,000-free-minute monthly tier, pure usage billing, and a one-line drop-in swap make it easy to evaluate solo; not yet tried personally, so it cannot be promoted past assess."
summary: "Drop-in replacement for GitHub Actions runners that runs your existing workflows on bare-metal gaming CPUs with co-located caching; raised $66M Series C at a $1B valuation in October 2026."
source: scraped
discovered-via: https://t3.gg/sponsors
first-seen: 2026-05-21
last-researched: 2026-12-14
managed: auto
homepage: https://blacksmith.sh
pricing: https://blacksmith.sh/pricing
---

# Blacksmith

**What it is:** A drop-in replacement for GitHub Actions runners that runs your existing workflows on bare-metal gaming CPUs with co-located caching and persistent Docker layers.

**Problem it solves:** Cuts the time you spend staring at slow CI on a side project, swapping one `runs-on` label for faster hardware, cheaper minutes, and better build observability without any migration.

**When I'd reach for it:**

- A repo where GitHub Actions runs feel sluggish and the slow loop is breaking flow.
- Docker-heavy CI that rebuilds layers from a cold cache on every push.
- Wanting log search, flaky-test analytics, and SSH-into-job debugging that stock GitHub runners do not give you.

**When I wouldn't:**

- A project not on GitHub Actions, since it supports nothing else.
- Needing GPU runners as a hard requirement, since Blacksmith focuses on Linux x64/ARM, Windows, and macOS.

**Pricing posture:** No per-seat fees. Every plan includes 3,000 free minutes per month, then pay-as-you-go: Ubuntu ARM $0.0025/min (75% per-job savings vs GitHub, assuming ~2× faster runs), Ubuntu x64 $0.004/min (67%), Windows x64 $0.008/min (60%), macOS M4 $0.08/min (35% per minute vs GitHub M1). The Ubuntu and Windows savings percentages include the runtime-reduction assumption Blacksmith markets (jobs complete faster, so fewer minutes are billed per job); the macOS 35% is a per-minute rate comparison only. Docker layer caching and sticky disks are $0.50/GB/month add-ons. Static IPs are $100/IP/month. Enterprise pricing via sales.

**Reality check:** Blacksmith raised $66M at a $1 billion valuation in October 2026 (Series C led by Sequoia), making it a unicorn. The company reports 90M+ weekly CI jobs and 17x ARR growth since January 2026. macOS M4 runners are new in 2026. Reviews back the speed and observability claims, with caveats: GitHub Actions only, Docker acceleration needs Blacksmith-specific actions, and per-minute billing plus separate cache-storage charges make costs harder to predict than a flat plan. Running CI on third-party infrastructure also means trusting them with your secrets and source.

**Links:** [Homepage](https://blacksmith.sh) and [Pricing](https://blacksmith.sh/pricing)

**Last researched:** 2026-12-14
