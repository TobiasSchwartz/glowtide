# Glowtide: design and dev notes

A small phone game in the spirit of the "Mob Control" ads: three lanes, endless hordes, upgrade
gates that compete with defending. One self-contained file, `index.html` (vanilla JS + canvas, no
build, no assets). Prototype for short play sessions, Android Chrome, portrait, one thumb.

## Game design

**Theme.** Bioluminescent abyss. The player is a glowing vent creature on the sea floor guarding the
reef; warm, rotting deep-sea creatures drift down. Everything is drawn procedurally: palette
`#04121F`→`#0A2540` background, player/bullets cyan `#4FF0E0`/`#B8FFF2`, enemies coral
`#FF6A3D`/`#FF2E63`, gates amber `#FFD76A`, pearls `#FFE9F3`, bosses and Shade violet `#7928CA`.
Fonts: Unbounded (display), Sora (UI). Single deliberate dark look.

**Controls.** The lane under your finger is your lane: touch a lane to jump there, slide to follow.
Firing is automatic into the current lane. Taps are reserved for the pearl tray. Arrow keys on desktop.

**Core loop.** Waves come down the three lanes; each creature reaching the reef costs shells
(5 total). A wave is announced 1.5 s ahead by a chevron at the top of its lane (`WAVE_WARN`), so
the player can plan gate vs. defend. Darters and the Anglerking only step to a neighbouring lane
(edge lanes move inward). Gates drift down slower than enemies:
- Shooting a gate fills its charge; when full the player gets its reward.
- **Twist, breeding gates:** while a gate is unclaimed, every creature passing through it is cloned
  (max 4 clones, then the gate collapses). You must clear the lane in front of a gate and charge it
  before the horde reaches it. This is the "upgrade vs. defend" decision.
- Gates keep spawning during boss fights (otherwise Glow collapses after each boss).
- **Ripening:** a gate ripens over time (dots, 1-3, one per 6 s) and pays more: Glow gates +1/+1.5/+2,
  pearl gates add +0.5 Glow per extra dot, score 200 per dot. A creature passing a ripe gate eats a
  dot instead of being cloned. Waiting pays, but only if you keep the lane clear.
- **Rotten gates** (15% from zone 2): dashed green, skull glyph, with the caged pack drawn inside.
  Claiming gives +2 Glow but releases the pack (a Splitter plus drifters) at the gate. Ignoring one is
  safe: rotten gates never clone.
- **Hatchling (v3.9):** claiming any fully ripe gate (3 dots; the third dot turns into a green egg
  and the rim goes mint) hatches one hatchling for 30 s (`PET_LIFE`). Another ripe claim while it
  lives levels it up (I-III) and renews it. It guards the lane with the frontmost creature other
  than yours on its own, and only charges gates when it is in your lane. Shots/s are a share of
  your vent's base bullets/s (`PET_RATE` 0.4/0.6/0.8, so Lantern 4/6/8); II adds twin shot, III
  piercing; damage follows yours. A leak costs it 8 s (`PET_LEAK_COST`); a ring around it shows its
  time, pips its level. v3.2-3.8 needed the gate below a DEEP line, gave up to two that fired only
  into your lane and fled on a leak: rare, weak, and gone exactly when needed.
- **Safe spawns:** a new gate avoids lanes with creatures near the top or queued, retrying up to
  four times (0.8 s apart) before it spawns in the calmest lane.
- **Reef burst:** a leaking creature costs shells as before, but bursts and damages the creatures
  just behind it in its lane, so a horde does not leak all at once.

