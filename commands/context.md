---
description: 查看或刷新当前会话的上下文用量面板
---

用户想查看上下文用量。先检查插件页内注入和自动刷新状态：

```powershell
$tu = "$env:KIMI_CODE_HOME\plugins\managed\kimi-token-usage\lib\cli.mjs"
node $tu status
```

如果未安装或不是最新，执行 `node $tu install`，并提醒用户重启 Kimi Code 或按 Ctrl+R。

如果用户只是问面板怎么看：说明鼠标悬浮上下文按钮仍显示原生提示，左键点击按钮会打开「上下文已用」面板，展示系统提示词、工具定义、对话消息三段。

如果用户说面板三段是 `—`：先确认是不是远程主机会话（插件会自动通过 `hosts=include` 解析主机并走 `/api/v1/hosts/<hostId>/proxy/...`）；本机会话执行 `node $tu refresh` 再点一次按钮，仍然没有说明当前会话还没有 `wire.jsonl`，发送一条消息后即可。远程会话仍为 `—` 时检查主机连接，并让用户按 Ctrl+R 重载页内脚本。

如果用户说上限显示 0、百分比是 0% 或没有 `/ 上限`：先检查 `~/.kimi-code/config.toml` 里当前模型是否有 `max_context_size`，再执行 `node $tu refresh` 并重开面板。页内脚本会优先从本地 `context/summary` 接口取上限。

用户这次的要求：$ARGUMENTS
