# RayCodes_KimiK2.7Tests

# Kimi K2.6 Web Tests - README Prompt Guide

This project contains specific prompts curated for testing the capabilities of Kimi K2.6, focusing strictly on UI generation, complex reasoning loops, and multi-agent persona simulation.

## Tech Stack
* **Target Model:** Kimi K2.6
* **Environment:** Web Interface / Chat Input

## Steps to Get Project Running
1. Open Kimi K2.6 in your browser.
2. Select one of the test prompts below.
3. Paste the prompt exactly as written into the chat interface.
4. Evaluate the model's response against the stated goals.

---

## 1. The "Napkin Sketch" UI Showdown
**Goal:** Test its "Coding-Driven Design" by turning a messy photo into production-ready UI.

**What to paste into Kimi:**
> (Upload the image generated from the prompt above, then paste this text)
> 
> "Attached is a messy napkin sketch of a SaaS analytics dashboard. Act as an expert frontend engineer. Write a single-file React component using Tailwind CSS that perfectly translates this sketch into a beautiful, modern UI. You must include interactive hover states for the sidebar, a working dark mode toggle, and placeholder animations for the main chart using Framer Motion. Make the design look like a premium enterprise product."

## 2. The "Overthinking" Token Burner
**Goal:** Force Kimi's internal reasoning module into a massive loop by giving it a scheduling paradox.

**What to paste into Kimi:**
> "I need to schedule 5 workers (Alice, Bob, Charlie, Dave, Eve) for a 24/7 continuous shift over 7 days. Apply these strict constraints:
> 
> Alice cannot work if Bob worked the immediately preceding shift.
> 
> Charlie can only work in blocks of hours that are prime numbers.
> 
> Dave demands exactly 13 hours of rest between any of his shifts.
> 
> Eve refuses to work on days ending in 'y' (Monday, Tuesday, etc.) unless she gets double pay, but the budget strictly forbids any double pay.
> Please output a minute-by-minute schedule. I want you to show every single step of your mathematical reasoning, constraint checking, and internal logic before giving the final answer."

## 3. The 300-Agent Swarm Simulator
**Goal:** See how well Kimi handles rapid context-switching and multi-agent debate in a single prompt.

**What to paste into Kimi:**
> "Initialize an internal swarm simulation. You will simultaneously act as four distinct agents: [Product Manager], [Lead Frontend Dev], [UX Designer], and [Marketing Lead]. The goal is to build a new app feature: 'AI-generated interactive video podcasts'.
> For the next 5 turns, have the agents autonomously debate the technical feasibility, user experience, and go-to-market strategy. They must argue and critique each other's ideas without breaking character. After the debate concludes, synthesize their agreements into a single, cohesive Product Requirements Document (PRD)."
