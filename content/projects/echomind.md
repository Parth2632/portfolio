---
slug: echomind
sort: 10
status: completed
title: EchoMind
subtitle: Local AI Video & Meeting Assistant
description: Built a fully local, privacy-first meeting assistant that converts video and audio into semantic meeting insights using a RAG pipeline.
repo: https://github.com/Parth2632/EchoMind
tech: 
  - name: 'Python'
    icon: 'simple-icons:python'
  - name: 'Whisper'
    icon: 'lucide:mic'
  - name: 'LangChain'
    icon: 'simple-icons:langchain'
  - name: 'Llama 3'
    icon: 'simple-icons:meta'
  - name: 'ChromaDB'
    icon: 'lucide:database'
category: web
tags: ['AI', 'RAG', 'Meeting Assistant']
image: /images/projects/echomind.png
---

# EchoMind -- Local AI Video & Meeting Assistant

- Built a fully local, privacy-first meeting assistant that converts video and audio into semantic meeting insights using a RAG pipeline powered by Whisper, LangChain, and Llama 3 (via Ollama).
- Cut processing of a 22-minute video from 54 minutes to ~2 minutes by moving from OpenAI Whisper `large-v2` to faster-whisper `tiny` (CTranslate2, INT8) with native PyAV audio streaming, trading some transcription accuracy for speed.
- Designed a semantic RAG layer using HuggingFace embeddings and a ChromaDB vector store with conversational memory for interactive, context-aware Q&A over meeting transcripts.
- Engineered a custom regex-based temporal "time-slicer" to overcome dense-vector retrieval's weakness on chronological queries. Scored 70/80 on a small manual evaluation (8 questions, one recording).
