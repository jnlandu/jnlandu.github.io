---
layout: project-detail
title: "Pivot pre-finetuning for English–Kikongo translation"
date: 2026-09-13
status: "In progress"
category: "NLP/Machine translation"
technologies: [Python, PyTorch, Hugging Face Transformers, Seq2seq models]
github: "#"
excerpt: "A replication and extension of pivot pre-finetuning for low-resource machine translation, moved from Kikamba in Kenya to Kikongo in the Congo Basin."
author: "Jeremie Nlandu Mabiala"
---

Pivot pre-finetuning first trains a multilingual model on a related, better-resourced language, then finetunes it on the few pairs available for the target language. A study on Kikamba found that a related language helped more than a cleaner but unrelated one.

This project tests that claim for English to Kikongo. The setting is a harder test. French is the official language of the DR Congo and a major source of loanwords, so it is a much stronger control than in Kenya. Kikongo also has many neighbours with different resource levels, such as Lingala, Luba-Kasai, Swahili and Sango. Sango is close geographically but not related, so it separates "related" from "nearby".

The first experiment uses Lingala as the pivot, with English–Lingala pairs that I reviewed by hand.
