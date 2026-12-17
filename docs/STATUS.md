# 实现状态、目录映射与验收边界

> 更新：2026-12-17。依据当前 `README.md`、各模块 README、提交记录与验证日志整理。本次只补充/修订文档，**未移动任何文件、未修改源码/CMake/脚本/二进制**。

## 1. 仓库定位

ESP32-S31 多模块汇总仓库：每个模块是独立工程（ESP-IDF 或 Arduino），共用 BLE 身份 `kskbl zdjd` 与 Service/Write/Notify UUID `6a400001/0002/0003-b5a3-f393-e0a9-e50e24dcca9e`，同一块板子同一时间只能烧录运行一个模块。

## 2. 硬件与开发板

| 项 | 值 |
|---|---|
| 主控/开发板 | 慧勤智远 Waiken-Smart ESP32-S31 CB V1.1，模块 ESP32-S31-WROOM-3-N16R16V（16MB Flash / 16MB PSRAM） |
| 板载音频 | ES8389（I2C SDA=GPIO0/SCL=GPIO1，7bit 0x10；I2S BCLK=GPIO3/WS=GPIO4/ASDOUT=GPIO6；PA_CTRL=GPIO7），双 MEMS 麦 LMA3729T381，NS4150B 功放 |
| 串口/烧录 | 板载 CH343（VID 1A86 / PID 55D3）；console 搬到 USB Serial/JTAG 的模块需插原生 USB 看日志 |
| 外接模块 | INMP441（GPIO19/46/13）、MAX98357（BCLK57/LRC56/DIN38/SD37）、SYN6288（UART1 TX GPIO9/RX GPIO8/BY GPIO12，3V3）、PAM8403（PDM GPIO17 经 RC 低通） |
| 工具链 | ESP-IDF v6.1.0（`esp32s31` 为 preview 目标，`idf.py` 必须带 `--preview`）；Arduino-ESP32 4.0.0 |

> 早期按乐鑫 Function-CoreBoard-1（ES8311、I2C 50/51）编写的方案在该板上扫不到设备，已废弃；当前以 CB V1.1 实测引脚为准。

## 3. 功能三态（按模块）

### 已实现（有验证证据）

| 项 | 证据 | 备注 |
|---|---|---|
| 仓库级公网演示站点 `tools/ai连接网址/` | `AI连接网址报告.md`：线上 HTTP 200、数据隔离、跨设备中继、布局检查、部署幂等 | 仅演示数据；自定义域名申请以 is-a.dev PR 状态为准 |

### 部分实现（缺哪一步已列出）

| 模块 | 已有证据 | 还缺 |
|---|---|---|
| 01 `串口/` BLE ↔ UART0 桥 | 编译 0 error/0 warning；COM8 烧录、三段镜像 verified；BLE 广播与 GATT 就绪 | 未见 BLE ON/OFF → UART0 → STM32 控 LED 的完整验收记录；“已烧录验证”只代表镜像烧录成功 |
| 02 `喇叭/` SYN6288 离线合成 | 编译通过；COM8 三段镜像 verified；帧格式与手册 5 个示例逐字节对齐；GB2312 码表 7445 项 | **未接 SYN6288 实物**：播报效果、BY 极性、实际耗时未实测 |
| 03 `音色/` DeepSeek TTS 云端合成 | 编译 0 error/0 warning（1,714,576 B，分区余 59%）；网页控制台可离线预览 | 未实机验证 API Key 配置、配网、I2S/PDM 出声；豆包后端未接，返回 `ERR:ENGINE` |
| 04a `麦克风/Speaker-Repeat-VSCode/` | 编译通过；已烧录 | 识别与 SYN6288 播报待实物验证 |
| 04b `麦克风/Phone-Receive-VSCode/` | 编译通过 | 待实机验证 |
| 04c `麦克风/Onboard-Microphone-VSCode/` | 已烧录；ES8389 探测、codec 打开、125ms 电平自检非零 | 模板/关键词识别未验证 |
| 04d `麦克风/Onboard-Microphone-Arduino/` | Arduino-ESP32 4.0.0 编译通过（约 1.03MB），COM8 已烧录 | 识别未验证 |
| `xiaozhi_ai/` | 代码完整；复用模块来源工程曾编译运行 | **本工程未完成完整编译、未生成 bin、未烧录、未实测**（见 `xiaozhi_ai/COMPILE_NOTES.md`） |

