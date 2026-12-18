# Simulator systems reference

Shared spine for every system: one Config module, one server profile per player with session locking, UID-keyed item records, client sends intent only, server validates and grants, snapshot or attributes push state to clients, animation and sound spec from `animation-and-sound.md`, test checklist in every prompt.

Data shape baseline:

```luau
type PetRecord = { uid: string, petId: string, variant: string, locked: boolean, obtainedAt: number }
type PlayerData = {
  version: number, coins: number, gems: number,
  pets: { [string]: PetRecord }, equipped: { string },
  discovered: { [string]: boolean }, pity: { [string]: number },
  codesClaimed: { [string]: boolean }, daily: { streak: number, lastClaimDay: number },
  rebirths: number, receipts: { [string]: boolean },
  settings: { tradingEnabled: boolean, musicOn: boolean, sfxOn: boolean },
}
```

## Egg hatching

- Architecture: EggService on server. Config holds eggs, price, pet weights, rarity colors. Luck multiplies rare weights through one shared function used by roll and odds panel.
- Remotes: HatchEgg RemoteFunction, args eggId and count 1 or 3, returns result list or error code. Cooldown 0.5s, per-player action lock.
- Rules: server owns price, weights, luck, pity counter per egg, GUID per pet. Capacity checked before charging. Triple hatch charged once, rolls three. Auto hatch is a server loop checking currency, space, cooldown, auto delete rules every hatch.
- Pity: saved counter, threshold in config, progress visible if it affects paid odds. Survives rebirth unless design says otherwise.
- Odds: percentages computed from weights plus active luck and pity, sum to 100, shown above egg and in panel. Paid random policy checks before selling.
- UI: egg stand prompt, odds panel, hatch buttons 1 and 3, auto hatch toggle, auto delete rarity toggles, reveal card.
- Animation and sound: hatch sequence and rarity ladder in animation reference. Skip after 0.25s, auto hatch fast version.
- Edge cases: full inventory, broke, spam, disconnect mid reveal (pending reward token, auto grant on timeout or leave), delete equipped or locked refused.
- Exploit checks: fake price, fake count, other player uid, 50 spam fires change nothing.

## Pet inventory

- Architecture: InventoryService. Pets keyed by uid, never counts. Equipped is ordered uid list capped by config.
- Remotes: EquipPet, UnequipPet, EquipBest, DeletePet, ToggleLock, each validated for ownership and state.
- Equip best: server sorts by effective power after variant multipliers, respects slots, never equips locked-out or deleted. Stagger equip animation 0.06s, power counts up.
- Index: discovered set separate from inventory, variant slots per species, best records. Selling never erases collection.
- UI: grid with rarity borders, sort by rarity, power, recent. Empty, full, loading states. Delete confirmation, rare delete extra warning.
- Edge cases: delete equipped, trade locked pet, capacity upgrades, variant display identical in bag, index, reveal.

## Trading

- Architecture: TradeService state machine. States: invited, offering, both ready, countdown, swapping, complete, cancelled.
- Remotes: TradeRequest, TradeRespond, TradeSetOffer, TradeReady, TradeConfirm, TradeCancel. Server fires TradeStateChanged to both.
- Rules: any offer change resets both ready states and cancels countdown. Final swap rechecks ownership and capacity on both sides, then swaps atomically. History log saved. Cooldowns, trading enabled setting, value warning for lopsided trades.
- Anti-dupe core: session-locked profiles plus atomic swap plus action locks. Never remove from one side before confirming the other can receive.
- UI: two columns, your offer and their offer, lock icons, countdown ring, offer changed flash.
- Edge cases: disconnect mid trade, delete offered pet, full inventory receiving, spam requests, trade with self.

## Shop GUI

- Architecture: ShopService. Config prices. Gamepasses remembered by Roblox, developer products granted in ProcessReceipt with receipt ID log saved before confirming.
- Remotes: BuyItem RemoteFunction with itemId only. Server reads price from config.
- UI: tabs for currency items, passes, products. Owned state, equipped state, cannot-afford shake with missing amount, buy max where sensible.
- Animation and sound: coin fly to card, counter counts down, sparkle burst, buy chime, error buzz softer than success.
- Edge cases: double click, already owned, receipt replay, price changed mid session, mobile layout.

## Codes

- Server table: code, reward, expiry, max redeems. Claimed set in profile. Input normalized, rate limited one try per second.
- Distinct errors: invalid, already redeemed, expired. Success flies rewards to counters.

## Daily rewards

- Server time decides the day. Streak state and last claim day in profile. Claim once per day, streak resets or freezes by design rule stated in prompt.
- UI: 7 day grid, today pulses, claimed stamp, tomorrow glows. Day 7 bigger celebration.

## Rebirth

- Explicit reset list and keep list. Compute new state, save, then apply live so a crash cannot wipe without granting.
- Confirm shows gains and losses. Hold to confirm. Celebration spec in animation reference, skippable.

## Sell and upgrades

- Sell: server recomputes total from its own records. Favorites and locked excluded. Rare inclusion triggers two-step confirm with expiring server token tied to exact set. Coin shower, counter count up.
- Upgrades: tracks with max level, base cost, growth exponent, per-level effect, prerequisites. Shared price function so UI preview and server charge match.

## Index, quests, idle income

- Index completion rewards, stat threshold quests claimed once, placed collectibles earn capped idle income with lazy timestamp accrual and one collect action. Daily goals plus login streak for return loop.
