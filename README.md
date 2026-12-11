# Dot Skills

Reusable skills for working with ChatGPT Dot and Codex. These are separate from the Story Atlas plugin.

| Skill | What it does |
| --- | --- |
| [Side-Tab Review](.agents/skills/side-tab-review/SKILL.md) | Start reviewable work as a Dot task, keep follow-ups in the same task, and pause at review gates you set. |
| [Task to Skill](.agents/skills/task-to-skill/SKILL.md) | Turn a completed workflow into a reusable skill when asked. |

## Use Side-Tab Review

Open this repository in Codex to use the repository skill. For a personal Windows installation, copy the `side-tab-review` folder to your Codex personal skills folder (typically `$HOME/.codex/skills`). Keep `SKILL.md` in that folder. In Codex, you can invoke `$side-tab-review` explicitly, or ask Dot to use **Side-Tab Review** when starting work you want to review alongside the current conversation.

The app provides the side-tab view. The skill guides task creation and follow-up; it does not move an existing standalone desktop chat, publish a share link, or broaden access. See [Build skills](https://learn.chatgpt.com/docs/build-skills) for skill discovery and [Dot tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory) for local task access.

## Use Task to Skill

Ask Dot: "Turn this task into a skill." In Codex, invoke $task-to-skill to capture a procedure. The skill distinguishes writing instructions from replaying the task or publishing the result.
