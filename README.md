# QuickBdayCard 💌

A single-page birthday site for **Aditi**, made by **Joel**.
Live at **https://jellofied.github.io/QuickBdayCard/**

## The flow

One smooth-scrolling page (`index.html`):

1. **Cover** — deep red envelope with a centred "CLICK TO OPEN" star seal.
   Clicking it flips the flap open like a real envelope, slides the postcard
   out from inside, and drops the envelope out of frame.
2. **The postcard letter** — perforated stamp edges, To/From lines, a photo
   stamp and a handwritten note; polaroids & cutout facts fan out from behind
   it as you scroll.
3. **Just us two** — a small personal note with a hanging ribbon of polaroids
   and a wax seal.
4. **The Aditi Games** (NYT-style stacked cards):
   - **Mini Crossword** — 6x6: CALIB, BURGER, LOCO, JOEL, KNEE, ADITI
   - **Us-Wordle** — five words in sequence: ADITI, PASTA, NINTH, GOMMA, CUTUS
5. **Footer** — a little sign-off from Joel.

Music: three controls top-left (play/pause, loop, mute) → `music/track.mp3`.

> Note: BOWLING (7 letters) and YUKI couldn't fit the 6x6 crossword grid —
> swap words in `CW_WORDS` in `index.html` if you'd like different ones.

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
