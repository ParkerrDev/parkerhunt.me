+++
title = "Qwen4 on 8 GB"
description = "I tested Qwen4-35B-A3B with 8 GB of video memory, 64 GB of system memory and a 131,072-token context."
date = 2026-12-12
weight = 12
[extra]
kind = "LOCAL AI"
card_image = "/imgs/project-cards/opt/qwen4-55879b7e.webp"
repo_url = "https://github.com/ParkerrDev/qwen4-35b-rtx4060-laptop"
tagline = "Running a 35B model on a laptop RTX 4060."
keywords = "qwen4 qwen local models benchmarks strata rtx 4060 laptop gpu inference"
+++

## What fits on a laptop?

I kept the context window fixed and changed when the engine loaded the
vision components and how much text it could reuse from the prompt.
I measured the wait for the first reply separately from the speed of
generating the rest.

## Check the results

The [test data](https://github.com/ParkerrDev/qwen4-35b-rtx4060-laptop/tree/master/results)
includes the individual requests and summaries. You can check the arithmetic
without downloading the model. The [setup notes](https://github.com/ParkerrDev/qwen4-35b-rtx4060-laptop/blob/master/SETUP.md)
cover the model files and settings for running the tests yourself.
