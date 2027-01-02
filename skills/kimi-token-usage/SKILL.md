---
name: kimi-token-usage
description: 查看、排查或调整 Kimi Code 的上下文用量面板：2.10+ 在原生右键菜单里追加缓存命中率与模型输出速度，旧版左键打开自绘明细，壁纸插件运行时自动透明模糊。
---

# Kimi 上下文用量

## 何时使用

- 用户问「上下文都用在哪里」「为什么上下文涨这么快」「系统提示词占多少」。
- 用户说上下文按钮左键没反应、面板三段显示 `—`、壁纸开启后面板不透明。
- 用户要安装、更新或移除本插件。

## 快速检查

```powershell
$tu = "$env:KIMI_CODE_HOME\plugins\managed\kimi-token-usage\lib\cli.mjs"
node $tu status
node $tu doctor
```

`status` 会显示页内注入、`context.json` 会话数量和自动刷新进程。`doctor` 逐项自检。

## 安装 / 更新

```powershell
node $tu install
```

然后重启 Kimi Code，或在窗口里按 Ctrl+R。安装会把页内脚本写入 `resources/desktop-dist/assets/kimi-token-usage/`，并在 `index.html` 的主模块前插入一段带标记的 `<script>`。

## 数据口径

- 优先调用 `GET /api/v1/sessions/<id>/context/summary`，用服务端返回的 `tokens.used` / `tokens.max` 和 `groups`：
  - `role=system` → 系统提示词
  - `role=definition` → 工具定义
  - 其余 role → 对话消息
- 远程主机会话：先调用 `GET /api/v1/sessions/<id>?hosts=include` 取 `host_id`，有值时把接口换成主机代理 `/api/v1/hosts/<hostId>/proxy/api/v1/sessions/<id>/context/summary`；缓存命中率和输出速度改从 `.../agents/main/turns` 的步骤用量统计。本机会话继续直接访问本地接口。
- 桌面端本地服务器鉴权由主进程通过 `webRequest` 自动注入 `Authorization`，页面 `localStorage` 通常没有凭据；页内脚本不应因为读不到凭据而跳过 API 请求。原生按钮文案同时支持旧版「使用 X / Y tokens (N%)」和新版「已用 X · 剩余 Y / Z (N%)」。
- 接口不可用时回退到原生 `.ctx-group` 的 `aria-label`，再回退到 `~/.kimi-code/sessions/<workspace>/<session>/agents/main/wire.jsonl`：
  - `profile.bind.systemPrompt` → 系统提示词
  - `llm.tools_snapshot.tools` → 工具定义
  - `context.append_message.message` → 对话消息
- 上限缺失时使用 `~/.kimi-code/config.toml` 里当前模型的 `max_context_size`。`context.json` 每个会话都带 `limit` 和 `limitSource`。
- 接口不可用时三段是字符启发式估算，按总量等比校准，面板用 `~` 标记近似值。
- 后台每 5 秒重算，页内每 4 秒刷新。

## 原生菜单增强（Kimi Code 2.10+）

- 触发器是 `button.ctx-group.ctx-trigger[aria-haspopup="dialog"]`，点击后由宿主渲染 `.ui-menu.ctx-card`；检测到这种触发器时插件不拦截点击，旧的自绘面板只在没有原生菜单的旧版客户端启用。
- 插件用 MutationObserver 监听 `.ctx-summary-body`，在末尾插入 `.ktu-native-extra`（缓存命中率 + 模型输出速度两行，样式与原生行一致），行内 `data-ktu-tip` 悬停用插件自己的玻璃 tooltip；菜单关闭后自动移除并停止轮询，打开期间每 4 秒刷新。

## 壁纸适配

不修改壁纸插件源码。页内脚本检测 `html.kimi-wallpaper-on` / `#kimi-wallpaper-style`，在运行时把一段带标记的玻璃规则追加到壁纸注入的样式里，使用 `--kw-menu-surface`、`--kw-card-border` 和 `blur(20px) saturate(1.15)`。原生 `.ctx-card` 在 `.composer-card` 内，后者在壁纸模式下自带 `backdrop-filter`（形成 backdrop root 会让弹层模糊失效）。不要关闭 `.composer-card` 的模糊，否则输入框背景会失去玻璃效果；脚本改为在 `.chat-dock`（backdrop root 之外）插入 `#ktu-native-backdrop` 模糊垫层，用相对 `.chat-dock` 的绝对定位（不能用 fixed：`.con` 的 `container-type` 会成为 fixed 后代的包含块，导致坐标偏移），打开期间逐帧对齐 `.ctx-card` 的矩形和圆角，弹层关闭或壁纸关闭时移除。壁纸关闭或重新注入后会自动补回。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 左键没反应 | `node $tu install`，重启或 Ctrl+R |
| 2.10+ 原生菜单里没有缓存率/输出速度 | 确认页内脚本已更新（`status` 显示“已安装且是最新”），然后重启或 Ctrl+R；旧版自绘面板在新版会被原生菜单替代 |
| 三段是 `—` | 本机会话还没有 wire 日志：发一条消息或 `node $tu refresh`；远程会话检查主机连接后按 Ctrl+R 重载页内脚本 |
| 壁纸开启后面板不透明 | 确认壁纸已注入；本插件会自动追加规则，仍不行就重启 |
| 上限显示 0 或没有 `/ 上限` | 检查当前模型在 `config.toml` 里的 `max_context_size`，运行 `node $tu refresh` 后重开面板 |
| 数字有偏差 | 接口可用时以服务端 `used` / `max` 为准；接口不可用时三段是近似值 |
| Kimi Code 更新后消失 | `node $tu install`；自动刷新进程通常会自动补回 |

## 移除

```powershell
node $tu remove
```

然后重启 Kimi Code，再 `/plugins remove kimi-token-usage`。
