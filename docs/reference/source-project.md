# 参考数据：上游项目

> 2026-12-10 查证。来源是直接阅读仓库源码、GitHub API 和微雪项目页。标“估算”的是推算，标“未核实”的是没有验证过的内容。

## 基本信息

| 项目 | 内容 |
|---|---|
| 微雪项目页 | <https://hub.waveshare.net/projects/WS-VH8QX6PB> |
| 源码仓库 | <https://github.com/Hunter-Han-SF/ESP32-S3-Touch-AMOLED-A-TradingView> |
| 许可证 | GPL-3.0；内置字库基于思源黑体，OFL-1.1 |
| 固定的提交号 | `be065094c01bd5cc5be1e4e8764dbc07cb249605` |
| 提交时间 | 2026-12-04，固件版本 V1.3 |
| 开发框架 | ESP-IDF 5.5.3、LVGL 9.4.0、板级支持包 `waveshare/esp32_s3_touch_amoled_2_16` 2.0.1 |
| 原始硬件 | 微雪 ESP32-S3-Touch-AMOLED-2.16 |

这个项目是开源的。微雪项目页底部写了“GitHub 开源”并附了仓库地址，仓库公开，可以克隆。

## 原始硬件

| 部件 | 型号 |
|---|---|
| 主控 | ESP32-S3R8，16MB Flash，8MB Octal PSRAM |
| 屏幕 | 2.16 寸 480×480 QSPI AMOLED，驱动芯片 CO5300 |
| 触摸 | CST9220 |
| 六轴传感器 | QMI8658 |
| 电源管理 | AXP2101 |
| 实时时钟 | PCF85063 |
| 实体按键 | BOOT（GPIO0）、KEY（GPIO18）、PWR（经 AXP2101 的中断） |

## 功能清单

来自微雪项目页：

- 交易时钟：北京时间、交易阶段、三大指数
- 大盘：指数行情和板块热力两屏
- 自选：最多 30 只，带迷你分时图
- 持仓：最多 30 只，在板上计算盈亏，有隐私模式
- 详情：分时、日周月 K 线、MA 均线、成本线、五档盘口
- 手机配网和手机管理页：免密热点加四位配对码
- 摆放：固定方向、随摆放旋转、换边选页
- 设置：亮度、熄屏、低亮时钟、数据源、刷新间隔、涨跌颜色
- 行情来源：腾讯、新浪、东方财富的公开接口，不需要账号和 API Key

## 目录结构

| 路径 | 作用 | 含硬件依赖 |
|---|---|---|
| `main/board_display.c` | 屏幕和触摸的启动、亮度、熄屏、旋转 | 是 |
| `main/board.c` | 按键、电源管理、六轴传感器、电源策略 | 是 |
| `main/board_rtc.c` | 实时时钟 | 是 |
| `main/board_io.h` | 读写 I2C 的小工具函数 | 是 |
| `main/board.h`、`main/board_display.h` | 上面这些文件的接口 | 否 |
| `main/board_logic.h` | 按键消抖和姿态判断的纯逻辑 | 否 |
| `main/ui.c`、`main/ui_chart.c`、`main/ui_design.h` | 界面和图表绘制 | 只有 6 行加锁和解锁 |
| `main/ui_design.json` | 版面尺寸和颜色的唯一定义 | 否 |
| `main/dash_font.c` | 内置字库，约 8.7MB 源码 | 否 |
| `main/market.c`、`main/market_parse.c` | 行情调度和解析 | 否 |
| `main/lookup.c`、`main/lookup_parse.c` | 证券搜索 | 否 |
| `main/network.c`、`main/network_portal.c`、`main/portal.html` | 联网、配网热点、手机管理页 | 否 |
| `main/store.c` | 配置和名单的持久化存储 | 否 |
| `main/calendar.c` | 交易日历 | 否 |
| `main/dashboard.h` | 公共数据结构 | 否 |
| `CMakeLists.txt`、`main/CMakeLists.txt`、`main/idf_component.yml` | 构建配置和依赖 | 是 |
| `sdkconfig.defaults`、`partitions.csv` | 芯片配置和分区表 | 是 |
| `tests/` | 主机测试和板上测试 | 部分是 |
| `docs/` | 设计方案、交互原型、界面截图 | 否 |

