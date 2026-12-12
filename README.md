# oh-my-agents

Several important rules AI Agents should obey. Especially for DeepSeek flash models.

Usage: copy GitHub link to AI Agents. Do this manually rather than relying on automatic functionality like context injector.

## Markdown and with GitHub

Import my recommended .markdownlint.json file.

```json
{
  "MD024": { "siblings_only": true },
  "MD013": false
}
```

And follow this: **DO NOT WRAP LINES.**

Let frontend renders to do word wrap. Also as for git commit messages, GitHub issues, PRs and discussions.

## Git Commit

Use English to write a message, and use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format.

**DO NOT WRAP LINES.**

**DO NOT WRITE TOO LONG.** A commit message is not a documentation, it should be a short key summary tell the maintainer what happened before. Just a brief summary is sufficient, and avoid to add any information that is repeating the same content in source codes or documentations.

Let user review your commit messages is better, feel free to ask for it every time.

## Git Operations

If user can easily do `git push`, you are better not touch this. Before the commits pushed, everything can be fixed locally and safely. Feel free to ask for it every time.
