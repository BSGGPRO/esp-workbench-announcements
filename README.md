# ESP 工作台远程公告数据源（请勿删除）

本仓库是“ESP 工作台”桌面端（v2.1.0 及以上，`repeat_on_launch` 需 v2.2.0 及以上）的远程公告数据源。客户端读取根目录的 `announcements.json`，有生效公告时以覆盖全界面的弹窗显示。**请勿删除本仓库，也不要修改文件名。**

- Gitee 主通道：`https://gitee.com/beausoleil/esp-workbench-announcements/raw/master/announcements.json`
- GitHub 备用通道：`https://raw.githubusercontent.com/BSGGPRO/esp-workbench-announcements/main/announcements.json`

## 客户端行为

- 启动时立即在后台拉取；成功后每 300 秒刷新一次；失败每 60 秒重试一次，并静默继续使用上次成功缓存（`%APPDATA%\esp-workbench\announcements_cache.json`）。
- 优先请求 Gitee；Gitee 不可用或解析失败时自动切换 GitHub。
- 有生效公告时弹出覆盖整个工作台、压暗背景的“卡密式”弹窗；多条同时生效时 `pinned: true` 优先，其余保持 JSON 中的顺序。
- `dismissible: false`（强制公告）：不显示右上角关闭 ×，`close` 按钮被忽略，按 Esc 和点击遮罩均无法关闭。撤下方式：删除该公告、设 `enabled: false`，或设置 `end_at` 让其过期。
- `dismissible: true` 且 `repeat_on_launch: false` / 省略（普通可关闭公告）：可点 ×、按 Esc 或“我知道了”关闭；客户端按 `id` 记住关闭状态，后续不再弹出。发布新公告请使用新的 `id`。
- `dismissible: true` 且 `repeat_on_launch: true`（每次启动都弹的常驻欢迎公告）：每次启动都会显示，仍可点 ×、按 Esc 或“我知道了”关闭；关闭**只在本次运行内有效**，不写入关闭记录，关闭软件重启后会继续弹出。撤下或停止：删除该公告、设 `enabled: false`、设置 `end_at` 过期，或把 `repeat_on_launch` 改为 `false`。
- 按钮 `action` 只支持 `open_url` 与 `close`；`open_url` 仅允许 `https://` 链接。

## 常驻欢迎公告示例（每次启动都弹）

```json
{
  "schema": 1,
  "enabled": true,
  "updated_at": "2026-12-31T22:30:00+08:00",
  "announcements": [
    {
      "id": "welcome-20261231",
      "title": "欢迎使用本软件",
      "body": "欢迎使用 ESP 工作台！\n\n- 连接 ESP 设备后即可查看设备信息、分区、应用和文件系统\n- 固件与数据默认仅保存在本机\n\n点击「我知道了」开始使用。",
      "level": "info",
      "published": true,
      "dismissible": true,
      "repeat_on_launch": true,
      "pinned": false,
      "start_at": null,
      "end_at": null,
      "min_version": "2.2.0",
      "max_version": null,
      "buttons": [
        { "label": "我知道了", "action": "close", "url": null, "style": "primary" }
      ]
    }
  ]
}
```

> `repeat_on_launch` 需要客户端 v2.2.0 及以上；给欢迎公告设置 `"min_version": "2.2.0"`，可避免旧版客户端把它当成“只弹一次”的普通公告。

## 强制公告示例

```json
{
  "schema": 1,
  "enabled": true,
  "updated_at": "2026-12-31T21:20:00+08:00",
  "announcements": [
    {
      "id": "20261231-update-220",
      "title": "重要公告：请更新 ESP 工作台",
      "body": "本次更新包含远程公告与稳定性改进。\n\n### 更新内容\n- 支持 Gitee 主通道与 GitHub 备用通道\n- 支持每次启动都显示的云端欢迎公告\n\n> 请先保存手头工作再更新。",
      "level": "important",
      "published": true,
      "dismissible": false,
      "repeat_on_launch": false,
      "pinned": true,
      "start_at": null,
      "end_at": "2027-01-15T23:59:59+08:00",
      "min_version": "2.2.0",
      "max_version": null,
      "buttons": [
        { "label": "查看详情", "action": "open_url", "url": "https://github.com/BSGGPRO/esp-workbench-announcements", "style": "primary" }
      ]
    }
  ]
}
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `schema` | 固定为 `1` |
| `enabled` | `false` 时客户端忽略全部公告 |
| `updated_at` | 最后修改时间（可选，ISO 8601） |
| `id` | 公告唯一标识；普通可关闭公告的关闭记录按它保存，不要重复使用 |
| `title` | 弹窗标题 |
| `body` | 正文，支持空行分段、`###` 标题、`-` 无序列表、`1.` 有序列表、`> ` 引用、`**粗体**`、`` `代码` `` |
| `level` | `info`（蓝）/ `warning`（橙）/ `important`（红） |
| `published` | 是否发布；`true` 才生效，默认 `false` |
| `dismissible` | 是否允许用户关闭；默认 `true`，设为 `false` 即为强制公告 |
| `repeat_on_launch` | 是否每次启动都重新显示；默认 `false`。设为 `true` 时点击关闭只在本次运行有效，重启后继续弹出（需客户端 v2.2.0+） |
| `pinned` | 是否置顶（可选） |
| `start_at` / `end_at` | 生效起止时间（可选，包含边界） |
| `min_version` / `max_version` | 仅在指定客户端版本范围生效（可选，包含边界） |
| `buttons` | 按钮列表：`label`、`action`（`open_url` 或 `close`）、`url`（仅 `open_url`）、`style`（`primary` / `danger` / 默认） |

当前状态：`announcements` 中有一条开启 `repeat_on_launch` 的欢迎公告 `welcome-20261231`。
