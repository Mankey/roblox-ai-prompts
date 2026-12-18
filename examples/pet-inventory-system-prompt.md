# Example prompt: Roblox Pet Inventory System

ROLE AND TARGET
You are building a Roblox pet inventory system in Roblox Studio. Luau strict mode on. No external packages. No invented asset IDs.

GOAL
Players view, equip, lock, delete, and collect pets, with equip best and an index that remembers every discovery.

CURRENT STATE
Simulator with coins and eggs already planned. Equip limit 3, storage 50 upgradeable to 200. Mobile required.

PLAYER LOOP
Open pets, grid sorted by power, tap pet to equip, equip best fills strongest, multiplier updates, lock favorites, delete weak pets with confirmation, index fills as new pets discovered.

SCOPE
Build now: grid, sort rarity/power/recent, equip, unequip, equip best, unequip all, lock, delete, delete confirmation, index with variant slots, capacity upgrades, search by name.
Not now: trading, merging, pet leveling.

CONSTRAINTS
Pets keyed by uid. Variants Normal, Golden, Rainbow with power multipliers in Config. Equipped pets follow player client-rendered from server equipped list with lerp formation, server does not simulate follow per frame. Delete equipped or locked refused. Rare delete needs extra confirm.

FILE LAYOUT
ServerScriptService/Server: InventoryService, DataService, EconomyService.
ReplicatedStorage/Shared: Config, Types, Remotes.
Client: InventoryClient, PetFollowClient, UIController.

DATA SCHEMA
version, coins, pets uid map, equipped ordered uid list, discovered set, index variant sets and best records, capacity level, settings. Session lock, reconcile, autosave, BindToClose.

SERVER AUTHORITY
Server owns equip slots, equip best calculation from stored power, lock state, delete, capacity. Client sends uid intent only. Snapshot after every change, no optimistic currency or pet edits.

REMOTES CONTRACT
EquipPet uid, UnequipPet uid, EquipBest, UnequipAll, ToggleLock uid, DeletePet uid, BuyCapacity. Errors NotOwned, SlotsFull, Locked, Equipped, NotEnoughCoins, InvalidArgument. Cooldowns 0.2s.

UI SPEC
Window with tabs Pets and Index. Grid cards rarity border, variant badge, power, equipped checkmark, locked icon. Empty state text, full state banner, capacity bar, sort dropdown, search box. Index grouped by egg or area, missing pets silhouetted, variant slots shown.

ANIMATION SPEC, INVENTORY
PanelIn 0.24s. Cards StaggerIn 0.04s. Equip slot pop, checkmark badge pop, pet spawns beside player pop and hop, ring under pet. Equip best stagger 0.06s total under 0.70s, power counts up green. Unequip shrink fade 0.22s. Delete card shrink with red flash after confirm.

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
