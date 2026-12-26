---
slug: frictionlabs
sort: 1
status: in-progress
title: FrictionLabs
subtitle: AI Personas That Usability-Test Websites
description: Give it a URL, a goal and an audience. AI personas try to complete the goal in a real browser and report where they get stuck, with screenshots as evidence.
repo: https://github.com/Parth2632/frictionlabs
tech:
  - name: 'Python'
    icon: 'simple-icons:python'
  - name: 'LangGraph'
    icon: 'simple-icons:langgraph'
  - name: 'FastAPI'
    icon: 'simple-icons:fastapi'
  - name: 'Playwright'
    icon: 'lucide:mouse-pointer-click'
  - name: 'PostgreSQL'
    icon: 'simple-icons:postgresql'
  - name: 'React'
    icon: 'simple-icons:react'
category: web
tags: ['AI Agents', 'LLM Evaluation', 'Usability Testing']
image: /images/projects/frictionlabs.png
---

# FrictionLabs -- AI Personas That Usability-Test Websites

- Built a LangGraph agent that drives a real browser through Playwright, choosing only from a fixed, validated set of actions.
- Used rule-based detectors on what actually happened at each step, because small models rarely admit they are confused. Findings that rest on the model's judgement are labelled.
- Measured it against demo sites with planted bugs: a 7B local model plus rule-based checks found 13 of 18 (middle of three runs), with no false alarms on a clean site. On two other demo sites it found 3 of 8.
- Used PostgreSQL as the job queue with `FOR UPDATE SKIP LOCKED`, and streamed each step live to a React dashboard.
- Runs on Groq or a local Ollama model, with 260+ backend tests run in GitHub Actions on every push.
