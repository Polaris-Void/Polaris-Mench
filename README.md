<div align="center">

<img src="PREVIEW.png" alt="Polaris Mench — a live match: the wooden board, tokens on the track, the die in Red's yard" width="100%">

English | [فارسی](README.FA.md)

**Polaris Mench, complete in one HTML file — desktop & mobile, Persian & English.**

**Polaris Mench** (پولاریس منچ) is a full Mench table inside a single `index.html`: a warm wooden board you orbit, tilt and zoom with mouse, touch or keyboard; shaped tokens in three designs and eight colours; bots at three levels — or pass-and-play with up to four friends on one device; the complete classic ruleset — yard exits on a 6, captures, safe start squares, two-token blockades, bonus rolls, the third-six pass and the exact-finish home lane; eight match modes including 2-vs-2 teams; automatic saving that lets you put a match down and pick it up later exactly where it stood; and a Persian/English interface that swaps language with one tap while the layout itself stays fixed left-to-right in both languages (Persian text reads right-to-left inside its fixed slots). The WebGL engine, the Persian typography and even the sound effects are baked into the file — it plays from a double-click with no install, no server, no account, and the browser is *forbidden by policy* from making a single network request.

**V6 · Polaris Mench · 8 match modes · ≈751 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy-data)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#install)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy-data)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Play online](https://polaris-void.github.io/Polaris-Mench/#lang=en)** · **⬇ [Download Polaris-Mench.html (V6)](https://github.com/Polaris-Void/Polaris-Mench/releases/download/V6/Polaris-Mench.html)** · [Features](#features) · [Match modes](#match-modes--one-board-eight-ways-to-play) · [Controls](#controls--shortcuts)

</div>

---

"Polaris Mench" = **Polaris** (the North Star — the fixed point every navigator aims by) + **Mench** (منچ — the Persian name of the classic Ludo): the timeless board game, charted toward a fixed star.

## Why a single file?

Most web games are tenants of somebody else's infrastructure: an account, a CDN, a patch server — and the day any of those disappears, your game stops working. Polaris Mench takes the opposite bet: everything the game will ever need is decided the moment you receive the file.

<table width="100%">
<thead><tr><th align="left"></th><th align="left">Typical web game</th><th align="left">Polaris Mench</th></tr></thead><tbody>
<tr><td align="left">Internet</td><td align="left">required, every session</td><td align="left">never — the file ships everything</td></tr>
<tr><td align="left">Install</td><td align="left">account, store, launcher</td><td align="left">double-click one file</td></tr>
<tr><td align="left">Sounds &amp; fonts</td><td align="left">fetched from a CDN</td><td align="left">embedded — zero downloads</td></tr>
<tr><td align="left">Privacy</td><td align="left">analytics beacons</td><td align="left">no request is even possible (CSP)</td></tr>
<tr><td align="left">Shelf life</td><td align="left">dies when the server does</td><td align="left">runs as long as browsers run</td></tr>
</tbody></table>


You can put `index.html` on a USB stick, e-mail it to yourself, or bury it in an archive for ten years — open it and it plays, online or off.

## The engine and the stage

The game is deliberately cut into two halves that never leak into each other:

- **A pure rules engine.** The board (an 11×11 classic Ludo track: 40 outer cells + a 4-square coloured home lane per seat), legal-move generation, captures, blockades, bonus rolls and win detection are plain functions over a small state object — no DOM, no `THREE`, no rendering. The same engine drives the screen, the bots and the tests.
- **A WebGL stage that only renders.** three.js r160 draws the board, the tokens and the dice and reads *nothing but engine state*: it can be replaced, paused or re-skinned without touching a single rule.
- **Bots are honest players.** The AI reads the engine's legal moves and scores them — it never peeks at the coming dice or bends a rule; the self-tests prove every level finishes full games in every mode.
- **Preferences never touch the rules.** Language, speed, sound, camera — all of it is presentation. Switching them mid-turn cannot change what is legal.

## What makes it different

