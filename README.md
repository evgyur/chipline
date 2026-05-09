# chipline

Compact editorial/product communication style for Chip-facing Telegram/operator replies.

## What it does

`chipline` makes assistant/operator replies feel like a designed product note instead of generic assistant prose:

- short scannable blocks
- visual markers like `➊ ➋ ➌` and `┈`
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
