# 2026-12-17: Logo bounce loop, hit sound

Short session, started from the bounce-loop session to finish its open items.

## What happened
- Noah confirmed frames 0 to 10 are clean with the time-wrap expressions, so the trail loops seamlessly.
- The hit frames come straight from the X and Y expressions at logo size 1.5. The side walls are 637.5 px apart at 318.75 px/s, so a hit every 2 s. Top and bottom are 1635 px apart at 327 px/s, so a hit every 5 s.

| Frame | Time | Hit |
|---|---|---|
| 0 | 0 s | corner, bottom-left |
| 50, 150, 350, 450 | 2, 6, 14, 18 s | right wall |
| 100, 200, 300, 400 | 4, 8, 12, 16 s | left wall |
| 125, 375 | 5, 15 s | top |
| 250 | 10 s | corner, bottom-right |

- The sound was made with ffmpeg `aevalsrc`, 20.000 s, 48 kHz stereo, 16-bit, saved as `PRODUCTION/12_DECEMBER/AUDIO/bounce_hits_20s.wav` (outside this repo).
  - Each wall hit is a 1500 Hz click that fades in about 50 ms.
  - Each corner is twice as loud: the same click, plus a 2250 Hz tone and a 95 Hz thump that fades over about 250 ms.
  - The first build clipped on the corners (peak 0 dB), so it was rebuilt quieter. It now peaks at -1.9 dB and the last 0.1 s is silent, so it joins cleanly when it loops.
- CRT plugin: the copy in Cavalry is the same as the latest build and its 19 tests pass. Noah checked it on the logo: "all looks good", so the earlier "something's off" is closed.

## Next
- CRT Phase 2 is waiting on Noah's screenshots of Figma's Mask type and Dispersion type dropdowns, opened. He'll send them later.
- If the hits sound wrong over the picture, rebuild the WAV with a different tone, length or level.
