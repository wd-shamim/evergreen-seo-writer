# Installation

Pick one method. Installing it twice gives you two copies of the same skill.

## With the skills CLI

```bash
npx skills add wd-shamim/evergreen-seo-writer
```

This installs into the current project. Useful options:

| Option | Effect |
| --- | --- |
| `-g` | Install for your user account instead of one project |
| `-a claude-code` | Install for one agent. Replace the name for others |

The [skills CLI](https://github.com/vercel-labs/skills) needs Node.js 22.20 or later and
supports many agents, including Codex and Cursor. It sends anonymous usage data unless you
set `DISABLE_TELEMETRY=1`.

Update with `npx skills update evergreen-seo-writer`. Remove with
`npx skills remove evergreen-seo-writer`.

## As a Claude Code plugin

In a Claude Code session:

```text
/plugin marketplace add wd-shamim/evergreen-seo-writer
/plugin install evergreen-seo-writer@wd-shamim
```

`wd-shamim` after the `@` is the marketplace name. If the skill doesn't appear, run
`/reload-plugins` or start a new session.

The same from your shell:

```bash
claude plugin marketplace add wd-shamim/evergreen-seo-writer
claude plugin install evergreen-seo-writer@wd-shamim
```

To update, run `claude plugin marketplace update wd-shamim` and then
`claude plugin update evergreen-seo-writer@wd-shamim`. To remove it, run
`claude plugin uninstall evergreen-seo-writer@wd-shamim`.

## By hand

Clone the repository and copy the folder `skills/evergreen-seo-writer` into the place your
agent reads skills from. For Claude Code that is `~/.claude/skills/` for all projects, or
`.claude/skills/` inside one project. For other agents, see their documentation. Copy the
whole folder, because `SKILL.md` needs its `references` folder beside it.

## In the claude.ai app

1. Download this repository and make a ZIP of the folder `skills/evergreen-seo-writer`. The
   folder itself must be at the top of the ZIP, with `SKILL.md` inside it.
2. Upload it by following Anthropic's help page,
   [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

The menus have changed before, so follow the help page and not a screenshot. It also
lists the plans and settings you need.

## Check that it works

Ask your agent: "Which skills do you have for writing articles?" It should name
`evergreen-seo-writer`. In Claude Code you can also type `/` and look for it.
