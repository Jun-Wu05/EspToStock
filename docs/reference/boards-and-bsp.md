# 参考数据：开发板和板级支持包

> 2026-12-10 查证。来源是微雪文档、微雪商城页面、乐鑫组件仓库和微雪支持包的源码。价格是搜索结果里的页面快照。标“未核实”的内容没有验证过。

## 先解释几个词

- **板级支持包（BSP）**：微雪为每块板子发布的软件包，替你完成屏幕、触摸、背光这些底层初始化。在 `main/idf_component.yml` 里写上名字和版本，编译时会自动下载。
- **LVGL**：画界面用的开源图形库。
- **粘合层**：把 LVGL 和屏幕驱动连起来，并提供加锁的一层代码。

## 候选开发板

| 型号 | 屏幕 | 六轴传感器 | 价格 |
|---|---|---|---|
| ESP32-S3-Touch-AMOLED-2.16（原板） | 2.16 寸 480×480 AMOLED | QMI8658 | 179.78 元；29.99–31.99 美元 |
| ESP32-S3-Touch-LCD-4B | 4 寸 480×480 IPS | QMI8658 | 约 199 元；33.99 美元 |
| ESP32-S3-Touch-LCD-4（带触摸的版本） | 4 寸 480×480 IPS | 无 | 约 149–169 元；25.99–32.99 美元 |
| ESP32-S3-Touch-LCD-3.5B | 3.5 寸 320×480 IPS | 未查 | 149.48 元 |
| ESP32-S3-Touch-LCD-4.3C | 4.3 寸 800×480 IPS | 无 | 39.99–47.99 美元 |
| ESP32-S3-Touch-LCD-4.3B | 4.3 寸 800×480 IPS | 无 | 36.99–43.99 美元 |
| ESP32-S3-Touch-LCD-4.3 | 4.3 寸 800×480 IPS | 无 | 27.99–32.99 美元 |
| ESP32-S3-Touch-LCD-7 | 7 寸 800×480 IPS | 无 | 31.99–36.99 美元 |
| ESP32-P4-WIFI6-Touch-LCD-7B | 7 寸 1024×600 IPS | 文档未列出 | 没有查到 |
| 斑梨电子 4 寸 480×480 | 4 寸 480×480 | 未查 | 146.45 元 |

除了 P4 7B，表里的板子都是 ESP32-S3、16MB Flash、8MB PSRAM。P4 7B 是 ESP32-P4，32MB Flash 和 32MB PSRAM，Wi-Fi 经 ESP32-C6 协处理器。

价格说明：人民币价格来自淘宝和微雪中文站的搜索结果快照（2026 年 9 月到 12 月），美元价格来自微雪海外商城页（2026-12-10），都会变动。Touch-LCD-4 的美元价格区间里，低的一端是不带触摸的版本。

## 为什么只推荐两块 4 寸板

- 分辨率和原板相同，都是 480×480，界面不用改。
- 芯片相同，联网、存储、交易日历这些代码不用动。
- 微雪为它们发布了官方板级支持包。

其他候选的问题：

| 候选 | 问题 |
|---|---|
| 3.5B | 分辨率 320×480，比原板还低，界面要整个重做；没有官方支持包 |
| 4.3、4.3B、4.3C、7 | 800×480 宽屏，界面要重新排版；没有六轴传感器；4.3 和 4.3B 没有官方支持包，4.3C 有 |
| P4 7B | 换了芯片，ESP-IDF 和 LVGL 的版本要升级；Wi-Fi 经协处理器，配网热点的成熟度不如 ESP32-S3；界面要重新排版 |
| 斑梨电子 4 寸 | 和微雪 Touch-LCD-4 价格接近，但没有官方支持包 |

## 两块 4 寸板的细节

