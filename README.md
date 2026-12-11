# CastleDefense-news

Public announcements for Castle Defense. The game downloads `news.json` over HTTPS at startup.
游戏启动时通过 HTTPS 读取本仓库的 `news.json`，作为游戏内公告。

- `news.json` — announcements (zh / en). 公告（中文 / 英文）。
- `images/` — cover images referenced by `news.json`. 公告封面图。

This repository only contains reviewed, approved, public announcements.
Do not edit `news.json` by hand: it is written by the developer's review and publish tool,
and the game rejects malformed entries.
本仓库只存放经过人工审核、批准公开的公告，不存放任何开发文件。请不要手动修改 `news.json`。
