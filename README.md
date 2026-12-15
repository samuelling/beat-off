# Beat-Off

A co-op rhythm game for one to eight chefs, on one screen or online. Chefs run between drum stations; a ring in your color marks the station of your next note, a second ring closes onto it, and hitting the station as the rings meet plays the drum and builds the shared groove. The Looper style adds recording: play a bar of your part, loop it, and run on to layer up the song. Seven places, each with its own look and its own take on the song.

Made by Jan Brascamp and Sam Ling.

Play: https://linglab.org/beat-off

## Modes

- **Beat-Off alone**: 1 to 4 players on one screen (keyboards, gamepads, or touch for P1).
- **Beat-Off with friends**: a private room with a 4-letter code and a link; up to 8 chefs across any mix of screens, keyboards and phones.
- **Beat-Off with strangers**: drops you into an open room with free seats (or opens one). Open rooms start rounds by themselves, and other people's voices start muted.

## Places

Each place has its own room art, props, lighting, chef headwear, ambient sounds and its own song: groove (drum parts, swing), chords, bass line, melody, lead voice, kit sounds and reverb. All songs share one arrangement (intro, verses, build, choruses, breakdown, finale), and the floor plan is the same everywhere, so every place plays the same way.

| Place | Groove | Sound |
| --- | --- | --- |
| Beat-Off on the beach | calypso, I–IV–V7–I in G | steel drum lead, bongos, waves |
| Beat-Off in the grocery store bathroom | bossa nova, ii–V–I–VI in C | muzak electric piano, big tiled reverb, drips |
| Beat-Off at work | swing with a walking bass, ii–V–I–VI in D | office-jazz vibraphone, keyboard clatter, a phone |
| Beat-Off in your basement | garage rock, i–III–IV–VI in E minor | fuzz bass, plucked lead, furnace hum, one bare bulb |
| Beat-Off at the holiday party | holiday shuffle, I–vi–ii–V7 in C | glockenspiel, sleigh bells, string lights, clinking glasses |
| Beat-Off in your shed | bluegrass boom-chick, I–IV–I–V7 in G | banjo, anvil and bucket, crickets |
| Beat-Off in the kitchen | Jan's original Beat Kitchen, in C | chimes |

## The crowd

Playing well brings the place to life. A crowd meter in the top strip follows the team's recent hit quality (a running average, so one miss never kills the party), and at each bar line the crowd level moves at most one step:

| Level | Music | Room |
| --- | --- | --- |
| 0 | dark, quiet chords and the bass on beat one | as built |
| 1 | the full bass line | 3 dancers on the empty counters |
| 2 | the chords open up | lights in the place's own colors, 6 dancers |
| 3 | an arpeggio in the place's lead voice | moving floor spots, 8 dancers |
| 4 | offbeat chord stabs, a cheer at the top of each phrase | beat pulse and sparkles, 10 dancers |

It drops a level only when the meter falls well below that level's threshold. Online, the host sends the meter with the score. With reduced motion turned on, the lights are only a calm tint. `&bot=0.6` makes the debug bot hit only 60% of its notes.

## Controls

| Player | Move | Hit | Loop |
| --- | --- | --- | --- |
| P1 | W A S D | E or Space | Q |
| P2 | Arrows | / or Right Shift | . |
| P3 | I J K L | O | U |
| P4 | Numpad 8 4 5 6 | Numpad 0 | Numpad . |

Gamepads: stick to move, A to hit, B or X to loop, Start to start or pause.

## Online

Pick **Beat-Off with friends**, then **Create a room**. You get a 4-letter code and a link (`linglab.org/beat-off/?room=ABCD`) to send; up to eight chefs in total, and each screen can have zero (a big screen that only hosts), one or two players. The first one in the room is the host and picks the place, style and tempo. Phones get a stick and Hit/Loop buttons, and can turn **Sound here** off to act as a controller next to the big screen (they then judge on the big screen's timing). Voice chat: hold V or the Talk button (WebRTC, ported from MEGAjam's Talkback; STUN only, so a few strict networks won't connect).

Open rooms (with strangers) list themselves in four small lobby rooms on the same relay (`beatoff-lobby-0..3`), which hold each open room's code, chef count and whether a round is on. The relay allows 8 connections per room.

How it works: every screen runs the whole game. The host's Start sends one message with a random seed, the station layout, who owns which seat and a start time on the host's clock; guests keep estimating the host's clock (ping every 0.6 s, best round trip wins), so every screen builds the same song and starts it together. Each screen judges its own players' hits and sends them on, along with positions and loop presses; the host sends the running score so totals agree. Clock corrections are slewed (at most 20 ms per second) so notes never jump.

Teammates on the beat: when a chef is standing at the station for their next note shortly before it's due, their screen sends a "ready" so every other screen schedules that drum at its exact time, instead of when the hit arrives a network hop later. Walking away before the beat cancels it. The lead is set per player from everyone's measured ping (half the two round trips plus 50 ms, 80 to 400 ms). The trade-off: if a ready teammate still misses, you hear that drum anyway (the miss still shows and counts). In tests with 200 ms one-way lag, 31 of 32 teammate hits landed on the beat.

## Timing

Hits are judged, and rings drawn, against the time you *hear*, not the time the sound is scheduled, so Bluetooth speakers don't cost you Perfects. By default the delay comes from the browser (`outputLatency + baseLatency`). The **Timing check** (K, from the menu or lobby) plays 16 beats; you tap along and it stores the median offset in this browser, which also covers keyboard and reaction lag.

Messages go through the small room relay on Sam's Cloudflare account (`crush-commando-mp.samuelling.workers.dev`, shared with Crush Commando, Brick Ninja and Slots Versus Resources). Rooms are prefixed `beatoff-` there. To test against a local relay, add `?server=ws://localhost:8787`; `&debug=1&bot=1` exposes `window.__bo()` and lets the chefs play themselves.

Everything (graphics, synth, song, networking) lives in `index.html`; there is no build step.
