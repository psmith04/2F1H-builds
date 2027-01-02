# 2F1H playtest builds

Playtest builds of **2F1H** (working title), a co-op game for two: one player is the **mount**, the other is the **rider** on its back. Early and rough, with placeholder art.

## Download

**[Latest build](https://github.com/psmith04/2F1H-builds/releases/latest)**: download the `.exe` under *Assets*. Nothing to install; it runs as is.

Windows will probably say **"Windows protected your PC"** the first time, because the game isn't code-signed. Click **More info**, then **Run anyway**.

**Both players must run the exact same build.** The version label is in the bottom-right corner, e.g. `v0.7.1 (08abf7d)`. The host turns away anyone whose label differs.

## Playing together

1. **Host:** pick a role (Mount or Rider) and click **Host**. If Windows asks about the firewall, click **Allow**.
2. **Joiner:** type the host's IP address, pick the other role, and click **Join**.

**Playing alone:** tick **AI partner** before you click Host, and a bot plays the other role.

Use the host's local IP on the same home network. Over the internet, use a VPN such as [Tailscale](https://tailscale.com) and the host's Tailscale IP (`100.x.y.z`). The game uses UDP port 7777.

## Controls

| | Mount | Rider |
|---|---|---|
| Move | W drive, A/D steer, S brake / back up (braking hard at speed skids), hold Shift: sprint (uses stamina; ramming enemies needs sprint speed; turning is wide at a sprint) | WASD (on foot) |
| Look | Mouse | Mouse (aims too) |
| Attack | Left click: stomp. Hold R, let go: **Launch Rider** (see below) | Left click: sword, or hold to draw the bow |
| Weapons | | 1 sword, 2 bow |
| Jump / block | Space: jump (while moving forward; costs stamina) | Right click with the sword out: raise the shield (blocks hits from the front, and protects the mount while seated; uses stamina) |
| Skills | Up to 3: tap Q = skill 1, hold Q + left click = skill 2, hold Q + right click = skill 3 (hold Q and let go = cancel) | Same as the mount |
| Other | Right click: zoom. Tab: upgrade picks (Survivors) | E dismount / remount, right click with the bow out: zoom. Tab: upgrade picks (Survivors). On foot you walk at 2 m/s |
| Revive | Hold F next to the downed rider (5 s). A rider downed inside a chalice shrine: hold F at the gold ring by its door | Hold F next to the downed mount (5 s) |

**Launch Rider** (mount, hold R): the horse gathers itself on its haunches while you hold, then bucks the seated rider forward when you let go. The rider flies through any enemies in the way (each takes a heavy hit and gets knocked back), lands on foot a few meters ahead, lies down a moment, and has to walk back and remount (E). Throws are longer and harder the longer you hold (up to 1 s) and the faster you're going: a charged sprint throws furthest. **Aim the height with the mouse** before you let go (the HUD shows it): tilt the camera down for a low throw straight through the enemies in front (and through barricades), up for a high lob over their heads that lands in the middle of the crowd. 10 s cooldown. Rider, watch for the gather.

Esc opens the pause menu: your stats and upgrades, Resume, Restart (host only), Main menu, Quit.

At 0 HP you're **downed**: you can't move or attack until your partner revives you. While the rider is seated, hits land on the mount. If you're both down, the run is lost.

**Stamina** (the thin bar at the bottom) drains while the mount sprints or the rider holds the shield up, and refills on its own. If it runs dry it turns red, and you can't use it again until it has refilled a bit.

## A run

The host picks the map in the menu (the joiner gets the host's). The run starts when both players are in.

**The Castle** (default) is a raid in **4 sections**: storm the field, fight along the outer wall, take the courtyard, then storm the keep. Each section has a goal shown at the top of the screen (for now: kill every enemy). Clearing it opens the **gate** ahead. Ride to the **campfire** behind it: it revives and fully heals you both, then each of you picks an upgrade for your own role, and the next section starts once you've both picked. Archers stand on the wall-walks; the ramps up are off the courtyard's south and east walls. If you're both down, the **whole run** starts over.

Other maps: **Arena** (100 × 100 m, rocks, pillars, low walls, plateaus with ramps; three sections), **The Drowned Valley**, and **The Gauntlet** (a tight, foggy test raid). The mount can jump low walls and 1 m ledges; enemies have to walk around.

**Survivors** (prototype): no objectives, just survive as long as you can in one big arena. Waves last 90 seconds and never stop; each one brings tougher, harder-hitting enemies. Every kill gives shared XP. Each level gives both of you one upgrade pick, and the game **doesn't pause**. Tap **Tab** to open your three cards, click one, and tap Tab again to close (the same cards wait for you). Picks bank without limit, so spend them in a quiet moment, but you're fully exposed while choosing and can't pick while downed. A gold diamond by your partner's HP bar shows how many picks they have banked. Levels 2, 5 and 9 are skill picks. A wipe or restart loses banked picks. Optional bonus events (a timed race, holding a summit, carrying a chalice) give extra XP. The run ends when you're both down; the results show the wave you reached.

From wave 3, watch for **Lancers**: one aims a red lane on the ground at you, the lane freezes, then it charges straight down it. If the lance hits you while mounted, the rider is thrown off and the horse is knocked down for a moment, whatever your stability or Brace. A charging Lancer goes straight through other enemies (only walls stop it). Get out of the lane once it freezes, or jump the lance. A stomp or full bow shot while it aims cancels the charge; after a miss it stands still for a few seconds, open to attack.

Enemies sometimes drop a **heart** (a glowing red ball; brutes and Lancers always drop one). Touch it to heal 15% of your max HP; it vanishes after 30 s. A player at full HP leaves it for their partner, and a heart the mount picks up with the rider seated heals whichever of you is lower. Damage you take shows under the crosshair, and both HP bars show current / max. The host can open **Upgrades** from the Esc menu (or F4) to add or remove upgrades for testing.

**Chainbridge** (prototype): a longer raid in six stages: clear the market, the moat guards (drop the bridge and cross), a ring course on a ridge, hold Signal Hill, clear the courtyard, then the rider fetches the Grail on foot and you escape.

**Combat Playground** is a practice field: launch lanes with single and triple walls (launch from the white stripes), blue sparring pads and two ramps. The host presses **Esc** for its controls: restart a lane, spawn enemies, turn their AI on or off, refill HP and stamina. Hits, shield blocks and missed swings now have their own sounds.

The mount is a horse with real legs, and it can fall:
- **Edges:** walking or running off a high edge (the plateaus) makes it stumble and fall, throwing the rider. Sprinting off clears the edge like a jump. The 1 m ledge is safe.
- **Logs:** the brown logs trip the mount if it sprints into them without jumping, throwing the rider. Slower, a log just blocks it. Jump them.
- **Knocked off:** the rider (now a knight with real arms and legs) flips through the air, lands on their back, and has to get up before they can walk, fight or remount.
- After a fall it lies there a moment, then gets up. Falls cost no HP. Enemies come in from the edges: **chasers** (fast, weak), **brutes** (slow, hit hard, can knock the rider off) and **archers** (keep their distance and shoot the rider; a red line shows where they're aiming, and you can block the arrow with the shield or hide behind cover). Hits are real: a swing or arrow has to actually reach a body, so aim up or down with the mouse, and walls block them (no hitting through a wall). Every hit has weight: the action freezes for a split second, the camera jolts and shakes, and what was hit flashes white.

**Weight:** everything has a mass. Light enemies (archers, chasers) get knocked around; brutes barely budge, and the mount hardly moves when hit. A hard enough hit **staggers** an enemy (it reels back and stops attacking for a moment); a light one just makes it flinch. Mounted, the sword hits harder the faster the mount closes on the target (up to double at a sprint); hold the click through the wind-up and let go for a wider powered slash. The rider's camera sits over the right shoulder. The rider's sword swing commits: the hit lands at the slash, and you can't raise the shield until the swing is over (a click pressed a little early is remembered). The mount has momentum: letting go of W coasts to a stop, S brakes. Falls are fast, and big drops make the mount stagger on landing: it keeps most of its speed but can't steer for half a second.

- **At campfires 1, 3 and 5:** pick a **skill** (up to 3, see Controls; the card shows which key it goes on, cooldowns show top left). Mount: *Intimidate* (roar: nearby enemies flee), *Brace* (no knockback, rider can't be knocked off; hits still hurt, and it doesn't stop a Lancer), *Rear Kick* (sends enemies behind you flying very far), *Flame Trail* (burning hoofprints for 4 s), *Poop* (3 mines behind you that make enemies fall over). Rider: *Javelin* (pins an enemy), *Motivate* (refills the mount's stamina, then it's free for 5 s), *Bomb* (lobbed blast; too close and it throws you off the horse), *Lasso* (drag the enemy you aim at to you), *Caltrops* (spikes ahead that hurt enemies on them).
- **At the other campfires:** pick **1 of 3**: stat boosts that stack (HP, armor, damage, stamina, knockback, launch distance, shorter skill cooldown; mount speed, turning, stamina refill and ram damage; sword speed and reach, bow draw speed; for both: critical hit chance and damage, health regeneration, revive speed; and rare ones: higher jump, an extra arrow per shot, arrows that pierce an enemy...) or one-time modifiers (mount: *Shockwave*, *Trample*; rider: *Triple Shot*, *Bleed*). Clear the last section to win. When the run ends, the host can restart or go back to the menu.
