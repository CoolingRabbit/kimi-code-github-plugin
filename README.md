# kimi-code-github-plugin

Kimi Code plugin that wraps [GitHub's official remote MCP server](https://github.com/github/github-mcp-server), giving your agent tools for repositories, issues, pull requests, Actions, code security, and more.

[中文说明](README.zh-CN.md)

## Install

In Kimi Code (TUI):

```
/plugins install https://github.com/CoolingRabbit/kimi-code-github-plugin
```

Then run `/reload` or start a new session.

## Prerequisite

The plugin reads your GitHub token from the **`GITHUB_TOKEN`** environment variable on the machine running Kimi Code. The token value is never stored in this plugin.

- Create a token at <https://github.com/settings/personal-access-tokens> (fine-grained) or <https://github.com/settings/tokens> (classic, needs `repo` scope).
- Make sure `GITHUB_TOKEN` is set in the environment where Kimi Code starts (system environment variables, then restart the host).

Verify with `/plugins info kimi-code-github-plugin` and `/mcp` after install.

## Uninstall

```
/plugins remove kimi-code-github-plugin
```

## License

MIT