- **A real table, not a CSS board.** Orbit freely (drag / arrows), zoom (wheel / pinch), pan, and let the *auto-follow camera* glide behind whoever is playing — or take over with free view. Keyboard, mouse and touch are all first-class.
- **Persian is a first-class citizen, not a skin.** The whole interface — lobby, banners, log, dialogs, digits — is authored in Persian on the same steady English-style layout, with Vazirmatn embedded; English is the guest with the same care. One tap flips the two, and the button always shows the *other* language's label.
- **Rules with teeth.** Safe start squares, blockades that rivals can neither land on nor pass while your own tokens cross freely, bonus rolls for a 6 / a capture / entering the home lane, a third consecutive 6 passing the turn unplayed, and a home lane that demands exact rolls — no overshooting.
- **Team play that actually cooperates.** In 2-vs-2 the victory is shared, and a player who finishes first keeps driving their partner's tokens instead of idling.
- **Leaving is always safe.** The match autosaves after every turn into a hardened, schema-validated save; a corrupted blob recovers to a clean lobby instead of a crash, and old save formats are migrated.
- **Offline is enforced, not promised.** A strict Content-Security-Policy (`default-src 'none'`, `connect-src 'none'`) plus fully inline fonts, styles and scripts means the browser *cannot* phone home even if it were asked to.
- **It checks itself.** 36 self-tests — rules, i18n parity, LTR layout lock, save round-trips, seat wiring, and full simulated games in all 8 modes × 3 bot levels — run right in the browser (`?test=1`).

## Features

- **Complete classic ruleset** — exit the yard on a 6 (up to three tries while your yard is full), move clockwise, capture lone rivals on ordinary squares, safe start squares, two-token blockades, bonus rolls, the third-six pass, an exact-finish home lane, and finished tokens that can shuffle within the lane to free their outer squares.
- **Eight match modes** — duels, last-man-against-many, 2-vs-2 teams, 3-vs-1, and free-for-alls for 2–4 (table below).
- **Three bot levels + pass-and-play** — fill any seat with a bot (Easy / Normal / Hard) or hand the device around the table; mix humans and bots freely in the lobby.
- **Three token designs × eight colours** — Classic, Shah (a little crown-topped pawn) and Dome, on eight seat colours; every player picks their look in the lobby.
- **A lobby with memory** — tabs for *vs AI* and *Friendly*, eight mode chips, per-seat colour / model / bot-level pickers; the whole setup is remembered for next time.
- **A cinematic camera** — auto-follow behind the active player, free orbit, one-tap recenter.
- **Game speed 0.5×–6×** — slow the camera down for guests or fast-forward the bots; one button.
- **Turn log** — every roll, exit, capture and homecoming is recorded in a slide-out drawer, in your language.
- **Synthesized sound** — dice, captures and victories are generated live with WebAudio oscillators and noise; there is not a single audio file, and a mute button.
- **Autosave & recovery** — one localStorage entry (`ludo3d.save.v2`), validated on load, migrated from the older format, and recovered cleanly when broken; the lobby's setup is saved with it.
- **Two languages, one steady layout** — every word, label and digit swaps in place; the layout itself never mirrors. Zero page reload.
- **Vazirmatn embedded** — the variable Persian font ships as base64 `woff2` in three unicode-range subsets; no font ever downloads.
- **Hard CSP** — `default-src 'none'`, `connect-src 'none'`, everything inline; external references are refused at build time, not just at runtime.
- **Steady on phones** — the board is sized to the stable small viewport (`100svh`) and ignores the height-only resizes of a mobile browser's showing/hiding URL bar, so the table never flickers or jumps while you touch it; touch devices also get a capped drawing buffer, lighter materials and no glass-blur compositing over the canvas, with adaptive resolution only after sustained slow frames.
- **36 self-tests** — one URL (`?test=1`) opens a panel and runs them in your browser.

## The rules, in brief

1. Roll the die on your turn. A token leaves its yard only on a 6, landing on your start square; while all four tokens are still in the yard you may roll up to three times.
2. Move one token exactly the number rolled, clockwise around the track — tap a glowing token or its destination marker.
3. Landing on a lone rival token on an ordinary square captures it: back to its yard.
4. Start squares are safe — no captures there, and any number of tokens may share them.
5. Two of your own tokens on one ordinary square form a **blockade**: rivals can neither land on it nor pass it, while your own tokens cross freely.
6. A 6, a capture or moving a token **into its home lane** earns a **bonus roll**; a third 6 in a row is not played — the turn passes and earlier moves stand.
7. After a full lap a token enters its 4-square coloured home lane; each square holds one token and overshooting is not allowed.
8. Finished tokens rest on the home squares and may advance inside the lane to free their outer squares.
9. The first player (or team) to bring all four tokens home wins; in team play a finished player keeps moving the partner's tokens.
10. Matches save automatically — leave and return anytime; the lobby remembers your setup too.

## Match modes — one board, eight ways to play

