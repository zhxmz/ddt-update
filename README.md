# ddt-update

新弹弹堂弹道助手更新检测服务端。

`latest.json` 字段说明：
- `version`：最新版本号（客户端 `CURRENT` 低于它即弹更新提示）
- `qq_group`：QQ 群号（群文件下载新版）

发新版时只需改 `latest.json` 里的 `version`，再传到 QQ 群群文件即可。

客户端访问地址（jsDelivr CDN）：
`https://fastly.jsdelivr.net/gh/zhxmz/ddt-update@main/latest.json`
