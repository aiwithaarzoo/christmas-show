# 🎄 Christmas Show

Turn any photo into a **Christmas light show in the night sky above a snowy city**. Your photo is built from
glowing light bulbs that rise from the rooftops like drones. A Santa hat floats down and settles on your
head. A 3D Santa in his sleigh, pulled by Rudolph and a friend, swoops in from the corner and writes your
message (for example "Merry Christmas") in tiny multicoloured lights. Then he keeps flying around you with
"HO HO HO", spreading red hearts and wishes like Love, Happiness and Good Luck. Elves hang lights on the
rooftops, two 3D Christmas trees turn slowly, snow falls, and Jingle Bells plays.

It's plain HTML, CSS and JavaScript on a `<canvas>`. There are no libraries, no build step and no server to
set up, and **your photo never leaves your computer**.

Follow [@aiwithaarzoo](https://www.instagram.com/aiwithaarzoo/) on Instagram for more AI builds like this.

---

## 1. Try it in 30 seconds

1. Download this folder (or `git clone` the repo).
2. Copy your photo into the folder, for example `my-photo.jpg`.
3. In a terminal, in this folder, run:
   ```bash
   node tools/embed-photo.js my-photo.jpg "Merry Christmas"
   ```
   This creates **`photo-data.js`** with your photo and your message. The message is optional; it defaults
   to "Merry Christmas" and can be up to 40 characters.
4. Double-click **`index.html`** to open it in Chrome, Edge, Firefox or Safari. The show starts by itself.
   Click anywhere once if the music doesn't start.

The tool needs [Node.js](https://nodejs.org), with no packages. It bakes the photo into a file because
browsers block reading pixels from a local image file, while an embedded photo works fine.

> 🔒 `photo-data.js` and photo files are listed in `.gitignore`, so they are **never committed**.
> Your photo stays private even if you push this folder to GitHub.

## 2. Change the message

| How | What it does | Example |
|---|---|---|
| Re-run the tool with new words | Bakes new words in, keeping the photo | `node tools/embed-photo.js my-photo.jpg "Happy New Year"` |
| Edit `photo-data.js` | Change the `window.LIGHTS_MESSAGE = "..."` line | `"Season's Greetings"` |
| `?text=` in the address | Use different words just for this link | `index.html?text=Happy%20Birthday%20Riya` |
| `?t=` in the address | Jump ahead in the show (seconds), handy for testing | `index.html?t=14` |

Re-running the tool with only a photo keeps your current message.

## Tips for the best result

- **Background:** a plain, light background (white, cream or light grey) works best. White areas stay
  dark, so only you light up.
- **Framing:** one person, head and shoulders, with a little space above the head. The Santa hat finds the
  top of your head and its width automatically, and sizes itself to fit.
- **Message length:** short messages look best. Longer ones shrink to fit and split onto two lines on phones.

## Controls

| Control | What happens |
|---|---|
| Speaker button (bottom right) | Music on/off. The icon shows whether music is actually playing |
| Replay button | Appears after the first HO HO HO, and starts the show again |
| Click or tap anywhere | A gentle puff of snow and tiny snow crystals |
| Your first click, tap or key press | Starts the music if the browser blocked autoplay |

## What's in the show

- **The sky:** a night sky with dreamy aurora hazes, a glowing moon, twinkling stars, soft bokeh,
  shooting stars and falling snow
- **The city:** a snowy skyline with lit windows. Tiny bulb elves walk the rooftops hanging coloured string
  lights, and jump for joy when the hat lands and when Santa laughs
- **Your photo**, built from crisp, dense bulbs that fly up from the rooftops like a drone show
- **The Santa hat**, which floats down like a falling leaf and keeps hovering softly on your head
- **3D Santa:** a solid model made of bulbs, with a curved sleigh, Santa, his gift sack and two galloping
  reindeer (one is Rudolph with a glowing nose). It is lit from one side and turns as he flies, so you see
  his side, a three-quarter view and his back, never a flat cut-out
- **Your message**, written by Santa on his first pass in tiny twinkling multicoloured lights, with a band
  of light sweeping across it
- **HO HO HO** in bulb letters, with voice-echo copies and sound-wave rings (animation only, no voice)
- **Hearts and wishes:** between HO HO HOs, red hearts made of tiny lights (each with a heart-shaped glow,
  turning to show their depth) and wishes like Love, Happiness and Good Luck float onto you
- **Two 3D Christmas trees:** turning cones of tiny lights with white and gold spiral ribbons, ornaments, a
  flaring star with a spark fountain, and 3D wrapped presents. Each tree gathers out of a little firework
- **Jingle Bells**, made live in the browser: bells, bass and sleigh bells, with no sound files
- Works on laptop and phone screens

## Make it with one prompt

[`CHRISTMAS_SHOW_PROMPT.md`](CHRISTMAS_SHOW_PROMPT.md) has a single prompt you can paste into Claude Code,
Antigravity or Codex to build this from scratch. Set your photo and your message at the top of the prompt.

## License

MIT: free to use, change and share.
