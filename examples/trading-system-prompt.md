# Example prompt: Roblox Trading System

ROLE AND TARGET
You are building a Roblox trading system in Roblox Studio. Luau strict mode on. No external packages. No invented asset IDs.

GOAL
Two players trade pets safely with no bait and switch and no duplication.

CURRENT STATE
Existing simulator. Pets are UID records in server profile. Currency Coins. Trading toggle in settings, default on.

PLAYER LOOP
Tap player, send invite, accept, both add up to 9 pets, both press Ready, 3 second countdown, both confirm, server swaps atomically, history saved, success banner.

SCOPE
Build now: invites, offers, ready lock, countdown, confirm, cancel, value warning, cooldowns, history log, trading toggle.
Not now: currency trading, Robux trading, offline trades, auction house.

CONSTRAINTS
Max 9 pets per side. Invite cooldown 3s. Any offer change resets both ready states and cancels countdown. Locked and equipped pets cannot be offered unless unequipped first by explicit rule. Lopsided value warning when one side is under 50 percent of other by config power value.

FILE LAYOUT
ServerScriptService/Server: TradeService, DataService, InventoryService.
ReplicatedStorage/Shared: Config, Types, Remotes.
Client: TradeClient, UIController.

DATA SCHEMA
Existing profile plus tradeHistory list capped at 50 {time, partnerUserId, gaveUids, gotUids}, settings.tradingEnabled. Session-locked profiles required.

SERVER AUTHORITY
Server owns both offers, ready state, countdown, ownership recheck at swap, capacity both sides, atomic swap. Client sends intent and uid lists only. Every uid ownership checked. Action lock during swap. Disconnect cancels cleanly, nothing moves.

REMOTES CONTRACT
TradeRequest targetUserId, TradeRespond accept boolean, TradeSetOffer uid list, TradeReady boolean, TradeConfirm, TradeCancel. Server fires TradeInvite, TradeStateChanged, TradeComplete, TradeCancelled. Errors: TradeBusy, NotOwned, InventoryFull, TradingDisabled, InvalidArgument.

UI SPEC
Two columns Your Offer and Their Offer, pet cards with rarity borders, ready buttons, lock icons, countdown ring, Offer changed flash, value totals, confirm and cancel. Mobile layout stacks columns. Exact text.

ANIMATION SPEC, TRADE
Item card pop Back Out 0.24s. Offer change: accept buttons gray with shake, warning flash. Ready fills green 0.25s, lock pops. Countdown number pops each second. Complete: grids cross over 0.55s Quint InOut, confetti 30 to 50, no shake. Secret item gets gold rays on that card only.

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
