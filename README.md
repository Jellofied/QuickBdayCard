# QuickBdayCard 💌

A birthday site for **Aditi**. Live at **https://jellofied.github.io/QuickBdayCard/**

## The flow

1. `index.html` — envelope cover: click the star seal, the flap opens, a paper-textured card slides out → Enter
2. `letter.html` — the main letter with polaroid photos & cutout facts fanning out from behind it
3. `note.html` — a small personal note with a few photos of the two of them
4. `games.html` — mini crossword, Wordle (answer: ADITI) and Connections, all about her, plus a cute footer

## Editing

Everything you'll want to change is wrapped in `[square brackets]` or marked with
`← change` comments: the letter text, the note, the polaroid captions, the
crossword/Connections clues, and `[your name]` in the footers.
Polaroids are emoji placeholders — swap each `<div class="photo">🌸</div>`
for `<img src="photos/whatever.jpg">` when you have the real pictures.

## Tech

Plain HTML + CSS + JS. No build step, no dependencies.

## Deploy

Already live via GitHub Pages from the `main` branch (Settings → Pages).
Push updates with:

```bash
git add -A && git commit -m "update" && git push
```

