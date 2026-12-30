# Evergreen SEO Writer

Write SEO articles that don't go out of date.

## Install

For Claude Code, Codex, Cursor and other agents that read `SKILL.md`:

```bash
npx skills add wd-shamim/evergreen-seo-writer
```

This needs Node.js 22.20 or later.

As a Claude Code plugin:

```text
/plugin marketplace add wd-shamim/evergreen-seo-writer
/plugin install evergreen-seo-writer@wd-shamim
```

Or paste this to your agent:

```text
Install this skill: https://github.com/wd-shamim/evergreen-seo-writer
```

To use it in the claude.ai app, upload the skill folder as a ZIP. Anthropic's help page has
the current steps: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

[docs/installation.md](docs/installation.md) covers requirements, manual installs, updates
and removal.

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
> | US | Amazon Prime Video store | Buy, by episode or season | [Amazon.com](https://www.amazon.com/gp/video/detail/B0GNJC3XNX) |
> | UK | Netflix | Subscription | [Netflix UK](https://www.netflix.com/gb/title/70143836) |

The first version is wrong as soon as the price or service changes. In the second, only the
table ever needs an edit. The full version, with sources, is in
[examples/where-to-watch.md](examples/where-to-watch.md).

## What it does

- Writes the main text from facts that will still be true in a year or more
- Puts times, prices, channels, availability and release dates in one section with a "Last
  checked" date
- Checks each fact against two independent sources, or leaves it out and tells you
- Edits for plain, specific writing
- Handles the focus keyword, title, meta description, slug, headings and links
- Tells you when to recheck each fact that changes

It works for any subject. Many of its examples come from sports events, films and shows,
because those pages go out of date fastest.

## How it works

1. Collects the topic, reader, country, language and keyword, and asks only for what is
   missing and matters
2. Works out what the reader wants to know and picks an article type
3. Researches, and marks each fact "stable" or "changes"
4. Outlines with the main answer first
5. Writes the stable text, then the dated section
6. Edits the draft and runs a final checklist
7. Delivers the article with its sources, the facts it left out, and recheck dates

It can also review an article without changing it, or update only the dated section.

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

## What is in this repository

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
examples/                      event guide, where to watch, review
docs/                          installation, usage, questions and answers
```

## Limits

- It doesn't promise rankings, traffic or a result from AI detectors.
- It needs web access to check facts. Without it, facts are marked as unverified.
- It can't try a product or watch a film. Reviews need your notes.
- It doesn't recheck articles on its own. It gives you the dates, and you ask for the
  update.
- It can make mistakes. Read the article and open the sources before you publish,
  above all on health, money, law and safety.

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