<table width="100%">
<thead><tr><th align="left">Mode</th><th align="left">Active seats</th><th align="left">Sides</th><th align="left">In &quot;vs AI&quot; you get</th></tr></thead><tbody>
<tr><td align="left"><strong>1 vs 1</strong></td><td align="left">2</td><td align="left">A vs B</td><td align="left">one rival bot</td></tr>
<tr><td align="left"><strong>1 vs 2</strong></td><td align="left">3</td><td align="left">one against two</td><td align="left">two rival bots</td></tr>
<tr><td align="left"><strong>1 vs 3</strong></td><td align="left">4</td><td align="left">one against three</td><td align="left">three rival bots</td></tr>
<tr><td align="left"><strong>2 vs 2 · Teams</strong></td><td align="left">4</td><td align="left">A+A vs B+B</td><td align="left">one partner bot, two rivals</td></tr>
<tr><td align="left"><strong>3 vs 1</strong></td><td align="left">4</td><td align="left">A+A+A vs B</td><td align="left">two partner bots, one rival</td></tr>
<tr><td align="left"><strong>Free-for-all · 2</strong></td><td align="left">2</td><td align="left">everyone solo</td><td align="left">one rival bot</td></tr>
<tr><td align="left"><strong>Free-for-all · 3</strong></td><td align="left">3</td><td align="left">everyone solo</td><td align="left">two rival bots</td></tr>
<tr><td align="left"><strong>Free-for-all · 4</strong></td><td align="left">4</td><td align="left">everyone solo</td><td align="left">three rival bots</td></tr>
</tbody></table>


In the *Friendly* tab the same layouts become pass-and-play seats — all humans, one device, one turn each. Team modes share a single victory: the first side to bring **all eight** tokens (four per player) home wins, and a finished player keeps piloting the partner's tokens.

## The bots

Every level reads only the engine's legal moves and scores them — none of them cheats.

<table width="100%">
<thead><tr><th align="left">Level</th><th align="left">How it plays</th></tr></thead><tbody>
<tr><td align="left"><strong>Easy</strong></td><td align="left">plays almost at random, taking a capture only about half the time one is available — a gentle opponent for children and newcomers</td></tr>
<tr><td align="left"><strong>Normal</strong></td><td align="left">scores every legal move — captures, home arrivals, safe squares, forming blockades, plain progress — and keeps an eye on danger, with a healthy dose of human-like sloppiness</td></tr>
<tr><td align="left"><strong>Hard</strong></td><td align="left">the same scoring with sharp weights and almost no randomness: it hunts captures, dodges threatened squares, builds blockades and races for home</td></tr>
</tbody></table>


And the honest part: the self-tests **simulate complete games for every mode × every level** and require them to finish — a bot that stalls or breaks the rules cannot pass the build.

## Usage

Pick a tab, pick a mode, dress the seats and press **Start game**. From then on the dock at the bottom is your dice: press **Roll dice** (or `Space`), tap a glowing token — or its destination marker — and watch the camera hand over to the next player.

Preferences are remembered where they belong:

<table width="100%">
<thead><tr><th align="left"></th><th align="left"><strong>Always on</strong></th><th align="left"><strong>Per game</strong></th></tr></thead><tbody>
<tr><td align="left">Speed, sound, camera, language</td><td align="left">remembered across sessions</td><td align="left">one tap on the toolbar</td></tr>
<tr><td align="left">Seat colours, token models, bot levels</td><td align="left">chosen in the lobby</td><td align="left">saved with the match</td></tr>
</tbody></table>


## Controls & shortcuts

<table width="100%">
<thead><tr><th align="left">Input</th><th align="left">Action</th></tr></thead><tbody>
<tr><td align="left">Drag (mouse / trackpad)</td><td align="left">orbit the table</td></tr>
<tr><td align="left">Wheel / two-finger scroll</td><td align="left">zoom</td></tr>
<tr><td align="left">Right-drag</td><td align="left">pan</td></tr>
<tr><td align="left">One finger / pinch / two fingers</td><td align="left">orbit / zoom / pan on touch</td></tr>
<tr><td align="left"><code>Space</code></td><td align="left">roll the dice</td></tr>
<tr><td align="left"><code>←</code> <code>→</code> / <code>↑</code> <code>↓</code></td><td align="left">orbit / tilt the camera</td></tr>
<tr><td align="left"><code>+</code> / <code>−</code></td><td align="left">zoom</td></tr>
<tr><td align="left"><code>R</code></td><td align="left">recenter the camera</td></tr>
<tr><td align="left"><code>F</code></td><td align="left">fullscreen</td></tr>
<tr><td align="left"><code>L</code></td><td align="left">turn log</td></tr>
<tr><td align="left"><code>S</code></td><td align="left">game speed</td></tr>
<tr><td align="left"><code>Esc</code></td><td align="left">close panels</td></tr>
<tr><td align="left">Camera button</td><td align="left">auto-follow (behind the active player) / free view</td></tr>
</tbody></table>


