# Model Providers

Milady supports multiple model providers. The provider is configured by setting the appropriate API key in `env` and referencing the model ID in your agent config.

The `models` config block (`src/config/types.milady.ts`) defines available providers. During onboarding, a `small` and `large` model are selected and used by default for fast and complex tasks.

---

## Supported providers

| Provider | Env variable | Notes |
|---|---|---|
| Anthropic | ANTHROPIC_API_KEY | Claude models |
| OpenAI | OPENAI_API_KEY | GPT-4o, o1, responses API |
| OpenRouter | OPENROUTER_API_KEY | 100+ models via one API |
| Ollama | none required | Local models, no API key |
| Groq | GROQ_API_KEY | Fast inference |
| xAI | XAI_API_KEY | Grok models |
| DeepSeek | DEEPSEEK_API_KEY | DeepSeek models |
| Google | GOOGLE_GENERATIVE_AI_API_KEY | Gemini models |
| AWS Bedrock | AWS SDK credentials | Via bedrockDiscovery config |

---

## Setting a model

In ~/.milady/milady.json:

```json
{
  "agent": {
    "name": "mila",
    "model": "anthropic/claude-opus-4-5"
  },
  "env": {
    "ANTHROPIC_API_KEY": "sk-ant-..."
  }
}
```

Set small and large model IDs separately:

```json
{
  "models": {
    "small": "anthropic/claude-haiku-3-5",
    "large": "anthropic/claude-opus-4-5"
  }
}
```

---

## CLI model commands

```
milady models          # list configured model providers
milady models add      # add a new provider interactively
milady models test     # test whether your API keys work
```

Switch models mid-session with the chat command `/model <id>`.

---

## Ollama (local models)

The `@elizaos/plugin-ollama` package has a known SDK version incompatibility. The workaround is to use Ollama's OpenAI-compatible endpoint:

```json
{
  "env": {
    "OPENAI_API_KEY": "ollama",
    "OPENAI_BASE_URL": "http://localhost:11434/v1",
    "SMALL_MODEL": "gemma3:4b",
    "LARGE_MODEL": "gemma3:4b"
  }
}
```

Install Ollama and pull a model:

```bash
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull gemma3:4b
```

Ensure `ollama serve` is running before starting Milady.

Models noted in the README:

| Model | Approx. size |
|---|---|
| gemma3:4b | ~3 GB |
| llama3.2 | ~2 GB |
| mistral | ~4 GB |
| deepseek-r1:8b | ~5 GB |

---

## Custom model providers

Define custom providers in `models.providers`. Each entry requires `baseUrl`, optional `apiKey`, API dialect (`api`), and model definitions.

Supported `api` values: `openai-completions`, `openai-responses`, `anthropic-messages`, `google-generative-ai`, `bedrock-converse-stream`.

---

## AWS Bedrock auto-discovery

```json
{
  "models": {
    "bedrockDiscovery": {
      "enabled": true,
      "region": "us-east-1"
    }
  }
}
```

Uses the standard AWS SDK credential chain.