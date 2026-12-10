# EspToStock

把开源的 A 股桌面行情看板固件，从 2.16 寸 AMOLED 开发板（微雪 ESP32-S3-Touch-AMOLED-2.16）移植到 4 寸 480×480 开发板。

| 项目 | 内容 |
|---|---|
| 上游固件 | Hunter-Han-SF/ESP32-S3-Touch-AMOLED-A-TradingView，GPL-3.0 |
| 目标开发板 | 微雪 ESP32-S3-Touch-LCD-4B 或 ESP32-S3-Touch-LCD-4，待定 |
| 当前状态 | 只有方案和参考数据，还没有源码，没有实机验证（2026-12-10） |

## 从哪里开始

| 你想做什么 | 看这里 |
|---|---|
| 了解整体方案、步骤和风险 | `docs/plans/2026-12-10-port-to-4inch-board.md` |
| 查上游源码的事实：结构、要改哪些文件、字库和测试 | `docs/reference/source-project.md` |
| 查开发板规格、价格、板级支持包和接口对照 | `docs/reference/boards-and-bsp.md` |

## 在新电脑上开始

1. 装好 Git 和 VS Code。在 VS Code 的扩展里安装 `ESP-IDF`（选 `EXPRESS`，版本 `v5.5.3`）。
2. 把本仓库克隆到一个短路径，例如 `C:\esp\EspToStock`。
3. 对 AI 助手说：“读 `AGENTS.md` 和方案文档，然后继续。”

方案文档的“交接说明”一节写了接手时要先确认的事。
