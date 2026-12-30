<p align="center">
  <img src="assets/banner.svg" alt="Evergreen SEO Writer. Write SEO articles that don't go out of date." width="100%">
</p>

<p align="center">
  <a href="https://github.com/wd-shamim/evergreen-seo-writer/releases"><img src="https://img.shields.io/github/v/release/wd-shamim/evergreen-seo-writer?style=flat-square&label=release&labelColor=16241d&color=3f5c4e" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3f5c4e?style=flat-square&labelColor=16241d" alt="MIT license"></a>
  <a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/format-Agent%20Skills-3f5c4e?style=flat-square&labelColor=16241d" alt="Agent Skills format"></a>
  <a href="docs/installation.md"><img src="https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-3f5c4e?style=flat-square&labelColor=16241d" alt="Works with Claude Code, Codex and Cursor"></a>
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;|&nbsp;
  <a href="#before-and-after">Before and after</a> &nbsp;|&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;|&nbsp;
  <a href="#example-requests">Example requests</a> &nbsp;|&nbsp;
  <a href="docs/faq.md">FAQ</a>
</p>

An open-source skill that teaches your AI agent to write SEO articles that stay accurate. The
main text holds facts that last. Times, prices and channels go in one section with a "Last
checked" date, so an update takes one edit instead of a rewrite.

## Install

```bash
npx skills add wd-shamim/evergreen-seo-writer
```

Works with Claude Code, Codex, Cursor and other agents that read `SKILL.md`. Needs Node.js
22.20 or later.

Or paste this to your agent:

```text
Install this skill: https://github.com/wd-shamim/evergreen-seo-writer
```

<details>
<summary><b>Install as a Claude Code plugin</b></summary>

```text
/plugin marketplace add wd-shamim/evergreen-seo-writer
/plugin install evergreen-seo-writer@wd-shamim
```

</details>

<details>
<summary><b>Install in the claude.ai app</b></summary>

Upload the folder `skills/evergreen-seo-writer` as a ZIP. Anthropic's help page has the
current steps: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

</details>

Requirements, manual installs, updates and removal: [docs/installation.md](docs/installation.md).

## Before and after

Before, as an illustration of weak writing:

> The hit Netflix series is currently streaming on [service] for only [price] a month,
> making it the perfect time to dive in to this must-watch cultural phenomenon.

After:

> Start with the series itself: five seasons, 62 episodes. Then watch El Camino, a film
> that picks up after the last episode.
>
> **Where it is streaming now.** Last checked: 30 December 2026
>
> | Country | Service | How | Source |
> | --- | --- | --- | --- |
> | UK | Netflix | Subscription | [Netflix UK](https://www.netflix.com/gb/title/70143836) |

The first version is wrong as soon as the price or service changes. In the second, only the
table ever needs an edit. The full version, with sources, is in
[examples/where-to-watch.md](examples/where-to-watch.md).

## What it does

| Feature | What you get |
| --- | --- |
| **Separates what changes** | Times, prices, channels, availability and release dates go in one section with a "Last checked" date |
| **Checks the facts** | Two independent sources, or one official source for its own schedule, price or policy. Anything else is left out, and you are told |
| **Handles on-page SEO** | Focus keyword, title, meta description, slug, headings and links |
| **Edits for a human voice** | Plain, specific writing without filler or empty praise |
| **Plans the next update** | Tells you when to recheck each fact that changes |

It works for any subject. Many of its examples come from sports events, films and shows,
because those pages go out of date fastest.

## How it works

<p align="center">
  <img src="assets/how-it-sorts-facts.svg" alt="Each fact needs two sources or one official source. Facts that fail are left out and reported. Facts that last go in the main text. Facts that can change go in the dated section with a recheck date." width="100%">
</p>

The skill has three modes and picks one from your request:

| Mode | Use it to | What it may change |
| --- | --- | --- |
| **Write** | Create or rewrite an article | Everything, but it keeps what already works |
| **Review only** | Get a list of problems | Nothing |
| **Update only** | Refresh times, prices or channels | The dated section |

<details>
<summary><b>The writing steps</b></summary>

1. Collects the topic, reader, country, language and keyword, and asks only for what is
   missing and matters
2. Works out what the reader wants to know and picks an article type
3. Researches, and marks each fact "stable" or "changes"
4. Outlines with the main answer first
5. Writes the stable text, then the dated section
6. Edits the draft and runs a final checklist
7. Delivers the article with its sources, the facts it left out, and recheck dates

</details>

## Example requests

```text
Write a "where to watch" article about The Great British Bake Off for readers in Canada.
```

```text
Review this article for outdated facts and weak SEO. Don't change anything: drafts/laptop-guide.md
```

```text
Update the dated section of posts/city-marathon.md for this year's race.
```

More in [docs/usage.md](docs/usage.md).

## Limits

- It doesn't promise rankings, traffic or a result from AI detectors.
- It needs web access to check facts. Without it, facts are marked as unverified.
- It can't try a product or watch a film. Reviews need your notes.
- It doesn't recheck articles on its own. It gives you the dates, and you ask for the
  update.
- It can make mistakes. Read the article and open the sources before you publish,
  above all on health, money, law and safety.

<details>
<summary><b>What is in this repository</b></summary>

```text
.claude-plugin/
  plugin.json                  plugin details for Claude Code
  marketplace.json             lets Claude Code install from this repository
skills/evergreen-seo-writer/
  SKILL.md                     the workflow
  references/
    evergreen-structure.md     what goes in the main text and in the dated section
    changing-facts.md          types of changing fact and when to recheck them
    fact-checking.md           the two-source rule and what to do when it fails
    human-writing.md           editing for clear, specific writing
    on-page-seo.md             keyword, title, description, slug, links, markup
    search-intent.md           what the reader wants, and choosing a keyword
    article-types.md           outlines for six kinds of article
    final-checklist.md         tests to run before delivery
assets/                        images for this page
examples/                      event guide, where to watch, review
docs/                          installation, usage, questions and answers
```

</details>

## Contributing

Corrections and new examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Changes
are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)

## Sources

- Google Search Central:
  [helpful, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content),
  [spam policies](https://developers.google.com/search/docs/essentials/spam-policies) and
  [generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)
- Wikipedia: [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
  read as background. The rules and examples here are written independently.
- [Agent Skills specification](https://agentskills.io/specification)
- Claude Code documentation: [skills](https://code.claude.com/docs/en/skills),
  [plugin manifest](https://code.claude.com/docs/en/plugins/manifest-reference) and
  [marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace)
