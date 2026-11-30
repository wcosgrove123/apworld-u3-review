# AP World Unit 3 review: Jeopardy for independent study

A one-player Jeopardy review for Unit 3, Land-Based Empires (c. 1450 to 1750), packaged as a static site for GitHub Pages. No build step, no accounts, no server. Every push to `main` redeploys it.

- **Student link:** https://wcosgrove123.github.io/apworld-u3-review/
- **Projector QR page:** https://wcosgrove123.github.io/apworld-u3-review/share.html

Share the github.io link. The Vercel copy of this repo (`apworld-u3-review.vercel.app`) does not load on the MCPS network, which blocks vercel.app addresses.

To change the game, replace `index.html` and push to `main`. The site updates in about a minute.

## What is here

| File | What it is |
|---|---|
| `index.html` | The game students open. Two rounds of 30 clues, two Final Jeopardy questions, honest self-checking, and a study list of every missed clue with its answer. |
| `share.html` | For the projector: the link as a QR code. Not linked from the game. |
| `404.html` | Sends a mistyped link back to the game. |

## How it works

- Students pick a clue, answer it in their head or type it, check the answer, and mark themselves. Right answers add points; misses go on their study list.
- Progress saves in the student's browser (localStorage) on the device they play on. Nothing to log into. A new device or a cleared browser starts fresh.
- Trap Check clues explain the five traps (wrong time, wrong place, too far, off-question, wrong actor) on screen, so students who have not seen them can still play.

## Sources

AP World History: Modern Course and Exam Description (effective Fall 2026), Unit 3, Topics 3.1 to 3.4. Excerpt sources are credited on each clue.
