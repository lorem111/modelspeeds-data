# ModelSpeeds Open Data (`modelspeeds.com`)

Daily-updated open JSON & CSV dataset of **81 hosted LLM models** tracking OpenRouter pricing, context windows, endpoint counts, and real measured snapshot TTFT & generation throughput.

- **Live interactive dashboard & cost calculator:** [https://modelspeeds.com](https://modelspeeds.com)
- **Live JSON feed:** `https://modelspeeds.com/data/models.json`
- **Historical probe series:** `https://modelspeeds.com/data/history.json`
- **Live RSS feed:** `https://modelspeeds.com/rss.xml`

## Quick Usage

```bash
curl -fsSL -A "modelspeeds-cli" https://modelspeeds.com/data/models.json | jq '.models[:5]'
```

## Snapshot Preview (Measured First, Top 30 Models)

| Model | OpenRouter ID | Context | Input $/1M | Output $/1M | Snapshot TTFT (ms) | Snapshot tok/s |
|---|---|---:|---:|---:|---:|---:|
| [Kimi K3](https://modelspeeds.com/models/kimi-k3) | `moonshotai/kimi-k3` | 1,048K | $0.19 | $15.90 | 8708 | 1460.0 |
| [Kimi K2.7 Code](https://modelspeeds.com/models/kimi-k2-7-code) | `moonshotai/kimi-k2.7-code` | 262K | $0.63 | $3.50 | 5276 | 1138.3 |
| [MiniMax M4](https://modelspeeds.com/models/minimax-m4) | `minimax/minimax-m4` | 1,048K | $0.80 | $3.10 | 3915 | 1070.1 |
| [Grok 4.3](https://modelspeeds.com/models/grok-4-3) | `x-ai/grok-4.3` | 1,000K | $1.25 | $2.50 | 16437 | 847.2 |
| [Gemini Helium](https://modelspeeds.com/models/gemini-helium) | `google/gemini-helium` | 1,048K | $1.50 | $7.50 | 13858 | 287.5 |
| [Gemini 4 Hydrogen](https://modelspeeds.com/models/gemini-4-hydrogen) | `google/gemini-4-hydrogen` | 1,048K | $1.50 | $7.50 | 14312 | 231.2 |
| [Gemini 3.5 Flash Lite](https://modelspeeds.com/models/gemini-3-5-flash-lite) | `google/gemini-3.5-flash-lite` | 1,048K | $0.30 | $2.50 | 2738 | 211.2 |
| [Claude Haiku 5.5](https://modelspeeds.com/models/claude-haiku-5-5) | `anthropic/claude-haiku-5.5` | 1,000K | $0.10 | $0.50 | 2526 | 205.9 |
| [Gemini 4 Neon](https://modelspeeds.com/models/gemini-4-neon) | `google/gemini-4-neon` | 1,048K | $3.00 | $15.00 | 20131 | 205.3 |
| [GPT-6.2 Sol](https://modelspeeds.com/models/gpt-6-2-sol) | `openai/gpt-6.2-sol` | 1,050K | $2.00 | $10.00 | 5707 | 179.4 |
| [Grok 4.7](https://modelspeeds.com/models/grok-4-7) | `x-ai/grok-4.7` | 500K | $2.00 | $6.00 | 12677 | 176.6 |
| [Gemini 3.1 Flash Lite](https://modelspeeds.com/models/gemini-3-1-flash-lite) | `google/gemini-3.1-flash-lite` | 1,048K | $0.25 | $1.50 | 2778 | 174.6 |
| [Claude Sonnet 5.6](https://modelspeeds.com/models/claude-sonnet-5-6) | `anthropic/claude-sonnet-5.6` | 1,000K | $2.00 | $10.00 | 2524 | 137.1 |
| [Claude Opus 5.5](https://modelspeeds.com/models/claude-opus-5-5) | `anthropic/claude-opus-5.5` | 1,000K | $4.00 | $20.00 | 5796 | 126.5 |
| [Claude Fable 5.2](https://modelspeeds.com/models/claude-fable-5-2) | `anthropic/claude-fable-5.2` | 1,000K | $8.00 | $40.00 | 6105 | 125.5 |
| [Claude Opus 5.6](https://modelspeeds.com/models/claude-opus-5-6) | `anthropic/claude-opus-5.6` | 1,000K | $4.00 | $20.00 | 3227 | 116.8 |
| [GPT-6.3 Astra](https://modelspeeds.com/models/gpt-6-3-astra) | `openai/gpt-6.3-astra` | 1,050K | $8.00 | $40.00 | 7057 | 107.1 |
| [Claude Sonnet 5.5](https://modelspeeds.com/models/claude-sonnet-5-5) | `anthropic/claude-sonnet-5.5` | 1,000K | $2.00 | $10.00 | 2611 | 106.3 |
| [Qwen4 Max](https://modelspeeds.com/models/qwen4-max) | `qwen/qwen4-max` | 1,000K | $1.43 | $4.28 | 6872 | 97.7 |
| [GPT-6.1 Terra](https://modelspeeds.com/models/gpt-6-1-terra) | `openai/gpt-6.1-terra` | 1,050K | $1.00 | $5.00 | 6033 | 94.6 |
| [GPT-6 Luna](https://modelspeeds.com/models/gpt-6-luna) | `openai/gpt-6-luna` | 1,050K | $0.10 | $0.50 | 6600 | 92.4 |
| [Gemini 4 Carbon](https://modelspeeds.com/models/gemini-4-carbon) | `google/gemini-4-carbon` | 1,048K | $4.00 | $20.00 | 7359 | 66.4 |
| [Kimi K3.1 Pro](https://modelspeeds.com/models/kimi-k3-1-pro) | `moonshotai/kimi-k3.1-pro` | 1,048K | $0.23 | $8.99 | — | — |
| [GLM 5.4](https://modelspeeds.com/models/glm-5-4) | `z-ai/glm-5.4` | 1,048K | $1.40 | $4.40 | — | — |
| [Amazon Ergo](https://modelspeeds.com/models/ergo-1-0) | `amazon/ergo-1.0` | 1,048K | $1.00 | $3.00 | — | — |
| [Muse Wonder](https://modelspeeds.com/models/muse-wonder) | `meta/muse-wonder` | 1,048K | $4.00 | $20.00 | — | — |
| [DeepSeek V4 Pro 0813](https://modelspeeds.com/models/deepseek-v4-pro-0813) | `deepseek/deepseek-v4-pro-0813` | 1,048K | $0.66 | $1.98 | — | — |
| [GPT-5.5](https://modelspeeds.com/models/gpt-5-5) | `openai/gpt-5.5` | 1,050K | $5.00 | $30.00 | — | — |
| [Mistral Large 4](https://modelspeeds.com/models/mistral-large-4-0) | `mistralai/mistral-large-4-0` | 1,048K | $0.70 | $2.10 | — | — |
| [DeepSeek V4.1 Flash 1214](https://modelspeeds.com/models/deepseek-v4-1-flash-1214) | `deepseek/deepseek-v4.1-flash-1214` | 1,048K | $0.15 | $0.60 | — | — |

## Files
- [`models.json`](./models.json) — Full structured catalog + probe telemetry
- [`models.csv`](./models.csv) — Flat spreadsheet-ready export
- [`history.json`](./history.json) — Longitudinal probe history

## License
MIT (code & original telemetry). Catalog pricing reflects public OpenRouter endpoint metadata; verify live rates at [modelspeeds.com](https://modelspeeds.com) before production routing.
