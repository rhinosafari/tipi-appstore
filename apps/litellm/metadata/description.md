# LiteLLM

[LiteLLM](https://github.com/BerriAI/litellm) is an OpenAI-compatible proxy server that gives
you one API for 100+ LLM providers: OpenAI, Anthropic, Google Gemini, Groq, Azure, Bedrock,
Ollama, and many more. It adds virtual keys, per-key spending limits, load balancing,
fallbacks and retries, and a web UI for managing models and keys — backed by the bundled
PostgreSQL database.

## First run

1. Install the app and set the provider API keys you want to use (all optional; you can also
   add models and keys later in the web UI).
2. Open the app. Sign in to the UI with the generated **LiteLLM Master Key** (shown in the
   app configuration).
3. Add models and create virtual keys in the UI, then point any OpenAI-compatible client at
   the proxy, e.g. `http://<host>:8400` with `Authorization: Bearer <virtual-key>`.

## Configuration

- **Master key** — the admin key for the proxy and UI. It can create virtual keys, so treat
  it as a secret and do not share it with end users; hand out virtual keys instead.
- **Provider keys** (OpenAI, Anthropic, Gemini, Groq) are optional install-time shortcuts.
  Additional providers and per-model settings are managed through the UI or a `config.yaml`
  (see the [LiteLLM docs](https://docs.litellm.ai/)).
- Data (including the PostgreSQL database) persists in the app's data directory and survives
  restarts and updates.

## Notes

- The image tracks the upstream rolling `main-latest` tag, so updates pick up new releases.
- Keep the proxy off the public internet unless you expose it through a domain with TLS;
  it holds provider credentials and the master key.
