# 🎹 GloopBop Studio

A tiny drag-and-drop synth game that lives in **one single HTML file**.
Drag music friends onto the stage, build a beat, flip the world from
sunny day to spooky night. **Zero images, zero audio files — every sound
is generated live by JavaScript math.**

**16 friends and counting** — Season 1: Boomy, Ticky, Grumble, Plinky,
Twinkle, Wubble, Oohla, Zippy. Season 2: Bumble (clap snare), Thumper (deep
tom), Doot (boxy square lead), Pip (music box), Boing (springy bass), Mallow
(soft hum), Lala (vox chops), Cricket (chirp). Every one is a handful of
lines of data + one tiny synth function — check `CHARACTERS` and `PATTERNS`.

![GloopBop Studio](docs/screenshot.png)

## ▶ Play it

- **Online:** https://yrovisoap93-create.github.io/gloopbop-studio/
- **Offline:** download `index.html` and double-click it. That's it. No build, no server, no internet needed.

## 🎮 How to play

- **Drag** a friend from the tray onto a stage slot (or tap one to auto-place)
- **Tap** a placed friend to mute/unmute · **drag them off** the stage to remove
- **🔊** on a tray card = hear that friend right now
- **🌙 Spooky night** = same code, different numbers: minor scale, slower tempo, darker filter, glowing eyes
- **Speed slider** changes the tempo live

## ⚙️ How it's made (the good part)

Click **"How it's made?"** inside the game — it explains, in kid-friendly
language, how the whole thing works:

- HTML = skeleton, CSS = paint, JavaScript = brain (right-click → *View Page Source* to see all three)
- Sound is just math: an oscillator wiggles air 440 times a second = the note A
- The kick drum is a sine wave whose pitch *falls*; the hi-hat is random noise through a filter
- The "heartbeat" is a sequencer that books every sound a fraction of a second ahead so nothing is ever late
- Drag & drop is `pointerdown`/`pointermove`/`pointerup` + "what's under my finger?"

Then it hands you the controls with **Notepad challenges**: change a color,
add a drum hit on step 4, change the tempo, invent a brand-new character.
Save, refresh, it's your game.

Press **F12** and the game talks back:

```js
GLOOP.bop('twinkle')   // hear Twinkle right now
GLOOP.chars            // list every character
```

## 📁 The whole game

| File | What it is |
|---|---|
| `index.html` | The entire game: paint, brain, characters, music. ~820 commented lines. |

No dependencies. No framework. No build step. Open in any modern browser.

## 📜 License

MIT — see [LICENSE](LICENSE). Remix it, teach with it, ship it, give it to
your kid. Keep making things. 🚀