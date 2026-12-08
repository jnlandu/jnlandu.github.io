---
layout: project-detail
title: "ML-ESS, a multi-agent research assistant"
date: 2026-03-28
status: "Prototype"
category: "LLM agents"
technologies: [Python, FastAPI, Llama 3.3, Next.js, Telegram bot]
github: "https://github.com/jnlandu/research-agent"
excerpt: "A multi-agent system that takes a research question and returns a cited, scored report, built in a team at the AIMS RIC Doctoral Training School 2026."
author: "Jeremie Nlandu Mabiala"
---

We built ML-ESS at the AIMS RIC Doctoral Training School 2026, as a team of five with Samuel I. Kargbo, Cecilia Akyeampong, Abigail Nunoo and Lambert Bizimana.

It takes a research question in plain language and returns a structured report with citations. Four agents work in turn. A search agent finds web sources and extracts evidence. A synthesis agent groups the evidence into themes and flags contradictions. A report agent writes the cited report. An evaluator scores it for coverage, faithfulness, hallucination and usefulness.

It runs on a FastAPI backend with a web interface that shows progress live, and it can also be used through a Telegram bot.
