# Audio Visualizer

A small browser project that visualizes audio as animated frequency bars. It uses the Web Audio API and an HTML canvas, so it needs no extra libraries.

## Features

- Load an audio file from your computer
- Play it with the browser’s audio controls
- View separate low, mid, and high frequency rows
- See 16 animated bars in each row
- Display gradient colors and a glow effect

The frequency rows show parts of the sound spectrum. They do not identify specific instruments.

## Run it

1. Save the visualizer code in a file named `index.html`.
2. Open `index.html` in a modern browser.
3. Use the file picker to choose an audio file.
4. Press **Play** on the audio player.

The audio file stays on your computer; the page loads it locally.

## How it works

The page connects the audio player to a Web Audio API analyser. The analyser measures the sound at different frequencies, and the canvas draws bars from those measurements.

The three frequency ranges are:

| Row | Frequency range |
| --- | --- |
| Low | 20–250 Hz |
| Mid | 250–2,000 Hz |
| High | 2,000–20,000 Hz |

Each row has 16 bars. The bars update while the audio plays.

## Troubleshooting

- **No bars appear:** Make sure you selected a file and pressed **Play**.
- **The bars are very short:** Try a louder or more energetic part of the audio.
- **The page looks blank:** Check that the background is drawn before the bars. The background `fillRect` should be outside the bar loop.
- **The glow is hard to see:** Try increasing `ctx.shadowBlur` or using a darker background.
- **Audio does not play:** Try another audio file format supported by your browser.

## Requirements

- A modern browser with Web Audio API support
- An audio file supported by that browser
