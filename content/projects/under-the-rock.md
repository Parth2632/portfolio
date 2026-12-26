---
slug: under-the-rock
sort: 2
status: active
title: Under the Rock
subtitle: Daily Indian News Game
description: Seven typed-answer questions a day about Indian news, where every fact links to its source. AI drafts the questions, and code and planted lies check its work.
link: https://parth2632.github.io/Under_The_Rock/
repo: https://github.com/Parth2632/Under_The_Rock
tech:
  - name: 'TypeScript'
    icon: 'simple-icons:typescript'
  - name: 'React'
    icon: 'simple-icons:react'
  - name: 'Python'
    icon: 'simple-icons:python'
  - name: 'FastAPI'
    icon: 'simple-icons:fastapi'
  - name: 'Firestore'
    icon: 'simple-icons:firebase'
  - name: 'Docker'
    icon: 'simple-icons:docker'
category: web
tags: ['LLM Evaluation', 'News', 'Daily Game']
image: /images/projects/under-the-rock.jpg
---

# Under the Rock -- Daily Indian News Game

- Seven questions a day, 30 seconds each, and every fact links to its source. [Play it in your browser](https://parth2632.github.io/Under_The_Rock/), no sign-in needed.
- AI models draft the questions, and code drops any line whose quote is not on the source page.
- A second AI checks the meaning while lies are planted in its work. If it misses one, the whole round is thrown away.
- On 58 labelled lines, the checker judged 54 correctly and accepted none of the 16 false ones. It is a small test, run once.
- A FastAPI and Firestore server adds Google sign-in, streaks and a daily score curve. The game still works when the server is down.
