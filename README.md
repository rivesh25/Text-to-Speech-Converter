# Text to Speech Converter

A lightweight browser-based text-to-speech utility built with plain HTML, CSS, and JavaScript.

## Overview

This app lets users:
- Type text into a textarea
- Select an available system/browser voice
- Click **Listen** to play spoken audio

It uses the browser's built-in **Web Speech API** (`SpeechSynthesisUtterance`).

## Features

- Clean, responsive single-page UI
- Dynamic voice list from `speechSynthesis.getVoices()`
- Voice selection via dropdown
- One-click text playback
- No build tools or dependencies

## Project Structure

- `index.html` - app markup
- `styles.css` - visual styling and responsive layout
- `scripts.js` - text-to-speech behavior

## Run Locally

1. Open `index.html` directly in a modern browser, or
2. Serve the folder with a local static server for best compatibility.

Example using Python:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Usage

1. Enter text in the textarea.
2. Choose a voice from the dropdown.
3. Click **Listen**.
