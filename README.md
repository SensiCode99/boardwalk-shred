![Boardwalk Shred](assets/banner.svg)

**▶ [Play free](https://games.sensicode99.com/boardwalk-shred/)** · 📱 Mobile ready · [All SensiCode99 games](https://games.sensicode99.com)

# 🛹 Boardwalk Shred

An original free-movement skateboarding game on a Jersey Shore boardwalk.
No lanes here: you roll forward on your own and steer **anywhere** — up,
down, forward, back — weaving through the summer crowd while the boards
speed up underneath you.

**Play it here: [games.sensicode99.com/boardwalk-shred](https://games.sensicode99.com/boardwalk-shred/)**

## How to play

- **Move:** the **arrow keys** move the skater in all four directions —
  the whole boardwalk is open. **WASD** works too.
  - **Mobile / touch:** press and **drag** anywhere on the boardwalk;
    the skater follows your finger.
- **Dodge:** 🧍 tourists, 👨‍👩‍👧 tour groups, benches, 🗑️ trash cans and the
  tram-track gaps in the boards. One hit = a wipeout; **three wipeouts
  ends the run**. After a wipeout you're briefly untouchable while you
  get back up.
- **Pickups:** 🍟 boardwalk fries (**+10**) and 🎟️ ride tickets (**+25**).
- **Style points:** skim past an obstacle without touching it for a
  **CLOSE ONE!** (**+15**).
- **🎫 The rare prize:** every 30–45 seconds a golden **ALL-DAY
  WRISTBAND** appears on the boards — rides and the water park, all day.
  It glows, it pulses, and it's gone if it scrolls past. Worth **+150**.
- **Speed:** the boardwalk scrolls faster the longer you survive, and
  obstacles crowd in. Distance is tracked in feet.
- **Pause:** **P** or the Pause button.
- Your **best score** is saved in the browser (`localStorage`, shared
  SENSICODE99 stats key).

## Controls summary

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | **Arrow keys** or **WASD** (all directions) | Press and **drag** — skater follows your finger |
| Start / again | Click the button, **Enter** or **Space** | Tap the button |
| Pause / resume | **P** | Pause button |

All controls are public — what you see is everything there is. No hidden
tricks in this one.

## Tech note

One self-contained `index.html`: vanilla JavaScript and a `<canvas>`,
zero external assets, all art drawn with emoji and canvas shapes
(scrolling boardwalk planks, a parallax shop skyline, a turning Ferris
wheel). No build step, no dependencies, works fully offline — just open
the file in a browser. The start and game-over panels are compact and
scrollable on small screens, so the start button is never buried.
Silent by design.

## License

MIT. Copyright (c) 2026 SensiCode99.

An original game. Not affiliated with any boardwalk, pier, or tram car.
