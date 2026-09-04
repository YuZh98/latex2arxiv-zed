# latex2arxiv — Zed (archived)

This repository held a Zed extension that launched the [latex2arxiv](https://github.com/YuZh98/latex2arxiv) MCP server. It was never published to Zed's extension registry: the extension did nothing that a custom context server does not already do, and a custom server reports a missing binary more clearly.

**Use a custom context server instead.**

Install the CLI with MCP support:

```bash
pip install "latex2arxiv[mcp]"
```

Add to Zed's `settings.json` (`cmd-,` on macOS, `ctrl-,` on Linux):

```json
{
  "context_servers": {
    "latex2arxiv": {
      "command": "latex2arxiv-mcp",
      "args": [],
      "env": {}
    }
  }
}
```

The Agent Panel then has `validate_submission` and `clean_submission`.

Per-editor setup for every other MCP client: [materials/mcp.md](https://github.com/YuZh98/latex2arxiv/blob/main/materials/mcp.md).

## License

MIT
