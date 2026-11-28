# Changelog

Each feature PR bumps `GAME_VERSION` in `index.html` by 1, adds a section here, and updates the version in the README. The start screen reads `GAME_VERSION` and shows it as "v1", "v2", and so on.

## 2

- Placing your last turret switches back to the wand you were using before you selected turrets, instead of always returning to Spark.
- The mobile left joystick stays in a fixed spot in the lower left. The knob still follows your finger's direction if you slide past the rim, and movement speed scales from a walk on a light push to a run at the edge.
- Start-screen and README mobile instructions no longer say you always run.

## 1

First versioned release.

- Career stats in `localStorage` (`dinowand.stats.v1`): total victories split by Easy and Hard, plus a best run per mode (fastest time, most coins collected on a tie). Shown on the start and victory screens, with a "New best!" callout when it applies. Missing or blocked storage (for example private mode) is ignored safely.
- Tempest spread tightened from ±9° to ±4.5°, and per-bolt damage dropped from 1 to 0.6 (below Spark's 1). Fractional hit points already work.
- Inferno cooldown shortened from 2.3s to 1.85s.
- On desktop, holding the left mouse button under pointer lock fires continuously at the active wand's rate. Turret placement (slot 4) is still one turret per click. Mobile firing is unchanged.
