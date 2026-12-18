# Animation and sound reference

Core rule: feedback within 0.10 seconds. Big moments get more time, particles, camera, sound layers. Small actions stay fast. Use UIScale for UI pops so layout stays stable.

## Motion tokens

| Token | Spec | Use |
|---|---|---|
| TapDown | Scale 1.00 to 0.92, 0.07s, Quad Out | Button press |
| TapUp | 0.92 to 1.04 to 1.00, 0.16s, Back Out | Button release |
| PopIn | 0.70 to 1.08 to 1.00, 0.28s, Back Out | Cards, rewards |
| PanelIn | 0.94 to 1.00, Y +18px to 0, 0.24s, Quint Out | Shop, inventory, trade |
| ErrorShake | X 0, -8, 7, -5, 3, 0px over 0.32s | Cannot afford, bad code |
| CountUp | 0.35s to 0.90s, Quad Out, tick capped 12 per second | Coins, XP |
| FlyToCounter | 0.45s to 0.65s, Quad In, slight arc | Coins to HUD |
| IdlePulse | 1.00 to 1.04 to 1.00, 1.10s loop, Sine InOut | Claim button |
| StaggerIn | 0.035s to 0.060s delay per item, Back Out | Grids |

Easing: Back Out playful pop, Elastic Out only rare reveals, Bounce Out falling rewards, Quint or Expo Out panels and camera, Quad In exits, Sine InOut pulses, Linear progress and rays.

## Hatch reveal sequence

1. Button squash, egg scale to 0.94 in 0.08s.
2. Egg shake rotation -4, 4, -6, 6, 0 degrees, speeding up. Crack lines at 35 and 70 percent.
3. Anticipation squash X 1.12 Y 0.88 for 0.10s.
4. Burst scale 1.25 in 0.08s, shell pieces fly with gravity and fade 0.55s.
5. Pet pop 0.20 to 1.18 to 1.00 over 0.42s Back Out, small hop and land squash.
6. Name card slides up, rarity rays rotate, chance text last.
7. Hold for screenshot, shrink into inventory icon 0.35s Quad In.
Skip after 0.25s. Auto hatch 0.65s common to epic, 1.10s legendary plus. Triple hatch stagger 0.12s, only highest rarity gets full treatment.

## Rarity reveal ladder

| Rarity | Color | Reveal time | Treatment | Shake | Particles | Sting |
|---|---|---|---|---|---|---|
| Common | Gray | 0.90s to 1.20s | Simple pop | 0.02 | 8 to 12 | 1 soft pop |
| Uncommon | Green | 1.10s to 1.40s | Glow, short rays | 0.03 | 16 to 22 | 2 rising notes |
| Rare | Blue | 1.40s to 1.80s | Rays, ring burst | 0.05 | 28 to 40 | 3 note arpeggio |
| Epic | Purple | 1.90s to 2.40s | Shockwave, dim bg | 0.10 | 50 to 70 | 4 notes plus shimmer |
| Legendary | Gold | 2.60s to 3.20s | Confetti, chance text | 0.16 | 90 to 130 | Fanfare sting |
| Mythic | Red or rainbow | 3.40s to 4.20s | Letterbox, beam, announcement | 0.22 | 140 to 200 | Riser into hit |
| Secret | Void | 4.20s to 5.50s | Silence beat, unique frame | 0.30 | 200 to 300 | Silence, sub hit, motif |

Rarity color matches card, name, glow, particles, slot, announcement. Recognizable with sound off. Reduced motion removes shake, orbit, letterbox, flashing.

## Other moments

- Equip: slot pop, border flash, checkmark badge, pet spawns with pop and hop, ring under pet. Unequip shrink and fade 0.22s.
- Trade: item card pop, any change resets accept buttons with shake and Offer changed flash. Ready fills green, lock pops. Countdown 3s linear. Complete: grids cross over 0.55s, confetti 30 to 50, no shake.
- Shop buy: card pop, coins fly HUD to card, counter counts down, sparkles. Cannot afford: red price, ErrorShake, Need X more label.
- Sell: icons fly to counter stagger 0.025s max 12 shown, coin burst, floating +Coins, counter pop.
- Rebirth: hold confirm 0.80s, white fade capped 0.85 opacity, rise 3 studs, shockwave ring, badge slam, confetti, max lock 1.80s skippable after 0.60s.
- Level up: XP bar flash, badge Elastic Out on milestones, unlock toast, no camera steal.
- Codes: success green border, checkmark pop, rewards fly. Invalid shake and red border. Already redeemed yellow, not red.
- Daily: claim pulse, stamp slam rotated -12 degrees, rewards burst, tomorrow glows, day 7 gold rays.

## Sound spec

No audio IDs are baked in. Pick real sounds in Studio Toolbox, Creator Store, Audio, preview, check rights, copy ID. Search terms per moment:

| Moment | Spec | Length | Search terms |
|---|---|---|---|
| UI click | Bright tick, pitch vary 0.97 to 1.03 | 30ms to 80ms | ui click, button click, soft pop ui |
| Panel open | Soft whoosh plus pop | 120ms to 220ms | ui whoosh open, menu open swish |
| Error | Low buzz, never louder than success | 180ms to 320ms | ui error buzz, denied ui |
| Shop buy | Coin clink plus chime | 300ms to 700ms | coin purchase chime, buy item game |
| Sell | Coin shower | 350ms to 900ms | coins pouring, coin shower |
| Coin pickup | Bright ping, combo pitch up | 60ms to 150ms | coin pickup ping, arcade coin |
| Pet equip | Soft pop plus click | 100ms to 250ms | equip item pop, pet equip |
| Egg shake | Rattle speeding up | 250ms to 700ms | egg wobble, rattle shake short |
| Hatch crack | Dry shell snap | 120ms to 300ms | egg crack, shell crack |
| Hatch burst | Pop plus sparkle | 250ms to 600ms | magic pop burst, sparkle burst |
| Trade lock | Lock click plus beep | 150ms to 300ms | lock click, padlock lock |
| Trade complete | Success chime plus whoosh | 500ms to 900ms | trade complete, success chime game |
| Code success | Unlock chime | 400ms to 800ms | code redeem success, unlock chime |
| Daily claim | Gift pop, warm chord | 600ms to 1.10s | daily reward claim, gift open sparkle |
| Level up | Rising arpeggio | 600ms to 1.20s | level up fanfare short, rpg level up |
| Rebirth | Riser, deep hit, shimmer | 1.20s to 2.20s | rebirth riser hit, magic transformation |

Reveal stings: Common 1 marimba pop, Rare 3 note arpeggio, Epic 4 notes plus choir pad, Legendary fanfare plus sparkle, Mythic riser into hit, Secret silence then sub hit and unique motif. Duck music 35 percent legendary plus, 55 percent secret. Preload hatch, reveal, buy, sell, error, level up sounds. Pool repeated cues. Test on phone speaker.
