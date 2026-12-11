# EspToStock

用好 A 股桌面行情看板（ESP32-S3 + LVGL）的官方固件，并在它之上做拓展。

## 项目现状（2026-12-10）

- 已决定使用**原板微雪 ESP32-S3-Touch-AMOLED-2.16**（决策记录：`docs/adr/0001-use-original-board.md`）。官方固件网页直接烧录即用，日常使用不需要移植，也不需要编译环境。
- 拓展需求在 GitHub Issues：#1 A 股涨跌幅前十榜单、#2 港股和美股行情。做拓展时才需要装 ESP-IDF，环境准备和源码导入见 `docs/plans/2026-12-10-port-to-4inch-board.md` 的阶段 0–1；构建目标就是原板，跳过阶段 2–5 的换板步骤。
- 4 寸移植方案搁置备查：`docs/plans/2026-12-10-port-to-4inch-board.md`，用户以后想要更大屏幕时再启用。
- 接手顺序：`README.md` → 本文件 → `docs/adr/0001-use-original-board.md` → 按任务读 `docs/reference/`。

## 协作方式

- 用户是编程新手：用到术语先解释，命令由你替用户执行，一次只请用户做一件动手的事（插线、看屏幕、拍照）。
- 事实以 `docs/reference/` 为准。其中标了"未核实"的条目，在依赖之前先验证。

## Agent skills

### 问题跟踪（Issue tracker）

问题记录在本仓库的 GitHub Issues，用 `gh` 命令行读写。见 `docs/agents/issue-tracker.md`。

### 分类标签（Triage labels）

使用默认的五个标签：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。见 `docs/agents/triage-labels.md`。

### 领域文档（Domain docs）

单上下文布局：`CONTEXT.md` 和 `docs/adr/` 都放在仓库根目录。见 `docs/agents/domain.md`。
