# chipline

Compact editorial/product communication style for Chip-facing Telegram/operator replies, with normal paragraphs for ordinary conversation.

## What it does

`chipline` makes assistant/operator replies feel like a designed product note instead of generic assistant prose:

- short scannable blocks
- `┈` as the preferred list marker
- `➊ ➋ ➌` only when numbered sections help
- low filler, lowercase-friendly phrasing
- concrete evidence for technical/operator work

## Install

Copy this folder into your Codex/OpenClaw skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R chipline ~/.codex/skills/chipline
```

Then ask your agent to use `chipline` for compact Chip-style replies.

## Example

```text
gотово.

➊ changed
┈ `/path/to/file`
┈ added compact style rules

➋ verified
┈ json ok
┈ gateway reload sent
```
