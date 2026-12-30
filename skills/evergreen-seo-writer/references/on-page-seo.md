# On-page SEO

Use this while writing, and for the title, description, slug, headings, links and
structured data.

## Google's own pages

Read the current version when you can. If this file and Google differ, follow Google and
tell the user.

- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Spam policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [Using generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)
- [Title links](https://developers.google.com/search/docs/appearance/title-link)
- [Snippets and meta descriptions](https://developers.google.com/search/docs/appearance/snippet)
- [URL structure](https://developers.google.com/search/docs/crawling-indexing/url-structure)
- [Structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Dates in search results](https://developers.google.com/search/docs/appearance/publication-dates)

Three points from them shape this skill. The page should leave the reader without a need
to search again. It should add something beyond a summary of other pages. And producing
many pages mainly to rank, by AI or by hand, is scaled content abuse. If a user asks for a
batch of near-identical pages, say this before you write any.

## Focus keyword

Use it in the title, the H1, the opening paragraph and the slug, where it reads
naturally. Adjust it so the sentence is grammatical: "where to watch the final" is fine
for the keyword "where watch final".

There is no target density, no set number of uses and no required length. Google says it
has no preferred word count. After those four places, write about the subject and let the
words follow. If a sentence exists only to hold the keyword, delete it. Read any paragraph
where the phrase appears twice aloud, and replace one with a pronoun or a plainer name if
it sounds forced.

## Title and H1

- Say what the page gives the reader. Aim for about 60 characters.
- Put the subject early, since the end is what gets cut.
- The title and H1 can match or differ slightly. They must promise the same thing.
- Promise only what the page delivers. No "you won't believe", no "ultimate".

## Meta description

One or two sentences that tell this reader what they will learn, in about 155 characters.
Leave changing values out, because nobody remembers to update them here.

The 60 and 155 figures are display guides. Google sets no limit on either and cuts them to
fit the screen. It may also show different text from the page.

## Slug

Lowercase words from the keyword, separated by hyphens, in the reader's language. Leave
out dates that will pass. Don't change the slug of a published page without a reason, and
if you do, tell the user a redirect is needed.

## Headings

One H1. H2s that let a reader scan and find their part, worded as topics or as real
questions. H3s only inside an H2 that needs dividing. Use the keyword in a heading only if
the heading would say it anyway.

## Links

- **Internal:** link where the reader would want the next page, using words that describe
  it. Use only pages you know exist. If you can't see the site, list suggestions for the
  user: "link 'offside rule' to your rules page if you have one". Never make up a URL.
- **External:** link to the source beside the fact it supports.
- Paid or affiliate links need `rel="sponsored"`. Readers should be told about them.

## Images

Suggest alt text that describes what the image shows. Add the keyword only if it is part
of an honest description.

## Structured data

Offer it only when it fits, and mark up only what a reader can see on the page.

- `Article` or `BlogPosting` suits most articles. `datePublished` and `dateModified` must
  match the visible dates.
- `Event` describes the event itself, on a page about that event. A broadcast or stream is
  not a local event, so a "where to watch" page shouldn't be marked up as one.
- `Review` and ratings need a real review by a named person, shown on the page.
- Check the current Google page for the type you pick. Supported features change.
- Tell the user to validate the result with the
  [Rich Results Test](https://search.google.com/test/rich-results). Valid markup doesn't
  guarantee a rich result.

## Who and how

Suggest a real byline with a link to an author page. Don't invent an author or
credentials. If AI wrote a substantial part and readers would reasonably wonder, suggest a
short note on how the article was made and checked. The user decides.
