# Skills by paipeline

A collection of personal agent skills. Each skill lives in its own folder under [skills/](skills/) and can be installed independently.

| Skill | When to use it |
| --- | --- |
| [What's My Next Move?](skills/next-move/SKILL.md) | Get the point of a tough choice in plain language. Ask for a deeper look at the evidence and tradeoffs when you need it. |
| [Intgral Business Notion](skills/intgral-business-notion/SKILL.md) | Run after a business meeting to update the team's Notion handbook, tasks, and working documents. |

## Use a skill in Codex

Clone the collection and link the skill you want into your personal skills directory. On macOS or Linux, run these commands from the directory where you keep your projects.

```sh
git clone https://github.com/paipeline/skills.git
cd skills
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
ln -s "$PWD/skills/next-move" "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Open a new Codex chat and try this prompt:

> Use $next-move to help me decide whether to switch careers or look for a healthier team in the same field.

Run `git pull --ff-only` in the clone to update linked skills.

## Maintaining the collection

Edit a skill in `skills/<name>/`. To add one, create its folder with a `SKILL.md`, use the folder name as the frontmatter `name`, describe when to use it in `description`, and add it to the table above. Keep any examples, references, or scripts specific to that skill alongside it.

Before publishing a change, try a representative request in a fresh chat. Check whether the skill produces the intended result, and note the request and outcome in the pull request or commit description.

## License

[MIT](LICENSE)