**Glow (temporary power, replaces permanent upgrades).** Glow gates add +1 Glow (0-4). Drain grows
with Glow (`GLOW_DRAIN_BASE + GLOW_DRAIN_PER*glow`), so tier IV needs upkeep and tier I is stable. A
Glow gate claim pauses the drain by ripeness, 2/4/6 s (`GLOW_PAUSE`); Glow above the cap still scores
and adds 3 s per point, all capped at 8 s (`GLOW_PAUSE_MAX`), about half the gap between Glow gates,
so you still need nearly every one (a light sweeps over the meter while paused). Leaks cost no Glow
since v3.9 (`LEAK_GLOW` 0; v2 took a tier, v3 0.35: shells plus Glow made every leak a spiral).
Catch-up: gates charge x1.6 below Glow II and x1.3 at II when the vent can reach III (`CATCHUP_CHARGE`).
The meter names its tiers (RAPID TWIN PIERCE BLOOM, faint until reached) and the top tier blinks in
its last 0.2 before it fades. A Shade that gets through drains 1 more (it used to drain when near the reef, i.e.
exactly while you fought it, which made it a run killer). Glow claimed above the cap becomes score.
Tiers: I faster shots (x1.25), II twin shot (extra bullet every 2nd volley, `GLOW_TWIN_EVERY`), III
piercing, IV Full Bloom (side-lane shots). Tiers are kept flat on purpose (tier 0 to III is about
x2.3 damage, it was x4): with steep tiers no enemy pressure is both survivable at low Glow and
challenging at high Glow, and every lost tier flips a run from cruising to collapse.
Design reason: v1 had 11 permanent stacking upgrades, which made the player too strong over time
and were opaque (unexplained icons). Glow keeps power tied to how well you play gates right now.

**Pearls (stored, player-triggered items).** ~30% of gates are pearl gates showing the specific
pearl. Pearls go into a 3-slot tray (bottom right) and are used by tapping: Polyp (sentry in your
lane, 15 s), Frost (slow all, 8 s), Undertow (push all back), Storm (kills arc to other lanes,
8 s, damage scales with zone), Ink (damage everything in your lane), Mend (+2 shells). Pearls have levels I-III (a numeral on the tray slot):
a pearl gate's ripeness sets the level, and a pearl you already hold levels up instead of taking a
slot. Higher levels last longer or hit harder (`PEARLS[k].lv`), and since v3.9 most change what the
pearl does: Frost freezes solid 2.5/3.5/5 s, then 2 s thaw at half speed, and frozen creatures take
+25% damage (`FROST_DMG`; bosses are only slowed); Undertow pushes 0.25/0.4/0.6 of the lane with a
0/0.75/1.5 s stun (ripples per lane as far as the push); Polyp II twin shot, III twin, piercing and
x1.4 rate (one sentry, so placing it stays a choice; drawn bigger with pips); Storm III arcs into
both other lanes. Ink and Mend unchanged. Using a pearl flashes its name, level and effect
("FROST III / 5 s freeze", `PEARLS[k].sub`). A full tray wastes new pearls, and
such gates are drawn dimmed with "FULL", so pearls are worth spending. A pearl's tip card shows when
it is collected, so it can be planned.

**Enemies.** Drifter (jelly, baseline), Krill (weak swarms), Darter (fast, jumps lanes once),
Bulwark (armoured, costs 2 shells), Splitter (bursts into krill), Shade (from zone 2, drains Glow).
HP scales per zone.

