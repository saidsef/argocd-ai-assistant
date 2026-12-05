# Questions for the Assistant

The Assistant answers questions about resources and Applications that Argo CD manages. It reads live data through Argo CD's API with your own permissions. When that data does not show the answer, it tells you. Its built-in tools can read but never change anything. When you have to act, it gives you a command to run.

## Resource tab

Every resource's slide-out panel has an **Assistant** tab, including the Application's own panel. Each question carries the resource's live manifest, events and a summary of its Application. Where they apply, it also carries pods and OutOfSync fields. The Assistant can look up other resources in that Application by itself.

| Kind of question | Example | What the Assistant reads |
|---|---|---|
| Health and status | Is this Deployment healthy? | attached manifest, pods and events |
| Crashes and restarts | Why does this pod keep restarting? | pod states, and logs from before the last restart |
| Errors in logs | Are there any errors in the logs? | recent log lines, searched for a string such as `error` |
| Related resources | Which port does the Service in front of this Deployment send traffic to? | live manifest and events of the related resource |
| Drift | Why is this resource OutOfSync? | fields that differ from the target state |
| Changes | What changed in the last deployment? | recent deployments with their commit messages or chart details, and the result of the last sync |
| Time | How long ago did this Application last sync? | current time, compared with timestamps in the context |
| Argo CD and Kubernetes | What does a sync wave do? | the model's own knowledge |

To send one container's recent logs with every question, type `attach`. [Conversation commands](architecture.md#conversation-commands) lists every command.

## Assistant page

When the settings list MCP servers, Argo CD's sidebar also shows an **Assistant** page at `/assistant`. This page is not tied to a single resource. Name the Application in your question.

| Kind of question | Example | What the Assistant reads |
|---|---|---|
| Overview | Are any Applications unhealthy or OutOfSync? | every Application you can read, with its sync status and health |
| One Application | What changed in the last deployment of shop? | recent deployments and last sync of the named Application |
| Resources in an Application | Why is the api Deployment in shop not ready? | resources, events and logs of the named Application |
| Argo CD and Kubernetes | How do I roll back an Application? | the model's own knowledge |

## MCP servers

To use an MCP server's tools, name the server in your question, as in `docs, what does a sync wave do?`. That question and the next can then use its tools. The welcome message and header badge show each server's name. [Addressing a server](architecture.md#addressing-a-server) describes how the Assistant matches a name.

Ask "Which tools do you have?" to list every built-in and MCP tool that the Assistant can use.

## Limits

- Built-in tools cannot sync, roll back, delete or edit anything. MCP tools can do whatever their server allows.
- In the resource tab, the Assistant reads only the open resource's Application. Ask about other Applications on the Assistant page.
- It can read only what your Argo CD account can read.
- Each question can run only a limited number of tools. Split a question that needs many lookups into several smaller ones.
- It answers from the data it reads and from general knowledge. It does not guess values that the data does not show.

[Built-in tools](architecture.md#built-in-tools) describes the tools behind these answers.