## Languages — one steady layout

- One button flips the entire interface between **فارسی** and English — no reload, no restart; while the UI is English the button reads *فارسی*, and in Persian it reads *EN*, so the label always tells you what you can switch to.
- The switch is textual, never structural: the document stays locked to the English layout (`dir=ltr` in both languages), every panel, drawer, chip row and button keeps its exact position, and the Persian UI uses Persian digits and proper right-to-left word flow inside its fixed slots.
- The **Vazirmatn** variable font (three `woff2` unicode-range subsets) is embedded as base64 — the same typeface renders on every machine, with no font downloads and no FOUT.
- The self-tests assert EN/FA string parity key-by-key, so one language can never silently miss a translation the other got.

## Install

<a name="install-desktop"></a>
### Desktop

1. Download **`index.html`** from this repository (or a release).
2. Double-click it. It opens in your browser and you are at the lobby.
3. That's all — keep the file anywhere (USB stick, network share, e-mail); it is the whole game.

Prefer zero downloads? The same single file runs in a browser tab from this repository's GitHub Pages link — `https://polaris-void.github.io/Polaris-Mench/#lang=en`.

<a name="install-mobile"></a>
### Mobile

1. Get `index.html` onto the phone — download it from the repo, or copy it over USB / messaging.
2. Open the file with your browser (*Files → open with → Chrome / Firefox*, or tap it in the Downloads list).
3. It runs and saves locally from then on — no connection needed, on the couch or on a plane.

## How it works

1. **One file, five ingredients.** At build time, esbuild bundles the game plus three.js r160 into a single IIFE; the stylesheet, the Persian fonts, the DOM and the boot code are stitched around it — and the build re-reads the artifact to assert: CSP present, `connect-src 'none'`, zero external `link`/`script`/`@import`/`url()` references.
2. **A pure engine.** The track (40 cells), the four home lanes, START/SAFE constants and all of move generation, capture, blockade, bonus and win logic are plain functions on a state object — deterministic, render-free, and therefore unit-testable.
3. **A WebGL stage.** three.js r160 renders the wooden board, RoundedBoxGeometry-based tokens and a tumbling die, lit through a PMREM room environment; OrbitControls supplies mouse, touch and keyboard camera control.
4. **Bots.** A scoring function evaluates captures, home arrivals, safe squares, blockades, progress and threat exposure; the three difficulty levels differ in weights and randomness only — and never look at the next dice.
5. **Persistence.** Every turn is autosaved as `{v:2, game, settings}` into one localStorage key; on load the blob is schema-validated (phase, mode, dice range, log, scores), the previous `v1` format is migrated, and anything unreadable falls back to a clean lobby.
6. **Sound.** Rolls, captures and wins are synthesized at runtime with WebAudio oscillators and noise buffers — zero audio files to load or license.
7. **Network kill-switch.** The CSP forbids every fetch source (`default-src 'none'`) and every connection (`connect-src 'none'`); with all fonts, scripts and images inline, the page has nothing to request and nowhere to request it from.
8. **Graceful failure.** If WebGL cannot start, the file explains itself in both languages instead of showing a black screen.

<a name="project-structure"></a>
## Project structure

```
Polaris-Mench/
├── index.html        # the whole game — the only runtime file, open this
├── README.md         # this documentation (English)
├── README.FA.md      # مستندات فارسی
├── LICENSE           # Apache-2.0
├── SECURITY.md       # security policy & disclaimer
├── PREVIEW.png       # gameplay hero — English, live match
└── PREVIEW.FA.png    # gameplay hero — Persian UI, steady layout
```

The repository is deliberately just these seven files — the game needs nothing else, and nothing else ships.

<a name="privacy-data"></a>
## Privacy & data

Polaris Mench makes **no network requests** and collects no data. There is no account, no analytics, no error reporting and no CDN round-trip — and unlike a privacy policy, this one is enforced by the browser's own CSP.

