# CLAUDE.md

This repository holds Maxime Lenne's personal HashQuiz decks. The public demo and its step-by-step
tutorial live in WhiteWoodTech/hashquiz-demo, not here. Keep the README deck table in sync with `decks/`
and `public/llms.txt`.

```bash
bun install                                            # install the hashquiz CLI
bun run check                                          # validate every deck
bun run dev decks                                      # local game (all decks, solo included)
bun run build                                          # static site in dist/ (Vercel)
bun run lint                                           # lint markdown, yaml and the last commit
bun run commit                                         # interactive gitmoji commit
```

Full conventions and tooling (release, GitHub settings, branches): [`docs/AGENTS.md`](docs/AGENTS.md).

- Decks only: the quiz engine is the `hashquiz` npm package (source: WhiteWoodTech/hashquiz). Never copy its code here.
- One folder per deck, `decks/<slug>/index.hashquiz.md`. Every question has exactly 4 choices.
  `.quizv.md` files are not read.
