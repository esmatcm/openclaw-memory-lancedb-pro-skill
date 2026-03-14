---
name: openclaw-memory-lancedb-pro
description: Install, enable, troubleshoot, and verify the memory-lancedb-pro plugin for OpenClaw. Use when setting up persistent long-term memory with memory-lancedb-pro, switching plugins.slots.memory from memory-core or memory-lancedb, wiring OpenAI-compatible embedding config, validating plugin discovery, fixing missing runtime dependencies after install, or packaging/sharing a repeatable setup for other OpenClaw machines.
---

# OpenClaw Memory LanceDB Pro

Install and enable `memory-lancedb-pro` without breaking the current OpenClaw memory setup.

## Core workflow

1. Confirm the current config file path and current memory slot.
2. Confirm plugin discovery before changing `plugins.slots.memory`.
3. Install the plugin into OpenClaw's extension root with:
   - `openclaw plugins install memory-lancedb-pro@beta`
4. Only after discovery succeeds, update `~/.openclaw/openclaw.json`:
   - add `plugins.allow: ["memory-lancedb-pro"]` if needed
   - set `plugins.slots.memory = "memory-lancedb-pro"`
   - add a `plugins.entries.memory-lancedb-pro` config block
5. Validate config:
   - `openclaw config validate`
6. Restart gateway:
   - `openclaw gateway restart`
7. Verify with both:
   - `openclaw status`
   - `openclaw plugins list`

## Safety rules

- Do not switch the memory slot before the plugin is discoverable, or config validation will fail with `plugin not found`.
- Do not replace the current memory plugin unless an embedding API key is available.
- Prefer a conservative first config:
  - `retrieval.rerank = "none"`
  - `sessionStrategy = "none"`
  - `sessionMemory.enabled = false`
- If the plugin is installed but tool calls fail at runtime, check extension-local dependencies before changing config again.

## OpenAI-first config pattern

Use this baseline for OpenAI-compatible setup:

- `embedding.provider = "openai-compatible"`
- `embedding.model = "text-embedding-3-small"`
- `embedding.baseURL = "https://api.openai.com/v1"`
- `llm.model = "gpt-4o-mini"`
- `autoCapture = true`
- `autoRecall = true`
- `smartExtraction = true`
- `captureAssistant = false`
- `retrieval.mode = "hybrid"`
- `retrieval.vectorWeight = 0.7`
- `retrieval.bm25Weight = 0.3`
- `retrieval.rerank = "none"`

Read `references/openai-config.md` when you need a ready-to-paste config block.

## Discovery + runtime troubleshooting

### If config validation says `plugin not found`

1. Remove or revert the invalid slot change.
2. Run `openclaw plugins install memory-lancedb-pro@beta`.
3. Confirm the plugin appears in `openclaw plugins list`.
4. Re-apply the config change.

### If the plugin registers but memory calls fail

Check the extension directory:
- `~/.openclaw/extensions/memory-lancedb-pro`

Then install extension-local dependencies:

```bash
cd ~/.openclaw/extensions/memory-lancedb-pro
npm install
```

Common symptom:
- `Cannot find module 'apache-arrow'`

After fixing dependencies, restart the gateway and test again.

## Verification checklist

Confirm all of the following:

- `openclaw config validate` passes
- `openclaw status` shows `Memory enabled (plugin memory-lancedb-pro)`
- `openclaw plugins list` shows `memory-lancedb-pro` as loaded
- gateway logs show `plugin registered`
- a temporary memory write + recall succeeds

## Cleanup note

If you create a temporary memory marker for verification, remove it after testing. If scope-based deletion fails, note it as a cleanup issue but do not mistake it for plugin activation failure.
