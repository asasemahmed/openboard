# FAQ

## Does my board leave my machine?

Boards are JSON files in your project’s `.openboard/` directory. Local mode runs on your machine. Shared mode exposes the server through the network route you configure; review access before sharing. See [Sharing boards](sharing.md).

## Which agents work?

Any MCP client that can connect to the OpenBoard server can use its tools. See [Getting started](getting-started.md) for connection instructions and [How agents work](agents.md) for the tool model.

## Do I need to keep a server running?

The browser canvas and MCP tools need a running server. The CLI can also read and edit board files directly for supported commands. See [Getting started](getting-started.md).

## Can two agents work on one board?

Yes. A running server coordinates changes and applies its review policy. See [How agents work](agents.md) and [Sharing boards](sharing.md) for access and review.

## Can I use it at work?

OpenBoard is available under the [MIT License](../LICENSE). Check your organization’s policies for use and sharing.

## How do I remove it from a project?

Stop the project server, then remove the project’s `.openboard/` directory if you no longer need its boards. Back up any boards first. If you configured git integration, run `openboard git remove` before removing the directory. See [Boards in git](git.md).
