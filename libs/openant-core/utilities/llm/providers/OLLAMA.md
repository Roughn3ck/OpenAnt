# Ollama Provider Guide

Run OpenAnt entirely on local models via [Ollama](https://ollama.com). No API
key, no per-token cost — source code never leaves the machine.

## Setup

1. Install Ollama and start the server:

   ```bash
   ollama serve   # often already running as a service
   ```

2. Pull at least one tools-capable model. The wizard defaults below are a
   good starting point for a SAST pipeline:

   ```bash
   ollama pull qwen2.5-coder:32b   # strong tier (needs ~20GB+ VRAM/RAM)
   ollama pull qwen2.5-coder:7b    # light tier (runs on modest hardware)
   ```

3. Configure OpenAnt:

   ```bash
   openant setup llm
   ```

   Pick `ollama` as the provider type. **Leave the API key blank** — Ollama
   doesn't authenticate local requests; the adapter sends a placeholder
   automatically. Leave the base URL blank to use `http://localhost:11434/v1`.

Or skip the wizard with a hand-authored config:

```json
{
  "$schema_version": 2,
  "default_llm": "local",
  "llm_providers": {
    "ollama": {"type": "ollama"}
  },
  "llm_configs": {
    "local": {
      "app_context": {"provider": "ollama", "model": "qwen2.5-coder:7b"},
      "llm_reach": {"provider": "ollama", "model": "qwen2.5-coder:32b"},
      "enhance": {"provider": "ollama", "model": "qwen2.5-coder:7b"},
      "analyze": {"provider": "ollama", "model": "qwen2.5-coder:32b"},
      "verify": {"provider": "ollama", "model": "qwen2.5-coder:32b"},
      "dynamic_test": {"provider": "ollama", "model": "qwen2.5-coder:7b"},
      "report": {"provider": "ollama", "model": "qwen2.5-coder:7b"}
    }
  }
}
```

## Model choice

The `enhance` and `verify` phases use an agentic tool-calling loop — pick a
model that handles tool calls reliably (the Qwen2.5-Coder family works well;
very small models often don't). If a model can't do tool calls, those phases
fail loud rather than silently producing empty results.

Model IDs are exactly what `ollama list` shows (`qwen2.5-coder:7b`,
`llama3.3:70b`, ...). An unpulled model is caught by the wizard probe /
init-time validation with an `ollama pull <model>` hint.

## Remote / LAN Ollama

Set `base_url` in the provider entry to the remote host, e.g.
`http://192.168.1.50:11434/v1`. If you front Ollama with a key-checking
gateway, set `api_key` on the provider entry — it is forwarded verbatim.

## Cost accounting

Local inference is free; Ollama models report $0 token cost. There is no
pricing table shipped for this adapter — nothing to keep current, no silent
cross-provider price guessing (issue #65).

## Troubleshooting

- **Connection refused / could not reach** → the daemon isn't running.
  Start it with `ollama serve`, or check `OLLAMA_HOST`/port and set
  `base_url` accordingly.
- **model not found, try pulling it first** → run `ollama pull <model>`.
- **Slow scans** → full-repo scans make many LLM calls; local hardware is
  the bottleneck. Use incremental modes (`openant scan --staged`,
  `--diff-base`, `--pr`) to scan only changed code, and consider a smaller
  model for the light phases.
