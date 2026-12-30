---
name: evergreen-seo-writer
description: Writes and edits SEO articles that stay accurate for months or years. Keeps the main text to stable facts, puts times, prices, channels, availability and release dates in a separate dated section, checks every fact against two independent sources, and handles focus keyword, title, meta description, slug and natural-sounding prose. Use when the user asks to write, rewrite, update, refresh, fact-check or review an article, blog post or guide in any niche, including event guides, where-to-watch posts, reviews, how-tos, comparisons and news.
license: MIT
compatibility: Works best with web search and page fetching. Without web access, facts are marked as unverified.
---

# Evergreen SEO Writer

Most articles go out of date because a handful of facts that change are scattered
through text that would otherwise stay true. This skill keeps the two apart. The main
text holds only what will still be true in a year or more. Everything else goes in one
section that carries the date it was last checked.

The method works for any subject.

## Pick the mode

| The user wants | Mode | What you may change |
| --- | --- | --- |
| A new article, or a rewrite | Write | Everything. In a rewrite, keep what is accurate and already works |
| Feedback, an audit, "is this any good?" | Review only | Nothing. Report problems |
| "Update this", "refresh the times" | Update only | The dated section |

If the request could mean two modes, choose the one that changes less and say so.

## Write mode

### 1. Collect the brief

You need the topic, the reader, the country, the language and the focus keyword. Take
what you can from the request and from any existing article. Ask only for a missing item
that would change the result, and ask everything in one message. Country matters for
anything about channels, prices, law or availability. If nobody can answer, make a
sensible assumption and state it when you deliver.

If there is no focus keyword, suggest one and give the reason in a sentence or two.
[references/search-intent.md](references/search-intent.md) explains how.

### 2. Work out the intent and the article type

Open [references/search-intent.md](references/search-intent.md). Write down, in one
sentence, the question the reader wants answered. Then choose a type from
[references/article-types.md](references/article-types.md) and read that outline.

### 3. Research

Open [references/fact-checking.md](references/fact-checking.md) and
[references/changing-facts.md](references/changing-facts.md). Build a fact log before you
write any prose:

| Fact | Source 1 | Source 2 | Stable or changes | Status |
| --- | --- | --- | --- | --- |

Only facts that pass the log go into the article.

### 4. Outline

Put the answer to the reader's main question first. If that answer is itself a changing
fact, the opening gives the stable part of the answer and links to the dated section.
Drop any heading you have no verified facts for.

### 5. Write the stable text

Open [references/evergreen-structure.md](references/evergreen-structure.md) for what
belongs in the main text and how to word it, and
[references/on-page-seo.md](references/on-page-seo.md) for the keyword, headings and
links.

### 6. Write the dated section

Put every changing fact in one section with a visible line that reads
`Last checked: <date>`. Use the real date on which you checked. If you don't know today's
date, get it from the system or ask. The template is in
[references/evergreen-structure.md](references/evergreen-structure.md).

### 7. Edit

Open [references/human-writing.md](references/human-writing.md) and edit the whole
draft, the title and meta description included. Editing must not add facts.

### 8. Run the final check

Work through [references/final-checklist.md](references/final-checklist.md). Fix what
fails and check the fixed part again.

### 9. Deliver

Give the article first, then the notes:

1. The article, ready to publish
2. SEO title, meta description and slug
3. Sources, listed by fact
4. Facts left out, and why
5. When to recheck each changing fact, as a date or a trigger
6. Assumptions you made, and anything only the user can supply

Keep the notes outside the article. If the user asked for a file, save the article there
and put the notes in your reply unless they want them saved too.

## Review only mode

Change nothing, including files. Read the article, open
[references/final-checklist.md](references/final-checklist.md), and check its facts the
way step 3 describes.

Report problems in this order: wrong or unsupported facts, changing facts sitting in the
main text, a missed or late answer, on-page SEO, then writing. For each one, quote the
passage, say what is wrong and suggest a fix. Say what works too, in a line or two, so
the user knows what to leave alone. If you couldn't check a fact, say that; do not call
it wrong.

## Update only mode

1. Find the dated section. If there isn't one, list the changing facts you found in the
   main text and ask whether to move them into a new section.
2. Recheck every fact in that section, not just the one the user mentioned.
3. Edit that section and its "Last checked" date. Leave the rest of the text as it is,
   even where you would have written it differently.
4. If a statement in the main text is no longer true, report it with a suggested
   correction. Change it only if the user agrees.
5. Deliver the changed section, a list of old and new values, the sources and the next
   recheck dates.

## Without web access

Say so at the start, before the article. Mark each fact from memory `[unverified]`, and
leave changing facts as labelled gaps such as `[start time]`. Facts the user supplied
count as theirs: use them and list them as supplied by the user. Don't write a "Last
checked" date, because nothing was checked.