## 要改的位置

行号对应上面固定的提交号。

| 文件和行号 | 现在的内容 | 移植时怎么处理 |
|---|---|---|
| `main/idf_component.yml:4` | 依赖 `waveshare/esp32_s3_touch_amoled_2_16: "2.0.1"` | 换成目标板的支持包 |
| `CMakeLists.txt:19-25` | 把支持包的 SPI 时钟换成 80MHz 的试验开关 | 删除 |
| `main/CMakeLists.txt:8` | 依赖 `espressif__esp_lcd_co5300` | 删除 |
| `main/board_display.c:12` | 引入 `esp_lcd_co5300.h` | 删除 |
| `main/board_display.c:37-53` | `apply_orientation`，调用 `bsp_display_rotation_set` | 改用 LVGL 软件旋转 |
| `main/board_display.c:55-74` | `read_touch`，处理触摸坐标和旋转 | 按新的触摸芯片调整 |
| `main/board_display.c:78-85` | `round_panel_area`，CO5300 要求像素成对 | 删除 |
| `main/board_display.c:92-108` | `draw_dma_strip`，QSPI 专用的刷屏方式 | 删除 |
| `main/board_display.c:124-131` | `set_brightness`，调用 `esp_lcd_panel_co5300_set_brightness` | 改成控制背光 |
| `main/board_display.c:133-201` | `board_display_start`，启动屏幕和触摸 | 重写 |
| `main/board_display.c:225-246` | `dash_board_screen`，熄屏和唤醒 | 改成控制背光 |
| `main/board.c:61-73` | `configure_dfs`，主频 240MHz 和 80MHz | 目标板同为 ESP32-S3，不用改 |
| `main/board.c:110-128` | `dash_board_ui_idle` 和 `dash_board_ui_resume`，调用 `esp_lv_adapter_pause` 与 `esp_lv_adapter_resume` | 取决于粘合层方案 |
| `main/board.c:150-214` | AXP2101 的驱动和电量读取，寄存器地址定义在 20–26 行 | 4B 保留，Touch-LCD-4 删除 |
| `main/board.c:216-265` | QMI8658 的驱动和姿态读取 | 4B 保留，Touch-LCD-4 删除 |
| `main/board.c:267-392` | 按键，`pins` 是 GPIO18 和 GPIO0 | 只保留 GPIO0 |
| `main/board.c:459-482` | `dash_board_start`，在 `bsp_i2c_get_handle()` 返回的总线上探测三个器件 | 按板调整 |
| `main/ui.c:174` 等 6 处 | `esp_lv_adapter_lock` 和 `esp_lv_adapter_unlock` | 取决于粘合层方案 |
| `main/ui.c:2482` | 只有 `INPUT_POWER` 能唤醒屏幕 | 加上触摸唤醒 |
| `main/ui.c:2695`、`2698` | 写死的 `480, 480` | 不用改，目标板分辨率相同 |
| `main/board_rtc.c` | PCF85063 的驱动 | 两块目标板都有这个型号，可能不用改；挂在哪条 I2C 总线上未核实 |

`ui.c` 里 6 处加锁和解锁的行号：174、187、2670、2674、2677、2706。

## 熄屏和唤醒

上游默认静置 120 秒后熄屏。熄屏后只有 `INPUT_POWER` 能唤醒屏幕（`main/ui.c:2482`）。`INPUT_POWER` 来自 AXP2101 的 PWR 短按中断（`main/board.c:169-181`），触摸不能唤醒。

没有 AXP2101 的板子（Touch-LCD-4）必须加一条唤醒路径。最简单的做法是：熄屏时检测到触摸按下，就当作 `INPUT_POWER`。

## 版面是怎么定义的

