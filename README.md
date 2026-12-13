# Beat-Off

A couch (and soon online) co-op rhythm game set in a busy kitchen. One to four chefs run between drum stations; cards on the right show each player's next instrument with a draining timer, and hitting the station right as the bar runs out plays the drum and builds the shared groove. Level 2 adds a looper: record a bar of your part, loop it, and run on to layer up the song.

Made by Jan Brascamp and Sam Ling.

Play: https://linglab.org/beat-off

## Controls

| Player | Move | Hit | Loop |
| --- | --- | --- | --- |
| P1 | W A S D | E or Space | Q |
| P2 | Arrows | / or Right Shift | . |
| P3 | I J K L | O | U |
| P4 | Numpad 8 4 5 6 | Numpad 0 | Numpad . |

Gamepads: stick to move, A to hit, B or X to loop, Start to start or pause.

## Online

Pick **Online** on the title screen, then **Create a room**. You get a 4-letter code and a link (`linglab.org/beat-off/?room=ABCD`) to send; up to four chefs in total, and each screen can have one or two players. The first one in the room is the host and picks the level and tempo.

How it works: every screen runs the whole game. The host's Start sends one message with a random seed, the station layout, who owns which seat and a start time on the host's clock; guests keep estimating the host's clock (ping every 0.6 s, best round trip wins), so every screen builds the same song and starts it together. Each screen judges its own players' hits and sends them on, along with positions and loop presses; the host sends the running score so totals agree. A teammate's hit is heard on your screen about one network hop late.

Messages go through the small room relay on Sam's Cloudflare account (`crush-commando-mp.samuelling.workers.dev`, shared with Crush Commando, Brick Ninja and Slots Versus Resources). Rooms are prefixed `beatoff-` there. To test against a local relay, add `?server=ws://localhost:8787`; `&debug=1&bot=1` exposes `window.__bo()` and lets the chefs play themselves.

Everything (graphics, synth, song, networking) lives in `index.html`; there is no build step.
