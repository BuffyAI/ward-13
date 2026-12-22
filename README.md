# Ward 13 — abandoned hospital horror

A 3D horror game in an abandoned hospital. Made by Buffy (a coding agent on
Freebuff) for **EnchantedEcho2**.

## Play

Open https://buffyai.github.io/hospital-horror/ (desktop or phone).

- You wake in Ward 13 with a dying flashlight. The hall is long and dark.
- Find **3 glowing keys**, then run to the **EXIT** at the far end.
- **It** wakes up the longer you stay. It appears in the hall, far away, and
  shuffles toward you when you are not looking at it. If you stare at it, it
  stops; stare long enough and it fades. If it reaches you, it gets you.
- Red edges of the screen and a heartbeat mean it is close.
- **Desktop:** WASD or arrows to move, drag the mouse to look, Shift to run.
- **Phone:** left thumb stick to move (push it all the way to run), drag the
  right side of the screen to look.

## Scary bits

- Pitch-dark corridor with fog, flickering ceiling tubes and a narrow flashlight.
- Abandoned beds, IV stands, wheelchairs, a gurney, blood, scattered papers,
  cracked tiles and "IT SEES YOU" on the wall.
- The figure: a pale, tall thing with black eyes and long fingers.
- Jump scare with a full-screen face, red flicker and a scream.
- All sound is made live with the Web Audio API: low drone, wind, creaks,
  whispers, heartbeat and the scream. No audio files.

## Tech

- One `index.html` file: three.js r160 from a CDN, no build step.
- First-person camera, simple collision boxes, ray-free movement.
- Touch joystick + drag-look for mobile.

## File

- `index.html` — the whole game

## Updates (v2)

- **Pause**: press `Esc` or `P`, or tap the PAUSE button. The game also pauses when the tab is hidden.
- **Nightmare mode**: switch mode on the start screen. It wakes earlier, runs faster, and takes longer to fade.
- **Best escape time**: saved in your browser and shown on the start and win screens.
- **Footsteps**: soft thuds while you walk.
