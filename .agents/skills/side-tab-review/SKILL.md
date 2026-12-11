---
name: side-tab-review
description: Set up reviewable Work or Codex tasks beside a Dot conversation when the user asks for a side tab, live task preview, or step-by-step review. Continue the same task after it is open.
---

# Side-Tab Review

Use this workflow when the user wants to keep talking to Dot while inspecting a live task beside the conversation.

1. If the user asks for a new side-by-side task, create it from the current Dot conversation using the Dot task workflow, rather than opening a standalone native Codex chat. Select the intended execution computer when needed; verify that it is connected. Use a short title and include only the context and files needed for the stage.
2. Keep the returned task identity and reuse that same task for follow-ups. The Dot task view provides the side-tab rendering. Don't replace it with a deep link that takes the user to another chat, a transcript, or a share link. If asked to put an existing standalone chat beside Dot, check for a supported attachment route; if unavailable, say so rather than duplicating or sharing the chat.
3. If the user asks to confirm the view or review a stage before proceeding, run only the authorized stage. Wait for explicit confirmation before starting the next one. Do not treat a task's completed status as confirmation that the user can see it.
4. Verify the task's actual result before reporting a pass. Distinguish an installed skill successfully read on the selected computer from a pasted substitute or a skill merely listed by name. If local skill discovery fails and the installed file is authorized and readable, use the connected computer to read the actual SKILL.md. If that fails, report the blocker; do not silently change surfaces, permissions, or settings.
