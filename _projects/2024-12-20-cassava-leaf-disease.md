---
layout: project-detail
title: "Cassava leaf disease classification"
date: 2024-12-20
status: "Completed"
category: "Computer vision"
technologies: [Python, PyTorch, CNNs, Transfer learning]
report: "https://github.com/jnlandu/AMMI2024/blob/main/Computer%20Vision/cassava-challenge/teamKO_jeremie_and_tony%204.pdf"
excerpt: "A Kaggle challenge at AMMI to classify cassava leaf diseases from photos, where a fine-tuned EfficientNet-B4 reached 88% test accuracy."
author: "Jeremie Nlandu Mabiala"
---

Cassava is a staple food in much of sub-Saharan Africa, including the DR Congo. Its leaves are often hit by diseases, and spotting them early matters for farmers and for food security.

This was a Kaggle challenge in the computer vision course at AMMI, done with Tony Chisenga. We classified photos of cassava leaves into four disease classes, using 5,656 training images and 3,774 test images.

We compared pretrained models in PyTorch, including ResNet, DenseNet, ResNeXt-101 and EfficientNet-B4. EfficientNet-B4 with an extra linear layer gave the best result, with 88% test accuracy.
