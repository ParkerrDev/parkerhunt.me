+++
title = "Modrix"
description = "A cross-platform mod manager with a desktop app, terminal interface and command line tools for Linux, Windows and macOS."
date = 2026-12-12
weight = 15
[extra]
kind = "MOD MANAGER"
card_image = "/imgs/project-cards/opt/modrix-e181c350.webp"
brand_image = "/imgs/project-brand/modrix-mark-1aae84db.webp"
repo_url = "https://github.com/ParkerrDev/Modrix"
tagline = "See which mod wins a file conflict before changing the game."
keywords = "nexus games mods modding rust linux macos windows"
+++

## Before you deploy

Two mods can replace the same file. Modrix builds a map of the game
directory from the enabled mods, shows the conflicts and lets you change
the load order before it writes anything.

## After you deploy

Modrix can check the installed files against the plan and undo a deployment.
Profiles keep different sets of mods for the same game. The desktop app,
terminal interface and command line all use the same engine.
