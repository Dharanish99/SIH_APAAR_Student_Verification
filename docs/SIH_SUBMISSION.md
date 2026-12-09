# Smart India Hackathon 2026 submission

**Project:** SetuTrace · **Team:** CodeRed Dominators · **Problem statement:** SIH26263 · **Theme:** Smart Automation · **Category:** Software

The submission deck identifies the challenge as “APAAR ID-Based Student Data Management and Verification Platform for AICTE-Approved Institutions.” SetuTrace proposes a reporting and correction layer alongside existing institutional systems. It connects reported values to their source and gives students a way to raise discrepancies for documented institution review.

[Problem brief](problem-brief.md) · [Solution report](solution-report.md) · [Team attribution](../TEAM.md)

## Submitted architecture

Slide 3 of the team's submitted idea deck outlines source integration, validation, correction, and reporting. The FastAPI, PostgreSQL, MongoDB, Redis, and cloud components on that slide describe the proposal. The runnable prototype implements a scoped workflow with React, TypeScript, Vite, Node 24, Express, and SQLite. APAAR/NAD responses and policy approvals are simulated.

![SIH submission slide 3 showing the proposed architecture, from data collection through review and reporting](assets/sih-2026-technical-approach.png)

## Prototype and research evidence

| Evidence | What to look for |
|---|---|
| [Prototype source and setup](https://github.com/Dharanish99/SIH_Project_Prototype) | Open the screenshot walkthrough or run the demo locally. The seeded correction changes the fictional CSE count from 7/6 to 6/6 while retaining the previous source revision. |
| [Hosted prototype](https://setutrace-sih.vercel.app/) | The hosted demo opens directly to the synthetic institution workspace. The source repository holds the screenshots and local setup. |
| [Synthetic research reproduction](../research/dharanish/experiments/README.md) | The model experiment uses fictional records and records reproducible checks separately from application validation. See the [results](../research/dharanish/experiments/reproduction-results.json). |

Submission references include the problem and proposed workflow on slides 1–2, the architecture on slide 3, and the team's research references on slide 6.
