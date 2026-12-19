# 2F1H playtest builds

Playtest builds of **2F1H** (working title), a co-op game for two: one player is the **mount**, the other is the **rider** on its back. Early and rough, with placeholder art.

## Download

**[Latest build](https://github.com/psmith04/2F1H-builds/releases/latest)**: download the `.exe` under *Assets*. Nothing to install; it runs as is.

Windows will probably say **"Windows protected your PC"** the first time, because the game isn't code-signed. Click **More info**, then **Run anyway**.

**Both players must run the exact same build.** The version label is in the bottom-right corner, e.g. `v0.3.2 (ceb6720)`. The host turns away anyone whose label differs.

## Playing together

1. **Host:** pick a role (Mount or Rider) and click **Host**. If Windows asks about the firewall, click **Allow**.
2. **Joiner:** type the host's IP address, pick the other role, and click **Join**.

Use the host's local IP on the same home network. Over the internet, use a VPN such as [Tailscale](https://tailscale.com) and the host's Tailscale IP (`100.x.y.z`). The game uses UDP port 7777.

## Controls

| | Mount | Rider |
|---|---|---|
| Move | W/S drive, A/D steer, hold Shift: sprint (uses stamina; ramming enemies needs sprint speed) | WASD (on foot) |
| Look | Mouse | Mouse (aims too) |
| Attack | Left click: stomp | Left click: sword, or hold to draw the bow |
| Weapons | | 1 sword, 2 bow |
| Jump / block | Space: jump | Right click with the sword out: raise the shield (blocks hits from the front, and protects the mount while seated; uses stamina) |
| Other | Right click: zoom | E dismount / remount, V switch view, right click with the bow out: zoom |
| Revive | Hold F next to the downed rider (5 s) | Hold F next to the downed mount (5 s) |

Esc opens the pause menu: your stats and upgrades, Resume, Restart (host only), Main menu, Quit.

At 0 HP you're **downed**: you can't move or attack until your partner revives you. While the rider is seated, hits land on the mount. If you're both down, the run is lost.

**Stamina** (the thin bar at the bottom) drains while the mount sprints or the rider holds the shield up, and refills on its own. If it runs dry it turns red, and you can't use it again until it has refilled a bit.

## A run

The run starts when both players are in. Survive **5 waves** of enemies; clearing a wave revives and fully heals you both, then each of you picks **1 of 3 upgrades** for your own role (more HP, armor, damage...). The next wave starts once you've both picked. Clear wave 5 to win. When the run ends, the host can restart or go back to the menu.
