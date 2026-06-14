# Issue tracker: GitHub

Issues and PRDs for this repo live as GitHub issues in `sayoriqwq/isomorph`.

Use the `gh` CLI for issue operations. The local git remote should point to:

```text
https://github.com/sayoriqwq/isomorph.git
```

## Conventions

- Create an issue: `gh issue create --repo sayoriqwq/isomorph --title "..." --body "..."`
- Read an issue: `gh issue view <number> --repo sayoriqwq/isomorph --comments`
- List issues: `gh issue list --repo sayoriqwq/isomorph --state open --json number,title,body,labels,comments`
- Comment on an issue: `gh issue comment <number> --repo sayoriqwq/isomorph --body "..."`
- Apply a label: `gh issue edit <number> --repo sayoriqwq/isomorph --add-label "..."`
- Remove a label: `gh issue edit <number> --repo sayoriqwq/isomorph --remove-label "..."`
- Close an issue: `gh issue close <number> --repo sayoriqwq/isomorph --comment "..."`

## When A Skill Says "Publish To The Issue Tracker"

Create a GitHub issue in `sayoriqwq/isomorph`.

## When A Skill Says "Fetch The Relevant Ticket"

Run `gh issue view <number> --repo sayoriqwq/isomorph --comments`.
