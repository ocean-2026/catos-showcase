CatOS Showcase 第三方与既存组件归属声明（NOTICE）

本展示仓（catos-showcase）的自研主体采用 Apache License 2.0（见 `LICENSE`），版权行 `Copyright 2026 ocean-2026`。下列 **9 类** 第三方 / 既存组件保留各自原许可，**均未纳入本展示仓**（其源码 / 二进制 / 字体 / 根证书不在本仓目录内）；完整归属、位置与证据链见主仓许可审计报告 `artifacts/review/v298-license/REPORT.md` 与主仓 `legal/NOTICE`。

| # | 组件 | 原始许可 | 说明 | 是否纳入本展示仓 |
|---|---|---|---|---|
| 1 | GNU GRUB 2.06 / Super Grub2 Disk 2.06s4 | GPLv3-or-later | 独立引导程序，未链接进内核；随交付 ISO 引导层分发 | 否 |
| 2 | Links 2.30 无头浏览器 | GPLv2 | 上游源码按需抓取不入库；仓内仅有预编译 ELF 探针/ fallback 二进制，均不在本仓 | 否 |
| 3 | uECC（Kenneth MacKay, 2014/2015） | BSD 2-Clause | 位于 `src/third_party/uecc/`，第三方 ECC 实现 | 否 |
| 4 | tiny-AES-c（kokke） | public domain / Unlicense | 位于 `src/third_party/tiny-aes/`，第三方 AES 实现 | 否 |
| 5 | TweetNaCl（tweetnacl.cr.yp.to, 20140427） | public domain | X25519/Ed25519/SHA-512 曲线段，混于 `crypto.c` | 否 |
| 6 | stb_image（Sean Barrett, 2017） | public domain / MIT 双选 | 参考留存，全仓未接线实现 | 否 |
| 7 | GNU Unifont 16.0.01 GB2312 子集位图 | GPLv2+ 字体嵌入例外 / SIL OFL 1.1 双选 | 内嵌汉字位图 `font_hz.inc` | 否 |
| 8 | IBM VGA / CP437 8×16 位图 | 事实公有领域（输入脚本 GPL-2.0 隔离口径见报告 GAP-2） | ASCII 字模 `font_ascii.inc` | 否 |
| 9 | DejaVu / Liberation Sans 子集 TTF | Bitstream Vera 式许可 / SIL OFL 1.1 | 子集字体资产，未编入镜像；许可全文在主仓 `legal/` | 否 |

补充说明：本展示仓内如出现对上述组件的文字注释（例如砍项记录、设计参考说明），仅为自研源码内的背景注释，不代表对应第三方代码或二进制被收录。