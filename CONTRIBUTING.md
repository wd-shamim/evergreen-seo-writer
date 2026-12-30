# Contributing

Thank you for helping. Small, focused pull requests are the easiest to review.

## Good contributions

- A rule that failed: include the request you made, what the skill did, and what it should
  have done
- A correction, with a link to the source
- An article type or a kind of changing fact that is missing
- An example from a subject the repository doesn't cover yet

## Where things go

Each rule lives in one file. `SKILL.md` holds the workflow and says when to open each
reference file, and the reference files hold the rules. If your change needs the same rule
in two places, link to it instead. Keep `SKILL.md` under 300 lines.

The skill folder has to work alone, because some installers copy only that folder. Don't
link from it to `examples/` or `docs/`.

## Writing

- Plain words and short sentences. No emoji.
- Write rules and examples yourself. Don't copy text from other skills, from Wikipedia or
  from Google's pages.
- Real facts in examples need two independent sources, linked. Use placeholders such as
  `[start time]` for facts that change.
- No ranking promises, made-up numbers or testimonials.

## Before you open a pull request

1. Run `claude plugin validate .` and fix what it reports.
2. Load the plugin with `claude --plugin-dir .` and try the request your change is about.
3. Open every link you added.
4. Add a line to `CHANGELOG.md`. If users should receive the change, raise `version` in
   `.claude-plugin/plugin.json`: Claude Code keeps installed copies on the old version
   until that number changes.

By contributing you agree that your work is released under the [MIT license](LICENSE).