- 所有尺寸和颜色都定义在 `main/ui_design.json`，由 `main/design/generate_ui_design.py` 生成 `main/ui_design.h`。
- 重新生成：`python -I main/design/generate_ui_design.py`；加 `--check` 只检查、不写入。
- 主要尺寸：屏幕 480×480；正文区域从 (28, 52) 开始，宽 424，高 372；底栏在 y=428，高 46；正文字号 20px。
- `main/ui.c` 共 2708 行，用 `box`、`container`、`label`、`caption`、`button` 五个辅助函数按绝对坐标摆放元素，一共约 180 处调用：`box` 56、`label` 67、`caption` 40、`container` 8、`button` 9。其中不少坐标是写死的数字。
- 写死 `480` 的只有 `main/ui.c:2695` 和 `2698` 两处。

所以换分辨率时，只改 `ui_design.json` 不够，那约 180 处摆放都要重新设计。

## 字库

- `main/dash_font.c` 由 `main/font/generate_dash_font.py` 生成。输入是 LVGL 9.4.0 自带的思源黑体 Normal 2.004，脚本会校验这个文件的 SHA-256。
- 内容：GB2312 全部 6763 个汉字、ASCII、全角字符和界面用到的符号。另有 96px 的时钟数字、16px 的说明文字和 26px 的“自选”标题。
- 格式：4 位色深（4bpp），不压缩。
- LVGL 默认每张字库表的位图偏移只有 20 位，上限 1MB。所以脚本把汉字拆成两张表，用 `fallback` 串起来；超过 1MB 会直接报错，位置在脚本第 71 行。
- 占用空间：整合固件一共 3.34MB，我估算其中字库约 2MB。

移植到 4 寸 480×480 不需要动字库。如果以后换更大的屏幕并放大字号，按面积估算：20px 放大到 32px，字库约 5MB；放大到 40px 约 8MB。脚本也要相应拆成更多张表。

## 分区和空间

`partitions.csv`：

| 分区 | 类型 | 偏移 | 大小 |
|---|---|---|---|
| nvs | data | 0x9000 | 0x10000 |
| phy_init | data | 0x19000 | 0x1000 |
| factory | app | 0x20000 | 8M |

Flash 共 16MB。整合固件（引导程序、分区表、应用）一共 3.34MB。

## 构建和烧录

上游 README 给出的命令。在 ESP-IDF 5.5.3 的终端里、仓库根目录执行：

```sh
idf.py build
idf.py merge-bin -o merged-binary_V1.3.bin
idf.py -p COM7 flash monitor
```

- 应用镜像：`build/ashare_dashboard.bin`。
- 整合固件从 `0x0` 烧录，会清空已保存的配置。升级时用分段烧录 `idf.py flash`，可以保留配置。
- 上游 README 要求 Windows 上使用 ESP-IDF 的 PowerShell 终端。

仓库根目录的 `.gitignore` 排除了 `/build*/`、`/managed_components/`、`/sdkconfig`、`/sdkconfig.old` 和 `__pycache__/`。

## 测试

| 目录 | 测什么 | 运行方式 |
|---|---|---|
| `tests/board` | 按键消抖、姿态判断 | `python tests/board/run.py` |
| `tests/store` | 配置存储 | `python tests/store/run.py` |
| `tests/calendar` | 交易日历 | `python tests/calendar/run.py` |
| `tests/market` | 行情解析和调度 | `python tests/market/run.py` |
| `tests/portfolio` | 持仓汇总 | `python tests/portfolio/run.py` |
| `tests/network` | 配网和联网 | `python tests/network/run.py` |
| `tests/lookup` | 证券搜索 | `python tests/lookup/run.py` |
| `tests/portal` | 手机管理页 | `node --test tests/portal/test_portal.cjs` |
| `tests/ui` | 用真实的 LVGL 渲染界面 | `python tests/ui/run.py`，需要 CMake、Ninja 和 C 编译器 |
| `tests/device` | 板上测试和性能测量，按原板编写 | 构建时打开 `ASHARE_DEVICE_TEST` 或 `ASHARE_DEVICE_BENCH` |

`python tests/ui/run.py --frames <目录>` 可以导出 480×480 的 PPM 图片，不接板子就能看到界面。

## 上游自己的文档

- `docs/A股看板-方案.md`、`docs/A股看板-持仓方案.md`、`docs/持仓开发交接.md`
- `docs/原型/`：可交互的 HTML 原型和固件实绘截图
