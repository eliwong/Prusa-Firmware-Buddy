# 《自制 xBuddy 板刷官方固件：能力边界》

标清日期：2026-12-03。背景：自制 MK4 / CORE One 主控板（xBuddy），主 MCU 仍用 STM32F427ZIT6，可换部分便宜器件；目标是刷 Prusa 官方编译好的 `.bbf`，可放弃 PrusaLink / Prusa Connect。LoveBoard 是挤出机从板，不是这套 OTP/引导的主体。

# 能做到什么程度

- 主控继续用 `STM32F427ZIT6`（LQFP144），官方 Buddy 固件对 xBuddy 默认就是这颗 MCU，不改主控时固件改动最小。
- 自己从 [Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy) 编译固件（含 MK4、CORE One、XL 等当前公开源码的机型）。
- 构建时下载官方已编译的 `bootloader.bin`，按 `boot` / `noboot` 预设合并进固件。Bootloader 源码未公开，但这份二进制可以用。
- 对照官方固件源码里 OTP 的解析结构（`src/common/otp.cpp` 及相关头文件，v0–v5），自行编写 STM32 内部 OTP：板本、时间戳、序列号、MAC、BOM ID、DataMatrix 等。这些是读格式公开，可以照着写。
- 编译时打开 `ALLOW_MISSING_OTP`，让自制固件在 OTP 为空时不直接蓝屏（这算自制固件，不是官方发布包）。
- 放弃 PrusaLink / Prusa Connect 后，仍可以使用本机打印功能（前提是固件能开机）。
- 以太网、Wi-Fi 模组在电路上可以工作；网络身份（MAC、序列号）官方固件从 OTP 读取。
- 空片或产线可用 SWD 先烧 bootloader 和 OTP；有官方 bootloader 后，才能走 U 盘刷 `.bbf` 这条官方路径。

# 待验证

- 按源码格式写好 OTP（板本、BOM ID 与实际硬件一致，序列号和 MAC 用自己的，不冒充原厂编号），再合并并烧入官方 `bootloader.bin` 之后，能否真正用 U 盘刷进官方发布的 `.bbf`、完整过签名校验并正常开机。这一点尚未在自制板上实测，不能当成已经具备。
- 自制板若缺少或改了 Security 封条（签名校验的硬件开关），官方 bootloader 对官方包 / 自签名包的具体表现。
- 替换为便宜元件后，BOM ID 应选官方哪个值才能让驱动、保护和电源路径都跑对；写错并锁定 OTP 后无法改。
- `STM32F437ZIT6` 等同封装近亲型号能否不改固件直接跑官方包（建议仍优先原型号）。
- 自定义 MAC / 序列号后，本地以太网与 Wi-Fi 能否在官方固件下正常起网（不依赖 Connect）。
- 自制 LoveBoard / 其它从板的 1-Wire 身份芯片（如 AT21CS11）与主控配对时，官方固件会不会另有识别或限制。
- 官方源码与刚发布的 `.bbf` 偶尔会有短暂滞后，影响的是自编能否跟到同一版，不是 OTP 格式本身。

# 肯定不行

- 不写 STM32 内部 OTP、也不开 `ALLOW_MISSING_OTP`，直接刷官方 `.bbf`：官方固件默认会因空 OTP 蓝屏。
- 只放弃 PrusaLink / Prusa Connect，就希望绕过 OTP 或签名校验：这两项在开机阶段就会检查，和云服务无关。
- 没有官方 bootloader，又想像原厂机一样用 U 盘刷官方已签名的 `.bbf`。
- 把 LoveBoard 上的 AT21CS11（1-Wire）当成 OTP 或刷 xBuddy 固件的入口：官方校验的是主控 STM32 内部 OTP；刷主控固件走 bootloader / SWD，不是这颗从板芯片。
- 换主控系列（如换到 STM32H7、G0 或不同封装）后不改固件，直接跑官方 MK4 / CORE One 包。
- 寄望有一份官方公开的 OTP 产线烧录工具或写入说明书：源码只公开读解析，没有现成的官方写入工具。
- OTP 写错并锁定后再改：STM32 OTP 是一次性的。
- 用冒充的原厂序列号去注册 Prusa Connect：不要做；本方案已放弃云服务。
- 把「知道要写 OTP、可以合并 bootloader」等同于「已经能稳定刷官方包」：前提清楚，实板验证尚未做。

## 来源要点

- https://github.com/prusa3d/Prusa-Firmware-Buddy
- `ProjectOptions.cmake`（xBuddy 默认 MCU `STM32F427ZI`，`ALLOW_MISSING_OTP` 默认关）
- `src/common/otp.cpp`、`otp.hpp`
- https://help.prusa3d.com/article/flashing-custom-firmware-core-one-l-core-one-mk4-s-mk3-9-s-mk3-5-s_814967
