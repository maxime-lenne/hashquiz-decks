# CLAUDE.md

This repository is a public demo of a HashQuiz decks repository, and the home of the example decks
(the engine repository only keeps a test fixture). Keep it small and didactic: the README is a
step-by-step tutorial, so update it with any change.

```bash
bun install                                            # install the hashquiz CLI
bun run check                                          # validate every deck
bun run dev decks/genai-introduction/index.hashquiz.md # local game
bun run build                                          # static site in dist/ (Vercel)
bun run lint                                           # lint markdown, yaml and the last commit
bun run commit                                         # interactive gitmoji commit
```

Full conventions and tooling (release, GitHub settings, branches): [`docs/AGENTS.md`](docs/AGENTS.md).

- Decks only: the quiz engine is the `hashquiz` npm package (source: WhiteWoodTech/hashquiz). Never copy its code here.
- One folder per deck, `decks/<slug>/index.hashquiz.md`. Every question has exactly 4 choices.
  `.quizv.md` files are not read.
