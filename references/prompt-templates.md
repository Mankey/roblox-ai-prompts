# Prompt templates

## Canonical agent spec structure

Every generated prompt uses these headings in order. Each section removes a guessing point.

```text
ROLE AND TARGET
You are building [system] in Roblox Studio / Rojo.
Tool: [Claude / Codex / ChatGPT / Gemini]
Luau strict mode on. No external packages. No Toolbox models.
No invented asset IDs. TODO_ASSET_ID placeholders listed at the end.

GOAL
One sentence. What the player can do when done.

CURRENT STATE
New baseplate or existing game. What exists and must not change. Exact names.

PLAYER LOOP
Trigger, action, server check, result, feedback, repeat. First 10 seconds, first reward, failure, reset.

SCOPE
Build now numbered. Not now numbered. Do not add not-now items.

CONSTRAINTS AND HARD RULES
Checkable numbers, limits, names, banned shortcuts.

FILE LAYOUT
Explorer tree and Rojo tree. Every script class, name, parent, job.

CONFIG
One config module. Every tunable number there and nowhere else.

DATA SCHEMA
Full player data shape, defaults, version, migration.

SERVER AUTHORITY
Client intent only. Server checks in order, deducts, rolls, grants, saves.

REMOTES CONTRACT
Table: name, type, direction, args, returns, errors, cooldown.

UI SPEC
Screens, hierarchy, exact text, states, mobile rules.

ANIMATION SPEC
Trigger, timing, easing, particles, camera, cancel rule.

SOUND SPEC
Trigger, spec, length, search terms, TODO ID, volume, cooldown.

EDGE CASES
Disconnect, full, broke, spam, double click, failed load, shutdown.

BUILD ORDER
Phase 1 server core. Phase 2 UI. Phase 3 feedback. Checkpoint each phase.

TEST CHECKLIST
Pass or fail checks builder must run and report.

OUTPUT FORMAT
Files changed, placement, TODO IDs, test results, known limits.

IF BLOCKED
Stop that step, finish rest, name missing input. Never invent.
```

Tool adaptations: Claude XML tags around sections. Codex standing rules in AGENTS.md, task prompt short. ChatGPT paste order and exact parent per script. Gemini one worked config and remote example. Roblox Build short mode below.

## File layout standard

```text
ServerScriptService/Server/
  Main.server.luau, DataService.luau, EconomyService.luau,
  EggService.luau, InventoryService.luau, TradeService.luau, ShopService.luau
ReplicatedStorage/Shared/
  Config.luau, Types.luau, Remotes.luau
ReplicatedStorage/Remotes/
StarterPlayer/StarterPlayerScripts/Client/
  UIController, HatchClient, InventoryClient, TradeClient, ShopClient
StarterGui/MainGui/
Workspace/Eggs/, SpawnLocation
```

## Per-system prompt starters

Fill brackets from interview, then expand with system reference, animation reference, canonical structure.

- **Egg hatching:** "Build a Roblox egg hatching system for [theme]. Eggs: [list with price]. Pets per egg with weights in Config. Hatch 1 and 3, auto hatch [on/off], auto delete by rarity, luck from [passes/upgrades], pity [threshold], equip limit [n], storage [n]. Odds panel computed from Config. Reveal ladder and sting by rarity. Server rolls, client animates."
- **Pet inventory:** "Build a Roblox pet inventory system. UID pets, equip [n], equip best, lock, delete confirm, index with variants, sort, capacity [n] upgradeable, saving with session lock."
- **Trading:** "Build a Roblox trading system. Invite, offer up to [n] pets, ready lock, 3 second countdown, any change resets both, atomic swap, history, value warning, trading toggle in settings."
- **Shop GUI:** "How to make a shop GUI in Roblox for [game]. Tabs [items/passes/products], server prices in Config, ProcessReceipt idempotent, cannot-afford feedback, coin fly, mobile safe."
- **Codes and daily:** "Build codes plus daily rewards. Server code table with expiry, claimed set, distinct errors. Daily 7 day streak by server time, claim stamp animation, tomorrow preview."
- **Rebirth:** "Build rebirth. Cost curve [formula], reset list, keep list, multiplier, hold confirm, celebration, save-then-apply."
- **Full simulator:** combine systems in build order: data, economy, eggs, inventory, shop, index, codes, daily, rebirth, trading last. Checkpoint after each. Never all at once without phases.

## Roblox Build short prompt mode

First prompt, one genre, one core action, two or three systems, clear theme:

```text
Make a pet simulator game. Players click to earn coins, buy eggs at stands,
hatch pets that follow them and boost coins per click. Start with one egg
costing 100 coins and 5 pets from common to legendary. Show coins at the
top. Bright cartoon style, mobile friendly.
```

Follow-up queue, one change each, playtest after each:
1. Add an inventory window with equip, unequip, and equip best.
2. Add triple hatch and auto hatch buttons on the egg stand.
3. Add an odds panel above the egg showing percentages.
4. Add a shop GUI with a luck gamepass and coin products.
5. Add codes window and a 7 day daily rewards window.
6. Add rebirth that resets coins for a permanent multiplier.
7. Add trading between players with ready lock and countdown.
8. Add hatch reveal animation with rarity rays and sounds by rarity.

## Anti-patterns banned in every prompt

Client decides price, odds, currency, inventory. Leaderstats as truth. SetAsync every change with no lock. Pets as name arrays with no uid. One giant script. Half instance half code UI with no rule. WaitForChild no timeout hiding errors. Invented IDs. Unrequested systems. Hand-typed odds. Trade removing before other side can receive. Receipt granting before log check. Kicking for normal failures.
