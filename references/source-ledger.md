# Source ledger

Research checked 2026-12-18. Link and credit. Copy code only where license allows, keep notices.

## Online resources

| Resource | System | License | Verdict |
|---|---|---|---|
| MadStudioRoblox/ProfileStore, github.com/MadStudioRoblox/ProfileStore | Session-locked player data | Apache 2.0 | Safest data base. Vendor allowed with notice. |
| rodrigo-guerraa/roblox-hub | Codes, daily, shop receipts, paid random policy | MIT | Best open reference for codes plus daily plus receipts. |
| DLinacre/slime-factory-tycoon | Rebirth, hatching odds, daily, codes, receipts | MIT | Readable template, audit before trusting at scale. |
| Layfate/Constella | Weighted rolls, luck, secure remotes | MIT | Luck and weighted random core pattern. |
| FlamingGMR/roblox-game-builder | Simulator playbooks | MIT | Pattern reference, low proof. |
| AveniumProject/Check-UI-Clean-Roblox | Shop, codes, rebirth, daily GUI | README says MIT, no license file seen | Learn layout, verify license before copying. |
| aseemsahoocodes/roblox-simulator-engine | Trading claim, inventory, hatching, rebirth | No license stated | Architecture pattern only, do not copy. |
| brockmartin roblox-game-skill simulator template | Pet service, prestige structure | No license verified | Structure only, do not copy text or code. |
| Roblox paid random items policy docs | Odds disclosure, luck, pity, PolicyService | Official docs | Rule source. Link, follow, recheck before launch. |
| Pet System Kit by chaboss, itch.io | Hatch 1 or 3, auto hatch, equip best, odds | Paid, no resell | Feature checklist or buy to use. Do not copy into public pack. |
| Pet Trading Kit by CyberMax | Trading state machine, countdown, history | Paid, no share code | Learn pattern or buy. Do not copy. |
| Modular Trading System, BuiltByBit | Anti-dupe trading, adapter pattern | Paid | Learn adapter pattern or buy. Do not redistribute. |
| Simulator GUI Pack, BuiltByBit | Shop, pets, rebirth, daily, codes windows | Paid | Window set pattern or buy. Pair with real saving. |
| StudUI by The Crypt Studios | Shop, daily streak, codes, receipts | Paid with free lite | Bundle pattern or buy. Do not copy paid code. |
| LUEE egg engine | Batch hatch, pity, luck stacking | No license verified | Pattern only until license verified. |
| Picoo rarity and trading guides | Weighted rolls, two-stage trade lock | No reuse license verified | Learn pattern, write your own. |
| Proppo egg rarity tables guide | Odds math, pity thresholds, variants | No reuse license verified | Balancing math reference. |

Gaps found: no strong free open-source trading system with clear license verified. No free pet inventory with equip best plus auto hatch plus auto delete and clear license verified. Complete versions are paid kits. That gap is exactly what generated prompts fill.

## Own game patterns, described generically

Patterns extracted from Dev District games already built. No private code in this skill.

- Fishing collection game: one config for species, rarities, rods, upgrades, areas. One profile, one snapshot remote, one generic action remote returning success plus message. Pending reward token for reveal: server rolls, client animates, claim by token, auto grant on timeout or leave. Shiny variant layer with stored base value and one shared effect renderer. Honesty payload with true odds and value breakdown. Favorite protection plus two-step rare sell confirm. Idle income from placed collectibles capped at 8 hours. Daily goals, login streak, index with variant slots.
- Animal rescue game: session-locked single-owner data module, attribute-driven state, shared config odds shown from same tables server rolls with, idempotent receipts, data-driven species rigs with body-plan clips, deterministic lane replication, daily quests, offline earnings with zero-before-pay.
- Arena game: config-driven codes with expiry and rate limit, gentle offers with 24 hour quiet period, cosmetic inventory with server-validated equip, analytics funnel events, music crossfade by state.

Missing in own games, so prompts must add: player trading, daily login streak in some, spin wheel, playtime rewards. Trading prompts use the state machine and anti-dupe rules above, not copied code.
