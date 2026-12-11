# 移植到 4 寸 480×480 开发板：方案

> 写于 2026-12-10。当时没有开发板、没有安装 ESP-IDF，也没有做过任何实机验证。本文件是计划，不是已经完成的事。
>
> **状态更新（2026-12-10）：已决定先用原板 ESP32-S3-Touch-AMOLED-2.16（见 `../adr/0001-use-original-board.md`）。本方案的移植部分（阶段 2–4）搁置备查；在原板上做拓展时，只需阶段 0–1。**

## 目标

让上游固件在 4 寸 480×480 开发板上运行，界面不重新排版，功能尽量一个不少：

- 交易时钟、大盘（指数行情和板块热力）、自选、持仓
- 证券详情：分时、日周月 K 线、五档盘口
- 手机配网和手机管理页
- 设置：亮度、熄屏、刷新间隔、涨跌颜色等

## 为什么选 4 寸 480×480

上游界面是按 480×480 方形屏、用绝对坐标排版的（见 `../reference/source-project.md`）。4 寸 480×480 板的像素数和屏幕形状完全相同，界面一行都不用改，画面整体放大约 1.85 倍。换成 800×480 或 1024×600 的宽屏就要重新排版，工作量会大很多。

## 待定决策

### 1. 买哪块板

| | ESP32-S3-Touch-LCD-4B | ESP32-S3-Touch-LCD-4（要带触摸的版本） |
|---|---|---|
| 淘宝参考价 | 约 199 元 | 约 149–169 元 |
| 屏幕、芯片、内存 | 4 寸 480×480，ESP32-S3，16MB Flash，8MB PSRAM | 完全相同 |
| 重力旋转、换边选页 | 支持，板载六轴传感器 | 不支持 |
| 电量百分比 | 支持 | 不支持 |
| 熄屏后怎么唤醒 | PWR 键 | 没有 PWR 键，要改成触摸唤醒 |
| 硬件版本 | 文档只提到 V1.0 | 有 V3.0 和 V4.0，板级支持包不通用 |

两块板的显示层移植完全相同，差别只在“阶段 3”。

推荐：重力旋转、换边选页、电量百分比这三项都要，买 4B；可以放弃，买 Touch-LCD-4。

**已决定（2026-12-10，见 `../adr/0001-use-original-board.md`）：买原板 ESP32-S3-Touch-AMOLED-2.16，移植搁置，本表和下文保留作研究记录。**

### 2. 仓库的许可证

现在只有文档。导入上游源码后，固件部分必须按 GPL-3.0 发布。仓库整体用什么许可证，等导入源码时再定。

### 决定之后

把结论写进本文件，并在 `docs/adr/` 新建一份决策记录，编号从 `0001` 开始。

## 后续拓展（移植完成后再做）

这两项已记录为 GitHub issue，阶段 5 的功能验证完成之后再开工：

