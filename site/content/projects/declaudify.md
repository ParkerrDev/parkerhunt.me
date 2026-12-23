+++
title = "declaudify"
description = "A command line tool for finding automated co-author trailers in a repository and checking how a history rewrite would change its commits."
date = 2026-12-12
weight = 22
[extra]
kind = "GIT UTILITY"
card_image = "/imgs/project-cards/opt/declaudify-6b5d1960.webp"
hide_on_home = true
repo_url = "https://github.com/ParkerrDev/declaudify"
tagline = "Preview and remove automated co-author credits in Git history."
keywords = "git github history commits terminal cli"
+++

## Checking the result

A commit message and the contributor list on a repository’s home page
can tell different stories. I built declaudify to find automated
co-author trailers, rewrite the affected commits and check the result
on GitHub.

A dry run works on a local clone and shows what would change. Publishing
the rewrite changes commit IDs, so collaborators need to coordinate
before anyone replaces the shared history.
