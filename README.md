# texposit-skills

Teach the AI assistant in [TeXposit](https://texposit.com), a collaborative LaTeX editor, how your kind of writing is done. A **skill** is a short Markdown playbook for one job, such as managing a bibliography or building Beamer slides. The assistant picks it up when your request matches, so you don't have to explain the same conventions in every chat. This repository is the community library of those skills.

## What's here

| Skill | For |
|---|---|
| [`building-beamer-presentations`](skills/building-beamer-presentations/SKILL.md) | Beamer slide decks |
| [`drawing-tikz-diagrams`](skills/drawing-tikz-diagrams/SKILL.md) | Diagrams in TikZ |
| [`managing-bibliographies`](skills/managing-bibliographies/SKILL.md) | `.bib` files and citations |
| [`_template`](skills/_template/SKILL.md) | Starting point for your own |

## Requirements

A TeXposit project where you are an editor or above.

## Quick start

1. In your project, open **Settings ▸ AI ▸ Skills**.
2. Under **Community skills**, choose **Add to project** on the one you want. This saves a copy into your project.
3. Ask the assistant for that task, for example "clean up my references".

You can also create a skill there yourself and paste in a `SKILL.md`. A project skill takes precedence over a built-in skill of the same name.

The app handles one `SKILL.md` file per skill. If a skill ships extra files (a `GUIDE.md` or other resources), add them to your project's `skills/<slug>/` directory yourself.

## How a skill works

Each skill is a folder with a `SKILL.md`: frontmatter that says when to use it, then instructions written for the assistant.

```markdown
---
name: managing-bibliographies
description: What the skill does and which requests should trigger it.
---
# Managing Bibliographies
... instructions for the assistant ...
```

These community skills are separate from the ones built into TeXposit.

## Contributing

Written instructions that work well for your field or your lab? Share them. See [CONTRIBUTING.md](CONTRIBUTING.md) for the format and how to submit.

## License

MIT, see [LICENSE](LICENSE). This applies to the skill content in this repository only; [TeXposit](https://texposit.com) itself is licensed separately.

**Community:** [Discord](https://discord.gg/fxxFGV2YuM) · [X](https://x.com/orient_labs) · [X 日本語](https://x.com/orient_labs_jp) · [Bluesky](https://bsky.app/profile/orientlabs.bsky.social) · [LinkedIn](https://www.linkedin.com/company/orientlabs/) · [GitHub](https://github.com/orient-labs) · [Zenn](https://zenn.dev/orient)
