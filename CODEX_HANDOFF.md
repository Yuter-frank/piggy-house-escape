# Codex handoff: Piggy House Escape

## What this is

A Roblox Studio first-person escape game. The player searches a house for red, blue, green and yellow keys, opens matching locked doors, avoids Piggy and reaches the exit. PC and mobile controls are included.

## Open on a new computer

1. Sign in to the GitHub account that has access to the private repository: https://github.com/Yuter-frank/piggy-house-escape
2. Clone the repository, or download `PiggyHouseEscape-Codex-Ready.zip` from the README and extract it.
3. Open the extracted repository folder as the Codex workspace. Codex should read `AGENTS.md` and this handoff file.
4. Install/open Roblox Studio, then open `PiggyEscapeMVP.rbxlx` with **File → Open from File**.
5. Press **Play**. Use **Test → Device** to inspect mobile layouts.

## Project files

- `PiggyEscapeMVP.rbxlx` — complete editable and playable Roblox place; use this as the authority for the actual experience.
- `PiggyGameServer.server.lua` — server source export: round state, keys, matching doors, exit, timer, shared key state and Piggy pathfinding.
- `PiggyHUD.client.lua` — client source export: first-person setup, animated intro, three-page guide, responsive HUD, flashlight and sprint controls.
- `Google-ncr-url.pptx` — user-provided original brief.
- `CONVERSATION.md` — project-related user requests and implementation summary.
- `VERIFICATION.md` — checks run and remaining test work.

The Lua files are exports for review and continuation. Editing them alone does not update the embedded scripts inside the `.rbxlx`; synchronize changes into the place before considering them integrated.

## Current state

- The place opens in Roblox Studio and starts in iPhone XR device simulation.
- The start overlay, animated title/card, three help pages, start action, timer, mobile HUD, flashlight and sprint controls were checked in Studio.
- The last startup check showed no script errors in Output.
- The full key → matching door → exit playthrough remains unverified. A scripted ProximityPrompt attempt did not collect the red key. Run that interaction manually before describing the full puzzle as proven.

## Recommended next task

Start a fresh Play session, walk to the red key using the on-screen joystick or keyboard, activate its prompt, and confirm the HUD marks it. Repeat for all keys, unlock matching doors, then escape. Fix any prompt or navigation issue found, update both the embedded place and source exports, and revise `docs/VERIFICATION.md` with the observed outcome.
