# richard7ao (GitHub profile README)

GitHub shows this repository's README.md on github.com/richard7ao.

- `README.md`: short and true. Who Richard is, what he's building, his hackathon record (7x winner, in his own words), one way to reach him. Every fact comes from his CV, a public repo or Richard himself; no badge walls or stats cards. Richard asked (6 Dec) for something eye-catching too: a typed headline and a 3D contribution calendar.
- `header/typing-*.svg`: the typed headline, light and dark, our own SMIL SVG made by research/readme/tools/typing.mjs in the portfolio notes repo (edit the lines there and regenerate; keep every line true).
- `profile-3d-contrib/`: the 3D contribution calendar, drawn nightly by the same workflow (github-profile-3d-contrib v0.9.3, MIT, pinned by commit; reads api.github.com/graphql only). The README shows green-animate (light) and night-green (dark).
- `bonsai/`: a pixel bonsai grown from his commit history (git-bonsai v1.0.0, MIT, pinned), drawn nightly by the same workflow; the README shows bonsai.gif beside the koi.
- `snake/snake.svg`: the contribution graph as a self-playing game of Snake, in a dark window frame (snake-and-commits, MIT, pinned by commit), drawn nightly.
- `cards/langs-*.svg`: the languages card, light and dark (github-readme-stats-action v2.1.1, MIT, pinned), drawn nightly. The streak card and the tool icons are live images from streak-stats.demolab.com and skillicons.dev (both MIT services): if either goes down, swap it for a generated file. Keep the icons to tools on his CV.
- `koi/koi.gif`: drawn nightly by `.github/workflows/koi.yml` (git-koi v1.0.2, MIT, pinned by commit). The workflow only needs `contents: write` on this repository and the built-in token. Run it by hand from the Actions tab (Koi, Run workflow).
- Check every link after an edit (a 404 on a profile is the first thing people click).
- Scheduled workflows pause after 60 days with no push; the koi commits keep it alive, but if it stops, re-enable it with `gh workflow enable koi.yml`.
