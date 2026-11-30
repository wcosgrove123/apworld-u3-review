# AP World Unit 3 review: Jeopardy for independent study

A one-player Jeopardy review for Unit 3, Land-Based Empires (c. 1450 to 1750), packaged as a static site. No build step, no accounts, no server. The code lives in this private repo; Vercel hosts the public link, and every push to `main` redeploys it.

**Student link:** https://apworld-u3-review.vercel.app
**Projector QR page:** https://apworld-u3-review.vercel.app/share.html

Share only the student link above. The team address (`apworld-u3-review-postmark.vercel.app`) and the per-deploy addresses ask for a Vercel login.

To change the game, replace `index.html` and push to `main`. The live link updates in under a minute.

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
