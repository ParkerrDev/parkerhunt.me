+++
title = "Kern"
description = "An experimental systems language for Linux. I wrote the compiler and runtime in assembly for x86-64 and AArch64."
date = 2026-12-12
weight = 2
[extra]
kind = "SYSTEMS LANGUAGE"
card_image = "/imgs/project-cards/opt/kern-695de040.webp"
brand_image = "/imgs/project-brand/kern-mark-1098884a.webp"
website_url = "https://parkerrdev.github.io/kern"
repo_url = "https://github.com/ParkerrDev/kern"
tagline = "A compiler that checks your claims before it writes a binary."
keywords = "assembly language compiler proofs programming linux arm64"
+++

## Try to break it

Take a function that clamps a number between 0 and 100. I want to know whether
there is *any* input that takes the result outside that range. In Kern I can
put that claim next to the function.

In the [interactive example](https://parkerrdev.github.io/kern/#example),
change what the function returns above the upper limit. A counterexample
shows the input that breaks the rule. The compiler stops before writing an
executable.

## From source to Linux

Kern writes a position-independent ELF file directly. The executable runs
without a dynamic loader or a solver. The [acceptance ledger](https://parkerrdev.github.io/kern/status.html)
tracks which checks pass and where the language still has limits.
