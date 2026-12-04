<p align="center">
  <a href="https://liveblocks.io#gh-light-mode-only">
    <img src="https://raw.githubusercontent.com/liveblocks/liveblocks/main/.github/assets/header-light.svg" alt="Liveblocks" />
  </a>
  <a href="https://liveblocks.io#gh-dark-mode-only">
    <img src="https://raw.githubusercontent.com/liveblocks/liveblocks/main/.github/assets/header-dark.svg" alt="Liveblocks" />
  </a>
</p>

# Liveblocks plugin

The Liveblocks plugin helps AI coding assistants write Liveblocks and Yjs code.
It bundles agent skills, MCP server configuration, and instruction files for
AI coding tools.

## Install

Install the Liveblocks plugin:

```bash
npx plugins add liveblocks/liveblocks-plugin
```

After installation, start a new thread in your AI coding tool so the Liveblocks
skills and MCP server are available.

## Supported tools

| Tool                                                          | Status    |
| ------------------------------------------------------------- | --------- |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Supported |
| [OpenAI Codex](https://openai.com/codex)                      | Supported |
| [Cursor](https://www.cursor.com/)                             | Supported |
| [Grok Build](https://x.ai/news/grok-build-cli)                | Supported |
| [GitHub Copilot](https://github.com/features/copilot)         | Supported |

The `plugins` CLI currently installs the plugin automatically for Claude Code,
Cursor, and OpenAI Codex. Grok Build and GitHub Copilot can use the repository's
plugin manifest, skills, MCP configuration, and instruction files directly.

## Available skills

| Skill                                                             | Description                                                                                                                    | Source        |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| [`liveblocks-best-practices`](./skills/liveblocks-best-practices) | Best practices for Liveblocks rooms, auth, presence, Storage, comments, notifications, text editors, React patterns, and more. | Authored here |
| [`yjs-best-practices`](./skills/yjs-best-practices)               | Guidance for Yjs data modeling, updates, performance, subdocuments, providers, and common debugging issues.                    | Authored here |

## MCP server

The plugin includes the
[Liveblocks MCP server](https://github.com/liveblocks/liveblocks-mcp-server),
giving agents tool access to create, modify, and delete different aspects of
Liveblocks such as rooms, threads, comments, notifications, and more. It also
has read access to Storage and Yjs.

The plugin connects to the official hosted endpoint at
`https://mcp.liveblocks.io/mcp` over HTTP. It does not install or run a local
server. Codex, Claude Code, and Cursor use their respective plugin MCP configs
in `.codex-plugin/mcp.json`, `.mcp.json`, and `.cursor-plugin/mcp.json`.

OAuth is the default: install the plugin, start a new agent session, and follow
your client's sign-in prompt to connect your Liveblocks account.
The server's tools can inspect and modify data in the connected project, so
review the requested access during sign-in. Check that the Liveblocks MCP tools
appear in your client before using them.

API-key authentication is an optional alternative for clients that support a
custom bearer token. Create a secret key for a development project in the
[Liveblocks dashboard](https://liveblocks.io/dashboard) and configure your
client to send it in an `Authorization: Bearer` header, following the
[hosted-server instructions](https://github.com/liveblocks/liveblocks-mcp-server#hosted-server).
For Codex, use `bearer_token_env_var = "LIVEBLOCKS_SECRET_KEY"` with the same
server URL in your local MCP configuration. Keep the key out of this repository
and never use a production project secret key.

## When to use

After installation, skills are automatically available in your AI tool. Your
agent will use them when it judges they are relevant.

### Examples

```
How do I handle unstable Wi-Fi connections with Liveblocks?
```

```
How do I pass custom headers to my auth endpoint?
```

```
Why is my Y.Map growing so large?
```

## Source code

The plugin package is available in
[`liveblocks/liveblocks-plugin`](https://github.com/liveblocks/liveblocks-plugin).

Standalone skills are available in
[`liveblocks/skills`](https://github.com/liveblocks/skills).
