---
title: "The Stack I Use for Every New SaaS in 2024"
description: "Python + FastAPI + React + PostgreSQL. How to build profitable SaaS with boring technology and deploy in under a week."
date: 2024-01-10
draft: false
tags: ["engineering", "saas", "infrastructure"]
---

After building multiple SaaS products, I've settled on a stack that lets me go from idea to deployed MVP in under a week. Here's what I use and why.

## The Stack

**Backend:** Python + FastAPI. Async by default, Pydantic for validation, type hints everywhere. I stopped debating frameworks — FastAPI gives me speed and correctness without the overhead.

**Database:** PostgreSQL. Always. It handles JSON, full-text search, and scales further than any SaaS I've built needs. Redis for caching and queues when needed.

**Frontend:** React + TypeScript + Tailwind. Next.js if I need SSR. Otherwise, a simple Vite setup. No CSS-in-JS. No state management library until I actually need one.

**Infrastructure:** DigitalOcean. App Platform for simple deploys, Droplets when I need control. Docker for local dev parity.

**Auth:** Roll my own with JWTs for simple apps. Auth0 or Clerk when I need social login or enterprise SSO.

## Why This Stack

Three reasons:

1. **I know it cold.** Speed comes from familiarity, not novelty.
2. **It scales to profitability.** None of these choices become bottlenecks before $1M ARR.
3. **Hiring is easy.** Python and React developers are everywhere.

## What I Explicitly Avoid

- GraphQL (REST is fine for 95% of SaaS)
- Microservices (monolith until forced otherwise)
- Kubernetes (overkill until you have a team to manage it)
- New frameworks (novelty is a trap)

## The Point

Your stack doesn't matter as much as you think. Pick boring technology. Ship fast. Iterate based on real users. The best stack is the one you can build with quickly and maintain alone.