<table width="100%">
<thead><tr><th align="left">Question</th><th align="left">Answer</th></tr></thead><tbody>
<tr><td align="left">Network requests</td><td align="left">none — <code>connect-src &#x27;none&#x27;</code> makes them impossible</td></tr>
<tr><td align="left">Account / sign-in</td><td align="left">none</td></tr>
<tr><td align="left">Analytics / telemetry</td><td align="left">none</td></tr>
<tr><td align="left">Data stored</td><td align="left">one localStorage entry (<code>ludo3d.save.v2</code>) — the match and your preferences; it never leaves the device</td></tr>
<tr><td align="left">Permissions asked</td><td align="left">none</td></tr>
<tr><td align="left">Removing your data</td><td align="left">clear the browser&#x27;s site storage — the game rebuilds cleanly next launch</td></tr>
</tbody></table>


## Requirements

- A modern browser with WebGL: Chrome, Edge, Brave, Vivaldi, Opera, Firefox or Safari — desktop, and on phones any browser that can open a local HTML file (Chrome / Firefox on Android).
- About 751 KiB of disk (and ~266 KB gzipped if you serve it over a network anyway).
- Nothing else — no server, no build, no account, no font downloads.

<a name="self-tests"></a>
## Self-tests

Open `index.html?test=1` and the results panel appears by itself — or call `LudoTest.run()` from the console on that same `?test=1` load (the test hook is not exposed in normal play, and the run restores your real game and save untouched). 36 checks, all green on the shipped file:

- **i18n** — EN/FA key parity, every DOM `data-i18n` hook resolved, Persian digits, LTR layout lock, Vazirmatn actually applied.
- **Engine rules** — yard exit only on 6, exact home-lane finish (no overshoot), captures on ordinary squares only (never on safe squares, teammates or the home lane), blockades blocking rivals — including home-lane entry — while own tokens cross, bonus roll on 6 / capture / entering the home lane, third-6 passes unplayed, three-try yard entry, win detection solo and team.
- **Seats & persistence** — colour/model round-trips, inactive seats never sharing a colour, save/load byte-exact round-trip, invalid blobs rejected.
- **Bots** — full games simulated for **all 8 modes × 3 levels** (plus a mixed-seats game) and required to finish.

The panel is click-to-dismiss and never ships in normal play.

## FAQ

**Does it ever touch the network?**
Never. There is nothing to fetch and nowhere to phone home — the CSP forbids it, and the build proves there are no external references.

**Where does my match go when I close the tab?**
Into one localStorage entry on your own device. Reopen the file and you are back at the exact dice you left.

**Can I really play with friends?**
Yes — up to four on one device (pass & play), including 2-vs-2 teams. Online play is deliberately absent: there is no server, so there is nothing to connect to.

**Does it work on a phone?**
Yes — touch orbit/zoom/pan are native, the lobby reflows to phone width (portrait and landscape), the board stays put when the browser URL bar shows or hides, and the file runs straight from local storage.

**Why is the file ~751 KiB?**
Because it carries everything: three.js r160, the complete Vazirmatn Persian font (three subsets), the sounds' synthesizer and the game itself. It is one download, once.

**Is the code readable?**
The shipped file is minified for size, but nothing is hidden: the CSP, the save schema and all 36 self-tests (`index.html?test=1`) run in the open and can be inspected, and this README documents the architecture end to end.

**The page says "Board unavailable"?**
Your browser or device could not start WebGL — enable hardware acceleration (or update the browser) and reload. The message is bilingual; nothing else on the page is broken.

**Does the lobby remember my seat picks?**
Yes — colours, token models, bot levels and the mode chip are saved with the match.

## Roadmap

Everything above ships in the current file — nothing is gated, promised or "coming soon". The honest list of ideas beyond it: more token designs and board themes, and whatever lands in [Issues](https://github.com/Polaris-Void/Polaris-Mench/issues).

## Security

To report a vulnerability or unintended behavior, open a report in the [Issues](https://github.com/Polaris-Void/Polaris-Mench/issues) tab with reproduction steps. The full policy and legal disclaimer live in [SECURITY.md](SECURITY.md). As the game makes no network requests and stores nothing outside `localStorage`, its attack surface is deliberately tiny — but every report is welcome.

## Acknowledgements

The rendering engine is [three.js](https://github.com/mrdoob/three.js) r160 (MIT License, © 2010–2024 three.js authors), bundled locally. The Persian typography is [Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar and contributors (SIL Open Font License 1.1), embedded as base64 subsets. The complete license texts of both are embedded inside `index.html` itself.

## License

Code and documentation are released under the [Apache License 2.0](LICENSE). Bundled third-party works keep their own licenses as noted above.