| | ESP32-S3-Touch-LCD-4B | ESP32-S3-Touch-LCD-4 |
|---|---|---|
| 屏幕驱动 | ST7701，16 位 RGB 并口 | ST7701（依据支持包的依赖），16 位 RGB 并口 |
| 触摸 | GT911 | GT911 |
| 主控 | ESP32-S3R8，模组 ESP32-S3-WROOM-1-N16R8 | ESP32-S3-WROOM-1-N16R8 |
| 实时时钟 | PCF85063 | PCF85063，I2C 地址 0x51 |
| 六轴传感器 | QMI8658 | 无 |
| 电源管理 | AXP2101 | V1–V3：SW6106；V4.0：由 CH32V003 读电池电压 |
| IO 扩展 | TCA9554 | V4.0：CH32V003，I2C 地址 0x24；V3.0：TCA9554 |
| 实体按键 | PWR、BOOT | BOOT、RESET、BAT_PWR（电源开关） |
| USB 口 | 两个 Type-C：`USB TO UART` 和 `ESP32-S3 USB` | 一个 USB Type-C |
| 电池接口 | PH2.0 | PH2.0 |
| 背光控制 | ESP32 的 GPIO4 | 经 CH32V003，PWM 范围 0–255 |
| 硬件版本 | 文档只提到 V1.0，是否还有别的版本未核实 | V3.0 和 V4.0 |
| 熄屏后怎么唤醒 | PWR 短按 | 没有 PWR 键，要改成触摸唤醒 |
| 官方示例仓库 | `waveshareteam/ESP32-S3-Touch-LCD-4B` | `waveshareteam/ESP32-S3-Touch-LCD-4` |
| 文档 | <https://docs.waveshare.net/ESP32-S3-Touch-LCD-4B/> | <https://docs.waveshare.net/ESP32-S3-Touch-LCD-4/> |

Touch-LCD-4 的 USB 转串口驱动芯片型号没有查到。板子插上电脑后如果设备管理器里没有出现新的 COM 口，就需要装驱动。

## 板级支持包

都发布在乐鑫组件仓库的 `waveshare` 名下。源码在 <https://github.com/waveshareteam/Waveshare-ESP32-components>，分支 `master`，目录是 `bsp/<名字>/`。

| 支持包 | 最新版本和日期 | 要求 | 粘合层 | 对应的板子 |
|---|---|---|---|---|
| `waveshare/esp32_s3_touch_amoled_2_16` | 2.0.2，2026-12-04 | IDF 5.5.5 及以上 | `esp_lv_adapter` 0.8.0 及以上 | 原板。上游固定用 2.0.1（2026-07-04，`esp_lv_adapter` 0.6，IDF 5.5 及以上） |
| `waveshare/esp32_s3_touch_lcd_4b` | 2.0.0，2026-06-18 | IDF 5.3 及以上，LVGL 8 或 9 | `esp_lvgl_port` 2.x | Touch-LCD-4B |
| `waveshare/esp32_s3_touch_lcd_4` | 3.0.0，2026-06-18 | IDF 5.3 及以上，LVGL 8 或 9 | `esp_lvgl_port` 2.x | Touch-LCD-4 V4.0 用 2.x；V3.0 用 1.1.0 |
| `waveshare/esp32_s3_touch_lcd_4_3c` | 3.0.2，2026-12-04 | IDF 5.5.5 及以上，LVGL 9.4 | `esp_lv_adapter` 0.8.0 及以上 | Touch-LCD-4.3C |
| `waveshare/esp32_p4_wifi6_touch_lcd_7b` | 3.0.2，2026-12-04 | IDF 5.5.5 及以上，LVGL 9.5 | `esp_lv_adapter` 0.8.0 及以上 | P4 7B |

补充：

- 2026-12-10 这一天，`waveshare` 名下一共发布了 57 个组件。带屏的板级支持包里没有 3.5B、4.3、4.3B、5、7 和 7B。
- Touch-LCD-4 支持包自带的版本对照表写的是：V4.0 对应 2.x，V3.0 对应 1.1.0。
- 4B 支持包自带的版本对照表写的是 V1.0 对应 1.x，但最新发布是 2.0.0。这张表可能没有更新，未核实。
- Touch-LCD-4 的官方示例仓库用 ESP-IDF v5.5.5 和 v6.0.2 做持续集成构建。
- `espressif/esp_lvgl_port` 最新是 2.9.3（2026-12-08），依赖只有 IDF 5.2 及以上、LVGL 8 或 9。它和 `esp_lv_adapter` 是两套不同的接口。

## 接口对照

左边是上游现在用的，右边是两块 4 寸板的支持包提供的。

