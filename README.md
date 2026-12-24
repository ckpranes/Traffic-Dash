# Traffic Dash

A lightweight, zero-dependency HTML5 Canvas road-crossing game built in a single [index.html](index.html) file.

## How to Run

Open [index.html](index.html) in any modern web browser. No build step or server is required.

## Controls

| Action | Input |
| :--- | :--- |
| Move Up | `Arrow Up` / `W` / **Up** button |
| Move Down | `Arrow Down` / `S` / **Down** button |
| Move Left | `Arrow Left` / `A` / **Left** button |
| Move Right | `Arrow Right` / `D` / **Right** button |
| Restart (from any state) | `R` / **Restart (R)** button |

Diagonal movement is normalized so holding two keys moves at the same speed as moving straight.

## Levels & Rules

### Level 1 — Tutorial
- **Goal:** Cross 4 alternating lanes to reach the green **SAFE FINISH ZONE**.
- **Traffic:** Slow speeds (`40–50 px/s`) with wide fixed gaps (`290–330 px`).
- **Geometry:** Fixed layout (no moving barriers).
- **Timer:** Counts **up** (`00:00`) with **no time limit**.
- **Instructions:** Brief on-screen banner shown until your first move.

### Level 2 — City Rush
- **Score Carry-Over:** Carries over your `score`, `lives`, and transitions cleanly from Level 1 via the **Start Level 2** button.
- **Timer:** **45-second countdown** (`00:45` → `00:00`). Turns red at `<= 10` seconds.
- **Changing Traffic:** Speeds cycle (`1.0×`, `1.4×`, `0.75×`, `1.3×`) with a **pulsing on-screen warning** `1.6s` before each change.
- **Shifting Geometry:** Two horizontal sliding road barriers with solid anti-trap, anti-overlap collision (they block and push the car out cleanly without pinning it against screen edges).

## Scoring, Lives & End States

- **Lane Bonus:** `+100` points for each new lane cleared toward the finish zone.
- **Completion Bonus:** `+500` points plus `+100` per remaining life.
- **Time Bonus (Level 2):** `+10` points per remaining second.
- **Lives:** Start with `3` lives (`♥♥♥`). Getting hit triggers a red flash, spark burst, brief screen shake, resets the car to the start zone, and grants temporary invulnerability (blinking car).
- **End States:**
  - **Level Complete:** Shows carried-over score and **Start Level 2**.
  - **All Levels Complete (Win):** Shows final score, time bonus (if applicable), and remaining lives with **Play Again**.
  - **Out of Lives (Lose):** Triggered at `0` lives; shows final score and level reached with **Play Again**.
  - **Time's Up! (Lose):** Triggered when the Level 2 countdown hits `0`; shows score and level reached with **Play Again**.

## Verification Checklist

- **Level 1:** Verify count-up timer, slow wide-gap traffic, brief instruction banner, lane scoring, and reaching the finish zone.
- **Level 2:** Verify score carry-over, 45s countdown (turns red at `<= 10s`), speed-shift warning banner before speed changes, and solid moving barriers that never trap the car.
- **Restart (`R` & button):** Verify resetting during play, after winning, and after losing restores Level 1, score `0`, `3` lives, and `00:00`.
- **End States:** Verify `"Level 1 Complete!"`, `"All Levels Complete!"`, `"Out of Lives"`, and `"Time's Up!"` overlays all display final score and allow restarting cleanly.
