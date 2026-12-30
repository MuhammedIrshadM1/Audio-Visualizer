# Audio Visualizer

A full-screen audio visualizer that turns a song into a tunnel of wavy, colour-changing rings. Built with HTML, CSS and JavaScript.

![Audio Visualizer](screenshot.png)

## Features

- Full-screen animation that reacts to the music
- A centre box that shows the song name
- Click outside the box, or press Space, to pause and play

## How to use

1. Download `index.html`.
2. Open it in your browser.
3. Click **choose songs** and pick an audio file.
4. Press F11 for full screen.

## How it works

The Web Audio API splits the song into frequency bands. Each frame, the canvas draws a wavy ring using sine and cosine, with its shape set by the loudness of each band. The previous frame is scaled up slightly, which creates the tunnel effect.

## My song

I can make my own loop in [Bosca Ceoil Blue](https://humnom.net/apps/boscaceoil/beta/), export it as WAV and play it in the visualizer.

## Author

Muhammad Irshad
