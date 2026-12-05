# argocd-ai-assistant [![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE.md)

argocd-ai-assistant is an Argo CD UI extension that adds an **Assistant** tab to Argo CD's resource panel. Ask about a resource in plain language, and the Assistant answers from its live state. Each question carries the resource's manifest, events and pod states, and a summary of its Application. For an OutOfSync resource, it also carries the fields that differ from Argo CD's target state. Users can also attach a container's logs. [Built-in tools](docs/architecture.md#built-in-tools) let the model look up resources, logs, recent deployments and drift, with the user's own Argo CD permissions.

It works with any backend that offers an OpenAI-compatible chat completions API, such as Ollama, [vLLM](https://github.com/vllm-project/vllm), OpenAI, Azure OpenAI, DeepSeek or Anthropic's [OpenAI-compatible endpoint](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk). Requests go through Argo CD's [proxy extension](https://argo-cd.readthedocs.io/en/stable/developer-guide/extensions/proxy-extensions/), which keeps the API key on the server.

[Questions for the Assistant](docs/assistant.md) lists what users can ask, with examples.

## Installation

[Deployment](docs/deployment.md) lists prerequisites and links to install pages for the Argo CD Operator, Helm chart and raw manifests. A backend that serves one model works without further settings. [Settings extension](docs/deployment/settings.md) explains how to name a model, replace the prompt and add MCP servers.

## MCP tool servers

The Assistant can call tools on [MCP](https://modelcontextprotocol.io/) servers listed in `data.mcpServers`. A question uses a server's tools only when it names the server:

```text
docs, what does a sync wave do?
```

[MCP servers](docs/deployment/settings.md#mcp-servers) explains how to configure them, including which servers receive the user's Argo CD token. [Architecture](docs/architecture.md#mcp-servers) explains how the Assistant uses them.

## Development

```shell
yarn install --frozen-lockfile
yarn typecheck
yarn test
yarn build-dev    # development build in dist/
yarn package      # production build and dist/extension-argocd-ai-assistant.tar
```

The kind harness installs the extension from your working tree on a throwaway cluster, as [Local testing with kind](docs/deployment/local-testing.md) describes:

```shell
./examples/kind/setup.sh raw    # or helm, operator
```

## Documentation

MkDocs Material builds the [documentation site](https://argocd-ai-assistant.readthedocs.io/) from [`docs/`](docs).

## Contributing

See the [contribution guide](CONTRIBUTING.md).
