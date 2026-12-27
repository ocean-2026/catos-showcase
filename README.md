# CatOS Showcase

CatOS 是一个面向 **i386（32 位）freestanding** 环境的自研教学 / 演示操作系统：包含一个自写的
内核（中断、分页、任务调度、文件系统、网络栈、图形与 TUI 前端等）以及一组以独立用户态镜像
（CE）运行的用户程序。本仓是 CatOS 的**对外展示仓**：只收录经过许可审计、确认自研的
源码与少量运行截图 / 标识素材，用于浏览代码与展示界面。

> 本仓**不提供独立构建链**：不含交叉工具链、构建 / 打包脚本、引导加载程序、预编译二进制、
> 第三方组件源码、字体资产与根证书表。完整可构建源码、构建脚本、三方组件与门禁产物均在主仓；
> 本仓与主仓的对应路径保持平铺镜像。

## 目录结构

```
catos-showcase/
├── README.md            本说明
├── LICENSE              Apache-2.0 全文（自研主体，Copyright 2026 ocean-2026）
├── NOTICE.md            第三方 / 既存组件归属声明（九类，均未纳入本仓）
├── MANIFEST.md          逐文件纳入 / 排除清单与裁定依据
├── assets/              标识素材
│   ├── CatOS_Logo_256.png
│   └── CatOS_Logo_512.png
├── screenshots/         运行截图（VGA 文本模式 shell / CE 演示）
├── include/cc_std/      自研 freestanding 最小桩头与运行时
├── kernel_v25/include/  内核 ABI / 接口头
├── kernel_v25/src/      内核自研模块（含 GUI 前端）
└── kernel_v25/extapp/   CE 用户态应用与自研探针 / 回归程序
```

## 截图

| 截图 | 说明 |
|---|---|
| `screenshots/r1_shell_ready.png` | 启动后的 shell 横幅与提示符 |
| `screenshots/r2_node_demo.png` | 内置 node 子集演示 |
| `screenshots/r3_node_testjs.png` | 运行 `/BIN/TEST.JS` |
| `screenshots/r4_test_ab.png` | CE 应用与分配 / 文件回环演示 |
| `screenshots/r7_node_after_reboot.png` | 重启后 node 脚本运行 |
| `screenshots/r8_hello_after_reboot.png` | 重启后 hello CE 运行 |

标识：`assets/CatOS_Logo_256.png`、`assets/CatOS_Logo_512.png`。

## 许可

- 本仓内自研源码以 **Apache License 2.0** 发布，版权行 `Copyright 2026 ocean-2026`，
  全文见 [`LICENSE`](LICENSE)。
- 第三方与既存组件的归属、原许可与未纳入口径见 [`NOTICE.md`](NOTICE.md)。
- 逐文件的许可依据与头注要点见 [`MANIFEST.md`](MANIFEST.md)。

## 第三方归属摘要

下列 9 类组件**未收录进本展示仓**（源码 / 二进制 / 字体 / 根证书均不在本目录）：
GNU GRUB（GPLv3+）、Links 2.30（GPLv2）、uECC（BSD-2）、tiny-AES-c（Unlicense / PD）、
TweetNaCl（PD）、stb_image（PD / MIT）、GNU Unifont 位图（GPLv2+ 例外 / OFL）、
IBM VGA/CP437 位图（事实 PD）、DejaVu / Liberation Sans 子集 TTF（Vera 式 / OFL）。
完整证据链与核对记录见主仓许可审计报告。

## 边界与说明

- 本仓为代码 / 界面展示用途；所列模块的完备性、性能指标与版本能力以主仓与发行物为准，
  本 README 不作性能或版本承诺。
- 目录内的探针 / 回归程序为自研测试用途，仅作为代码可见性一并收录；其行为不构成产品功能声明。
- 本展示仓为代码 / 界面快照，不随主仓逐次自动同步；纳入 / 排除的逐项裁定见 `MANIFEST.md`。
