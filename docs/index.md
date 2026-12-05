# Argo CD AI Assistant

The Argo CD AI Assistant adds an **Assistant** tab to Argo CD's resource panel. Users ask about a resource in plain language, and the Assistant answers from that resource's live state.

## Features

- Each question carries the resource's live manifest, events and pod states, and a summary of its Application. For an OutOfSync resource, it also carries the fields that differ from Argo CD's target state. Users can also attach a container's logs.
- It works with any backend that offers an OpenAI-compatible chat completions API, such as Ollama, vLLM, OpenAI, Azure OpenAI or DeepSeek. A backend that serves one model does not need any settings.
- Requests go through Argo CD's proxy extension, which keeps the API key on the server.
- Replies stream in as the model writes them, and follow Argo CD's light or dark theme.
- Built-in tools let the model look up resources, logs, recent deployments and drift, with the user's own Argo CD permissions.
- MCP servers can give the model more tools, which a question uses only when it names the server.

## Starting points

- [Questions for the Assistant](assistant.md) for what users can ask, in the resource tab and on the Assistant page.
- [Deployment](deployment.md) for prerequisites, install methods and release artefacts.
- [Settings extension](deployment/settings.md) for model, prompt and MCP server settings.
- [Proxy and backend](deployment/proxy.md) for backends, API keys, timeouts and RBAC.
- [Verification and troubleshooting](deployment/verification.md) to confirm that an install works.
- [Architecture](architecture.md) for what the Assistant sends and how it uses tools.

Source code and releases are on [GitHub](https://github.com/saidsef/argocd-ai-assistant).
