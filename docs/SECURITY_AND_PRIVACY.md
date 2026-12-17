# 安全与隐私说明

> 更新：2026-12-17。范围：默认分支当前文档与配置抽查；未做历史提交逐字节扫描。

## 1. 已确认的风险

| 等级 | 位置 | 问题 | 建议 |
|---|---|---|---|
| 高 | `音色/main/wifi_prov.h`、`xiaozhi_ai/main/wifi_prov.h` | `PROV_AP_PASSWORD` 为空，`kskbl-setup` 是开放热点，连上路由器后仍常开 | 设置 WPA2 密码，或仅配置期开热点 |
| 高 | `音色/main/wifi_prov.c`、`xiaozhi_ai/main/wifi_prov.c` | `/api/save`、`/api/reset`、`/api/test`、`/api/chat` 无鉴权/限速；同场任何人可改配置、擦除或耗 Key | 增加配网令牌或限制来源；未改代码前仅在可信环境使用 |
| 中 | `音色/main/cfg_store.c`、`xiaozhi_ai/main/cfg_store.c` | WiFi 密码、API Key 明文存 NVS（接口不回传 Key） | 设备丢失时及时吊销 Key |
| 低 | `tools/ai连接网址/README.md`、`AI连接网址报告.md` | 原含临时平台域名 + sharecode；已移除该临时链接 | 如链接仍有效请在平台下线 |
| 低 | 多份 README / 报告 | 原含本地绝对路径、设备 MAC、邮箱 | 本次 Markdown 已占位化并给 MAC 打码 |

## 2. 本地路径与设备标识

已将 Markdown 文档中的 `<用户目录>/...`、`D:/esp/...`、`C:/Espressif/...`、`C:/espwork/...` 等替换为 `<...>` 占位符，设备 MAC `xx:xx:xx:xx:xx:xx` 替换为 `xx:xx:xx:xx:xx:xx`。涉及 `喇叭/README.md`、`音色/README.md`、`xiaozhi_ai/README.md`、`xiaozhi_ai/COMPILE_NOTES.md`、`AI连接网址报告.md` 等。

## 3. 密钥与凭据

- 抽查源码、`sdkconfig.defaults` 与文档：**未发现真实 API Key、WiFi 密码或令牌**。
- 网页控制台只回 `has_key`，不回传 Key；Key 存在设备 NVS。
- 请勿把真实 `#key sk-...`、`#wifi 名称|密码` 写入 Issue、README 或提交记录；若历史提交中曾出现真实 Key，请在平台吊销并轮换。

## 4. 公网站点

- `tools/ai连接网址/site/index.html` 只使用示例数据（`192.0.2.x`），配置存浏览器 `localStorage`，不上传服务器。
- `public-link.bat` 隧道无鉴权，不用时关闭。

## 5. 许可证与第三方

- 本仓库当前未声明 LICENSE；建议补 MIT（版权人 WuJiapeng-dev），需所有者确认后另行提交。
- `esp_codec_dev`：Apache-2.0（保留各目录 LICENSE）；`cJSON`：MIT（保留 `xiaozhi_ai/components/json/LICENSE`）。
