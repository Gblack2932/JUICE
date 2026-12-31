# JUICE — The Video Game

An 8-level 2D platformer by **Ghetto Geekz**, built from a hand-drawn picture of four friends — redrawn as real animated characters you can play.

**▶ Play it live: https://gblack2932.github.io/JUICE/**

No downloads. No sign-up. Works on your phone and your computer — keyboard or touch.

## How to play

Run the neighborhood, **collect every cassette tape** in the level, then **reach the boombox** to clear the stage and move to the next level.

Watch out for **security**: a guard walks in every so often. If he spots you, he gives chase — and if he catches you, **he takes all the tapes you collected in that level** and you start the stage's collecting over from your last safe spot. Outrun him and break his line of sight, and he gives up. Falling costs you nothing — your tapes stay yours. Only the guard takes tapes.

## Choose your player

| Character | Look |
|---|---|
| **Raheem** | Red jacket |
| **Bishop** | Blue hoodie |
| **GEE-Q** | Bucket hat & coat |
| **STEEL** | Camo bucket, the big man of the crew |

Pick your hero on the title screen — arrows, taps, or the name chips. Whoever you don't pick is waiting for you at the boombox when you clear the final level.

## The levels

1. **Under the El**
2. **Rooftop Run**
3. **Train Rush**
4. **Corner Store Dash**
5. **Alley Cats**
6. **Skate Park Flow**
7. **Night Shift**
8. **The Reunion**

## Soundtrack

All music by **Hound Da GOD** — a real playlist inside the game. Open the **Music** panel to customize it:

- **Per-Level** — assign a song to each stage
- **Rotation** — the playlist plays through in order across levels
- **Single** — one song loops for everything

| Track | Notes |
|---|---|
| Str8 Ballin | |
| Colors | prod. by Audio Jones |
| 1992 | |
| High Till I Die | |
| Real Deal | prod. by Audio Jones |

Footsteps, passing cars, distant sirens, and the trains on Levels 1 and 3 are part of the soundscape.

## Controls

- **Move / jump:** arrow keys or on-screen touch buttons — tap for a hop, hold for a higher jump
- **Pause:** ⏸ button, **P**, or **Esc** — the game and the music freeze and pick back up in the same spot
- **Sound:** 🔊 button or **M** mutes everything
- **Music:** ⏮ / ⏭ skip tracks in the playlist

## Tech

One single self-contained HTML file — art, animation, sound, and all five songs embedded. No build step, no dependencies. Deployed with GitHub Pages from this repo.

## Upgrade log

**Dec 27, 2026 — Playlist update** *(current build)*
- Full customizable playlist: five Hound Da GOD tracks with Per-Level, Rotation, and Single modes, track skip buttons, and live track credits
- City ambience bed removed at the creator's call — footsteps, cars, sirens, and trains stay

**Dec 27, 2026 — Bug-fix pass**
- Fixed: clearing a stage not advancing — the win banner now carries a **▶ Next Level** button (Enter works too)
- Fixed: a guard who had given up could still bust you on a brush-past and take your tapes
- Fixed: a rare double game loop that silently doubled game speed
- Verified: all 4 characters × all 8 stages completable (32/32), 208 gameplay flow tests passed

**Dec 27, 2026 — Pause**
- ⏸ Pause / ▶ Resume button plus P and Esc keys; music freezes mid-note and resumes in place

**Dec 27, 2026 — Music**
- "Str8 Ballin" by Hound Da GOD loops through the title screen and all 8 levels

**Dec 27, 2026 — Security guards**
- Guards patrol in every so often, chase on sight, and confiscate your level's tapes when they catch you — no lives, no game over

**Dec 27, 2026 — Soundscape**
- Synthesized city sound: footsteps timed to the run cycle, passing cars, distant sirens, trains synced to the trains on screen

**Dec 27, 2026 — The crew**
- All four characters from the drawing playable, with a character select screen
- Names locked: **Raheem, Bishop, GEE-Q, STEEL** — STEEL redrawn to his proper chubby build
- Real frame animation (run cycle, idle, jump, fall) replacing the original poster-crop sprite, plus a feel pass: run bob and lean, landing squash, coyote time, jump buffering, variable jump height

**Dec 27, 2026 — Deployed**
- JUICE goes live on GitHub Pages

**Dec 4, 2026 — v1.0**
- The original build: 8 levels, the hand-drawn character as the player sprite, level select, phone and desktop controls

---

*A Ghetto Geekz game. Just Overtown.*

Dec 31, 2026 — Music switch: the soundtrack playlist now has a simple Music On/Off switch in the controls bar and the MUSIC panel. Off freezes the track mid-song; On resumes where it stopped. Game sounds are unaffected, and Off stays Off when a new match starts.

Dec 31, 2026 — No automatic audio: nothing plays when the page loads or on any first tap (pictures, character select, buttons). Tapping the game screen starts gameplay silently. The song starts only from the Start Level button or the playlist Play controls, and the Music switch can stop any song at any time.
