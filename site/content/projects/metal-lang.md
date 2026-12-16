+++
title = "Metal Lang"
description = "Metal is a systems programming language for AI agents. You specify what a program should do, and Metal searches for code that satisfies those rules."
date = 2026-12-12
updated = 2026-12-15
weight = 2
[extra]
kind = "SYSTEMS LANGUAGE"
now = "Building a language for AI coding agents."
card_image = "/imgs/project-cards/opt/metal-lang-2490db97.webp"
brand_image = "/imgs/project-brand/metal-mark-183f61e9.svg"
website_url = "https://parkerrdev.github.io/metal-lang/"
website_label = "Visit Metal"
repo_url = "https://github.com/ParkerrDev/metal-lang"
tagline = "A language for AI agents, one layer above assembly."
keywords = "metal-lang metallang kern sloplang compiler proofs program synthesis native linux arm64 wasm webassembly"
+++

## What does the proof actually prove?

Ask an agent to keep a battery reading between 0% and 100%. Suppose
its code caps the reading at 99%. Every result is in range, so the
range check passes even though a full battery reads 99%.

In the [interactive proof](https://parkerrdev.github.io/metal-lang/#example),
set the upper limit to **99**. Switch from **Range** to **Exact spec**.
Now the rule also says that valid inputs must stay unchanged. Metal shows
which input breaks that rule.

## From rules to a program

I’m building Metal so an agent can search for an implementation, check it
against a specification and compile it to native code or WebAssembly.
The [benchmarks](https://parkerrdev.github.io/metal-lang/#compare) compare
programs on the same tasks. The [project status](https://parkerrdev.github.io/metal-lang/status.html)
tracks the checks the compiler passes today.
