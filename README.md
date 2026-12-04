# roblox-skills

![roblox-skills: game UI, effects, icons and a loading screen from the examples in these skills](docs/banner.png)

Agent skills for building Roblox games with an AI agent, from [RoDesigner](https://rodesigner.com/?utm_source=roblox-skills&utm_medium=readme&utm_campaign=github): made and tested in Claude Code, and loadable in Codex. They cover the whole path from planning interview to release, with what we learned shipping test games.

## Install

Skills only load their full text when a task needs them, so keeping every skill installed costs little.

In Claude Code:

```
/plugin marketplace add RoDesignerAI/roblox-skills
/plugin install roblox-skills@roblox-skills
```

Without the plugin system, copy `plugins/roblox-skills/skills/*` into `~/.claude/skills/`. Use one way, not both: a manual copy plus the plugin gives every skill twice (`roblox-pitfalls` and `roblox-skills:roblox-pitfalls`).

Check the install with files, then restart Claude Code so new skills show up:

```bash
claude plugin list                          # roblox-skills@roblox-skills enabled
```

Skills load on their own when the task matches their description. To update, run `/plugin marketplace update roblox-skills`.

In Codex, copy the skill folders into `~/.agents/skills/` (all projects) or a project's `.agents/skills/`, then restart Codex:

```bash
git clone https://github.com/RoDesignerAI/roblox-skills
mkdir -p ~/.agents/skills
cp -R roblox-skills/plugins/roblox-skills/skills/* ~/.agents/skills/
```

Codex picks a skill from its `description`; to be sure, name it: `$roblox-game-pipeline I'm making a Roblox game`. To update, `git pull` and copy again. The skill format matches the Codex loader (checked against the Codex source, 2026-11-11), but we build and test in Claude Code: setup steps written for Claude Code have a Codex line where one is needed (MCP servers below), and a few workflow notes about subagents and plugins still name Claude Code tools.

## Starting a game

- Mention Roblox in the first message: "I'm making a Roblox game, what do you think of a gym tycoon?" loads `roblox-game-pipeline` and `roblox-market-research`. Without the word Roblox, a generic brainstorming skill may answer instead.
- `/roblox-game-pipeline` always works.
- After the first session, intake writes a project `CLAUDE.md` (Codex: `AGENTS.md`) whose first line marks the folder as a Roblox project, so "I'm making a game" alone is enough there.
- The first step is a tool check: the agent shows which tools are connected, says what each one unlocks, sets up the required ones with you, and lets you skip optional ones.
- When the plan is done, the agent asks what to see first: a core-fun prototype to playtest, concept images, a concept trailer, or straight to the full build.

## Skills

| Skill | Use it for |
|---|---|
| `roblox-game-pipeline` | Run first: staged game-development workflow (tool check, vision, live-market and platform-fit advice, style board with eight reference lane cards, four basic UI style cards and a Studio UI mockup script, cinematics and small decisions as decision cards, choice of auto/staged and solo/subagents, plan, build loop with evidence, release) |
| `roblox-market-research` | Judge an idea against the live market: trending and rising charts, keyword competition, competitor teardown, hit decay curves, and a catalog of sites and public APIs for Roblox charts and keywords. `scripts/market.py` needs only Python 3 |
| `roblox-combat-tools` | Weapons and Tools, hit detection, server validation, lag compensation and Server Authority caveats |
| `roblox-match-flow` | Rounds, lobbies, matchmaking and teleports, reserved servers, leaderboards, AFK and shutdown handling |
| `roblox-cinematics` | Whether and how to add intros, boss reveals and unlock moments: questions, budgets, shot list, skip and restore rules, testing through Studio MCP |
| `roblox-data-saves` | Player saves: what to store, DataStore layout, session lock, retries, schema versions and migrations, test cases, limits, deletion rules |
| `roblox-bots-npcs` | NPCs, enemies, allies and bot fill so a solo player never waits in an empty server: pathfinding, state machines, server cost, tests |
| `roblox-feel-audio-vfx` | Game feel: feedback map, particle and effect budgets, lighting and atmosphere, mobile checklist |
| `roblox-audio` | Game audio: event sound map with stable ids, mix and starting volumes, buses and ducking (Audio API), loops and music, Sound vs AudioPlayer, phone budgets, Creator Store sourcing and rights, measuring in Studio |
| `roblox-fun-effects` | Make effects fun, not only working: fun card, rarity tier ladder, roll and hatch reveal beats, auras and status others see, announcements and clip sharing, mutations, hit stop and finishers, odds and flashing guard rails |
| `roblox-character-design` | How characters, creatures, enemies, robots and towers look: silhouette at play distance, size against the avatar, menace or cute, role and tier by shape, one style across a roster, parts for animation, crowd and boss budgets, tool bake-off |
| `roblox-character-motion` | Custom character motions (exercise loops, sitting, interactions, emotes): which authoring path, contact-first solve and bake (tested push-up baker), runtime IK, upload for live servers, measuring contacts |
| `roblox-project-intake` | Run first: tool check (Studio, Studio MCP and git required; Script Sync or Rojo, Blender MCP, Open Cloud key optional) with step-by-step setup from the live docs, interview about the game, audience and art sources, writes `docs/brief.md` and a project `CLAUDE.md` |
| `roblox-engine-2026` | Current engine rules: task scheduler, deferred events, Parallel Luau, types, flex layouts and UI styling, Input Action System, streaming, memory budgets, remote security and server-side exploit detection, Server Authority, platform chat change, status board of betas and rollouts |
| `roblox-dev-workflow` | Idea to live ops in 9 phases, project layout, and which tool makes each asset (Cube, procedural models, Blender, Creator Store) |
| `roblox-studio-ai-tools` | Built-in Studio MCP server (setup, full tool map), Assistant (Planning Mode, skills, BYOK), generation commands, headless Luau |
| `roblox-design-and-launch` | Core loops, prototyping, onboarding, monetization and DevEx, content maturity and age rules, AI rules, icon/thumbnail and publish checklist, localization setup. `scripts/l10n_sync.py` pushes UI text to the translation table |
| `roblox-launch-benchmarks` | Pre-launch checklist with values measured from live top-chart games: thumbnails, description length, players per server, game pass count and prices, like ratio. Refresh scripts in the skill's `scripts/` |
| `roblox-release-automation` | What an agent can automate in a release (Open Cloud publish, server restart, passes, products, config) vs what the user must do (create game, maturity questionnaire, icon, thumbnails, public release), API key scopes per step, and what to ask when a permission is missing |
| `roblox-pitfalls` | Field notes: Open Cloud publish 409, Studio vs live asset loading, Creator Store 403, testing through Studio MCP with bot scenarios, Roblox Cube mesh generation, teleport/DataStore/light/texture/terrain limits |
| `roblox-blender-export` | Blender meshes into Studio: scale, pivot, axis, FBX export call, palette textures, triangle budgets, upload |
| `roblox-store-art-pack` | Any genre: Creator Store picks and quarantine, map composition check, game icon and thumbnails. Bright world palette for simulator/tycoon games |
| `roblox-ui-typography` | Fonts and text for any genre: built-in and Creator Store fonts (no uploads), display and body pair per genre, phone readability, stroke and text performance, numbers, fonts for Korean and other languages |
| `roblox-ui-mobile` | Phone-first UI for any genre: which Device Simulator presets to test on and why (player share, real safe frames), build order, HUD around the touch controls, how panels open (size, dim or blur, which HUD stays, close, grid, timing) with a tested PanelStage module, keyboard, tablet and desktop differences |
| `roblox-ui-layout` | Any genre: one placement and size standard for phone, tablet, desktop and console, with Roblox's reserved zones in px (top bar, thumbstick, jump, hotbar, chat), insets, scaling, touch and text floors, TV-safe area and a device check script |
| `roblox-ui-genre-studs` | Simulator/tycoon games only: stud-style UI with outlines, lips, gradients, HUD zones, motion |
| `roblox-ui-genre-scifi` | Sci-fi, military, tower defense and shooter UI without uploads: cut-corner glass panels, hazard stripes, segmented wave bars (tested script), store frame art vs primitives, look check against the mockup |

## Works best with

- Roblox Studio MCP: easiest is the official plugin (`/plugin`, search **Roblox Studio**, then ask "Get me set up with Roblox Studio"). Manual: Studio Assistant > ... > Settings > MCP Servers > Enable Studio as MCP server, then Quick connect > Claude Code, or register it by hand. macOS: `claude mcp add Roblox_Studio -s user -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP`; Windows: `claude mcp add Roblox_Studio -s user -- cmd.exe /c "%LOCALAPPDATA%\Roblox\mcp.bat"`. Check with `claude mcp list` (Connected). Codex: Quick connect lists Codex CLI too, or `codex mcp add Roblox_Studio -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP` (macOS) or, in Windows PowerShell, `codex mcp add Roblox_Studio '--' cmd.exe /c 'cd /d %LOCALAPPDATA%\Roblox && .\mcp.bat'` (keep the quotes around `'--'`), then check with `codex mcp list`. Open Cloud calls through it (`open_cloud_invoke`, no API key) need MCP Permissions per game: Studio Assistant > ... > Settings > MCP Permissions. The old Rust server is archived
- Rojo, Lune, selene, StyLua, luau-lsp, Wally; install them with Rokit
- Blender MCP (`claude mcp add blender uvx mcp-for-blender`; Codex: `codex mcp add blender -- uvx mcp-for-blender`) for custom meshes and rigs. In Blender, turn the add-on on first: Edit > Preferences > Add-ons > MCP for Blender (tick it), then press Connect to MCP server in the viewport `N` panel. Read the safety notes in `roblox-blender-export` section 9
- Optional: [RoDesigner](https://rodesigner.com/?utm_source=roblox-skills&utm_medium=readme&utm_campaign=github) MCP, the Roblox design MCP from the makers of these skills (350 free credits at sign-up; every step has a free route): reference screens from top Roblox games with measured layouts, a UI linter (KitLint) on four devices and a layout score against one reference, motion timing clips, free kit packs (lint, icons, characters, effects) and art in the game's style (concept stills, screen previews, icons, particle sheets, logo, loading art, thumbnails). Search, the design guide, the lint and the layout score are free; generation, genre kit packs and the first open of a reference cost credits, quoted (`dry_run`) and asked first. Setup: Claude Code `claude mcp add --transport http --scope user --callback-port 3118 rodesigner https://rodesigner.com/api/mcp`, then sign in once in the browser; Codex `codex mcp add rodesigner --url https://rodesigner.com/api/mcp`; Cursor: add `https://rodesigner.com/api/mcp` to `mcp.json`. Without it the agent uses written storyboards, Studio screenshots, Roblox Cube and Blender

## Keeping it current

The skills do not copy API signatures; the agent looks them up live through the Studio MCP (`list_skills`, `http_get`). The skills hold workflow, judgment, policy, market data, beta status and pitfalls. Market numbers come live from `roblox-market-research/scripts/market.py`; the snapshot in that skill expires about 2026-12-15. `python3 -I scripts/check_apis.py` checks that every API name used in the skills still exists in the live reference. The update routine is in `docs/weekly-update.md`.

## Design pack

The design values (layout floors and zones, stud kit tokens, motion, fonts, icon packs, effect tiers, UI style presets) are mirrored as versioned JSON with one provenance tag per value in `design/`, and `scripts/export_design_pack.py` packs them with the design-related skill sections. Tags `design-pack-v*` publish the pack as a GitHub release. Format: `design/README.md`.

## License

MIT. Credits for sources are in [NOTICE.md](NOTICE.md).
