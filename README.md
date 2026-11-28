# Pomodoro Timer

A clean, single-file Pomodoro timer. No build step, no dependencies, no tracking — just open `index.html` in a browser and focus.

## Features

- **Focus / Short Break / Long Break** modes with a circular progress ring
- **Auto-advance**: after a focus session it switches to a break; after 4 focus sessions it switches to a long break
- **Session dots** showing progress toward the next long break
- **Customizable durations** — focus (default 25 min), short break (5 min), long break (15 min)
- **Sound + vibration** when a session ends (WebAudio beep, no audio files needed)
- **Live countdown in the browser tab title** while running
- **Spacebar** toggles start/pause

## Usage

Open `index.html` directly in any modern browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

1. Pick a mode (Focus / Short Break / Long Break) or just press **Start**.
2. Press **Space** to pause/resume, **Reset** to restart the current session.
3. Change the minute values at the bottom to fit your own rhythm — they apply to the next session of that type.

## How it works

The whole app is one HTML file: inline CSS for the dark card UI and a small vanilla-JS state machine (`focus → short/long break → focus`) driven by `setInterval`. The progress ring is an SVG circle whose `stroke-dashoffset` is updated every second. Session end is announced with three short WebAudio beeps.

## License

MIT — do whatever you like with it.
