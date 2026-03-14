# OpenAI baseline config for memory-lancedb-pro

Use this as a safe first-pass config block inside `plugins.entries.memory-lancedb-pro.config`.

```json
{
  "embedding": {
    "provider": "openai-compatible",
    "apiKey": "${OPENAI_API_KEY}",
    "model": "text-embedding-3-small",
    "baseURL": "https://api.openai.com/v1"
  },
  "dbPath": "~/.openclaw/memory/lancedb-pro",
  "autoCapture": true,
  "autoRecall": true,
  "captureAssistant": false,
  "smartExtraction": true,
  "extractMinMessages": 2,
  "extractMaxChars": 8000,
  "sessionStrategy": "none",
  "sessionMemory": {
    "enabled": false
  },
  "retrieval": {
    "mode": "hybrid",
    "vectorWeight": 0.7,
    "bm25Weight": 0.3,
    "rerank": "none",
    "candidatePoolSize": 12,
    "minScore": 0.3,
    "hardMinScore": 0.35,
    "filterNoise": true
  },
  "llm": {
    "apiKey": "${OPENAI_API_KEY}",
    "model": "gpt-4o-mini",
    "baseURL": "https://api.openai.com/v1"
  }
}
```

## Activation order

1. `openclaw plugins install memory-lancedb-pro@beta`
2. Confirm plugin discovery with `openclaw plugins list`
3. Update `plugins.slots.memory`
4. `openclaw config validate`
5. `openclaw gateway restart`
6. Verify plugin registration in logs and a test write + recall
