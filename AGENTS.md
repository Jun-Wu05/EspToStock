# EspToStock

把开源的 A 股桌面行情看板固件（ESP32-S3 + LVGL）从 2.16 寸 AMOLED 开发板移植到 4 寸 480×480 开发板。

## 项目现状（2026-12-10）

- 仓库里只有方案和参考数据，还没有固件源码，也没有做过实机验证。
- 目标开发板尚未最终确定（ESP32-S3-Touch-LCD-4B 或 ESP32-S3-Touch-LCD-4），动手之前先问用户买的是哪一块。
- 接手顺序：`README.md` → `docs/plans/2026-12-10-port-to-4inch-board.md` → `docs/reference/` 下的两份参考数据。

## 协作方式

- 用户是编程新手：用到术语先解释，命令由你替用户执行，一次只请用户做一件动手的事（插线、看屏幕、拍照）。
- 事实以 `docs/reference/` 为准。其中标了“未核实”的条目，在依赖之前先验证。

## Agent skills

### 问题跟踪（Issue tracker）

问题记录在本仓库的 GitHub Issues，用 `gh` 命令行读写。见 `docs/agents/issue-tracker.md`。

### 分类标签（Triage labels）

使用默认的五个标签：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。见 `docs/agents/triage-labels.md`。

### 领域文档（Domain docs）

单上下文布局：`CONTEXT.md` 和 `docs/adr/` 都放在仓库根目录。见 `docs/agents/domain.md`。
