# ESP 工作台 · 远程公告数据源（请勿删除）

> ⚠️ **重要：请不要删除或改名本仓库，也不要删除 `announcements.json`。**
> 这是 ESP 工作台客户端的远程公告数据源。软件会通过 Gitee 主通道 / GitHub 备用通道读取本仓库里的 `announcements.json`，向用户下发公告。

## 仓库用途

- `announcements.json`：公告数据文件，ESP 工作台启动时后台拉取并在公告页显示。
- 双通道同源：Gitee 和 GitHub 两个仓库保存同一份公告 JSON，Gitee 优先，失败时自动切 GitHub。
- 公开仓库：所有人可读，只有仓库所有者可修改。
- 请不要删除 / 改名仓库、不要修改默认分支、不要删除 `announcements.json`。

## 修改公告

1. 编辑 `announcements.json` 并保存（UTF-8、合法 JSON）。
2. 把同一份内容同步到 Gitee 与 GitHub 两个仓库。
3. 客户端启动时自动拉取，也可在软件公告页手动刷新。

## 字段说明

- `schema`：数据格式版本，目前固定为 `1`。
- `enabled`：公告总开关；`false` 时客户端不显示公告。
- `updated_at`：最近更新时间（ISO 8601）。
- `announcements`：公告数组，可为空 `[]`。
- `id`：公告唯一 ID（用于记住关闭状态）。
- `title` / `body`：标题与正文（纯文本或简单 Markdown）。
- `level`：`info` / `warning` / `important`。
- `published`：是否发布。
- `dismissible`：用户是否可关闭。
- `pinned`：是否置顶。
- `start_at` / `end_at`：生效时间范围，可为 `null`。
- `min_version` / `max_version`：适用软件版本范围，可为 `null`。
- `buttons`：按钮数组，元素包含 `label`、`action`（`open_url` 或 `close`）、`url`、`style`。

## 公告格式示例

```json
{
  "schema": 1,
  "enabled": true,
  "updated_at": "2026-12-31T21:20:00+08:00",
  "announcements": [
    {
      "id": "20261231-01",
      "title": "ESP 工作台公告",
      "body": "公告通道已建立。",
      "level": "info",
      "published": true,
      "dismissible": true,
      "pinned": false,
      "start_at": null,
      "end_at": null,
      "min_version": null,
      "max_version": null,
      "buttons": [
        { "label": "查看详情", "action": "open_url", "url": "https://gitee.com/beausoleil/esp-workbench-announcements", "style": "primary" }
      ]
    }
  ]
}
```

---

闲鱼小店：Beausoleil
