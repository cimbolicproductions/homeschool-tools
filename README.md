# Homeschool tools

One page that links to 6 separate tools, each at its own address:

- [Phonics Word Cards](https://phonics-word-cards.vercel.app/)
- [Read It Out Loud](https://cimbolicproductions.github.io/read-it-out-loud/)
- [Worldline](https://worldline-history.vercel.app/)
- [Daily Grammar](https://cimbolicproductions.github.io/daily-grammar/)
- [Obscure Fun Facts](https://cimbolicproductions.github.io/obscure-fun-facts/)
- [Outing](https://outingsa.com/)

Live at https://cimbolicproductions.github.io/homeschool-tools/

There is no build step. GitHub Pages publishes the root of `main`. To preview, run `python -m http.server 8000` and open http://localhost:8000.

To add a tool, copy an `<li>` in `index.html`, give its class a color and a `--units` value in `styles.css`, and add a picture in `images/`. Read `DESIGN.md` first. Refresh `images/share.png` (1200 by 630) when the page changes.

The sea otter in `images/facts.webp` is by [Marshal Hedin](https://commons.wikimedia.org/wiki/File:Sea_Otter_(Enhydra_lutris)_(25169790524).jpg), CC BY-SA 2.0.

Nunito is used under the SIL Open Font License in `fonts/OFL-Nunito.txt`.
