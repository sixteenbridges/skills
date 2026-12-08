---
name: sixteenbridges-bubbles
description: Read and save the user's Sixteen Bridges bubbles, context they saved once (project briefs, preferences, skills, chat summaries) to use in any AI app. Use when the user mentions bubbles or Sixteen Bridges, asks to save this chat or a summary for later or for another AI app, or wants to continue something they started in ChatGPT, Claude, Gemini, Grok, Perplexity or Cursor.
---

# Sixteen Bridges bubbles

A bubble is context the user saved once, in Markdown (up to 512 KB each), so it can move between AI apps. When the user says "bubbles", they mean these.

## Connect

- If the `sixteenbridges_*` tools are available, use them.
- If you can run shell commands, use the CLI. Run `npx -y sixteenbridges whoami`; exit code 3 means sign in with `npx -y sixteenbridges login` (the user only clicks Allow in their browser). Then `npx -y sixteenbridges --help`.
- Otherwise, tell the user how to connect their app: https://sixteenbridges.com/llms.txt

## Use

- List first (`sixteenbridges_list_bubbles`, or `list`; pass a query to search), then read only the bubbles you need (`sixteenbridges_get_bubble`, or `get <id>`). Long ones come in pages.
- Show bubbles as a short numbered list: title, source, a one-line gist. Don't paste a whole bubble unless asked.
- To save, use a short specific title, Markdown content, the source set to the app you are, and the bucket whose description fits. To add to one, append.
- Ask the user before making, renaming or deleting a bucket, and before deleting a bubble (it goes to the trash for 7 days).
- Other people see a shared bucket: save or move into one only when the user names it.
- Share only when the user asks, to the exact address they give.
