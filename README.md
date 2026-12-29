# CEVTUO CAPPERR

**Kindle KOReader 阅读统计插件** — 把 KOReader 自己的 `statistics.sqlite3` 导出成 JSON，并自动推送到 [z.cevtuo.com](https://z.cevtuo.com/paperr) 的阅读仪表盘。

技术说明 / 下载：<https://capperr.cevtuo.com> · 分发页：<https://apps.cevtuogrnd.com/p/capperr.html> · 仪表盘：<https://z.cevtuo.com/paperr>

![CEVTUO CAPPERR](site/assets/logo.png)

配套 cevlocalsend 接收端（v1.4.9 cevtuo 版，修复点击 Start server 无反应；启动接收时弹窗选择 news1 / magzine1 / oribooks1）：<https://capperr.cevtuo.com/dist/cevlocalsend-koplugin-v1.4.9-cevtuo.zip>

## 安装

1. 从 [Releases](https://github.com/cevtuocjw/CEVTUO-CAPPERR/releases) 或 <https://capperr.cevtuo.com/dist/cevtuo-capperr.koplugin.zip> 下载插件。
2. 解压后把 `cevtuo-capperr.koplugin` 文件夹放到 Kindle 的 `koreader/plugins/` 下（`/mnt/us/koreader/plugins/cevtuo-capperr.koplugin/`，不要多套一层同名目录）。
3. 在 `koreader/settings/cevtuo-capperr.conf.json` 放入配置（见下）。
4. 重启 KOReader → 工具菜单出现「导出阅读统计（CEVTUO）」。

## 配置

放在 **`koreader/settings/cevtuo-capperr.conf.json`**（设备上，不写进插件源码）：

```json
{
  "url": "https://z.cevtuo.com/api/paperr",
  "token": "<设备 token>",
  "deviceId": "scribe3",
  "autoOnWifi": true,
  "minIntervalMinutes": 15
}
```

| 字段 | 默认 | 说明 |
|---|---|---|
| `url` | — | 推送地址；支持 `http://` 与 `https://`。没有 = 只导出文件，不推送 |
| `token` | — | `Authorization: Bearer <token>` |
| `deviceId` | — | 多设备同步标识（如 `kpw12` / `scribe3`）；服务器按它各自保存快照再合并 |
| `autoOnWifi` | `true` | 显式 `false` 才关闭 |
| `minIntervalMinutes` | `15` | 两次自动推送的最小间隔（去抖，不是省电） |

## 功能

- **完整导出**：在 KOReader 进程内用 `ljsqlite3` 读取 `statistics.sqlite3`（WAL 模式下不会读到旧快照），导出书籍、进度、每日 / 每小时 / 每月阅读时长。
- **自动同步（6 种触发时机）**：`NetworkConnected` +3s、`NetworkDisconnecting` 立即（关 WiFi 前，8s 超时）、KOReader 启动 +12s、文档关闭 +1s、`Suspend` 同步（8s 超时）、手动菜单立即（不受 15 分钟去抖限制）。自动触发共享 15 分钟去抖；仅 HTTP 2xx 推进 `lastPushAt`；未联网绝不主动拉起 WiFi。
- **笔记 → Notion（v1.3.0，每天最多一次）**：在 KOReader 选中文字 → 添加笔记（或仅划线）即可。每天首次成功同步扫描三个书库的 sidecar `annotations`，把上次同步以来的批注随统计 POST；服务端写入 Notion **Learn** 页面当天日期 toggle（Notion date mention，如 `@December 29, 2026`，按日期语义匹配；没有时按同样格式新建）内的嵌套 toggle `YYYY-MM-DD HH:mm 到 YYYY-MM-DD HH:mm KOReader 笔记`。
- **三个书库文件夹**：每次导出都会扫描 `/mnt/us/news1`、`/mnt/us/magzine1`、`/mnt/us/oribooks1`（直接放在文件夹里的书），用 `util.partialMD5` 匹配统计库 `book.md5`，给每本书标上 `folder`。仪表盘据此把杂志单独列出。
- **多设备合并**：`deviceId` 不同则各存一份；服务端把书目按 partial MD5 合并、时长 / 页数 / 每日 / 每月累加，旧记录不会因为另一台设备推送而消失。新设备不要拷旧 `statistics.sqlite3`，否则历史会被算两遍。
- **只读**：只有 SELECT 和 PRAGMA，不改任何一条阅读统计；只写一个 JSON 导出文件（以及设备根目录的 `cevtuo-capperr.json`）。

## 测试

```bash
cd koreader-plugin/test && ./test.sh
```

离线测试，使用真实 sqlite3 库（schema 与 KOReader Statistics 插件一致）和真实的 `buildPayload()`，在 LuaJIT 下跑 112 条断言（main / legacy / nopagestat / notime / auto）。

## 目录

```
koreader-plugin/
  cevtuo-capperr.koplugin/   # 插件本体（_meta.lua, main.lua）
  test/                      # 离线测试与夹具
  dist/                      # 打包好的 .koplugin.zip
site/                        # https://capperr.cevtuo.com 静态站
```

## 许可

MIT