**Run structure.** Zones of 60 s waves, then a boss. After each boss the player picks one of three
run-only rewards (`BOONS`). Each levels up to a max when picked again and its card shows the change
("Damage +25% -> +50%", "Lv 2/3").
**Cascading loot (v3.3).** Rewards have five tiers: Common, Uncommon, Rare, Epic, Legendary. A
reward's tier belongs to its next level (`t` per level), so stronger levels are rarer: Keen shots
and Quick vent go Common -> Uncommon -> Rare, Side vents Uncommon -> Rare -> Epic, Needlepoint Rare
-> Epic. Utility rewards (Steady glow, Open gates, Coral reef) stay mostly Common, Old souls is
Uncommon/Rare, Brighter vent Epic.
Glow and rewards (v3.9): Quick vent, Needlepoint and Side vents overlap Glow I, III and IV and say on
the card how they stack. Side vents and Full Bloom now add their side-shot rates (an accumulator,
`state.sideAcc`; before, a volley fired side shots if either triggered, so overlaps were lost).
Glowheart (+8% damage per Glow tier per level, Rare -> Epic) is the high-Glow build, Ember fury
(+40/+70% damage at Glow I or lower, Rare -> Epic) the comeback build. Pearl rewards: Oyster bed (10/15/20% more gates, all extras pearl
gates, so Glow gates stay as common; Common -> Rare), Deep pockets (4th tray slot, Rare; the tray
slots shrink to keep the shells' room on narrow phones), Pearl diver (pearls arrive one level
higher, Epic). Spring tide is the only Legendary: up to 3 rewards you hold gain a level, lowest
level first, ties at random, named on the card (v3.3 levelled all of them, so one long run maxed
everything); it needs two upgradable rewards. Each card rolls its tier as a cascade: start Common, climb
one tier per success (36/28/22/16%), then draw a reward of that tier (falling back to the nearest
lower, then higher, tier when none is left). Luck adds to every climb: +10% for a zone without
leaks (zone 2+), +1% per zone, +5% per offer in a row without Rare or better (pity). Base odds per
card are roughly 64/26/8/2/0.4%; a flawless zone 5 is 50/29/13/5/2%. This replaced the old rule
(a flawless zone guaranteed one of two "rare" rewards, so good players saw them every boss while
the strong stat levels were always common). Held rewards show as tier-coloured pills under the
zone bar (`DMG ●●○`), with full effects on the pause screen.
**Rescue (v3.6).** Bad runs get better drops instead of extra cards. Luck: +8% on every climb per
missing shell. Floor: after losing 2 shells one card is at least Uncommon, from 3 lost at least
Rare. At 2 shells or fewer Mend the reef (refill all shells) comes as a 4th card, so it never takes
a real reward's place. Sunken cache (fill every empty pearl slot with a level II pearl, III with
Pearl diver) is a normal Uncommon reward. v3.5's comeback cards (Last stand, Second wind) took one
of the three slots; the bot showed that a weak rescue card just costs a real reward, so they were
removed.
**Reef flare (v3.7).** Once per zone, the leak that leaves 2 shells or fewer pushes every non-boss
creature back up the lanes (`FLARE_PUSH` 0.45). Feedback was "either a clean zone or dead, nothing
in between": the rescue drops only come between zones, so a bad zone needs a breather to be survived
at all. Pearl gates' labels show the level of the pearl they give (ripeness plus Pearl diver). Bosses: odd zones Maelstrom (3-lane vortex wall, one
segment per lane, spawns krill), even zones Anglerking (one big fish that hops lanes after a
telegraph, spawns darters). Beating a boss: next zone, +1 shell, palette deepens. Score = kills +
gates + boss bonus; depth in metres. Target run length 3-5 min.

**Meta progression: sidegrades only, no pay to win.** Four "vents" with roughly equal strength,
unlocked by achievements, never by grinding currency. Each changes a rule, not only weapon stats:
- Lantern, the Keeper (default): fast stream; the only vent that reaches Glow IV without Brighter
  vent, and Glow never drains below tier I by time.
- Needle, the Hunter (reach zone 2): heavy piercing shots, Glow capped at II; no Glow gates, every
  gate holds a pearl, and killing Bulwarks, Splitters and Shades feeds +0.25 Glow.
- Spore, the Gardener (claim 6 gates in a run): 3-shot fan, Glow capped at III; every 5th kill
  plants a 6 s sentry.
- Tidecaller, the Tide (beat 2 bosses in a run): ebb and flood alternate every 10 s. Ebb: creatures
  x0.75 speed, gates charge double, Glow does not drain. Flood: creatures x1.2, fire rate x1.3,
  Glow drains 1.6x.

**Title screen.** One swipeable row of cards: today's dive first, then vents 1-4 in unlock order.
The centred card is the choice and the single Dive button plays it (disabled on a locked vent).
Help, field guide and sound are icon buttons. The daily dive uses the last chosen vent.

