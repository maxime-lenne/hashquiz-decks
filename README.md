# HashQuiz demo decks

A step-by-step example of how to use [HashQuiz](https://github.com/WhiteWoodTech/hashquiz): write a
quiz in Markdown, play it live with an audience, and publish it on the web with
[Vercel](https://vercel.com) and [Supabase](https://supabase.com).

HashQuiz is a real-time multiplayer quiz, a Kahoot alternative. The host shows the questions on a
big screen and the players answer from their phones. Everything comes from the
[`hashquiz`](https://www.npmjs.com/package/hashquiz) npm package, so this repository only holds
decks and three small config files. Fork it to start your own.

## What's in this repository

```text
decks/
  genai-introduction/
    index.hashquiz.md  # the tutorial quiz: 10 questions on generative AI, playable solo
  tech-fundamentals/
    index.hashquiz.md  # 34 questions on tech basics, from the terminal to the cloud
  ai-dev/
    index.hashquiz.md  # 24 questions on AI development, 12 drawn per game
  web-annees-2000/     # five general-audience decks (10 to 15 questions), playable solo:
  retrogaming/         #   the 2000s web, retro video games, geek films and series,
  culture-geek/        #   tech history, and life in a tech team
  histoire-tech/
  open-space-tech/
  tech-rocks-jour-1/
    index.hashquiz.md  # 20 questions on the first day of the Tech Rocks Summit 2026, playable solo
  tech-rocks-jour-2/
    index.hashquiz.md  # 20 questions on the second day, playable solo
public/
  llms.txt             # a summary for AI assistants, copied to the site root by the build
  theme.css            # the look of the site: the maxime-lenne.fr charter
  favicon.svg          # the icons of the site (with PNG copies for browsers and phones)
package.json           # the hashquiz CLI and three scripts: check, dev, build
vercel.json            # how Vercel builds and serves the site
.env.example           # the Supabase settings used by the build
.github/workflows/
  ci.yml               # checks and builds the decks on every push
```

Once it's deployed, the site has two pages:

| URL | Who uses it | What it does |
| --- | --- | --- |
| `/host` | The presenter | Picks a deck, opens a room, shows the questions and the podium |
| `/` | The players | Join the room with its code (or a QR code) and answer |

## Step 1. Install

You need [Bun](https://bun.sh) 1.1 or later.

```bash
git clone https://github.com/maxime-lenne/hashquiz-decks.git
cd hashquiz-decks
bun install
```

`bun install` installs the `hashquiz` CLI. To start from an empty folder instead, run
`bun init` and then `bun add -d hashquiz@beta`, and copy `vercel.json` and the scripts of
`package.json`.

## Step 2. Write a deck

A deck is one Markdown file with the `.hashquiz.md` extension, `decks/<slug>/index.hashquiz.md`.
It starts with a frontmatter that describes the quiz:

```markdown
---
title: Introduction à l'IA Générative
description: >
  Deck de démonstration HashQuiz : 10 questions sur les bases
  de l'IA générative, des LLM, du prompt et du RAG.
theme: default
author: Maxime Lenne
tags: [ia, llm, prompt, rag, gen-ai]
solo: true            # also playable alone, see "Going further"
---
```

Each question has its own small frontmatter, then the question, its choices and an explanation:

```markdown
---
type: single
timer: 20
difficulty: easy
tags: [ia, histoire]
---

## En quelle année a été publié l'article "Attention is All You Need" qui a révolutionné l'IA ?

- [ ] 2012
- [ ] 2015
- [x] 2017
- [ ] 2022

> L'article **"Attention is All You Need"** de Vaswani et al. (Google, 2017) a introduit l'architecture
> **Transformer**, qui est aujourd'hui la base de tous les LLM modernes.
```

| Part | Meaning |
| --- | --- |
| `type` | `single` (one right answer) or `multiple` (several, say "sélectionnez 3" in the question) |
| `timer` | Seconds to answer, 20 by default. A faster answer scores more points (500 to 1,000) |
| `difficulty` | `easy`, `medium` or `hard` |
| `## ...` | The question |
| `- [x]` / `- [ ]` | A right / wrong choice. Always write **exactly 4 choices** that look alike |
| `> ...` | The explanation shown after the answer is revealed |

Open [`decks/genai-introduction/index.hashquiz.md`](decks/genai-introduction/index.hashquiz.md) for the
full example, including a `multiple` question. To add a deck, create another folder in `decks/`.

The other decks are examples to play or copy:

| Deck | What it shows |
| --- | --- |
| [`tech-fundamentals`](decks/tech-fundamentals/index.hashquiz.md) | 2 or 3 questions on each tech basic: terminal, bash, Git, JSON / YAML / Markdown, HTML, APIs, databases, Docker, CI/CD, code checks, observability, cloud, scraping and no-code |
| [`ai-dev`](decks/ai-dev/index.hashquiz.md) | Question selection: `max-questions: 12` and `target-difficulty: hard` draw 12 of the 24 questions for each game, mostly hard ones, and `one-shoot: true` makes the first answer final |
| [`web-annees-2000`](decks/web-annees-2000/index.hashquiz.md), [`retrogaming`](decks/retrogaming/index.hashquiz.md), [`culture-geek`](decks/culture-geek/index.hashquiz.md), [`histoire-tech`](decks/histoire-tech/index.hashquiz.md), [`open-space-tech`](decks/open-space-tech/index.hashquiz.md) | General-audience decks for an afterwork: 10 to 15 light, nostalgic questions each, on the 2000s web, retro gaming, geek films and series, tech history, and startup culture and team rituals |
| [`tech-rocks-jour-1`](decks/tech-rocks-jour-1/index.hashquiz.md), [`tech-rocks-jour-2`](decks/tech-rocks-jour-2/index.hashquiz.md) | Event recap decks: 20 questions each, written from the talk notes of the two days of the Tech Rocks Summit 2026 (keynote, legacy modernization, voice agents, AI in the public sector and the media, agent security, build vs buy, digital sovereignty) |

## Step 3. Check and play locally

```bash
bun run check                                           # validate every deck
bun run dev decks/genai-introduction/index.hashquiz.md  # start a local game
```

`bun run dev` needs no account. It starts the host on <http://localhost:3031/host/> and the
players on <http://localhost:3032>. Open the host and pick the deck: a lobby opens with a room code
and a QR code. Join it from one or two other tabs, then click **Start Game** on the host.

## Step 4. Create the Supabase project

Online, the host and the players are on different devices. HashQuiz sends the game messages through
[Supabase Realtime](https://supabase.com/docs/guides/realtime), so you need a Supabase project.
The free plan is enough, and a multiplayer game needs no table or schema.

1. On <https://supabase.com>, create a new project.
2. In **Project Settings → API**, copy the **Project URL** and the **anon public** key.

The anon key is meant to be public: it ends up in the site's `hashquiz-config.js`.

## Step 5. Build the site

`bun run build` turns every deck in `decks/` into a static site in `dist/`:

```text
dist/
  index.html          # player app
  host/index.html     # host app
  host/decks.json     # the deck list read by the host
  hashquiz-config.js  # the settings below, read by both apps at runtime
```

The build reads its settings from the environment. To try a Supabase build locally, copy
`.env.example` to `.env` and fill in the values from step 4 (Bun loads `.env` by itself):

| Variable | Value |
| --- | --- |
| `HASHQUIZ_TRANSPORT` | `supabase` (without it, the site only works with `bun run dev`) |
| `HASHQUIZ_SUPABASE_URL` | The Project URL |
| `HASHQUIZ_SUPABASE_ANON_KEY` | The anon public key |

## Step 6. Deploy on Vercel

1. Push your repository to GitHub.
2. On <https://vercel.com/new>, import it. Leave the framework preset on **Other**.
3. In **Environment Variables**, add the three variables of step 5 for Production and Preview.
4. Click **Deploy**.

You don't need to set the build command or the output folder: [`vercel.json`](vercel.json) does it.

```json
{
  "buildCommand": "bun run build",
  "outputDirectory": "dist",
  "framework": null,
  "rewrites": [
    { "source": "/host", "destination": "/host/index.html" },
    { "source": "/host/(.*)", "destination": "/host/$1" },
    { "source": "/((?!host/|host$).*)", "destination": "/$1" }
  ]
}
```

The rewrites send `/host` to the host app and every other path to the player app. From now on,
each push redeploys the site.

## Step 7. Play online

1. Open `https://<your-domain>/host` on the big screen and pick the deck.
2. Players scan the QR code of the lobby, or open `https://<your-domain>/` and type the room code.
3. Click **Start Game**. After the last question, the host shows the podium.

## Going further

- **Solo mode**: a deck with `solo: true` can also be played alone, with a leaderboard, like
  [`genai-introduction`](decks/genai-introduction/index.hashquiz.md). The player home lists it
  under the join form, and its host card shows **Jouer en solo**. Each solo deck has its own link,
  `/solo/<slug>` (e.g. `/solo/tech-rocks-jour-1` for `decks/tech-rocks-jour-1/index.hashquiz.md`). Locally,
  `bun run dev decks` (the folder, not a single file) serves it with no setup and keeps the runs in
  `.hashquiz/solo.db`. Online, it needs the
  HashQuiz schema in Supabase, which one command deploys once the site is live (it needs the
  [Supabase CLI](https://supabase.com/docs/guides/cli), and `SUPABASE_ACCESS_TOKEN` and
  `SUPABASE_DB_PASSWORD` in the environment):

  ```bash
  HASHQUIZ_SITE_URL=https://<your-domain> bunx hashquiz supabase deploy --project <project-ref>
  ```

- **Search engines and link previews**: the build copies everything in `public/` to the site root, like
  [`public/llms.txt`](public/llms.txt), a short summary that AI assistants read (its quiz links point to the
  public quiz pages below, so turn `HASHQUIZ_CATALOG` on with it; it never links the deck files, which hold the
  answers). Add a `sitemap.xml` or your own
  `og.png` (the image shown when a link is shared) the same way. Three optional variables complete it:
  `HASHQUIZ_SITE_URL` (your public URL, for the canonical link and the share image),
  `HASHQUIZ_LANG` (the language of your decks, e.g. `fr`) and `HASHQUIZ_INDEXABLE=true` (let search engines
  index the player page and the host quiz list, which they skip by default). From `hashquiz@1.0.0-beta.13`, the
  host list `/host/` and its tag pages `/host/tag/<tag>` (e.g. `/host/tag/conference`) carry the quiz titles and
  descriptions in plain HTML, and `HASHQUIZ_INDEXABLE=true` opens them to search engines too (`robots.txt` and
  `sitemap.xml` follow). Game screens are never indexed, and no page shows a question.

- **Public quiz pages**: `HASHQUIZ_CATALOG=true` (from `hashquiz@1.0.0-beta.7`) also publishes plain HTML pages
  that search engines and AI assistants read without JavaScript: `/quiz/` lists the decks, `/quiz/<slug>/` shows
  one (description, tags, difficulty, links to host it or play it solo) and `/quiz/tag/<tag>/` groups them by tag.
  No page shows a question or an answer. With `HASHQUIZ_SITE_URL` set, the build also writes a `sitemap.xml` and
  declares it in `robots.txt`. Try it locally:

  ```bash
  HASHQUIZ_CATALOG=true bun run build   # then open dist/quiz/index.html
  ```

- **Your own look**: `public/theme.css` restyles the whole site (host and players) without touching the
  engine: `hashquiz build` and `hashquiz dev` link it after the app styles, so its `:root` block overrides
  the HashQuiz `--hq-*` tokens (colors, fonts, corners, shadows, particles). This repository wears the
  [maxime-lenne.fr](https://maxime-lenne.fr/) charter: slate surfaces, blue actions, the site's
  blue-to-green gradient on the logo, Inter and Roboto Mono, rounded corners. Replace `favicon.svg` and
  its PNG copies (`favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`) the same way.
  Token list: the [design system](https://github.com/WhiteWoodTech/hashquiz/blob/develop/docs/DESIGN_SYSTEM.md#deck-repository-theme).

- **Every option** of the CLI and the build: the
  [`hashquiz` package docs](https://github.com/WhiteWoodTech/hashquiz/blob/develop/docs/PACKAGE.md).

## License

[MIT](LICENSE)
