# Maxime Lenne's HashQuiz decks

My own quizzes, played with [HashQuiz](https://github.com/WhiteWoodTech/hashquiz), a real-time
multiplayer quiz written in Markdown (a Kahoot alternative). The host shows the questions on a big
screen and the players answer from their phones. The engine comes from the
[`hashquiz`](https://www.npmjs.com/package/hashquiz) npm package: this repository only holds decks,
the site look and its tooling.

Looking for a step-by-step tutorial to start your own decks repository? Fork the public demo,
[WhiteWoodTech/hashquiz-demo](https://github.com/WhiteWoodTech/hashquiz-demo).

## Decks

| Deck | Questions | Solo | Content |
| --- | --- | --- | --- |
| [`genai-introduction`](decks/genai-introduction/index.hashquiz.md) | 10 | Yes | Basics of generative AI: LLMs, prompts, RAG |
| [`tech-fundamentals`](decks/tech-fundamentals/index.hashquiz.md) | 34 | Yes | Tech basics from the terminal to the cloud: bash, Git, formats, HTML, APIs, databases, Docker, CI/CD, observability, scraping, no-code |
| [`ai-dev`](decks/ai-dev/index.hashquiz.md) | 24 (12 per game) | No | AI development: LLMs, prompt and context engineering, agents, agentic coding, RAG. Mostly hard questions, first answer is final |
| [`tech-rocks-jour-1`](decks/tech-rocks-jour-1/index.hashquiz.md) | 20 | Yes | Recap of day 1 of the Tech Rocks Summit 2026 |
| [`tech-rocks-jour-2`](decks/tech-rocks-jour-2/index.hashquiz.md) | 20 | Yes | Recap of day 2 of the Tech Rocks Summit 2026 |

All decks are in French. One folder per deck, `decks/<slug>/index.hashquiz.md`, and every question has
exactly 4 choices. The format is described in the
[`hashquiz` package docs](https://github.com/WhiteWoodTech/hashquiz/blob/develop/docs/PACKAGE.md).

## Repository layout

```text
decks/<slug>/index.hashquiz.md  # the quizzes
public/                         # copied to the site root: theme.css (maxime-lenne.fr charter), icons, llms.txt
vercel.json                     # Vercel build and rewrites
.env.example                    # settings read by `hashquiz build` (Supabase, SEO, quiz pages)
docs/                           # conventions, technical guide, tasks (start with docs/AGENTS.md)
.github/                        # CI, release, repository settings, issue and PR templates
scripts/                        # GitHub settings and branch helpers
```

## Commands

You need [Bun](https://bun.sh) and Node `^22.14.0 || >=24.10.0`.

```bash
bun install            # hashquiz CLI and dev tooling (husky hooks)
bun run check          # validate every deck
bun run dev decks      # local game, no account: host on :3031/host/, players on :3032, solo runs too
bun run build          # static site in dist/
bun run lint           # markdown, yaml and the last commit message
bun run commit         # interactive gitmoji commit
bun run setup:github   # apply .github/settings.yml to GitHub
bun run clean:branches # delete local branches whose PR was merged
```

## Deployment

Vercel builds the site on every push with [`vercel.json`](vercel.json) (`bun run build`, output `dist/`).
Online games go through Supabase Realtime: copy [`.env.example`](.env.example) for the variable list
and set the same variables in the Vercel project (`HASHQUIZ_TRANSPORT`, `HASHQUIZ_SUPABASE_URL`,
`HASHQUIZ_SUPABASE_ANON_KEY`, plus the optional SEO and `HASHQUIZ_CATALOG` ones). Solo mode online also
needs the HashQuiz schema in Supabase:

```bash
HASHQUIZ_SITE_URL=https://<domain> bunx hashquiz supabase deploy --project <project-ref>
```

The site has two entry points: `/host` for the presenter, `/` for the players (room code or QR code).

## Workflow

- Branches start from `develop` (linear history), pull requests target `develop`.
- Commits follow [Gitmoji](https://gitmoji.dev) or Conventional Commits, checked by commitlint.
- CI: `ci.yml` checks and builds the decks, `lint.yml` lints markdown, yaml and commits.
- Releases run with semantic-release (`release.yml`), see [`docs/TECHNICAL_GUIDE.md`](docs/TECHNICAL_GUIDE.md).

## License

[MIT](LICENSE)
