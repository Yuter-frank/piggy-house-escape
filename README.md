# Piggy House Escape

Roblox Studio horror escape project. This repository contains the editable place, extracted Lua source, original brief, and task notes.

## Direct downloads

- [Download the editable Roblox Studio place (.rbxlx)](https://github.com/Yuter-frank/piggy-house-escape/raw/refs/heads/main/PiggyEscapeMVP.rbxlx)
- [Download all project materials (.zip)](https://github.com/Yuter-frank/piggy-house-escape/raw/refs/heads/main/PiggyHouseEscape-Download.zip)

This repository is private, so GitHub sign-in is required to download these files.

## Open in Roblox Studio

1. Download PiggyEscapeMVP.rbxlx or the complete ZIP archive.
2. Open Roblox Studio and choose File → Open from File, then select the .rbxlx file.
3. Press Play to test. The project was checked in iPhone XR device simulation; use Test → Device to inspect other screen sizes.

The .rbxlx file is the complete editable place. The files named PiggyGameServer.server.lua and PiggyHUD.client.lua are readable exports of scripts embedded in the place. Editing these .lua files alone does not patch the place automatically.

## Features

- Animated start overlay and three-page Traditional Chinese gameplay guide.
- First-person camera, PC/mobile controls, sprint stamina, flashlight battery/recharge, timer and key HUD.
- Four colored key prompts, matching doors, escape requirement, shared team key state and replay reset.
- Piggy pathfinding pursuit, proximity warning, escape house map, lighting details, and responsive UI.

## Files

- PiggyEscapeMVP.rbxlx — editable Roblox Studio project.
- PiggyGameServer.server.lua — server game flow, keys, doors, escape, timer, Piggy AI.
- PiggyHUD.client.lua — opening animation, guide, controls, HUD and responsive UI.
- Google-ncr-url.pptx — original supplied brief.
- CONVERSATION.md — task conversation excerpts and implementation summary.
- VERIFICATION.md — checks performed and remaining end-to-end check.
- PiggyHouseEscape-Download.zip — all project materials in one downloadable archive.
