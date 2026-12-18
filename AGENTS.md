# Codex project instructions

Before editing this project, read `CODEX_HANDOFF.md` and `docs/VERIFICATION.md`.

## Source of truth

- `PiggyEscapeMVP.rbxlx` is the complete Roblox Studio place and the authoritative playable project.
- `PiggyGameServer.server.lua` and `PiggyHUD.client.lua` are readable exports of scripts embedded in that place. If either script changes, synchronize the matching Script or LocalScript in the `.rbxlx` place before calling the change integrated.
- `PiggyHouseEscape-Codex-Ready.zip` is a portable snapshot containing the project, scripts, original brief, notes and Codex instructions.

## Workflow

- Preserve the Traditional Chinese player-facing UI and the first-person PC/mobile support.
- Make reversible changes and save the `.rbxlx` project.
- For game logic, verify in Roblox Studio Play mode and inspect Output. Do not claim the full puzzle is verified until a player collects all four keys, opens matching doors and completes the exit interaction.
- Keep the project-specific conversation notes limited to user requests and implementation facts; do not add unrelated account or browser data.
- Do not add external assets unless their source/license is documented in the project.
