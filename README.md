# EspToStock

A 股桌面行情看板：用开源固件 [ESP32-S3-Touch-AMOLED-A-TradingView](https://github.com/Hunter-Han-SF/ESP32-S3-Touch-AMOLED-A-TradingView)（GPL-3.0）+ 微雪原板 ESP32-S3-Touch-AMOLED-2.16。

| 项目 | 内容 |
|---|---|
| 开发板 | 微雪 ESP32-S3-Touch-AMOLED-2.16（已决定，见 `docs/adr/0001-use-original-board.md`） |
| 当前状态 | 只有方案和参考数据；固件先用官方成品，拓展还没开工（2026-12-10） |
| 拓展需求 | GitHub Issues：#1 A 股涨跌幅前十榜单、#2 港股和美股行情 |
| 备选路线 | 4 寸移植方案已搁置，见 `docs/plans/` |

## 只想用起来（不写代码）

1. **买板**：微雪 ESP32-S3-Touch-AMOLED-2.16，建议选带锂电池版本；另备一根能传数据的 USB-C 线。
2. **烧录官方固件**：打开 hub.waveshare.net 的项目页 `WS-VH8QX6PB`，用桌面版 Chrome、Edge 或 Firefox 151+，按页面指引在线烧录 `merged-binary.bin`（起始地址 0x0；全新设备不用担心清空配置）。
3. **配网**：首次开机停在"手机管理"页并开启免密热点 `A-Board-…`；手机连这个热点 → 扫屏上二维码 → 输四位配对码 → 选自家 2.4GHz Wi-Fi 并保存。
4. **录入**：手机回到同一 Wi-Fi，在管理页搜索加入自选、录入持仓数量和成本价；顺手导出一份 JSON 备份。

日常操作：底栏点选或横滑切页；KEY 键翻页、BOOT 返回、PWR 熄屏唤醒。

## 要做拓展（issue #1 / #2）时

才需要开发环境。步骤：

1. 装 Git 和 VS Code，在 VS Code 装 `ESP-IDF` 扩展（选 `EXPRESS`，版本 `v5.5.3`）。
2. 把本仓库克隆到短路径，例如 `C:\esp\EspToStock`。
3. 按 `docs/plans/2026-12-10-port-to-4inch-board.md` 的**阶段 0–1** 准备环境和导入源码（构建目标就是原板，跳过阶段 2–5 的换板移植步骤）。
4. 对 AI 助手说："读 `AGENTS.md` 和 ADR-0001，继续 issue #1。"

## 文档地图

| 想了解什么 | 看这里 |
|---|---|
| 为什么选原板、4 寸备选路线 | `docs/adr/0001-use-original-board.md`、`docs/plans/2026-12-10-port-to-4inch-board.md` |
| 上游源码的事实（结构、要改哪里、字库、测试） | `docs/reference/source-project.md` |
| 开发板规格、价格、电池、板级支持包 | `docs/reference/boards-and-bsp.md` |
