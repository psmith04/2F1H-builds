# 2F1H playtest builds

Playtest builds of **2F1H** (working title), a co-op game for two: one player is the **mount**, the other is the **rider** on its back. Early and rough, with placeholder art.

## Download

**[Latest build](https://github.com/psmith04/2F1H-builds/releases/latest)**: download the `.exe` under *Assets*. Nothing to install; it runs as is.

Windows will probably say **"Windows protected your PC"** the first time, because the game isn't code-signed. Click **More info**, then **Run anyway**.

**Both players must run the exact same build.** The version label is in the bottom-right corner, e.g. `v0.2.1 (743efc4)`. The host turns away anyone whose label differs.

## Playing together

1. **Host:** pick a role (Mount or Rider) and click **Host**. If Windows asks about the firewall, click **Allow**.
2. **Joiner:** type the host's IP address, pick the other role, and click **Join**.

Use the host's local IP on the same home network. Over the internet, use a VPN such as [Tailscale](https://tailscale.com) and the host's Tailscale IP (`100.x.y.z`). The game uses UDP port 7777.

## Controls

| | Mount | Rider |
|---|---|---|
| Move | W/S drive, A/D steer | WASD (on foot) |
| Look | Mouse | Mouse (aims too) |
| Attack | Left click: stomp | Left click: sword, or hold to draw the bow |
| Weapons | | 1 sword, 2 bow |
| Jump / block | Space: jump | Right click with the sword out: raise the shield (blocks hits from the front, and protects the mount while seated) |
| Other | Right click: zoom | E dismount / remount, V switch view, right click with the bow out: zoom |
| Revive | Hold F next to the downed rider (5 s) | Hold F next to the downed mount (5 s) |

Esc frees the mouse, and clicking the game window grabs it again.

At 0 HP you're **downed**: you can't move or attack until your partner revives you. While the rider is seated, hits land on the mount. If you're both down, the run starts over.
