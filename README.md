# QuickBdayCard 💌

A single-page birthday site for **Aditi**, made by **Joel**.
Live at **https://jellofied.github.io/QuickBdayCard/**

## The flow

One smooth-scrolling page (`index.html`):

1. **Cover** — straight red envelope with a centred red wax star seal and
   "Click to open" below it. The tilted postcard letter sits permanently
   between the envelope's back and front layers (fixed z-order, never swapped).
   Clicking flips the back flap up, slides the letter up to the middle of the
   page, and drops both envelope layers down together.
2. **The postcard letter** — perforated stamp edges, To/From lines, a photo
   stamp and a handwritten note; four paperclipped polaroids fan out above and
   below it as you scroll.
3. **Just us two** — a small personal note with a hanging ribbon of polaroids
   and a wax seal.
4. **The Aditi Games** (NYT-style stacked cards):
   - **Mini Crossword** — 8x8: RASMALAI, SPAG, ADITI, AIRBNB, CALIB, KNEE, JOEL
   - **Us-Wordle** — eight words in sequence: ADITI, PASTA, NINTH, GOMMA,
     CUTUS, RAMEN, SUSHI, BUBBA
5. **Footer** — a little sign-off from Joel.

Music: three controls top-left (play/pause, loop, mute) with a six-song
playlist — the now-playing title shows beside the buttons. Drop the songs
into `music/` with these exact names:

| File | Song |
|---|---|
| `Built This Way (Slow Remix).mp3` | Built This Way (slow remix) — Samantha Ronson |
| `Baat Ban Jaye (From Qurbani ).mp3` | Baat Ban Jaye — Biddu, from *Qurbani* |
| `Doja Cat - Cards (Audio).mp3` | Cards — Doja Cat |
| `Doja Cat - Streets (Official Video).mp3` | Streets — Doja Cat |
| `horse-with-no-name.mp3` | A Horse With No Name — America |
| `hello.mp3` | Hello — Clairo & Rejjie Snow |

Play runs the list in order; Loop (on by default) repeats the playlist
forever, off stops after the last song. Missing files are skipped.

> Note: LOCO, DINO, KFC, SHAWARMA and BURGER didn't interlock into the 8x8
> grid — swap words in `CW_WORDS` in `index.html` if you'd like different ones.

## Editing

Everything to personalize is in `[square brackets]` in `index.html`: the
postcard letter and note text, photo captions, crossword clues, the Wordle word
list (`WD_WORDS`), and the crossword entries (`CW_WORDS`).
Photos live in `assets/` — replace `photo-us-*.jpg` and `photo-her-*.jpg`.
Your song goes at `music/track.mp3`.
Paperclip photo in `assets/paperclip.png`: [Büroklammer by Mot2, Wikimedia Commons, CC BY-SA 3.0](https://commons.wikimedia.org/wiki/File:Bueroklammer-rund-trans.png).

## Fonts

Title fonts are **PP Editorial New / Old** (commercial Pangram Pangram fonts).
Drop the licensed `.woff2` files into `fonts/` as
`PPEditorialNew-Regular.woff2` and `PPEditorialOld-Regular.woff2`, then
uncomment the two `@font-face` rules at the top of `styles.css`. Until then,
the site falls back to `Instrument Serif`. Body copy is Helvetica Neue / Helvetica.

## Deploy

GitHub Pages serves `main` automatically. Push updates with:

```bash
git add -A && git commit -m "update" && git push
```
