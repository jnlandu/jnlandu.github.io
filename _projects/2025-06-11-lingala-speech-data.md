---
layout: project-detail
title: "Lingala speech data for speech-to-text"
date: 2025-06-11
status: "Data collection"
category: "Speech/NLP"
technologies: [Python, Web scraping, ASR data]
github: "https://github.com/jnlandu/lingala-stt"
excerpt: "A catalogue of Lingala broadcast news audio, and the scraper used to collect it, as a first step towards Lingala speech recognition."
author: "Jeremie Nlandu Mabiala"
---

Lingala is spoken by tens of millions of people in the DR Congo and the Republic of the Congo, but there is very little open speech data for it.

This project collects Lingala radio news bulletins from Radio Okapi and catalogues them for transcription. The repository holds a manifest of the bulletins, with dates, durations and checksums, and the scraper that rebuilds the audio locally. The audio itself is not redistributed, as it belongs to Radio Okapi.

The next steps are transcription, segmentation and a first speech recognition model. The data is also part of [lingala-nlp-datasets](https://github.com/jnlandu/lingala-nlp-datasets), with an English–Lingala parallel corpus and Lingala proverbs.
