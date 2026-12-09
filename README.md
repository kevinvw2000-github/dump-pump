# Dump Pump

A gross-out retro arcade browser game. President Blowhard (a fictional character) texts, shouts "FAKE NEWS!" and keeps heading to the throne, and his sewage pipe rains down on the town below. Plug the pipe with corks while he's sitting, hide under your umbrella, and keep the town clean.

Plain HTML5 canvas and vanilla JavaScript, no build step. Made to play on a phone held upright.

## Controls

| Action | Phone | Keyboard |
|---|---|---|
| Move | Arrow buttons | ← → or A D |
| Fire a cork | FIRE | Space, ↑ or W |
| Umbrella (hold) | Umbrella button | ↓, S or Shift |
| Pause | Pause | P |

## Running it

Browsers won't load the sound files if you double-click `index.html`. Serve the folder instead:

```
python3 -m http.server 8000
```

then open http://localhost:8000. Or turn on GitHub Pages for this repo (Settings → Pages → branch `main`).

## Voice clips

| File | When it plays |
|---|---|
| `sounds/fake-news-1.mp3` … `fake-news-4.mp3` | One at random each time he shouts |
| `sounds/ewww.mp3` | When a plugged pipe backflows on him |

The starter clips are generated with a robot voice. To use your own:

1. Record the line (Voice Memos works). Keep it to 1–2.5 seconds and trim the silence at the start.
2. Export as MP3 or WAV (Voice Memos saves `.m4a`, so convert it).
3. Put it in `sounds/` with the same name as the clip it replaces.

To add, remove or rename clips, edit the `VOICE_CLIPS` list at the top of the script in `index.html`:

```js
const VOICE_CLIPS={
  fakeNews:['sounds/fake-news-1.mp3','sounds/my-best-whine.wav'],
  eww:['sounds/ewww.mp3']
};
```

Any file listed is picked at random. If a file is missing or won't load, the game falls back to the browser's built-in voice.
