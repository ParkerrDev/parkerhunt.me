+++
title = "Windscribe for NixOS"
description = "An unofficial repackaging of the Windscribe VPN client for NixOS, with a graphical client and a headless option."
date = 2026-12-12
weight = 23
[extra]
kind = "LINUX PACKAGE"
card_image = "/imgs/project-cards/opt/windscribe-72452f8a.webp"
hide_on_home = true
repo_url = "https://github.com/ParkerrDev/nixpkgs-windscribe"
tagline = "A NixOS package for Windscribe on desktops and servers."
keywords = "vpn linux nixos nixpkgs desktop server"
+++

## One package, two ways to use it

I wanted to install Windscribe alongside the rest of my NixOS configuration.
This package takes the upstream Debian build and lays out its files for
NixOS. It includes the Qt desktop client and a headless build for servers.

The [setup guide](https://github.com/ParkerrDev/nixpkgs-windscribe#install)
shows how to add the flake and enable the module. The project covers
packaging and integration. Windscribe develops the VPN client.
