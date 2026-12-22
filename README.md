# ModelSpeeds Open Data (`modelspeeds.com`)

Daily-updated open JSON & CSV dataset of **81 hosted LLM models** tracking OpenRouter pricing, context lengths, endpoint counts, and real measured snapshot TTFT & generation throughput.

- **Live interactive dashboard & cost calculator:** [https://modelspeeds.com](https://modelspeeds.com)
- **Live JSON feed:** `https://modelspeeds.com/data/models.json`
- **Historical probe series:** `https://modelspeeds.com/data/history.json`

## Quick Usage

```bash
curl -fsS https://modelspeeds.com/data/models.json | jq '.models[:5]'
```

```python
import urllib.request, json
data = json.loads(urllib.request.urlopen("https://modelspeeds.com/data/models.json").read())
print(len(data["models"]), "models tracked")
```

## Snapshot Preview (Top 30 Models)

| Model | OpenRouter ID | Context | Input $/1M | Output $/1M | Snapshot TTFT (ms) | Snapshot tok/s |
|---|---|---:|---:|---:|---:|---:|
| [Claude Opus 5.6](https://modelspeeds.com/models/claude-opus-5-6) | `` | — | — | — | 3227 | 116.8 |
| [GPT-6.3 Astra](https://modelspeeds.com/models/gpt-6-3-astra) | `` | — | — | — | 7057 | 107.1 |
| [Claude Fable 5.2](https://modelspeeds.com/models/claude-fable-5-2) | `` | — | — | — | 6105 | 125.5 |
| [Gemini 4 Neon](https://modelspeeds.com/models/gemini-4-neon) | `` | — | — | — | 20131 | 205.3 |
| [Claude Opus 5.5](https://modelspeeds.com/models/claude-opus-5-5) | `` | — | — | — | 5796 | 126.5 |
| [Gemini 4 Carbon](https://modelspeeds.com/models/gemini-4-carbon) | `` | — | — | — | 7359 | 66.4 |
| [MiniMax M4](https://modelspeeds.com/models/minimax-m4) | `` | — | — | — | 3915 | 1070.1 |
| [Kimi K3.1 Pro](https://modelspeeds.com/models/kimi-k3-1-pro) | `` | — | — | — | — | — |
| [Grok 4.7](https://modelspeeds.com/models/grok-4-7) | `` | — | — | — | 12677 | 176.6 |
| [Qwen4 Max](https://modelspeeds.com/models/qwen4-max) | `` | — | — | — | 6872 | 97.7 |
| [Claude Sonnet 5.6](https://modelspeeds.com/models/claude-sonnet-5-6) | `` | — | — | — | 2524 | 137.1 |
| [GLM 5.4](https://modelspeeds.com/models/glm-5-4) | `` | — | — | — | — | — |
| [Amazon Ergo](https://modelspeeds.com/models/ergo-1-0) | `` | — | — | — | — | — |
| [Kimi K3](https://modelspeeds.com/models/kimi-k3) | `` | — | — | — | 8708 | 1460 |
| [Gemini Helium](https://modelspeeds.com/models/gemini-helium) | `` | — | — | — | 13858 | 287.5 |
| [GPT-6.2 Sol](https://modelspeeds.com/models/gpt-6-2-sol) | `` | — | — | — | 5707 | 179.4 |
| [Muse Wonder](https://modelspeeds.com/models/muse-wonder) | `` | — | — | — | — | — |
| [Claude Sonnet 5.5](https://modelspeeds.com/models/claude-sonnet-5-5) | `` | — | — | — | 2611 | 106.3 |
| [Gemini 4 Hydrogen](https://modelspeeds.com/models/gemini-4-hydrogen) | `` | — | — | — | 14312 | 231.2 |
| [DeepSeek V4 Pro 0813](https://modelspeeds.com/models/deepseek-v4-pro-0813) | `` | — | — | — | — | — |
| [GPT-6.1 Terra](https://modelspeeds.com/models/gpt-6-1-terra) | `` | — | — | — | 6033 | 94.6 |
| [GPT-5.5](https://modelspeeds.com/models/gpt-5-5) | `` | — | — | — | — | — |
| [Mistral Large 4](https://modelspeeds.com/models/mistral-large-4-0) | `` | — | — | — | — | — |
| [DeepSeek V4.1 Flash 1214](https://modelspeeds.com/models/deepseek-v4-1-flash-1214) | `` | — | — | — | — | — |
| [Claude Haiku 5.5](https://modelspeeds.com/models/claude-haiku-5-5) | `` | — | — | — | 2526 | 205.9 |
| [Kimi K2.7 Code](https://modelspeeds.com/models/kimi-k2-7-code) | `` | — | — | — | 5276 | 1138.3 |
| [GLM 5.3](https://modelspeeds.com/models/glm-5-3) | `` | — | — | — | — | — |
| [Grok 4.3](https://modelspeeds.com/models/grok-4-3) | `` | — | — | — | 16437 | 847.2 |
| [GPT-6 Luna](https://modelspeeds.com/models/gpt-6-luna) | `` | — | — | — | 6600 | 92.4 |
| [GPT-6.2 Astra Pro](https://modelspeeds.com/models/gpt-6-2-astra-pro) | `` | — | — | — | — | — |

## Files
- [`models.json`](./models.json) — Full structured catalog + probe telemetry
- [`models.csv`](./models.csv) — Flat spreadsheet-ready export
- [`history.json`](./history.json) — Longitudinal probe history

## License
MIT (code & original telemetry). Catalog pricing reflects public OpenRouter endpoint metadata; verify live rates at [modelspeeds.com](https://modelspeeds.com) before production routing.
