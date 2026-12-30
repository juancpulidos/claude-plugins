# claude-plugins

Claude Code plugins by Juan Carlos Pulido.

| Plugin | What it does |
| --- | --- |
| `writing-comments` | Short, clear writing for code comments, commits, PRs, reviews and issue trackers (Jira, Plane) |

## writing-comments

Adds the `concise-writing` skill. Claude uses it when drafting or editing text other people will read:

- Adapts the text to its reader: developer, reviewer, product or client.
- Writes in the language you ask for, or the one the repo, ticket or thread already uses.
- Shows you a draft before publishing anything.

It needs no setup. Ask as usual, for example: "write the Plane comment for this fix, in Spanish".

Install:
```
/plugin marketplace add juancpulidos/claude-plugins
/plugin install writing-comments@juancpulidos
```
