# Roblox AI Prompts

Super in-depth prompts for Roblox simulator systems, by Dems ([@Mankey](https://github.com/Mankey)), built for the [Dev District](https://devdistrict.xyz) community. Tell it what you want, answer a few quick questions, get a copy paste prompt for Claude, ChatGPT, Codex, Gemini, or Roblox Build that includes server logic, data saving, UI, animation styles, sounds, and a test checklist.

Join the community: https://discord.gg/vb6ccYmbEn

Website: https://devdistrict.xyz

## Roblox Build Prompts

Roblox Build mode gives one short first prompt for the playable loop, then a numbered queue of one-change follow-up prompts. That is how Build actually succeeds. The mega spec goes to coding agents, not Build prompt one.

## Roblox Egg Hatching System

Triple hatch, auto hatch, auto delete, luck, pity, equip best, and an odds panel that reads the same config table the server rolls from. Shown odds can never drift from real odds.

## Roblox Pet Inventory System

UID-keyed pets, equip slots, lock, delete with confirmation, pet index, storage capacity, variants, and saving that survives rejoin.

## Roblox Trading System

Invite, offer, lock, countdown, final confirm, atomic swap, trade history. Any offer change resets both players, so bait and switch does not work.

## How To Make A Shop GUI In Roblox

Shop window wired to a safe server buy flow. Gamepasses, developer products with idempotent receipts, cannot-afford feedback, coin fly animation, and buy sounds.

## Example prompt teaser

> Build a Roblox egg hatching system. Server owns price, weights, luck, pity, and the GUID for each new pet. Client sends eggId and count only. Odds panel computes percentages from Config weights. Hatch reveal: egg shake, crack at 35 and 70 percent, burst, pet pop with Back Out easing, rarity rays, sting by rarity. Test: hatch broke, hatch full, spam remote 50 times, fake price, rejoin keeps pets and pity.

The full generated prompt is far deeper: file layout, data schema, remotes contract table, UI states, edge cases, build order, exploit tests.

## What you get

- Interview first, defaults offered, no blank-page guessing
- Agent spec mode and Roblox Build queue mode
- Animation timing, easing, particles, camera, rarity ladder
- Sound spec per moment with Creator Store search terms
- Server authority, validated remotes, honest odds, session-locked saving
- Test checklist including exploit and two-player checks

## Honest limits

- Prompts are specs, not magic. A builder AI can still make mistakes, which is why every prompt ends with tests it must report.
- No audio or asset IDs are invented. You get TODO placeholders plus search terms to pick real sounds in Studio.
- Odds and prices default to sensible starting values. Balance them for your game.
- Paid random item rules change. Recheck official Roblox policy before launch.
