# QuickBdayCard 💌

A single-page birthday site for **Aditi**, made by **Joel**.
Live at **https://jellofied.github.io/QuickBdayCard/**

## The flow

One smooth-scrolling page (`index.html`):

1. **Cover** — oxblood red envelope with a centred "CLICK TO OPEN" star seal.
   Clicking it flips the flap open like a real envelope, slides the letter out
   from inside, and drops the envelope out of frame.
2. **The letter** — scroll down and polaroids & cutout facts about her fan out
   from behind the letter.
3. **Just us two** — a small personal note with polaroids of the two of them.
4. **The Aditi Games** — mini crossword, Wordle (answer: ADITI) and Connections,
   all about her.
5. **Footer** — a little sign-off from Joel.

## Editing

Everything to personalize is in `[square brackets]` in `index.html`: the letter
and note text, photo captions, crossword clues, Connections groups, and the
Wordle `ANSWER`. Polaroids use emoji placeholders — replace each
`<div class="photo">🌸</div>` with `<img src="photos/whatever.jpg">`.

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
