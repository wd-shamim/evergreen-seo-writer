# Usage

Ask for an article in your own words. The skill should start by itself when you ask to
write, rewrite, update or review one. To call it by name in Claude Code, type
`/evergreen-seo-writer`. Installed as a plugin, its full name is
`/evergreen-seo-writer:evergreen-seo-writer`.

## What to tell it

| Detail | Example | If you leave it out |
| --- | --- | --- |
| Topic | "The Boston Marathon" | It asks |
| Reader | "First-time spectators" | It assumes one and says so |
| Country | "United States" | It asks when channels, prices or law depend on it |
| Language | "British English" | It uses the language you write in |
| Focus keyword | "boston marathon guide" | It suggests one and says why |

Also helpful: a sample of your writing, a list of pages on your site to link to, and your
notes if the article is a review.

## Write

```text
Write an event guide to the Boston Marathon for first-time spectators in the US.
Keyword: boston marathon guide.
```

```text
Rewrite drafts/router-setup.md so it doesn't go out of date. Keep my tone.
```

```text
Write a review of this coffee grinder from my notes: notes/grinder.txt
```

## Review only

```text
Review posts/visa-guide.md. Tell me what is wrong, but don't edit the file.
```

You get a list of problems, each with the passage, the reason and a suggested fix. Nothing
is changed.

## Update only

```text
Update the prices in posts/streaming-comparison.md. Leave the rest alone.
```

It rechecks everything in the dated section and gives you the old and new values. If the
main text has become wrong, it tells you and waits for your answer.

## What you get

The article, an SEO title, meta description, slug, sources, the facts it left out with
reasons, and a recheck date or event for each changing fact.

"Facts left out" is worth reading. It shows where sources disagree, and you may have a
document that settles the question. Give it to the agent and ask it to add the fact.

## Keeping articles current

The skill doesn't run on a schedule. Put the recheck dates in your calendar and send an
update request when one arrives.
