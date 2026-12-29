# Mini Reading Games

A portrait, touch-first collection of 20 reading mini-games for a young child —
letters, words, and short sentences, built around spinners, fans, marbles, and
a scooter. No accounts, no tracking, no server: one static page plus its assets.

The hub is sticker-only: tap a sticker to open that game. Word difficulty is a
global Levels 1–5 setting (Level 1: 3-letter words with occasional 1-syllable
4-letter words → Level 5: tricky multi-syllable words) that applies to every
game; it lives in the parent menu (triple-tap). Spoken words are bundled voice
clips under `assets/voice/` — device text-to-speech is not used, because it is
silent in some Android WebViews.

## The 20 games

1. Marble Run — build-the-run word builder (see "Status" below)
2. Bridget's Fan
3. Throw the Spinner
4. Sail the Boat
5. Silly Sentence
6. Scooter Delivery
7. Fishing
8. Duck Parade
9. Glow Ball Hunt
10. Magnet Crane
11. Bubble Pop
12. Bath Bomb
13. Counting Drum
14. Rhyming Ramps
15. Beginning Sound Fan
16. Paint Splash
17. Word Train
18. Treasure Dig
19. Feather Catch
20. Story Paths

## How to run

Serve this folder with any static file server and open it in a browser
(portrait phone/tablet viewport is the design target):

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

Opening `index.html` directly from disk (`file://`) mostly works, but a local
server is recommended so every asset and voice clip loads the same way it does
when hosted. The only network dependency is Google Fonts (Fredoka + Nunito);
without it the games fall back to system fonts and still play.

## Layout

```
index.html            the whole app: hub, all 20 games, word banks, styles
icon.webp             app icon
assets/
  three.min.js        vendored Three.js (Game 1's 3D scene)
  cannon.min.js       vendored cannon.js (Game 1's physics)
  game-01..20.webp    hub stickers
  bg-*.webp           scene backgrounds
  marble-*.webp       marble-run piece art
  heroes-a.webp, props.webp, spr1..5.webp
  voice/*.mp3         bundled spoken-word clips (3,331 files)
```

All paths are relative (`assets/...`), so the folder runs standalone wherever
it is copied or hosted.

Assets in this repo are the compressed copies: images are WebP quality ~82
with metadata stripped, sized at or below their retina (2x) display size —
most were already there, so only files where re-encoding saved over 10% were
replaced. Voice clips are mono 32 kbps MP3 as generated. The vendored
Three.js/cannon.js are already minified; `index.html` is intentionally left
readable and unminified. Uncompressed originals live in the Muse Space source
(`river-s-reading-games`), not in this repo.

## Core spec

These rules govern every game; they are not polish notes.

- **80% game / 20% reading.** Actual games, not quizzes in costume. Reading is
  woven into play, never a gate in front of it.
- **At least 10 choices, with more interactions between choices.** A round is
  a sequence of real decisions and manipulations, not one tap among three.
- **No janky experiences at all.** Nothing floating, overlapping, misaligned,
  escaping its frame, passing through solid-looking objects, or fake-moving.
  Every visible object is physically what it looks like, aligned and anchored.
  If it looks solid, things collide with it; if it looks like a container,
  things land in it. Scripted/fake interaction is not acceptable — real
  physics only.
- **Free placement; wrong components naturally don't fit.** The child can put
  any piece anywhere — forcing the correct piece takes away the decision and
  the fun. Instead, correctness is physical: in Marble Run, letter-keyed
  connectors mean a correct letter sits flush and the channel aligns so the
  marble flows, while a wrong letter sits visibly crooked/raised, the channel
  misaligns, and the marble stalls or falls at that joint. A wrong build can
  never reach the end, the basket, or the cup — and placement is never steered
  or blocked.
- **Letters stay vertical at all times.** Letter badges are self-righting
  wheels: a disc on an axle with a hidden bottom weight, gentle pendulum
  settle, upright in the tray, placed, flipped, mid-drag, and mid-seesaw-tip.
  Never a tilted letter at rest.
- **Calm and full-screen.** No small framed stage, no clickbait/chaotic
  motion: things move only when clicked/touched, then physics owns them.
  No guiding hand, no explanatory text — the game must read clearly without
  instructions. Easy-to-read words, big touch targets.
- **HOME is always reachable.** A clear home icon, center-bottom, in every
  game, never overlapped by game content.
- **Speaker says the word.** A big, always-visible play-the-word speaker
  button; voice comes only from that button (tapping scenery never speaks).

## Status

- **Game 1, Marble Run, is the exemplar.** It was rebuilt as a real 3D WebGL
  scene (vendored Three.js + cannon.js) after the 2D raster version kept
  producing exactly the jank the core spec bans — floating balls, letters
  escaping the sign, a bell that was a moving rectangle, a tub that was just
  a picture. In 3D the geometry *is* the collider: funnel bowl, basket, cup,
  bell, seesaw, and lid are all real, and occlusion comes free. It has the
  wooden play button (green triangle), free placement with
  wrong-components-don't-fit, self-righting letter wheels, and speaker-only
  voice. It is much better than the 2D version but not yet final-approved;
  known gaps include some piece/material combinations that can stall a marble
  mid-run (it fades and can be re-released) and a funnel orbit shorter than
  the old 2D spiral.
- **Games 2–20 are pending.** They still run on the earlier 2D engine and have
  not yet been rebuilt to the Game 1 standard. They stay untouched until
  Game 1 is approved as the template; then each gets the same treatment —
  full-screen, real physics, no jank — one at a time.

## Notes for contributors

- Keep everything in this folder self-contained: relative asset paths only,
  no build step, no server code.
- New spoken words need a matching clip in `assets/voice/<word>.mp3`; word
  banks draw with no-repeat shuffle-bags per game + level.
- Before calling a change done, look at it: check alignment, margins, and
  anchoring in a portrait viewport, and confirm nothing overlaps HOME or
  escapes its frame.
