# *To the Stars* — Storyboard & Animatic Adaptation

A ai generated anime adaption pipeline based on Chapters 3 and 4 (*"Mami Watches a Movie"*) of [*To the Stars*](https://archiveofourown.org/works/777002) by [Hieronym](https://www.tumblr.com/ttshieronym).

The ultimate goal is to create a high fidelity anime adaption of the in-universe movie, AKEMI. This repo archives the most current generated artifacts for this.

We are using Gemini to create storyboards from the source material, break down each scene into cuts, draw keyframes and generate each cut. This is an iterative process: storyboards will expand, keyframes will be redrawn, cuts will be reanimated. 

Currently, the primary blocker is rate-limiting. Gemini limits video generation to only 3x 10-second cuts every 5-hour on PLUS plan. Contributions are welcome! If we parallelize the cut generation, we can move and iterate much faster to next phases.

Most likely, high quality audio dubbing need to be complete as a seperate step. Heavy editing would likely need to be done outside of Gemini to fix pacing issues. These steps and roles would have to be figured out when we move further.


## Shared Gemini Chats

* [Storyboard](https://share.gemini.google/JvdUFdqKgcQa)
* [Act A](https://share.gemini.google/of84O0rA8C3s)
** [A2-A4](https://share.gemini.google/tbRuZdAdvWQV) [A5](https://share.gemini.google/fZ5dgFl9Di19) [A7B](https://share.gemini.google/0h5uMxPbqBF9) [A7D](https://share.gemini.google/NRaV21quGTxa)
* [Act BR](https://share.gemini.google/EGukJ7hdicWw)
** [BR5](https://share.gemini.google/9liZ0zOWMilC)
* [Act TR](https://share.gemini.google/fnYPLqqwkM95)
* [Act B]()
** [B1](https://share.gemini.google/9cWr6bwUhlgI) [B2](https://share.gemini.google/NEL4uLT0lBdg)
* [Act MSY](https://share.gemini.google/yHzBPvGJUAnC)

