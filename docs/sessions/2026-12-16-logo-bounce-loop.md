# 2026-12-16: Logo bounce loop in Cavalry

Session ran 2026-12-15 to 2026-12-17. A daily piece: a logo bouncing off the frame edges like the old DVD screensaver, changing colour on every wall, for Instagram. Built in Cavalry with expressions only, no keyframes. Reference stills sit in `references/dvd-screensaver/`, untracked on purpose in this public repo.

## What was built
- A clock (a JS Utility driven by a Frame behaviour) gives seconds, and closed-form triangle waves give X and Y.
- A wall-hit counter (minus corner hits, mod 6) picks from a six-colour Color Array.
- A separate size control feeds both the logo's scale and the bounce maths. Reading the scale inside the expression that writes the position made a loop that fed a stale value.
- The loop is 20 s and seamless: corners land at frames 0 and 250, and frame 499 joins frame 0.
- Phosphor trail: the logo sits in a Group used as a Duplicator's input, with 6 copies. Shape Time Offset and Shape Opacity are each driven by a Stagger, giving a 10-frame fading tail. Time is wrapped around the loop so trail copies at the start read the end of it.

## Decisions
- Keep the bounce speed steady and drive size from its own control.
- Keep the seamless loop rather than adding a restart flash. As a result, near-misses before the corner hit cannot read at this size (the closest miss is about 320 px), so they are parked.
- From now on every code change ships as a full block, never a line to replace.

## Next
- Confirm the time-wrap expressions (frames 0 to 10).
- Generate the sound from the hit maths.
- Add the CRT look, through a private filter plugin with its own repo and directive.