1. [#1](https://github.com/Jun-Wu05/EspToStock/issues/1) A 股涨跌幅前十榜单。数据源已实测可用（东方财富排行接口），主要是加一个榜单页。
2. [#2](https://github.com/Jun-Wu05/EspToStock/issues/2) 港股和美股行情。数据源已实测可用（腾讯行情接口），改动面较大：代码格式、解析、交易时段、币种和小数位。

## 仓库结构（计划）

```
EspToStock/
├── AGENTS.md
├── README.md
├── docs/
│   ├── agents/          技能配置
│   ├── adr/             决策记录（需要时再建）
│   ├── plans/           方案
│   └── reference/       参考数据
└── firmware/            移植后的固件源码（阶段 1 导入）
```

固件源码放在 `firmware/`，是上游源码在固定提交号上的一份拷贝，不带上游的 `.git`。不用子模块，因为克隆时容易漏掉。

## 步骤

每个阶段都写了“做什么”和“怎么确认完成”。阶段 2 和阶段 3 需要一边编译一边改，这里没有写具体代码；到那一步时，建议用 `writing-plans` 技能把它们拆成带完整代码的小步骤。

### 阶段 0：准备新电脑

做什么

1. 安装 Git 和 VS Code。
2. 在 VS Code 的扩展里搜索 `ESP-IDF`，安装 Espressif 出品的那个。按 `F1`，运行 `ESP-IDF: Configure ESP-IDF Extension`，选 `EXPRESS`，版本选 `v5.5.3`。
3. 磁盘至少留 10 GB 给工具和编译产物。
4. 把本仓库克隆到一个短路径，例如 `C:\esp\EspToStock`。Windows 上路径太长会让编译失败。

怎么确认完成

在 VS Code 的 ESP-IDF 终端里运行 `idf.py --version`，输出里包含 `v5.5.3`。

### 阶段 1：导入源码，原样编译一次

做什么

在仓库根目录的 PowerShell 里执行：

```powershell
git clone https://github.com/Hunter-Han-SF/ESP32-S3-Touch-AMOLED-A-TradingView.git ..\upstream-tmp
git -C ..\upstream-tmp checkout be065094c01bd5cc5be1e4e8764dbc07cb249605
robocopy ..\upstream-tmp firmware /E /XD .git
git add firmware
git commit -m "chore: 导入上游固件源码 (Hunter-Han-SF @ be06509)"
```

然后不做任何修改，直接编译：

```powershell
cd firmware
idf.py build
```

此时目标仍是 2.16 寸原板，不接板子。这一步只是为了确认工具链能用。

怎么确认完成

编译成功，出现 `firmware/build/ashare_dashboard.bin`。首次编译会联网下载依赖组件，可能要十几分钟。

说明

- 上游的 `.gitignore` 已经排除了 `build/`、`managed_components/`、`sdkconfig`，这些不会入库。
- 提交号 `be06509` 的来历见 `../reference/source-project.md`。

### 阶段 2：换板级支持包，改显示层

做什么

1. 替换依赖（`firmware/main/idf_component.yml` 第 4 行）：
   - 4B：`waveshare/esp32_s3_touch_lcd_4b: "2.0.0"`
   - Touch-LCD-4 V4.0：`waveshare/esp32_s3_touch_lcd_4: "3.0.0"`
   - Touch-LCD-4 V3.0：`waveshare/esp32_s3_touch_lcd_4` 的 1.x 版本（未核实，以支持包自带的版本对照表为准）
2. 删除只有原板才需要的部分：
   - `firmware/main/CMakeLists.txt` 第 8 行的 `espressif__esp_lcd_co5300`
   - `firmware/CMakeLists.txt` 第 19–25 行的 80MHz QSPI 试验，以及 `firmware/main/board_display.c` 和 `board_display.h` 里对应的 `ASHARE_LCD_80MHZ` 代码
   - `board_display.c` 里的 `draw_dma_strip` 和 `round_panel_area`
3. 重写 `board_display.c` 里和屏幕打交道的函数。新旧接口的对照表见 `../reference/boards-and-bsp.md`：
   - 亮度：`set_brightness`
   - 熄屏和唤醒：`dash_board_screen`
   - 旋转：`apply_orientation`
   - 触摸：`read_touch` 和 `board_display_attach`
   - 启动：`board_display_start`
4. 衔接 LVGL 的粘合层。上游直接调用 `esp_lv_adapter`，两块 4 寸板的支持包用的是 `esp_lvgl_port` v2。先试下面第一种，编译不过再换第二种：
   - 保留 `esp_lv_adapter`：只从支持包里取面板、触摸、背光这几个底层函数（`bsp_display_new`、`bsp_touch_new`、`bsp_display_brightness_set`、`bsp_display_backlight_on` 和 `bsp_display_backlight_off`），`board.c` 几乎不用动。
   - 全部改用 `esp_lvgl_port`：`board.c` 里的 `esp_lv_adapter_lock`、`esp_lv_adapter_pause`、`esp_lv_adapter_resume`，以及 `ui.c` 里 6 处加锁和解锁都要换。
5. 删除旧的 `firmware/sdkconfig` 和 `firmware/dependencies.lock`，重新配置后再编译。新支持包的配置选项（例如 RGB 缓冲高度）要在 `sdkconfig.defaults` 里补上，选项名看支持包的 `Kconfig` 文件（未核实）。

怎么确认完成

`idf.py build` 通过，并且 `idf.py size` 显示应用小于 8MB 的应用分区。

### 阶段 3：按键和外设

两块板都要做的

- 上游把 GPIO18 当作翻页键（`firmware/main/board.c` 第 268 行），而两块 4 寸板的 GPIO18 都是 LCD 数据线。按键表只保留 BOOT（GPIO0）。
- 翻页改走触摸：点底栏或左右滑动，上游已经实现。
- 加上触摸唤醒：上游熄屏后只认 PWR 键，触摸不能唤醒屏幕。改成熄屏时检测到触摸按下，就当作按了 PWR 键。4B 也加上，作为 PWR 键不可用时的退路。
- `firmware/tests/device/` 下的板上测试是按原板写的，会替换 GPIO18，要先禁用或改写。

只有 4B 需要做的

- 保留 AXP2101（电量和 PWR 短按）和 QMI8658（重力）的驱动，它们在 `board.c` 里，直接读写 I2C 寄存器。
- 上电后看串口日志。出现 `QMI8658 unavailable` 说明六轴传感器不在支持包初始化的那条 I2C 总线上，需要单独初始化。

只有 Touch-LCD-4 需要做的

- 删除 AXP2101 和 QMI8658 的驱动。电量读不到时，界面会显示“USB 供电”。
- 设置里的“摆放模式”固定为“固定方向”。
- 背光由板上的 CH32V003 辅助控制器控制，不在 ESP32 的引脚上，只能通过支持包的 `bsp_display_brightness_set` 调节。

怎么确认完成

`idf.py build` 通过。

### 阶段 4：首次上板

做什么

1. 用数据线连接。4B 插标着 `USB TO UART` 的口；Touch-LCD-4 插它的 USB Type-C 口。
2. 打开 Windows 的设备管理器，确认“端口”里出现了新的 COM 口。没有出现，就是缺 USB 转串口驱动。
3. 烧录并查看日志：`idf.py -p COMx flash monitor`，把 `COMx` 换成实际的口号。
4. 看屏幕，把现象告诉 AI 助手，最好拍照。

如果屏幕不亮

先编译并烧录微雪官方的 LVGL 示例，确认板子和工具链没问题，再回头查移植的代码：

- Touch-LCD-4：`waveshareteam/ESP32-S3-Touch-LCD-4` 仓库的 `examples/esp-idf/07_lvgl_demo_v9`
- 4B：`waveshareteam/ESP32-S3-Touch-LCD-4B` 仓库里的示例

### 阶段 5：功能验证

| 功能 | 怎么验证 |
|---|---|
| 屏幕和触摸 | 时钟页正常显示，点底栏能切页 |
| 亮度和熄屏 | 设置里调亮度有变化；静置后自动熄屏，触摸后恢复 |
| 配网 | 手机能搜到 `A-Board-…` 热点，扫码后能打开管理页 |
| 自选 | 搜索“茅台”并加入，板上出现这一行 |
| 持仓 | 录入数量和成本价后，总览里的盈亏正确 |
| 详情 | 分时、日周月 K 线、五档盘口都能显示，长按能查价 |
| 配置保留 | 断电重启后 Wi-Fi、自选、持仓还在 |
| 数据源切换 | 设置里切换腾讯和新浪，行情正常 |
| 电量百分比（仅 4B） | 只用电池供电时显示百分比 |
| 重力旋转（仅 4B） | 转动板子，画面跟着转 |

### 阶段 6：收尾

- 运行上游自带的主机测试，确认没有改坏逻辑。`tests/board`、`tests/store`、`tests/calendar`、`tests/market`、`tests/portfolio`、`tests/network`、`tests/lookup` 各自的 `run.py`；`tests/ui` 需要 CMake、Ninja 和 C 编译器。
- 保留 `LICENSE`（GPL-3.0）和字体的 OFL 声明。发布固件时，必须同时公开源码。
- 更新 `README.md`，写上新板子的构建和烧录方法。

## 风险和未核实项

1. **整条路线没有人实机跑过。** 第一版很可能点不亮，需要几轮来回。
2. **两套 LVGL 粘合层怎么衔接没有验证。** `esp_lvgl_port` v2 和 `esp_lv_adapter` 能否在同一工程里共存，要实际编译一次才知道。
3. **4B 的六轴传感器和电源管理芯片接在哪条 I2C 总线上没有核实。** 六轴探测不到时，上游会自动降级成“仅手动方向”。电源管理芯片探测不到时，电量和 PWR 唤醒都会失效，所以触摸唤醒要一起做。
4. **LCD 上的旋转靠软件实现，流畅度未知。** 4B 的重力旋转依赖它。
5. **少一个实体按键。** 翻页键所在的 GPIO18 被 LCD 占用，改用触摸。
6. **IPS 屏和 AMOLED 不同。** 纯黑背景不再省电，对比度也会低一些。
7. **价格是 2026 年 9 月到 12 月的搜索结果快照。** 下单前以页面为准。
8. **Touch-LCD-4 的硬件版本要先确认。** V3.0 和 V4.0 的支持包不通用。

## 交接说明

接手时先向用户确认三件事：

1. 买的是哪块板。Touch-LCD-4 还要确认板上的硬件版本号。
2. 板子到手了没有。
3. 新电脑上 ESP-IDF 装好了没有。

然后从“阶段 0”或“阶段 1”开始。所有已知事实都在 `docs/reference/` 里，不用重新调查上游源码。

建议使用的技能：

- `writing-plans`：进入阶段 2 之前，把它拆成带完整代码的小步骤。
- `tdd`、`implement`：按步骤改代码。
- `diagnosing-bugs`：板子表现不符合预期时。
- `to-tickets`：想把阶段拆成 GitHub issue 时。
