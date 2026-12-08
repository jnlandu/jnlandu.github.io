---
layout: project-detail
title: "From Congolese Sign Language to Lingala"
date: 2026-11-03
status: "Planning"
category: "Vision/NLP"
technologies: [Python, MediaPipe, Transformers, LLMs, Text-to-speech]
github: "#"
excerpt: "A phone app that recognizes Congolese Sign Language (LSC) from the camera and turns it into fluent Lingala and French, with optional Lingala speech."
author: "Jeremie Nlandu Mabiala"
---

Deaf people in the DR Congo use Congolese Sign Language (Langue des Signes Congolaise, LSC). Few hearing people understand it.

This project aims to recognize LSC signs from a phone camera and turn them into a fluent sentence in Lingala and French. The sentence can also be spoken aloud in Lingala.

The model tracks hand, face and body points instead of raw video, so it can work with little data and run on a phone. LSC is close to American Sign Language, so the model can first learn from public ASL datasets and then be finetuned on LSC. The first vocabulary will cover clinic visits.

The project is at the planning stage. Data will be collected with Deaf signers in Kinshasa, with their consent and fair pay.
