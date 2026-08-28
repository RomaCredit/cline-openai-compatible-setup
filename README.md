# Cline — custom API endpoint setup

Point [Cline](https://github.com/cline/cline) (`saoudrizwan.claude-dev`) at any
OpenAI-compatible endpoint instead of a first-party provider.

## Install

```bash
code --install-extension saoudrizwan.claude-dev
```

Works in VS Code and Cursor.

## Configure

Cline sidebar → gear icon → **API Configuration**:

| Field | Value |
|---|---|
| **API Provider** | `OpenAI Compatible` |
| **Base URL** | `https://apimaster.ai/v1` |
| **API Key** | your key |
| **Model ID** | `claude-sonnet-4-6` (or any id your endpoint serves) |

Click **Done** — settings do not persist until you do.

## Verify

Send any message. The footer should read:

```
openai-compat:claude-sonnet-4-6
```

If it shows a different provider prefix, the API Provider dropdown didn't save.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Key has whitespace, or is from a different host | Re-copy from the console, no trailing space |
| `404 Not Found` | Model ID not served by this endpoint | `GET /v1/models` to list real ids |
| `404` on every model | Base URL missing `/v1` | Cline appends `/chat/completions` only |
| Settings ignored | Provider not `OpenAI Compatible`, or **Done** not clicked | Re-select and confirm |
| Streaming cuts off | Upstream `finish_reason: content_filter` | Check the raw SSE stream, not Cline's render |

## Model ids

Cline sends the Model ID string verbatim. It must match your endpoint exactly —
there is no aliasing. List what's available:

```bash
curl https://apimaster.ai/v1/models -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Verify before you debug

Before blaming the agent, confirm the endpoint itself works. This repo ships a
zero-dependency checker that tests both protocols and prints the exact base_url
to paste into each tool:

```bash
python check_endpoint.py --url https://apimaster.ai --key YOUR_API_KEY
```

It reports which protocol the endpoint speaks, TTFT, the advertised model list,
and whether your model id is actually on it.

---

## Other agents

Configs for Claude Code, Kilo Code, OpenCode, Aider, Codex, Cursor, LiteLLM and
LangChain: **[ai-coding-agent-api-configs](https://github.com/RomaCredit/ai-coding-agent-api-configs)**

---

## Endpoint used in the examples

Examples use `https://apimaster.ai/v1`, an OpenAI-compatible endpoint fronting
multiple model providers with one key. Every config here works with any
OpenAI-compatible endpoint — substitute your own, including a self-hosted
[new-api](https://github.com/QuantumNous/new-api) or LiteLLM proxy.

[Get a key](https://apimaster.ai/docs/en/getting-started/api-key) ·
[Docs](https://apimaster.ai/docs/en)

## License

MIT
