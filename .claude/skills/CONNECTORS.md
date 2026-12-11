# Connectors

The product skills in this folder come from Anthropic's open-source
[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)
(`product-management` plugin, Apache 2.0; see `LICENSE-product-management`).
They are copied here so every session has them without installing a plugin.

The skills use `~~category` placeholders for tools. In this squad they map to:

| Placeholder | Tool in this squad | MCP server in `.mcp.json` |
|---|---|---|
| `~~project tracker` | Jira (only if CLAUDE.md sets a Jira project key) | `atlassian` |
| `~~knowledge base` | Confluence, or `docs/` in this repo | `atlassian` |
| `~~design` | Figma | `figma` |
| `~~product analytics` | Not connected. Use `docs/brief.md` success measures | none |
| `~~competitive intelligence` | Not connected. Use WebSearch and WebFetch | none |
| `~~user feedback`, `~~chat`, `~~email`, `~~calendar`, `~~meeting transcription` | Not connected | none |

If a category isn't connected, skip that step and work from the files in `docs/`.
