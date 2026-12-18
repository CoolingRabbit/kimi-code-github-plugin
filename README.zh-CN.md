# kimi-code-github-plugin

Kimi Code 插件，封装 [GitHub 官方远程 MCP server](https://github.com/github/github-mcp-server)，让 AI 助手获得仓库浏览、Issue / PR 管理、Actions CI/CD、代码安全警报等 GitHub 工具能力。

[English README](README.md)

## 安装

在 Kimi Code（TUI）中执行：

```
/plugins install https://github.com/CoolingRabbit/kimi-code-github-plugin
```

安装后运行 `/reload` 或开启新会话生效。

## 前置要求

插件从运行 Kimi Code 的机器上的 **`GITHUB_TOKEN`** 环境变量读取 GitHub token，token 值不会存储在插件中。

- 在 <https://github.com/settings/personal-access-tokens> 创建 fine-grained token，或在 <https://github.com/settings/tokens> 创建 classic token（需要 `repo` 权限）
- 确保 `GITHUB_TOKEN` 在 Kimi Code 启动的环境中已设置（设置系统环境变量后需重启宿主程序）

安装后可用 `/plugins info kimi-code-github-plugin` 和 `/mcp` 验证连接状态。

## 卸载

```
/plugins remove kimi-code-github-plugin
```

## 许可证

MIT
