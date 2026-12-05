# `listen/` — the accessible poster

**[Open it](https://maqasid-listen.onrender.com)**

A research poster is a wall of small text and charts. A blind visitor to the stand cannot read it, and should not have to ask a stranger to describe it. So we built a second version of the poster that does not need eyes.

It holds:

- The **complete text** of the poster, in reading order, under proper headings so a screen reader can jump between sections.
- **Every figure repeated as a table.** The five charts on the poster carry the argument, so their numbers are written out rather than only drawn.
- A **recorded reading** of the whole poster, about five minutes.

The written text and the recording say the same words, so nobody is getting a shorter version of the research than anyone else.

It is one self-contained HTML file plus the audio. No framework, no build step, and it works offline once loaded.

| File | What it is |
|:---|:---|
| `index.html` | The whole page: text, tables, player and styles. |
| `poster_audio.mp3` | The reading. Mono, 24 kHz, about 5 minutes. |

## Deployment

This folder is published separately from the demo app, as a static site. The Flask app in `app.py` does not serve it: that app has four routes and none of them is `/listen`.

The QR code on the printed poster labelled **Listen** points here.
