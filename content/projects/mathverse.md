---
slug: mathverse
sort: 5
status: completed
title: MathVerse
subtitle: Adaptive Maths Practice Game
description: Maths practice as boss battles, with questions that adapt to each student and progress reports for parents and teachers. Built in a team of four.
repo: https://github.com/Harshitnegii27/Mathverse-ai_2026-27
tech:
  - name: 'Python'
    icon: 'simple-icons:python'
  - name: 'FastAPI'
    icon: 'simple-icons:fastapi'
  - name: 'React'
    icon: 'simple-icons:react'
  - name: 'TypeScript'
    icon: 'simple-icons:typescript'
  - name: 'MediaPipe'
    icon: 'lucide:scan-face'
category: web
tags: ['Education', 'Adaptive Learning', 'Computer Vision']
image: /images/projects/mathverse.jpg
---

# MathVerse -- Adaptive Maths Practice Game

- Technical lead in a team of four: owned the backend, database, security, server-side gameplay, camera privacy pipeline, testing and CI.
- Questions adapt through Bayesian Knowledge Tracing, which keeps one mastery estimate per student per topic.
- The server generates questions, keeps the answers and awards points, so the client cannot score itself.
- The optional camera estimate runs entirely in the browser with MediaPipe. No image or video is stored or uploaded.
- Covered by 469 backend and 231 frontend tests, run in GitHub Actions on every push.
