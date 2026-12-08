---
layout: project-detail
title: "Tensor-tensor product toolbox in Python"
date: 2025-09-01
status: "Released"
category: "Numerical linear algebra"
technologies: [Python, PyTorch, Tensors, Kaczmarz methods]
github: "https://github.com/jnlandu/tensor-tensor-toolbox-in-python"
excerpt: "A Python and PyTorch package for linear algebra with third-order tensors under the t-product, with randomized Kaczmarz solvers for tensor linear systems."
author: "Jeremie Nlandu Mabiala"
---

The t-product extends matrix linear algebra to third-order tensors. It is used in imaging, video recovery and other problems with multidimensional data.

This package implements t-product operations in Python and PyTorch. It follows the MATLAB [Tensor-tensor-product-toolbox](https://github.com/canyilu/Tensor-tensor-product-toolbox) by Canyi Lu, adapted to Python, with added functions, and packaged to be easy to install and use. It runs on CPU, CUDA or Apple MPS.

A companion package, [tensor-randomized-kaczmarz-algorithms](https://github.com/jnlandu/tensor-randomized-kaczmarz-algorithms), implements randomized Kaczmarz methods for large, inconsistent tensor linear systems. Both packages support my research on [tensor Kaczmarz methods](https://github.com/jnlandu/tensor-greedy-double-extended-kaczmarz).
