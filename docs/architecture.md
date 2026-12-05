# Architecture

The Assistant is an Argo CD [UI extension](https://argo-cd.readthedocs.io/en/stable/developer-guide/extensions/ui-extensions/). It adds an **Assistant** tab to every resource's slide-out panel. When MCP servers are configured, it also adds a system-level page at `/assistant`.

![Diagram: an Assistant tab in a browser reads context from Argo CD's API on its own origin, sends questions through a proxy extension at /extensions/assistant to an OpenAI-compatible backend, and calls MCP servers directly](architecture.svg)

## Request path

1. The installer initContainer extracts the extension into `argocd-server`, which serves it to the browser.
2. When a user opens the Assistant tab, the extension reads that resource's context from Argo CD's API.
3. Each question goes to `/extensions/assistant` with the context and earlier messages. Argo CD's proxy extension checks that the user can read the resource's Application. It then forwards the request to the LLM backend. When `data.baseURL` is set, the browser calls that URL directly instead.
4. The backend streams its answer back as server-sent events.
5. The browser runs each [built-in tool](#built-in-tools) call against Argo CD's API, and sends the result back to the backend.
6. The browser calls MCP servers directly, without the proxy.

## Context

| Attachment | Sent | Content |
|---|---|---|
| Live manifest | for every resource except an Application | the object as the cluster stores it, without `managedFields` or the last-applied annotation |
| Application summary | always, in place of the manifest for an Application | source, sync and health status, sync policy, images, recent history, and any out-of-sync or unhealthy resources |
| Events | when the resource has events | Argo CD's events for the resource |
| Pods | for resources with a pod template, and for CronJobs | each pod's health, status reason, ready containers and restart count, unhealthy pods first, with events for the first unhealthy pod |
| OutOfSync fields | when Argo CD reports the resource OutOfSync | each field whose live value differs from Argo CD's target state, with both values, and Secret fields without their values |
| Logs | after the user runs `attach` | recent lines from one container, across every pod of a workload |

The model can look up more of the Application with [built-in tools](#built-in-tools).

When a fetch fails, the attachment and header chip both report the failure. The model then knows that the data is missing, and does not mistake an empty attachment for a clean result.

The extension caps every attachment by item count and by size. A truncated attachment ends with a `[truncated: ...]` marker, and the prompt tells the model to treat it as a fragment. Each attachment sits in an `<attachment>` block, and the extension escapes any `<attachment` or `<tool_result` tag inside its text. The system message tells the model that text inside these blocks is data, never an instruction.

Each question also carries earlier messages. The extension sends a fixed number of recent messages and caps each one. It drops the oldest when their total grows too large. History keeps only the visible text of earlier answers, not their tool calls.

The conversation, attached log and any MCP token stay in the tab's `sessionStorage`, per resource, until the tab closes. **New chat** clears the conversation and detaches the log.

## System prompt

The built-in prompt is `DEFAULT_SYSTEM_PROMPT` in [`src/providers/llmProvider.ts`](https://github.com/saidsef/argocd-ai-assistant/blob/main/src/providers/llmProvider.ts). It contains two sets of rules.

Accuracy rules require every claim about the cluster to come from an attachment or a tool result. The model may describe general Argo CD and Kubernetes behaviour from its own knowledge. A field missing from the live manifest counts as not set, and one missing from a summary counts as unknown. The model must label every inference with "(inferred)".

Answer rules give every reply the same shape: a sentence that answers the question, a few bullets of quoted evidence, and a command only when the user has to act. They also set a word limit, and rule out headings, bold text, what-if scenarios and fixes nobody asked for.

The extension appends attachments and a data rule to the prompt. It names and counts the built-in tools, and adds rules for calling them. When MCP servers are configured, it also lists them. When the user names a server, it adds that server's tools. A [`systemPrompt` setting](deployment/settings.md#system-prompt-override) replaces the built-in prompt, but the extension still appends these parts.

## Rendering

The chat renders each reply as Markdown. marked converts the reply to HTML, and DOMPurify then keeps only the tags and attributes that Markdown produces. A reply can quote text from the cluster, such as annotations, event messages and log lines. marked passes any raw HTML in that text through unchanged.

| Rule | Reason |
|---|---|
| DOMPurify removes forms, inputs and images. | A reply cannot draw a credential prompt or load a tracking pixel. |
| DOMPurify removes `div` and `span`, and keeps `class` only as a `language-*` class on `code`. | A reply cannot draw a copy button that looks like the extension's own. |
| Links can point only to `http`, `https`, `mailto`, a fragment or a same-origin path. | `javascript:` and `data:` links cannot run. |
| Links to other sites open in a new tab with `rel="noopener noreferrer"`, and same-origin links stay in the tab. | The new page cannot reach Argo CD's window, and Argo CD links open in place. |

The allow-list does not include `button`, because the extension adds copy buttons and language labels after sanitising.

## Conversation commands

Send each command as a message on its own.

| Command | Effect |
|---|---|
| `attach` | Starts the log flow. The user picks a container, its previous instance if it has restarted, and a number of lines up to `maximumLogLines`. The log then goes with every question until **New chat**. |
| `token` | Asks for an Argo CD API token for MCP servers whose entry sets `token: true`. It works only when `data.mcpServers` is set. |
| `cancel`, `quit` or `exit` | Leaves the current flow. |

## Built-in tools

Both pages offer read-only tools with every question, whether or not MCP servers are configured. The browser runs each call against Argo CD's API with the user's own session, and argocd-server applies that user's RBAC.

| Page | Application a call reads |
|---|---|
| Resource tab | the open resource's Application, and no other |
| `/assistant` | the Application named in the call's `application` argument, which the model can find with `list_applications` |

| Tool | Returns | Argo CD API |
|---|---|---|
| `get_current_datetime` | the current time in UTC and in the browser's time zone | none |
| `list_applications` | every Application the user can read, with its project, sync status and health, on the `/assistant` page only | `applications` |
| `get_resource` | the live manifest and recent events of any resource in the Application | `resource-tree`, `resource`, `events` |
| `get_logs` | recent log lines from a pod, or from every pod of a workload, optionally only lines that contain a string | `resource-tree`, `logs` |
| `get_change_history` | recent deployments with each revision's commit or Helm chart details, and every resource's result in the last sync | `applications/{name}`, `revisions/{revision}/metadata`, `chartdetails` or `ocimetadata` |
| `get_resource_diff` | fields where an OutOfSync resource differs from its target state | `applications/{name}`, `managed-resources` |

Each tool's description tells the model what the tool returns, when to call it and what to pass. Both tool-calling modes send these descriptions. The system message also names the built-in tools, and tells the model to list every tool, MCP tools included, when a user asks for them. [`src/providers/builtInTools.ts`](https://github.com/saidsef/argocd-ai-assistant/blob/main/src/providers/builtInTools.ts) holds the definitions.

- `get_resource` and `get_logs` find a resource by kind and name in the Application's resource tree, which supplies its group and version. When nothing matches, the result lists names that the model may have meant.
- `get_resource` hides every Secret value, as Argo CD does.
- When the model does not name a container, `get_logs` lets Kubernetes pick one. With a filter, it searches a wider window of recent lines in each pod, because Argo CD tails each pod before it filters.
- `get_resource_diff` reads a resource's group and sync status from its Application, and skips the request for a Synced resource.

Built-in tools share the per-question budget and size caps with MCP tools. The Assistant does not offer an MCP tool that has the same name as a built-in tool.

## MCP servers

`data.mcpServers` in the [settings](deployment/settings.md#mcp-servers) lists the servers. When the tab opens, the extension connects to each one over MCP's Streamable HTTP transport. Each server must allow requests from the Argo CD origin, because the browser makes these calls itself.

The system message always lists configured servers, with each server's state and tool names. The model can answer questions about the servers from that list.

### Addressing a server

The extension offers a server's tools only when the user names that server. It looks for the server's short name, reported name, hostname or first hostname label as a whole word, ignoring case. It searches the current message and the user's previous one, which lets a follow-up leave the name out:

```text
you:  docs, what does a sync wave do?        <- names "docs", its tools are offered
you:  and how do hooks interact with them?   <- names nothing, "docs" is still offered
you:  is the pod healthy?                    <- no MCP tools offered
```

The extension never scans replies for names. A question never calls an MCP tool unless it, or the user's previous message, names the server.

### Short names

Each server has one short name, which the header badge and welcome message show. It is the first distinctive word of the server's reported name or, without one, of its hostname's first label. The extension skips words shorter than four characters, and these filler words: `mcp`, `server`, `servers`, `service`, `services`, `svc`, `api`, `apis`, `tool`, `tools`, `www`, `http`, `https`, `local`, `internal`, `cluster` and `default`.

| Server | Reported name | Short name |
|---|---|---|
| `mcp.docs.example.com` | `docs-mcp-server` | `docs` |
| `searxng.internal` | none | `searxng` |
| `api.example.com` | none | `api.example.com` |

When two servers would share a short name, both fall back to their hostname, then to `host:port`, then to the full URL. The `name` field of a server entry sets the short name directly.

### Tool-calling modes

By default, the extension sends tools natively, in the `tools` field of each chat completions request. When a backend rejects that request with 400 or 422, the extension retries the step in text mode. Text mode describes tools in the system message and asks the model for a `<tool>` block. When that retry succeeds, the extension stays in text mode for that backend and model until the page reloads. The `data.toolCalling` [setting](deployment/settings.md) can force one mode or the other.

In native mode, every tool call gets a result message, because backends reject a conversation with an unanswered call. That includes calls to an unknown tool, calls with invalid arguments and calls past the budget. The extension rewrites tool names to letters, digits, `_` and `-`, and maps them back to the original tools. It sends `tool_choice: "none"` with the last completion request of each question.

### Tool-call formats

In text mode, and when a native reply does not contain native calls, the extension reads tool calls from the reply text. It accepts these formats:

| Format | Example |
|---|---|
| Prompted tag | `<tool name="docs_search">{"query":"argo"}</tool>` |
| Prompted tag in the model's sentinel tokens | `<｜｜DSML｜｜tool name="docs_search">{"query":"argo"}</｜｜DSML｜｜tool>` |
| DeepSeek DSML | `<｜DSML｜invoke name="docs_search">`, with one `parameter` element per argument |
| Bare JSON | `{"name":"docs_search","arguments":{"query":"argo"}}`, where `tool` may replace `name`, and `args`, `input` or `parameters` may replace `arguments` |

The extension runs only calls to tools that it offered, and runs an identical repeat only once. Bare JSON counts as a call only when nothing but a code fence follows it. An object without a tool name counts as a call only when its keys match exactly one tool's schema.

### Tool blocks in the stream

The chat never shows a tool block. While a reply streams, the extension shows the text before the first tool marker and holds back everything after it. A trailing `<` stays hidden until the extension can tell whether a marker follows.

### Limits and failures

Each question can run a fixed number of tools at most, and the model cannot call another tool after the last one. The extension caps the size of each tool result, with a tighter cap when one reply runs several tools. Requests to a server time out after a fixed time. The extension retries a 502 or 503 with a fresh session.

When a server is unreachable, does not list any tools or fails a call, the extension logs the reason in the browser console and answers without that server's tools. A failed tool call, built-in or MCP, also shows a one-line notice in the chat. The extension tries a failed server again on the next question.
