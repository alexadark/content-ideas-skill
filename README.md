# content-ideas

Turn any topic into a search-intent content plan, and ship it as a shareable page, in one prompt.

## Why

Content planning usually means guessing what people search for, then writing generic angles. This skill grounds the plan in real Google autocomplete data: it pulls actual keyword suggestions for a topic, sorts them by search intent, and writes three concrete content angles per intent. No fabricated keywords, no invented demand.

## What it does

1. Runs the [`ideas`](https://github.com/alexadark/ideas-cli) CLI against Google Suggest for your topic (`--deep` mode: every letter A-Z plus question words, for broad coverage).
2. Classifies every keyword into one of four buckets: **Questions**, **Comparisons**, **How-to**, **Commercial**.
3. Writes 3 grounded content angles per bucket (format, target keyword, hook).
4. Saves a local `content-plan-<topic>.md`.
5. Hands off to the [`plan-preview`](https://github.com/alexadark/plan-preview-skill) skill to render it as a styled HTML page and deploy it to Vercel.

## Prerequisites

- [Claude Code](https://claude.com/claude-code)
- [`ideas` CLI](https://github.com/alexadark/ideas-cli) installed and on your `PATH`
- [`plan-preview` skill](https://github.com/alexadark/plan-preview-skill) installed
- A Vercel account (for the deploy step; the CLI is provided by `plan-preview`)

## Install

```bash
git clone https://github.com/alexadark/content-ideas-skill ~/DEV/skills/content-ideas
ln -s ~/DEV/skills/content-ideas ~/.claude/skills/content-ideas
```

Then install the CLI and the plan-preview skill it depends on (see Prerequisites).

## Usage

Inside a Claude Code session:

```
content ideas for AI automation
```

or

```
plan content around "claude code skills"
```

Claude runs the pipeline end to end and reports back the local `.md` path and the live Vercel URL.

## File structure

```
content-ideas/
├── SKILL.md    # entry point, workflow, intent-classification rules
├── README.md   # this file
└── LICENSE
```

## Related

- [`ideas-cli`](https://github.com/alexadark/ideas-cli) — the Google Suggest CLI this skill runs
- [`plan-preview-skill`](https://github.com/alexadark/plan-preview-skill) — renders and deploys the plan
- [Full skill index](https://github.com/alexadark/skills)

## License

MIT

## Author

Built by Alexandra Spalato — [@alexadark](https://github.com/alexadark)
