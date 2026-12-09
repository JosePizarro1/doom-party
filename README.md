# DOOM PARTY 3.5 — WORLD RESCUE

A 3D browser arcade game about surviving 45-second disasters and rescuing people along the way.

## Play locally

Open `DOOM_PARTY_3.5_FINAL (2).html` in Chrome. Choose a character and select **Play**. Move with **WASD**, the **arrow keys**, or the touch joystick when using touch controls.

Follow SOS markers to earn rescue points. Survive until the timer reaches zero to unlock the next world. If you lose, retry the current world.

The campaign progresses through tsunami, meteor shower, earthquake, tornado, and volcanic eruption. The game also includes a date-seeded daily mode and a score history stored on the current device.

## Technology and validation

The standalone build uses HTML, CSS, JavaScript, and WebGL2 with a software-rendering fallback. The supplied test report records 500 deterministic replays and server tests with in-memory substitutes. The standalone build was opened in Chrome and used to capture the lobby, tsunami, volcano, and results screens. Scores shown in the screenshots came from automated test runs.

Devvit SDK compilation, deployment, and validation against real Redis remain pending.

## Project pages

- [Devpost portfolio](https://devpost.com/software/doom-party-3-5-world-rescue)
- [Reddit showcase](https://www.reddit.com/user/Trikko19/comments/1ygdq4q/doom_party_35_45_seconds_to_survive_with_sos/)