**Daily dive.** Same seed for everyone plus two modifiers picked from the date (`DAILY_MODS`: Black
Tide, Brood Day, Cracked Reef, Krill Tide, Rot Bloom, Riptide, Heavy Water, Armed Dive), shown on the
title. Medals for reaching zone 3/5/7, own best score, "Copy result" on the game-over screen. No
permanent stat boosts anywhere.

**Onboarding.** A 3-card intro before the first run (also "How to play" on the title). Learn-as-you-
go callouts: the first time each enemy, boss, gate kind, pearl or Glow change appears, the game
pauses and shows a large card until tapped. Field guide on the title lists everything seen
("Reset tips" replays intro and callouts). Seen ids persist in localStorage.

**Audio.** WebAudio synthesis only (shots, hits, gate charge, claims, leaks, boss roar, drone),
starts on first tap, mute toggle persisted.

## Code notes

- All tuning numbers live in `const CONFIG` and the `VENT_DEFS` / `ENEMY_TYPES` tables at the top
  of the script. Zone 1 easing: `ZONE1_WAVE_MUL`, `ZONE1_DRAIN_MUL`. Rule tables: `BOONS`, `DAILY_MODS`, vent rules are checked via `state.vent`.
- Battery: drawing is capped at 60 fps in play (120 Hz phones would draw twice as often) and 30 fps
  on menus (20 fps made the drifting particles step), timed with `performance.now()` (rAF timestamps stall in headless Chrome);
  pause, result, reward and tip-card screens redraw the canvas only while something on it still
  moves (the death burst, a card's fade-in), then not at all; `DPR_CAP` 1.5; the AudioContext is
  suspended outside play and while muted.
- Rendering, not logic, is the cost: `update` stays under 0.1 ms with 65 creatures. Crowds were
  fill-rate bound by the creature glows, so from `GLOW_LAYER_MIN` (18) creatures the glows are drawn
  into a half-resolution layer blended once (crossover measured between 14 and 24). Glows draw in one
  additive pass under all bodies; Krill, Darter, Bulwark and Splitter bodies are cached sprites;
  particles are pooled and stamp a cached dot; bullets draw in batched paths. Slow frames catch the
  simulation up in steps of at most 1/30 s instead of running in slow motion (stalls over 0.25 s are
  dropped). A 60-creature test scene went from about 16 ms to about 12 ms per frame (headless Chromium).
- The frame cap gives 90 Hz phones an even 45 fps; 60 there would mean uneven frame pacing.
- Popups: identical toasts merge, at most two show, Glow tier toasts at most every 4 s. Side shots
  (Full Bloom, Side vents) and sentries pass through gates; only your lane volley and hatchlings
  charge them.
- Best scores are per vent (`save.bestBy`, `save.depthBy`); the daily keeps its per-day best.
- Gameplay randomness uses one seeded PRNG (mulberry32); daily seed = hash of the local date.
- Save: localStorage key `glowtide.v1` (`best`, `bestDaily`, `unlocked`, `vent`, `muted`, `stats`,
  `seen`), every access in try/catch (private mode can block storage).
- Hosted on GitHub Pages as an installable PWA: `manifest.webmanifest`, `icons/`, and `sw.js`
  (network first, cache fallback, so it plays offline after the first visit). Only Google Fonts
  as external resource, no alert/confirm/prompt, no `shadowBlur` per entity (pre-rendered glow
  sprites for phone performance).
- `window.GT` exposes `CONFIG` and `state` for debugging. `#bot` in the URL runs an autopilot
  (defend the lowest threat, else charge a gate, use pearls when enemies near the reef) that
  auto-restarts runs and skips intro/callouts.

## Testing and balancing

`test/harness-prefix.html` replaces `requestAnimationFrame`/`performance.now` with a manual clock
(`window.tick(frames)`), so the game can be fast-forwarded even in a hidden browser tab.
```sh
cat test/harness-prefix.html index.html > test/test.html   # test.html is a throwaway build
python -m http.server 8765 --bind 127.0.0.1                # from the repo root
# open http://127.0.0.1:8765/test/phone.html  (412x870 iframe, #bot)
# in the console: T(600) advances 10 s of game time, G() returns the game state
```
Measure over several bot runs: survival time, zone reached, average Glow, gates claimed, enemy
count. Keep each `T()` call short (a few thousand frames); long synchronous loops time out CDP.

Faster: `node test/sim.js <vent> <runs> [daily]` runs the script headless in Node (stubbed DOM, bot
autopilot) and prints zone/score/minutes per run plus the cause of death (`w` waves, `b` during a
boss, `B` boss reached the reef). Run the four vents in parallel; 8 runs take a few minutes.
`CFG='{"HP_SCALE":0.3}' node test/sim.js ...` overrides CONFIG values without editing the game.

Pressure model: `node test/sim.js model [tier]` prints per zone and vent, from the game's own
formulas (`GT.fn`): U = incoming creature HP/s over your damage/s (share of time spent shooting
creatures; the rest is free for gates) and B = one full wave's HP over the damage you deal while it
crosses the lane (above 1 it leaks even with perfect play). Assumes +20% damage per boss reward.
Bot calibration: the bot dies where U at tier II reaches about 2.5-3. Pressure grows slowly
(fewer, bigger waves every 4.5-6 s; HP `1 + 0.2(z-1) + 0.01(z-1)^2`); the quadratic term outgrows
boss rewards so every run ends. v3 grew HP x count / interval about cubically, which gave a wall at
zone 5.

Balance as of v3.2 (bot, 8 runs each): median zone 6 for every vent, averages 6.3-8.1, 8-11 min.
The bot reacts instantly, so humans will die earlier; most bot deaths are now during bosses.
v3.3 (bot, 12 runs each, cascading rewards): averages 6.8-7.5. The old numbers were held down
because the bot takes the first card and a flawless zone always put Old souls or Brighter vent there.
v3.4 (pearl and comeback rewards, Spring tide capped at 3): averages 6.3-6.7, medians 6-7, so no
wave retune. The bot picks its first card blindly; a human choosing well does better.
v3.5: the bot now takes the rarest card (comeback cards only over Commons, Mend when at 2 shells),
since the first card is now usually a comeback card. Averages 6.0-7.6, medians 6-7.
v3.6 (rescue as luck, floor and a 4th Mend card): averages 6.7-7.1, medians 6-7.
v3.7: feedback "dying in zone 7 no matter what; longer runs are fine if rewards matter".
`HP_SCALE_SQ` 0.02 -> 0.01 so the quadratic wall comes later and a good build goes visibly
further: averages 7.1-8.4, 9-11 min, best runs zone 10-21.
v3.9 (no Glow loss on leaks, catch-up charging, drain pause by ripeness, pearl levels, reward
stacking; bot, 10 runs each): before 7.2-8.8, after with `HP_SCALE` 0.2 -> 0.23 and Frost +25%:
Lantern 8.8 (17 runs), Needle 8.0, Spore 7.0, Tidecaller 8.4; Glow IV share on Lantern 10% -> 24%.
The bot claims gates at once, so it never ripens one and never hatches: hatchling strength is
untested by the sim and needs real play.

## History

- v1: first build (deepseek won a 3-model bake-off), permanent stacking upgrades.
- v2: feedback "gets too easy, buffs meaningless, want swipe" → Glow, pearls, Shade, swipe,
  callouts, field guide. Balance by a Sonnet subagent.
- v2.1: gates during bosses (fixes the zone-2 wall, diagnosed by GLM), faster Glow drain.
- v2.2: intro cards, callouts pause until tapped with larger text.
- v2.3: gentler zone 1.
- v3: feedback "Glow random/all-or-nothing, vents and daily feel the same, wall at ~14.5k, want more
  strategy". Design ideas from a 4-model brainstorm (deepseek, gemini, glm, sonnet). Wall removed
  (`HP_SCALE` 1.0 -> 0.6, clones at half HP, Bulwarks never cloned), Glow drain rework, reef burst
  (owner's idea), ripening and rotten gates, boss rewards, vent rules, daily modifiers and medals.
- v3.2: feedback "Shade kills runs, hatchlings kept forever, Early bloom always offered". Wave
  warning, Shade drains on leak, 30 s hatchlings, Early bloom removed, flatter Glow tiers, pressure
  model and retune (Needle damage 2.75 -> 3), inward-only lane jumps, daily seed no longer consumed
  by visual effects.
- v3.3: feedback "rare rewards drop every round, stat levels feel more valuable". Cascading
  reward tiers (Common to Legendary), tier per reward level, pity luck, Spring tide, held rewards
  in the HUD and on the pause screen.
- v3.4: feedback "Spring tide maxes everything, want comebacks and pearl perks, no cursed trade-offs".
  Spring tide capped at 3 (lowest level first), Oyster bed, Deep pockets, Pearl diver, comeback
  pool (Mend, Last stand, Second wind).
- v3.5: feedback "rescue comes too late and too weak". Rescue luck per missing shell, comeback cards
  from the first leak (two when in trouble), Sunken cache, Last stand +75% at 3 shells or fewer.
- v3.6: feedback "rescue cards take space from real rewards". Comeback cards removed; rescue is
  luck per missing shell, a tier floor and Mend as a 4th card.
- v3.8: result screen: score hero, tiles (zone, time played, bosses, kills, gates, pearls used),
  one chip per zone coloured by leaks, the run's build, cause of death in the subtitle.
- v3.9: feedback "once Glow fades there is no chance, gate and pearl levels make no difference,
  hatchling unclear and weak, menu background shakes". Leaks cost no Glow, catch-up gate charging,
  drain pause by ripeness and overflow, tier names and fade warning on the meter; pearl levels
  change behaviour (Frost freeze, Undertow stun, Polyp twin/pierce, Storm double arc) with a numeral
  in the tray and an effect flash; one autonomous levelling hatchling from any ripe gate, DEEP line
  removed; Side vents and Full Bloom add up, cards say how rewards stack with Glow, Glowheart and
  Ember fury; shake froze on menus (it decayed only during play), menus at 30 fps; haptic on leaks.
- v3.10.1: feedback "big glows look like two circles". The glow sprite's 3-stop ramp had a kink at
  35% of the radius; it is now a smooth tight core plus a wide haze, eased to zero at the edge.
- v3.10: feedback "laggy late in a run, slow motion and smeared visuals with 50+ creatures".
  Performance only: half-res glow layer in crowds, glows under bodies, sprite-cached bodies, pooled
  particles, batched bullets, catch-up steps instead of slow motion, still screens stop redrawing.
- v3.7: feedback "too hard, no comebacks, Pearl diver looks broken". Reef flare, flatter HP curve,
  pearl gate labels show the pearl level.
- v4.1: feedback "controls feel awkward, too much text on first play". The lane under the finger is
  the player's lane (tap or slide, with hysteresis and a haptic tick) instead of a 28 px relative
  swipe; first play shows one intro card, obvious enemies get no pop-up, pop-ups use a short tip
  while the Guide keeps the full text.
- v4.1.1: feedback "sliding feels sluggish on iOS, fine on Android". The canvas claims touches
  (non-passive touchstart/touchmove with preventDefault) and follows the finger from touchmove, so
  Safari no longer throttles the drag. Untested on iOS at release.

## Ideas not done yet

- Difficulty feedback from real play: zone 2+ may still feel hectic.
- More pearls/enemies, a third boss (bosses still alternate odd/even), new content from zone 5 on.
- Wild ideas from the brainstorm: leaked shells hatch into pets, a nemesis that returns the enemy
  types you leaked most, taming gates that turn heavy enemies into allies, an upside-down zone.
- Bosses are now the main killer in sims (boss HP still scales with `hpMul`; reaching the reef
  ends the run regardless of shells).