| 用途 | 原板支持包 2.0.1 | 4B 和 Touch-LCD-4 的支持包 |
|---|---|---|
| 创建屏幕面板 | `bsp_display_new(config, &panel, &io)` | 相同 |
| 创建触摸设备 | `bsp_touch_new(const bsp_display_cfg_t *, &touch)` | `bsp_touch_new(const bsp_touch_config_t *, &touch)` |
| 旋转 | `bsp_display_rotation_set(角度)`，在屏幕面板里完成 | `bsp_display_rotate(disp, 角度)`，由 LVGL 用软件完成 |
| 亮度 | 屏幕驱动芯片的命令 `esp_lcd_panel_co5300_set_brightness(panel, 百分比)` | `bsp_display_brightness_set(百分比)`，控制背光 |
| 背光开关 | 没有单独的接口 | `bsp_display_backlight_on()` 和 `bsp_display_backlight_off()` |
| 屏幕开和关 | `esp_lcd_panel_disp_on_off(panel, on)` | 熄屏时用背光开关更稳妥 |
| LVGL 加锁和解锁 | `esp_lv_adapter_lock(ms)` 和 `esp_lv_adapter_unlock()` | `bsp_display_lock(ms)` 和 `bsp_display_unlock()` |
| 暂停和恢复 LVGL 任务 | `esp_lv_adapter_pause(ms)` 和 `esp_lv_adapter_resume()` | 没有读到对应的接口，未核实 |
| 高层一键启动 | `bsp_display_start_with_config(cfg)` | 同名，但配置结构体的内容不同 |
| 分辨率宏 | `BSP_LCD_H_RES`、`BSP_LCD_V_RES`，都是 480 | 相同 |
| 色深 | `BSP_LCD_BITS_PER_PIXEL` 为 16 | 相同 |
| 背光引脚 | 无，`GPIO_NUM_NC` | 4B：GPIO4；Touch-LCD-4：无，经 CH32V003 |

说明：

- `bsp_display_rotation_set` 在上游代码里被调用，位置是 `main/board_display.c:45`。它在原板支持包的哪个头文件里声明，没有查。
- `esp_lcd_panel_disp_on_off` 对 RGB 面板是否有效，没有核实。
- 两块 4 寸板上 GPIO18 都是 LCD 数据线：4B 是 `BSP_LCD_DATA7`，Touch-LCD-4 是 `BSP_LCD_DATA14`。所以 GPIO18 不能再当按键。

## 电池

两块板的电池都是整块可插拔的 3.7V 锂聚合物电池包（带插头插在板上的插座里），不是焊死的，也不是遥控器式的标准干电池。日常通过 USB 线充电；充放电循环寿命一般几百次，到头后买同规格的电池包整块更换。

| 板 | 电池插头 | 换电池时 |
|---|---|---|
| ESP32-S3-Touch-LCD-4B | PH2.0 两针 | 电池在外壳内，要打开后盖；外壳总厚 14 毫米，电池厚度要放得下 |
| ESP32-S3-Touch-AMOLED-2.16（原板） | MX1.25 两针 | 官方可选的 1000mAh 电池装在外壳内，外壳背面四颗螺丝 |

购买或更换时的要求：电压 3.7V、插头型号一致、线序（正负极方向）一致、大小能放进外壳。插反可能损坏板子。原板的电池可以直接买微雪官方的同款，插头和尺寸都不用操心。

## 来源

- 微雪项目页：<https://hub.waveshare.net/projects/WS-VH8QX6PB>
- 原板文档：<https://docs.waveshare.net/ESP32-S3-Touch-AMOLED-2.16>
- 4B 文档和商城页：<https://docs.waveshare.net/ESP32-S3-Touch-LCD-4B/>、<https://www.waveshare.net/shop/ESP32-S3-Touch-LCD-4B.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-4b.htm>
- Touch-LCD-4 文档和商城页：<https://docs.waveshare.net/ESP32-S3-Touch-LCD-4/>、<https://www.waveshare.net/shop/ESP32-S3-Touch-LCD-4.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-4.htm>
- Touch-LCD-4 官方示例仓库：<https://github.com/waveshareteam/ESP32-S3-Touch-LCD-4>
- 4B 官方示例仓库：<https://github.com/waveshareteam/ESP32-S3-Touch-LCD-4B>
- 3.5B、4.3、4.3B、4.3C、7 的商城页：<https://www.waveshare.net/shop/ESP32-S3-Touch-LCD-3.5B.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-4.3.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-4.3b.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-4.3c.htm>、<https://www.waveshare.com/esp32-s3-touch-lcd-7.htm>
- P4 7B 文档：<https://docs.waveshare.net/ESP32-P4-WIFI6-Touch-LCD-7B/>
- 斑梨电子 4 寸板：<https://spotpear.cn/shop/ESP32-S3N16R8-4inch-LCD-Captive-TouchScreen-Display-LVGL-HMI-480x480-TVBOX.html>
- 微雪支持包源码：<https://github.com/waveshareteam/Waveshare-ESP32-components>
- 乐鑫组件仓库里的微雪组件列表：<https://components.espressif.com/api/components?namespace=waveshare>
- 原板支持包：<https://components.espressif.com/components/waveshare/esp32_s3_touch_amoled_2_16>
- 4B 支持包：<https://components.espressif.com/components/waveshare/esp32_s3_touch_lcd_4b>
- Touch-LCD-4 支持包：<https://components.espressif.com/components/waveshare/esp32_s3_touch_lcd_4>
