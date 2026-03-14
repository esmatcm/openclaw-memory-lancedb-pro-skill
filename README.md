# openclaw-memory-lancedb-pro-skill

AgentSkill for installing, enabling, troubleshooting, and verifying the `memory-lancedb-pro` plugin in OpenClaw.

## Included

- `openclaw-memory-lancedb-pro/` — the skill source folder
- `openclaw-memory-lancedb-pro.skill` — packaged distributable skill

## What this skill helps with

- install `memory-lancedb-pro@beta`
- enable `plugins.slots.memory = "memory-lancedb-pro"`
- apply a safe OpenAI-first baseline config
- avoid the `plugin not found` ordering mistake
- fix runtime dependency issues like missing `apache-arrow`
- verify plugin registration and working memory write/recall

## Repo structure

```text
openclaw-memory-lancedb-pro/
  SKILL.md
  references/
    openai-config.md
openclaw-memory-lancedb-pro.skill
README.md
```

## Install the skill package

Import or install the packaged file:

```bash
openclaw skills install ./openclaw-memory-lancedb-pro.skill
```

Or use the source folder directly as a local skill reference.

## Notes

This repo focuses on OpenClaw + `memory-lancedb-pro` setup flow, especially:
- plugin discovery order
- OpenAI-compatible configuration
- post-install runtime dependency repair
- activation verification