### 计划中 / 待验证

- 豆包（火山引擎）TTS 后端：仅保存配置，选择时返回 `ERR:ENGINE`。
- 云端 ASR 接入点：离线识别只能认用 `EN:` 教过的句子（最多 8 条、单句 2 秒），不是通用中文听写；需在 `on_utterance_done()` 接云端 ASR。
- 自定义域名 `yueyueniao.is-a.dev` 绑定（等 is-a.dev PR 合并后跑 `bind_domain.py`）。
- 后续新模块按根 README“新增模块步骤”扩展。

## 4. 构建与烧录入口

```bat
:: 进入对应 ESP-IDF 模块目录后
idf.py --preview set-target esp32s31
set IDF_PY_BUILD_JOBS=3
idf.py --preview build
idf.py --preview -p COMx flash monitor
```

- 必须在已激活 ESP-IDF v6.1.0 的终端执行；中文目录编不过时把工程复制到纯 ASCII 路径再编。
- Arduino 工程用 Arduino IDE 2.x 打开 `Onboard-Microphone-Arduino.ino`，板卡包选 arduino-esp32 4.0.0，分区选 Huge APP (3MB No OTA/1MB SPIFFS)。
- 各模块 `flash.bat/flash.ps1` 默认 COM 口与工具路径按本机修改。

## 5. 配置与注意

- WiFi / DeepSeek Key / 音色：经 `音色/`、`xiaozhi_ai/` 的 SoftAP `kskbl-setup`（`http://192.168.4.1/`）写入 NVS；源码不含真实密钥。
- 01/02 模块只用 BLE 写特征，不联网。
- 踩坑：UART1 及以上无默认引脚需显式 `uart_set_pin`；USB PHY 占 GPIO33/34；GPIO29/41 不可用；非 ASCII 路径编译失败；并行度用 `IDF_PY_BUILD_JOBS`。

## 6. 目录映射（分类 → 现有路径，0 移动）

| 分类 | 现有路径 |
|---|---|
| firmware / modules | `串口/`、`喇叭/`、`音色/`、`麦克风/Speaker-Repeat-VSCode/`、`麦克风/Phone-Receive-VSCode/`、`麦克风/Onboard-Microphone-VSCode/`、`麦克风/Onboard-Microphone-Arduino/`、`xiaozhi_ai/` |
| components（第三方） | `麦克风/*/components/esp_codec_dev/`（两份副本）、`xiaozhi_ai/components/json/` |
| website / web | `控制台.html`、`tools/ai连接网址/site/index.html`、模块内嵌网页 |
| tools | `tools/check_syntax.py`、`tools/gen_page.py`、`tools/ai连接网址/*.py`、`喇叭/tools/gen_gb2312_table.py`、`音色/tools/gen_preview.py` |
| docs | 各模块 `README.md`、根 `README.md`、两份报告、`docs/` |
| tests / 验收 | 各模块 README 验收章节；无独立自动测试目录 |
| 分支产物 | `gh-pages`（Pages 页面，保持不动） |

## 7. 已知问题

1. 根 README 原克隆地址为旧仓库名 `ESP32-S31-Modules.git`，已修正为 `ESP32-S31-Module-Test.git`；Pages 地址仍是 `https://wujiapeng-dev.github.io/ESP32-S31-Modules/`（不改）。
2. 根 README 原模块表缺 `xiaozhi_ai`，已在补充章节列出。
3. 模块状态原混用“编译通过/已烧录/已实测”，本文件已拆成三态。
4. 配网热点 `kskbl-setup` 是开放热点且网页接口无鉴权，见 `docs/SECURITY_AND_PRIVACY.md`。
5. 仓库未声明 LICENSE；第三方 `esp_codec_dev`（Apache-2.0）与 cJSON（MIT）保留各自 LICENSE。

## 8. 本次验证

- 仅修改 Markdown，不涉及 C/CMake/脚本，无需重新编译固件；公网站点未重新部署。
- 硬件验收未执行（无远程硬件访问）。

## 9. 移动对照表与回滚

- 移动对照表：无（全部文件保持原路径）。
- 回滚：`git revert <提交号>`；不改写历史、不删分支。
