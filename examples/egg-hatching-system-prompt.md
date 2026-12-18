# Example prompt: Roblox Egg Hatching System

ROLE AND TARGET
You are building a Roblox egg hatching system in Roblox Studio. Luau strict mode on. No external packages. No Toolbox models. No invented asset IDs, use TODO_ASSET_ID and list them at the end.

GOAL
Players buy eggs with coins, hatch pets with honest shown odds, equip pets for coin multiplier, and chase rare variants with luck and pity.

CURRENT STATE
New baseplate. Currency is Coins. Theme is cartoon pets. Mobile support required. R15.

PLAYER LOOP
Walk to egg stand, see odds panel, tap Hatch 1 or Hatch 3, server checks coins and space, charges once, rolls, client plays reveal, pet lands in inventory, equip best updates multiplier, earn faster, hatch better egg.

SCOPE
Build now: 3 eggs, 15 pets, hatch 1 and 3, auto hatch, auto delete by rarity, luck upgrades, pity per egg, odds panel, equip limit 3, storage 50.
Not now: trading, rebirth, quests, combat. Do not add these.

CONSTRAINTS
Egg prices 100, 2500, 50000 coins. Weights in Config only. Pity: guaranteed epic or better every 100 hatches per egg, counter saved and shown. Variants Golden 1 in 100 at 3x power, Rainbow 1 in 1000 at 10x. Hatch cooldown 0.5s. Odds percentages computed from weights plus luck and pity, sum to 100, update live.

FILE LAYOUT
ServerScriptService/Server: Main, DataService, EconomyService, EggService, InventoryService.
ReplicatedStorage/Shared: Config, Types, Remotes. ReplicatedStorage/Remotes.
StarterPlayerScripts/Client: UIController, HatchClient, InventoryClient.
Workspace/Eggs with 3 stands and ProximityPrompts.

DATA SCHEMA
version, coins, pets keyed by uid {uid, petId, variant, locked, obtainedAt}, equipped uid list, discovered set, pity per eggId, settings. Session lock, reconcile defaults, autosave, BindToClose.

SERVER AUTHORITY
Client sends eggId and count only. Server checks types, data loaded, count is 1 or 3, distance to stand, balance, capacity, cooldown. Server charges, rolls weights with luck and pity, creates GUIDs, saves, returns results. Client animates only. Pending reward token so disconnect mid reveal auto grants once.

REMOTES CONTRACT
HatchEgg RemoteFunction eggId string, count number, returns results or error code NotEnoughCoins, InventoryFull, OnCooldown, InvalidArgument. EquipBest RemoteEvent. DataChanged RemoteEvent server to client snapshot.

UI SPEC
Egg panel: egg name, price, odds list with rarity colors, Hatch 1, Hatch 3, Auto toggle, auto delete rarity toggles. Reveal card: pet name, rarity, variant, chance text, power. Inventory grid sort rarity and power. Exact text, no placeholders. Scale sizing, aspect constraints, safe area.

ANIMATION SPEC, HATCH
Egg squash, shake speeding up, cracks at 35 and 70 percent, burst, pet pop 0.20 to 1.18 to 1.00 Back Out 0.42s, rarity rays, name card, hold, shrink to inventory. Rarity ladder: Common 1.0s simple pop, Rare 1.6s blue rays shake 0.05, Epic 2.2s purple shockwave, Legendary 3.0s gold confetti chance text, Secret 5.0s silence beat unique frame. Skip after 0.25s. Auto hatch fast 0.65s, legendary plus 1.10s. Triple stagger 0.12s, highest rarity full treatment only.

ANIMATION SPEC
Use UIScale pops. Button TapDown 0.92 in 0.07s Quad Out, TapUp Back Out 0.16s. Panels PanelIn 0.24s Quint Out. ErrorShake X 0,-8,7,-5,3,0 over 0.32s. Feedback within 0.10s. Reduced motion setting removes shake and flashing.

SOUND SPEC
No invented audio IDs. TODO_ASSET_ID placeholders, pick in Studio Toolbox Creator Store Audio: ui click, ui error buzz, coin purchase chime, sparkle burst, success chime game. Preload success and error. Error never louder than success. Pitch vary repeats 0.97 to 1.03.

EDGE CASES
Disconnect mid action, spam clicking, double click, full inventory, not enough currency, failed data load (no save, clear message), server shutdown saves, mobile portrait and landscape, gamepad selectable buttons.

BUILD ORDER
Phase 1 server core and data. Checkpoint: print test in Studio. Phase 2 UI. Checkpoint: phone viewport. Phase 3 animation and sound. Checkpoint: full loop.

TEST CHECKLIST
Static: no Output errors, remotes exist, config valid, TODO IDs listed. Core loop pass and fail paths. Exploit: wrong types, spam 50, fake price, other player uid, nothing changes. Persistence: rejoin keeps data, failed load does not wipe. Mobile: tap targets, no overlap. Report pass, fail, or not run per check. Never claim a playtest you did not run.

OUTPUT FORMAT
Files changed, where each script goes, TODO asset IDs, test results, known limits.
IF BLOCKED: stop that step, finish the rest, name the one missing input. Never invent an ID, price, odds, or existing system.
