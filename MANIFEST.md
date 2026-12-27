# CatOS Showcase — 文件清单与许可裁定（MANIFEST）

- 基线主仓 main HEAD：`fd1b4a635e65767f0c13637e38d9f3a2b913fa59`
- 本清单由本地 staging 扫描生成：逐文件读取头注，记录版权/许可依据与头注要点；第三方来源、许可不明或内嵌二进制/数据大表的文件不纳入。
- 统计：纳入源码 **301** 个（`.c/.h/.cc`）；排除项见 §2；截图 6 张、logo 2 张；总文件 313。

## 1. 纳入清单

| 纳入路径 | 类别 | 版权/许可依据 | 头注要点 |
|---|---|---|---|
| `include/cc_std/cc_glib.c` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | glib-lite 定义单元；API 兼容重实现，无上游 GLib 代码拷贝 |
| `include/cc_std/cc_rt.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cc_rt.h -- CatOS 自举 cc 子集的最小 freestanding 运行时（B5-4）。 |
| `include/cc_std/errno.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | errno.h -- freestanding <errno.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/fcntl.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fcntl.h -- freestanding <fcntl.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/float.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | float.h -- freestanding <float.h> (B5 / M1b 真摄入，2026-12-19)。 |
| `include/cc_std/glib.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | GLib 兼容形状级独立重实现，未拷贝 GLib(LGPL) 代码（审计报告 §2.1） |
| `include/cc_std/glib/gstdio.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gstdio 最小桩层；无上游 GLib 代码拷贝 |
| `include/cc_std/iso646.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | iso646.h -- C89 7.12 / C99 7.19 <iso646.h>: alternative token macro aliases. |
| `include/cc_std/limits.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | limits.h -- freestanding <limits.h> 最小占位（B5 / M1a，2026-12-05）。 |
| `include/cc_std/math.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | math.h -- freestanding <math.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/signal.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | signal.h -- freestanding <signal.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/stdalign.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdalign.h -- C11 7.19 <stdalign.h>: alignment alias macros. |
| `include/cc_std/stdarg.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdarg.h -- freestanding <stdarg.h>（B5 / M1a；2026-12-24 补 gcc 兼容）。 |
| `include/cc_std/stdbool.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdbool.h -- freestanding <stdbool.h> 最小占位（B5 / M1a，2026-12-05）。 |
| `include/cc_std/stddef.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stddef.h -- freestanding <stddef.h> 最小占位（B5 / M1a，2026-12-05）。 |
| `include/cc_std/stdint.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdint.h -- freestanding <stdint.h> 最小占位（B5 / M1a，2026-12-05）。 |
| `include/cc_std/stdio.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdio.h -- freestanding <stdio.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/stdlib.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdlib.h -- freestanding <stdlib.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/stdnoreturn.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stdnoreturn.h -- C11 <stdnoreturn.h> (B5 / M1b 真摄入，2026-12-19)。 |
| `include/cc_std/string.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | string.h -- freestanding <string.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/time.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | time.h -- freestanding <time.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/unistd.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | unistd.h -- freestanding <unistd.h> 最小映射（cc 子集 v2）。 |
| `include/cc_std/wchar.h` | cc_std 最小桩头 / freestanding 运行时 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | wchar.h -- freestanding <wchar.h> 最小映射（cc 子集 v2）。 |
| `kernel_v25/extapp/adofai.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 源自 2026-11-11 内部交接 zip(game.c)，内部谱系，归 Apache-2.0 |
| `kernel_v25/extapp/allocprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | allocprobe.c -- CE probe for the per-task user heap (V-5 / P0-1). |
| `kernel_v25/extapp/bc.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bc.c - P4 package: tiny non-interactive calculator for CatOS. |
| `kernel_v25/extapp/benchrt.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | benchrt.c -- ring3 syscall round-trip probe for the light perf axis. |
| `kernel_v25/extapp/blkgen.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 仓内工具脚本 gen_blkgen_ce.py 自动生成的结构性探针 CE |
| `kernel_v25/extapp/calc.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/cap2test.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2test.c -- ring3 end-to-end probe for the cap2 decl channel ABI |
| `kernel_v25/extapp/captest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/cc.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 自研 CatOS 子集 C 编译器（编译到 CE01 镜像） |
| `kernel_v25/extapp/ce_app.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ce_app.c -- v2.49 shared CE application layer (libc.a 雏形第一步). |
| `kernel_v25/extapp/ce_app.h` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ce_app.h -- v2.49 shared CE application boilerplate (libc.a 雏形第一步). |
| `kernel_v25/extapp/cfm.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cfm.c - CatOS file manager TUI (three panes: tree / list / preview) |
| `kernel_v25/extapp/cgreet.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cgreet.c - CatOS greeting TUI (whale + block banner + scripted session) |
| `kernel_v25/extapp/charness.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | charness.c - CatOS agent-session TUI (scripted harness, streaming) |
| `kernel_v25/extapp/clangc.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | clangc.c -- route-A probe: C application compiled with the clang/ld.lld |
| `kernel_v25/extapp/clangcpp.cc` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | clangcpp.cc -- route-A probe: minimal C++ compiled with clang++/ld.lld |
| `kernel_v25/extapp/cmenu.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cmenu.c - CatOS TUI launcher (the win-demo `catos-menu` port) |
| `kernel_v25/extapp/crash.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/ctheme.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ctheme.c - CatOS theme lab (semantic token inspector) |
| `kernel_v25/extapp/ctop.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ctop.c - CatOS task manager TUI (real kernel data, CatOS semantic tokens) |
| `kernel_v25/extapp/curl.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 参考样例，非发行版 curl 实现；网络 GET 演示 CE |
| `kernel_v25/extapp/d10big.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | D10 stream acceptance app: the image itself is ~46 KiB of payload, so the |
| `kernel_v25/extapp/dektest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dektest.c -- ring3 probe for the P3 declarative GUI ABI (slots 72..76). |
| `kernel_v25/extapp/demo.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | demo.c - beginner-friendly tour of the CatOS CE API (v2.0, 25 calls). |
| `kernel_v25/extapp/dltest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dltest.c -- runtime dynamic-link demo (stage 2C block ②). |
| `kernel_v25/extapp/e3probe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | e3probe.c -- E3 regression probe: per-task syscall staging buffers. |
| `kernel_v25/extapp/fmgr_port.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | --- fmgr port: shared buffers come from ot --- */ |
| `kernel_v25/extapp/fpu.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fpu.ce - Stage 1 FPU roundtrip probe (ring3 x87 exercise). |
| `kernel_v25/extapp/fwprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fwprobe.c -- T-2026-12-05-05 driver: ONE 16 KiB api->file_write() call. |
| `kernel_v25/extapp/gen_ce.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gen_ce.c - pipe producer: writes 10 lines via CE_API()->write (which the |
| `kernel_v25/extapp/gfxdemo.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/go.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | go.ce -- CatOS "go" subset: a tiny Go-syntax interpreter (CE user app). |
| `kernel_v25/extapp/gotoprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gotoprobe.c -- v2.69 regression for CE ABI slot 65 (gotoxy). |
| `kernel_v25/extapp/heap.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | heap.c -- Stage 3B block 3: per-process shared heap probe. |
| `kernel_v25/extapp/heaptest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | heaptest.c -- CE probe for cross-page heap allocation (V-6 / P0-2). |
| `kernel_v25/extapp/hello.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | entry point: must be at image offset 0 (see ce.ld / build_ce.sh). |
| `kernel_v25/extapp/hexedit_port.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | --- keycodes (kernel getch, verified by probe) --- */ |
| `kernel_v25/extapp/hw.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hw.ce - ring3 demo of the v2.4 hardware-properties syscalls |
| `kernel_v25/extapp/keyprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | keyprobe.c - diagnostic: does pollkey()/getch() see keys in a CE task? |
| `kernel_v25/extapp/libmath.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | libmath.c -- CSO2 shared object for CatOS (stage 2C block ②). |
| `kernel_v25/extapp/locale.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | locale.c -- Stage 3 block 4: minimal locale round-trip probe. |
| `kernel_v25/extapp/memlog.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | memlog.c - v2.54 demonstration daemon: periodic memory watermark logger. |
| `kernel_v25/extapp/minimal_ce.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))); |
| `kernel_v25/extapp/mmap.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | mmap.c -- Stage 2B CE acceptance: file-backed read-only mapping. |
| `kernel_v25/extapp/mmaptest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | mmaptest.c -- CE regression for the v2.10 mmap/munmap ABI. |
| `kernel_v25/extapp/mouseprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | mouseprobe.c -- v2.69 P1 regression for CE ABI slots 66..68. |
| `kernel_v25/extapp/netinfo.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/ocntools.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 源自 2026-11-11 内部交接 zip(ocean_tools.c)，内部谱系，归 Apache-2.0 |
| `kernel_v25/extapp/pecho0.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix-1206 fixture: child that exits 0.  The kernel waitpid must report a |
| `kernel_v25/extapp/pecho7.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix-1206 fixture: child that exits with a non-zero status (7).  The |
| `kernel_v25/extapp/perms.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/posixtest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posixtest.ce -- posix-1206 minimal fork/exec/waitpid closed-loop probe. |
| `kernel_v25/extapp/preempt.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | preempt.c -- Stage 3 block 3/2: preemption + blocked-thread probe. |
| `kernel_v25/extapp/punctest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | punctest.c -- CJK punctuation / font-coverage regression probe (v2.16). |
| `kernel_v25/extapp/rel8.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | rel8.c -- 2C block ③ synthetic R_386_RELATIVE(8) probe library. |
| `kernel_v25/extapp/rel8test.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | rel8test.c -- 2C block ③ synthetic R_386_RELATIVE(8) probe app. |
| `kernel_v25/extapp/rps.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | rps.c - P4 package: one-round rock-paper-scissors against the machine. |
| `kernel_v25/extapp/share_a.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | share_a.c -- 2C block ④ dual-process shared-library probe, child A. |
| `kernel_v25/extapp/share_b.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | share_b.c -- 2C block ④ dual-process shared-library probe, child B. |
| `kernel_v25/extapp/share_parent.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | share_parent.c -- 2C block ④ dual-process shared-library probe, parent. |
| `kernel_v25/extapp/sink_ce.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sink_ce.c - pipe consumer: reads lines from stdin (readline is wired to |
| `kernel_v25/extapp/sndtest.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sndtest.c -- CE probe for the v2.11 Sound Blaster 16 ABI (slots 57..60). |
| `kernel_v25/extapp/spinner.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | spinner.ce - multitasking proof: prints a line every 500 ms for ~5 s. |
| `kernel_v25/extapp/stackovf.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/extapp/stats.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | stats.c - P4 package: text statistics (lines / words / bytes). |
| `kernel_v25/extapp/sysinfo.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | struct ls_ctx { int count; }; |
| `kernel_v25/extapp/t1.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | t1.c -- Stage 3A-3 slice B: single user-thread create/join smoke. |
| `kernel_v25/extapp/test_ab.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | test_ab.c - v2.5 kernel-side feature test: |
| `kernel_v25/extapp/threads.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | threads.c -- Stage 3A-3 slice C: four-thread isolation probe. |
| `kernel_v25/extapp/vprobe.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | vprobe.c -- ring3 regression probe for user-pointer syscall validation. |
| `kernel_v25/extapp/zhdemo.c` | CE 用户态应用 / 探针 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | catos_api_t *__ce_api __attribute__((section(".ce_api"))) = (catos_api_t *)0; |
| `kernel_v25/include/ac97.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ac97.h -- Intel 82801AA (ICH) AC'97 audio, PCM-out bus master. |
| `kernel_v25/include/acpi.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | acpi.h -- minimal ACPI table discovery for CatOS platform bring-up. |
| `kernel_v25/include/ata.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS ATA PIO driver (primary/secondary bus x master/slave, LBA28). |
| `kernel_v25/include/boot_mode.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | boot_mode.h -- 引导源判定 + 全局只读契约（T-32 预览模式线） |
| `kernel_v25/include/bootdev.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | T-32: "where did I boot from?" -- a distinction the kernel never had. |
| `kernel_v25/include/bootscan.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bootscan.h -- v2.91 boot-time CatOS install discovery. |
| `kernel_v25/include/bsod.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bsod.h -- v2.59 full-screen kernel crash report ("blue screen of death"). |
| `kernel_v25/include/catos_version.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Single source for the user-visible kernel version string. |
| `kernel_v25/include/cdeconf.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cdeconf.h -- v2.82 A1.4: /etc/cde.conf appearance configuration mirror. |
| `kernel_v25/include/ce.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CE - CatOS Executable format. |
| `kernel_v25/include/ce_abi.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ce_abi.h -- CatOS Executable (CE) user-mode ABI, kernel v2.5. |
| `kernel_v25/include/ce_rec_gen.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ce_rec_gen.h —— CE 记录/绘图描述结构唯一来源（P5 §4.4） |
| `kernel_v25/include/cfg.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cfg.h -- I2 second cut: unified key=value configuration layer. |
| `kernel_v25/include/clip.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | clip.h -- v2.57 kernel-internal clipboard. |
| `kernel_v25/include/cpu.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cpu.h - GDT / TSS / IDT / interrupt frames / context switching |
| `kernel_v25/include/cs4231a.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cs4231a.h -- Crystal CS4231A "WSS compatible" audio driver for CatOS. |
| `kernel_v25/include/dash.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dash.h -- v2.67 full-screen TUI dashboard (the TUI toolkit's demo). |
| `kernel_v25/include/deflate.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | deflate.h -- RFC 1950 (zlib) / RFC 1951 (deflate) 解压接口，CatOS 自实现。 |
| `kernel_v25/include/diag.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Last fatal fault seen, ring0 or ring3.  Queried by the shell's |
| `kernel_v25/include/display.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | display.h -- v2.83 R16：屏幕几何的单一来源。 |
| `kernel_v25/include/dl.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dl.h -- CSO1 (CatOS Shared Object v1) runtime dynamic-linker interface. |
| `kernel_v25/include/e1000.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS -- standalone Intel PRO/1000 (e1000) driver. |
| `kernel_v25/include/es1371.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | es1371.h -- Ensoniq ES1370 / ES1371 PCI audio driver for CatOS. |
| `kernel_v25/include/fat.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS FAT32 on-disk layer over the ATA driver. |
| `kernel_v25/include/fcache.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fcache.h -- Stage 2B: per-process CE fd handle table + read-only file |
| `kernel_v25/include/fpu.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fpu.h - per-task FPU (x87 / SSE) lazy context switching for CatOS. |
| `kernel_v25/include/fs.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS file system API.  Backed by a real FAT32 volume on the IDE drive |
| `kernel_v25/include/gfx24.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gfx24.h -- CatOS 24-bit truecolour drawing API (ABI v2.12). |
| `kernel_v25/include/gui/block.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | block.h -- 块化 GUI 数据模型（规格 §1）。 |
| `kernel_v25/include/gui/decl.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | decl.h -- CE 声明式 ABI（P3，append-only，syscall 槽 72..76）。 |
| `kernel_v25/include/gui/gui.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gui.h -- 块化声明式 GUI 对外接口（内核态，规格 §2 / §9 / §11）。 |
| `kernel_v25/include/gui/lnk.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lnk.h -- v2.83 R15：`.lnk` 快捷方式（方案 A）。 |
| `kernel_v25/include/gui/svg.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | svg.h -- 按钮图片资源：内核极简 SVG 光栅化子集（规格 v3 追加）。 |
| `kernel_v25/include/gui/tokens.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | tokens.h -- 块化 GUI 样式令牌（规格 §6）。 |
| `kernel_v25/include/gui/varscope.h` | 内核 GUI 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | varscope.h -- 作用域语义变量解析（阶段一纯函数切片，规格见 |
| `kernel_v25/include/hda.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hda.h -- Intel High Definition Audio (HDA) playback driver for CatOS. |
| `kernel_v25/include/hive.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hive.h -- CatOS binary configuration hive (v2.67). |
| `kernel_v25/include/hivecmd.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Shell front-end for the binary hive (v2.67). |
| `kernel_v25/include/hw.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hw.h - hardware-properties query API (CatOS' HardwarePropertiesManager). |
| `kernel_v25/include/hwprobe.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hwprobe.h - one-shot machine self-description (feat/hw-1206 item 3). |
| `kernel_v25/include/ime.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ime.h -- minimal pinyin IME over the US-QWERTY keyboard (v2.58 stage 1). |
| `kernel_v25/include/initstate.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | initstate.h -- v2.91 first-time setup transactional state. |
| `kernel_v25/include/install.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | T-31 install-line: runtime installer. |
| `kernel_v25/include/intr.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | intr.c: GDT/IDT/PIC/PIT + tick counter (see cpu.h for frames/TSS) */ |
| `kernel_v25/include/io.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | static inline void outb(uint16_t port, uint8_t val) { |
| `kernel_v25/include/keyboard.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Special keys returned by kb_getkey (all > 0xFF so they never collide |
| `kernel_v25/include/keys.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | keys.h -- centralized key-binding descriptor table. |
| `kernel_v25/include/kstring.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Freestanding memory helpers. |
| `kernel_v25/include/kvheap.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | kvheap.c - Stage 3A-1: page-backed virtually-contiguous kernel heap. |
| `kernel_v25/include/lang.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lang.h -- v2.21 user-visible language setting (T50). |
| `kernel_v25/include/locale.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | locale.h -- Stage 3 block 4: minimal in-memory locale state. |
| `kernel_v25/include/lock.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lock.h - J7 并发原语：mutex + waitqueue（非抢占单核心）。 |
| `kernel_v25/include/mouse.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | mouse.h -- v2.57 PS/2 auxiliary (mouse) driver on the 8042 controller. |
| `kernel_v25/include/net.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS networking. |
| `kernel_v25/include/nvme.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | nvme.h - minimal read-only NVMe driver (feat/hw-1206) */ |
| `kernel_v25/include/opl2.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | opl2.h -- Yamaha OPL2 (YM3812, "adlib") tone driver for CatOS. |
| `kernel_v25/include/pager.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | pager.h -- v2.63: paging REMOVED.  This header is kept only as a |
| `kernel_v25/include/paging.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | paging.c - frame allocator + per-task address spaces (see cpu.h for the |
| `kernel_v25/include/palette.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | palette.h -- semantic colour roles backed by the hive (v2.67). |
| `kernel_v25/include/part.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | P2: MBR partition-table parser.  Scans every IDE drive found by the ATA |
| `kernel_v25/include/pf_rag.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | PF:RAG -- 只打印、不 abort、不改控制流的返回地址守卫（diag，默认关）。 |
| `kernel_v25/include/png.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | png.h -- PNG 解码接口（CatOS 组件级原生解码，v1）。 |
| `kernel_v25/include/posix.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix.h -- v2.67 uniform POSIX-style command-line diagnostics. |
| `kernel_v25/include/posix_proc.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix_proc.h -- v2.83 minimal POSIX process-compat layer (posix-1206). |
| `kernel_v25/include/power.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | power.h -- machine power-off (v2.67). |
| `kernel_v25/include/render.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | render.h -- CatOS display FRONT-END contract (mode-agnostic console). |
| `kernel_v25/include/render_be.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | render_be.h -- the BACK-END contract (v2.9).  Private to the rendering |
| `kernel_v25/include/ro_mode.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | Preview (read-only) session -- install-line. |
| `kernel_v25/include/rtc.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | typedef struct { |
| `kernel_v25/include/sec.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sec.h -- v2.67 capability policy + audit trail. |
| `kernel_v25/include/serial_log.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | serial_log.h -- v2.59-crashscreen P0-1: polled COM1 (0x3F8) channel |
| `kernel_v25/include/shell.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | void shell_run(void); |
| `kernel_v25/include/smp.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | smp.h -- platform SMP diagnostics for CatOS. |
| `kernel_v25/include/snd.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | snd.h -- unified PCM audio facade for CatOS (v2.84, audio-v3). |
| `kernel_v25/include/svga.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | svga.h -- VMware SVGA II framebuffer driver (ABI v2.20). |
| `kernel_v25/include/task.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | task.h - processes, scheduling, ring3 syscall interface, permissions. |
| `kernel_v25/include/ttf.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ttf.h - v2.55-ttf: minimal TrueType (sfnt/glyf) outline parser. |
| `kernel_v25/include/tui.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | tui.h -- CatOS Terminal User Interface toolkit (v2.67 rewrite). |
| `kernel_v25/include/usb.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | usb.h -- v2.26 USB 1.x host controller (UHCI) + HID keyboard. */ |
| `kernel_v25/include/user.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CatOS user + capability security model (v2.13). |
| `kernel_v25/include/vga.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | vga.h -- LEGACY compatibility facade.  DEPRECATED. |
| `kernel_v25/include/vma.h` | 内核 ABI / 接口头 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | vma.h -- anonymous mmap entry points (declared out of paging.h because |
| `kernel_v25/src/ac97.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ac97.c -- Intel 82801AA AC'97 bus-master PCM-out for CatOS. |
| `kernel_v25/src/acpi.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | acpi.c -- minimal ACPI table discovery (see include/acpi.h). |
| `kernel_v25/src/ata.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | PIO ATA driver with channel/device discovery. |
| `kernel_v25/src/be_gfx.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | be_gfx.c -- BACK-END B: VGA Mode 13h (320x200x256), TEXT CELLS ONLY. |
| `kernel_v25/src/be_text.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | be_text.c -- BACK-END A: VGA text mode 03 (80x25 cells of 8x16). |
| `kernel_v25/src/be_vbe.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | be_vbe.c -- BACK-END C: VBE / Bochs-QEMU dispi, 800x600x32bpp LFB. |
| `kernel_v25/src/be_vbe24.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | be_vbe24.c -- BACK-END D: Bochs/QEMU dispi 800x600x24bpp LFB + drawing. |
| `kernel_v25/src/bench_heavy.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bench_heavy.c -- "heavy" performance axes (PERF_SPEC.md §6). |
| `kernel_v25/src/bench_light.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 内核侧基准；仅调用自研 SHA-256 摘要，本体自研 |
| `kernel_v25/src/boot_mode.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | boot_mode.c -- 引导源判定 + 全局只读判定（T-32 预览模式线）。 |
| `kernel_v25/src/bootdev.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | extern void ser_write(const char *s); |
| `kernel_v25/src/bootscan.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bootscan.c -- v2.91 boot-time CatOS install discovery (see bootscan.h). |
| `kernel_v25/src/bsod.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bsod.c -- v2.59-crashscreen full-screen kernel crash report. |
| `kernel_v25/src/builtin_apps.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 内置 CE 播种安装器；引用构建期生成的 builtin_apps.inc（未纳入）；仅用自研 SHA-256 哈希 |
| `kernel_v25/src/cdeconf.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cdeconf.c -- v2.82 A1.4: /etc/cde.conf appearance configuration mirror. |
| `kernel_v25/src/ce.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ce.c - CE format support that stays kernel-side: |
| `kernel_v25/src/cfg.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cfg.c -- I2 second cut: unified key=value configuration layer. |
| `kernel_v25/src/clip.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | clip.c -- v2.57 kernel-internal UTF-8 clipboard (see clip.h). |
| `kernel_v25/src/cs4231a.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cs4231a.c -- Crystal CS4231A (WSS compatible) driver, see cs4231a.h. |
| `kernel_v25/src/dash.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dash.c -- v2.67 TUI dashboard. |
| `kernel_v25/src/diag.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | diag.c -- last-fault record + kernel panic hook. |
| `kernel_v25/src/dl.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | dl.c -- CSO2 runtime shared-object loader (v2.48). |
| `kernel_v25/src/e1000.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | e1000.c -- Intel PRO/1000 (82540EM / 82545EM / 82544GC) NIC driver. |
| `kernel_v25/src/es1371.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | es1371.c -- Ensoniq ES1370 / ES1371 PCI audio driver for CatOS. |
| `kernel_v25/src/fat.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | — |
| `kernel_v25/src/fcache.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fcache.c -- Stage 2B: per-task CE fd handle table + read-only file page |
| `kernel_v25/src/fpu.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | fpu.c - per-task FPU (x87 / SSE) lazy context switching. |
| `kernel_v25/src/fs.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 自研 FAT/VFS；含 crypto.h 接口引用，本体自研 |
| `kernel_v25/src/gui/agentd.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | agentd.c -- CatOS 内置 computer-use bridge（agent-use-computer M1）v2.96。 |
| `kernel_v25/src/gui/anim.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | anim.c -- cap2 固定缓动动画：16ms tick 预生成帧表 + 6 属性独立插值 + 可中断。 |
| `kernel_v25/src/gui/blkgen.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | AUTO-GENERATED by run2/assemble_blkgen.py from blk2bin --emit-c |
| `kernel_v25/src/gui/bootui.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | bootui.c -- v2.88 开机动画 + 登录界面（块树 + anim 内容动画）。 |
| `kernel_v25/src/gui/browser.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 自研；注释中 stb_image 仅为 v0 砍项记录，全仓未接线 stb 实现 |
| `kernel_v25/src/gui/btable.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | btable.c -- 块表：内核唯一真源（规格 §1）。 |
| `kernel_v25/src/gui/calc.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | calc.c -- 内置计算器（CatOS GUI 线，T-2026-12-10-22）。 |
| `kernel_v25/src/gui/canvas.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | canvas.c -- BLK_CANVAS 兼容层（规格 §7 组件层 / §7 像素缓冲）。 |
| `kernel_v25/src/gui/cap2p_ce.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2p_ce.c -- CE 通道包探针（rec2 全字段镜像 / kind 扩权 / 事件回传）。 |
| `kernel_v25/src/gui/cap2p_interact.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2p_interact.c -- 交互包探针（cap2 §A/§B）。 |
| `kernel_v25/src/gui/cap2p_render.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2p_render.c -- 渲染/合成包探针（alpha / 阴影 / 逐角 / 图标 / 滚动条绘制 / 性能）。 |
| `kernel_v25/src/gui/cap2p_text.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2p_text.c -- 文本排版包探针（wrap / 省略 / 四档字高 / 伪粗 / 等宽 / |
| `kernel_v25/src/gui/cap2probe.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cap2probe.c -- cap2 探针族分派：`gui cap2-<case>`。 |
| `kernel_v25/src/gui/chrome.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | chrome.c -- 内核内 demo 块树、shell 主循环与自检探针（规格 §10 M0）。 |
| `kernel_v25/src/gui/compose.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | compose.c -- 帧调度、damage 合并、统计打点（规格 §4 / §5 / §9）。 |
| `kernel_v25/src/gui/cua.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cua.c -- 命令行键鼠注入（CLI CUA）v1。 |
| `kernel_v25/src/gui/cvchan.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | cvchan.c -- 隔离式画布通道（v2.81，规格 §8 应用唯一合法像素出口）。 |
| `kernel_v25/src/gui/decl.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | decl.c -- CE 声明式 ABI（P3，syscall 槽 72..76，append-only）。 |
| `kernel_v25/src/gui/desc.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | desc.c -- 声明式建块 API 与描述 diff 提交（规格 §1 / §2 / §3）。 |
| `kernel_v25/src/gui/filemgr.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | filemgr.c -- 资源管理器（GUI，Finder 形态；2026-12-09 UI-G2 重构）。 |
| `kernel_v25/src/gui/font8.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | font8.c -- cap2 8px 档点阵字库（ASCII 95 + 常用标点）。 |
| `kernel_v25/src/gui/glass.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | glass.c -- B.1211 液态玻璃完整形态（全分辨率、全窗口、整数定点）。 |
| `kernel_v25/src/gui/gui_int.h` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | gui_int.h -- GUI 子系统内部跨模块声明（不对外暴露）。 |
| `kernel_v25/src/gui/icons.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | icons.c -- cap2 内置单色图标（16 档位图；≥24px 块 2× 放大到 32 档）+ tint 着色。 |
| `kernel_v25/src/gui/images.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | images.c -- 图片查看器（BLK_CANVAS 承载，规格 §7 组件层）。 |
| `kernel_v25/src/gui/input.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | input.c -- 命中、焦点、拖拽 / resize（规格 §8）。 |
| `kernel_v25/src/gui/inputbox.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | inputbox.c -- BLK_INPUT 单行输入框（块子树，规格 §7 组件层）。 |
| `kernel_v25/src/gui/instwiz.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | instwiz.c -- CatOS first-boot GUI installer wizard (install-firstboot-1211). |
| `kernel_v25/src/gui/layout.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | layout.c -- 两阶段布局（规格 §3）。 |
| `kernel_v25/src/gui/lnk.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lnk.c -- v2.83 R15：`.lnk` 快捷方式解析（方案 A：纯文本单行绝对路径）。 |
| `kernel_v25/src/gui/notepad.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | notepad.c -- 记事本组件（块子树，规格 §7 组件层）。 |
| `kernel_v25/src/gui/paint.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | paint.c -- LFB 原语封装与节点绘制（规格 §5）。 |
| `kernel_v25/src/gui/popover.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | popover.c -- cap2 锚定浮层：measure -> place -> 翻转 -> 钳制(8px) -> 内部滚动。 |
| `kernel_v25/src/gui/preview.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | preview.c -- Quick Look 独立入口 v1（apps-overnight 线）。 |
| `kernel_v25/src/gui/registry.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | registry.c -- 通用实例登记表（04-C2 / P4-a）。 |
| `kernel_v25/src/gui/render_surf.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | render_surf.c -- A.1211 渲染底座：窗口离屏 surface 池 + 合成器统计 / 遮挡跳过 / |
| `kernel_v25/src/gui/sak.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sak.c -- SAK (Secure Attention Key) 安全模式系统覆盖层。 |
| `kernel_v25/src/gui/sb.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sb.c -- cap2 标准滚动条：track + thumb 内核统一绘制 + 滚轮 + 拖 thumb。 |
| `kernel_v25/src/gui/settings.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | settings.c -- 设置组件（块子树，规格 §7 组件层）。 |
| `kernel_v25/src/gui/shadows.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | shadows.c -- cap2 elevation 0..5 柔和投影（v2.90：跟随块体圆角轮廓）。 |
| `kernel_v25/src/gui/svg.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | svg.c -- 内核极简 SVG 光栅化子集（规格 v3 追加，见 include/gui/svg.h）。 |
| `kernel_v25/src/gui/taskmgr.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | taskmgr.c — Windows 风格任务管理器 v1（CatOS GUI 线，apps-overnight）。 |
| `kernel_v25/src/gui/term.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | term.c -- BLK_TERM 多会话块内终端（规格 §7 组件层）。 |
| `kernel_v25/src/gui/textlayout.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | textlayout.c -- cap2 文本排版（折行 / 省略 / 四档字号 / 伪粗 / 等宽数字 / |
| `kernel_v25/src/gui/titlebar.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | titlebar.c -- v2.83 统一窗口标题栏（需求 1/2/4）。 |
| `kernel_v25/src/gui/tokens.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | tokens.c -- 三套令牌取值（规格 §6）。 |
| `kernel_v25/src/gui/tree.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | tree.c -- 块树挂载 / 摘除 / 子树销毁（规格 §1 投影规则）。 |
| `kernel_v25/src/gui/varscope.c` | 内核 GUI 前端 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | varscope.c -- 作用域语义变量解析纯函数（见 gui/varscope.h）。 |
| `kernel_v25/src/hda.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hda.c -- Intel High Definition Audio (HDA) playback driver for CatOS. |
| `kernel_v25/src/hive.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hive.c -- CatOS binary configuration hive (v2.67). |
| `kernel_v25/src/hivecmd.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hivecmd.c -- `hive` shell command (v2.67). |
| `kernel_v25/src/hw.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hw.c - hardware-properties queries (the CatOS analogue of Android's |
| `kernel_v25/src/hwprobe.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | hwprobe.c - guest-side machine self-description (feat/hw-1206 item 3). |
| `kernel_v25/src/ime.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ime.c -- pinyin IME, stage 1 (v2.58).  Chinese input on a US-QWERTY |
| `kernel_v25/src/inflate.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | inflate.c -- RFC 1950 (zlib) / RFC 1951 (deflate) 解压，CatOS 自实现。 |
| `kernel_v25/src/initstate.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | initstate.c -- v2.91 first-time setup transactional state (see initstate.h). |
| `kernel_v25/src/install.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | T-31 install-line: runtime installer (see include/install.h). |
| `kernel_v25/src/intr.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | intr.c - GDT / IDT / PIC / PIT: the interrupt pillar of CatOS. |
| `kernel_v25/src/kernel.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | — |
| `kernel_v25/src/keyboard.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | US QWERTY scancode set 1 (make codes, unshifted / shifted) */ |
| `kernel_v25/src/keys_table.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | keys_table.c -- centralized key-binding descriptors (see keys.h). |
| `kernel_v25/src/kvheap.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | kvheap.c - Stage 3A-1: page-backed virtually-contiguous kernel heap. |
| `kernel_v25/src/lang.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lang.c -- v2.21 user-visible language setting (T50). |
| `kernel_v25/src/locale.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | locale.c -- Stage 3 block 4: minimal in-memory locale tables (see locale.h). */ |
| `kernel_v25/src/lock.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | lock.c - J7 mutex + waitqueue 实现与 locktest 探针。 |
| `kernel_v25/src/mouse.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | mouse.c -- v2.57 PS/2 auxiliary (mouse) driver, IRQ12 top half. |
| `kernel_v25/src/net.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | net.c - AMD PCnet-PCI (Am79C970A) driver. |
| `kernel_v25/src/netstack.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | netstack.c - minimal Ethernet ARP / IPv4 / TCP (client) / HTTP stack. |
| `kernel_v25/src/nvme.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | nvme.c - minimal NVMe (NVM Express) read-only driver (2026-12-06, feat/hw-1206) |
| `kernel_v25/src/opl2.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | opl2.c -- Yamaha OPL2 (YM3812 / adlib) tone driver, see opl2.h. |
| `kernel_v25/src/pager.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | pager.c -- v2.63: paging REMOVED, this is now a pass-through shim. |
| `kernel_v25/src/paging.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | paging.c - the memory-management pillar of CatOS. |
| `kernel_v25/src/palette.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | palette.c -- semantic colour roles backed by the hive (v2.67). |
| `kernel_v25/src/part.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | P2: MBR partition-table parser over the multi-drive ATA layer. */ |
| `kernel_v25/src/perf.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | perf.c -- rdtsc benchmark instrumentation (see perf.h / bench/PERF_SPEC.md). |
| `kernel_v25/src/perf.h` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | perf.h -- rdtsc benchmark instrumentation for CatOS (bench builds only). |
| `kernel_v25/src/png.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | png.c -- PNG 容器层（v1）：chunk 状态机 / CRC32 / IDAT 虚拟流拼接 / |
| `kernel_v25/src/posix.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix.c -- v2.67 command-line contract for every shell builtin. |
| `kernel_v25/src/posix_proc.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | posix_proc.c -- v2.83 minimal POSIX process-compat layer (posix-1206). |
| `kernel_v25/src/power.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | power.c -- ACPI power-off for CatOS (v2.67). |
| `kernel_v25/src/pz_port.h` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | pz_port.h -- png.c / inflate.c 的唯一宿主依赖面。 |
| `kernel_v25/src/render.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | render.c -- CatOS display FRONT-END (v2.9). |
| `kernel_v25/src/ro_mode.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ro_mode.c -- 只读会话（预览模式）闸门。 |
| `kernel_v25/src/rtc.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | CMOS RTC ports */ |
| `kernel_v25/src/sec.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | sec.c -- v2.67 capability policy + audit ring. |
| `kernel_v25/src/serial_log.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | serial_log.c -- polled COM1 (0x3F8) breadcrumb channel. |
| `kernel_v25/src/smp.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | smp.c -- SMP topology observation + AP release (see include/smp.h). |
| `kernel_v25/src/snd.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | snd.c -- unified PCM audio facade + SB16 (ISA) + PC speaker backends. |
| `kernel_v25/src/stubs.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 自研 freestanding 运行时桩（memcpy/memset 等）；通用桩，被 vendored crypto 引用但本体非第三方代码 |
| `kernel_v25/src/svga.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | svga.c -- VMware SVGA II framebuffer driver (ABI v2.20). |
| `kernel_v25/src/task.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | task.c - processes, the scheduler and the int 0x80 system-call layer. |
| `kernel_v25/src/ttf.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | ttf.c - v2.55-ttf minimal TrueType outline parser.  See ttf.h for the |
| `kernel_v25/src/tui.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | tui.c -- v2.67 cell-grid widget toolkit. |
| `kernel_v25/src/usb_uhci.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | usb_uhci.c -- USB 1.x host controller driver (UHCI) + HID keyboard. |
| `kernel_v25/src/user.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | 自研用户/身份模块；含 crypto.h 接口引用，本体自研 |
| `kernel_v25/src/vga.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | vga.c -- thin LEGACY shim: vga_*() -> con_*(). |
| `kernel_v25/src/vma.c` | 内核自研模块 | Apache-2.0 自研，Copyright 2026 ocean-2026（审计报告 §2.1 已核无外部拷贝） | vma.c - per-task virtual memory area list + page-fault-driven lazy mapping. |

## 2. 排除清单

| 排除路径 | 排除理由 |
|---|---|
| `kernel_v25/extapp/DEMO.csc` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/MANIFEST.md` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/attacks/atk_args.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_autostart.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_common.h` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_fs.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_gfx.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_heap.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_len.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_mmap.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_net.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_pipe.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_proc.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_stack.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_sysnr.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_sysprot.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_taskstat.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/attacks/atk_wait.c` | 红队崩溃/攻击向量探针（adversarial harness），非展示功能 |
| `kernel_v25/extapp/bin/hello.elf` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/bin/libmath.so` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/bin/links-musl-pie.elf` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/bin/links-musl.elf` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/bin/links.elf` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/bin/rel8.so` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build/mkce.py` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build/mkrel8.py` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build/mkso.py` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build_ce.sh` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build_ce_clang.sh` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/build_so.sh` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/cases/CHARBUG.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/DEMO.GO` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/EASY.TAD` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/EXTRA.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/GOTO.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/HARD.TAD` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/HELLO.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/MARATHON.TAD` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/MINI_GO.GO` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/MINI_IN.GO` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/NOCE.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/NORMAL.TAD` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/README.md` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/cases/STRUCT.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/SWITCH.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/SYN.GO` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/TEST.GO` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/cases/TNC2.C` | 探针/样例输入用例（.C/.GO/.TAD） |
| `kernel_v25/extapp/ce.ld` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/ce_stub.c` | 宿主桩（待主代理裁定，先不拷） |
| `kernel_v25/extapp/demo1.tad` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/demo2.tad` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/desktop.c` | LEGACY REFERENCE ONLY, NOT SHIPPED（旧用户态桌面原型） |
| `kernel_v25/extapp/docs/API.txt` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/docs/CEFORMAT.txt` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/docs/guide.md` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/docs/hello_c.txt` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/docs/syntax.md` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/docs/welcome.md` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/gfx24.c` | LEGACY REFERENCE ONLY（旧命令式位图原型，已退役） |
| `kernel_v25/extapp/gfxdesk.c` | LEGACY REFERENCE ONLY（旧命令式桌面原型） |
| `kernel_v25/extapp/gfxtext.c` | LEGACY REFERENCE ONLY（旧命令式文本原型） |
| `kernel_v25/extapp/host_stub_go.c` | 宿主桩（待主代理裁定，先不拷） |
| `kernel_v25/extapp/ns_dt_driver.c` | 围绕 GPL-3.0-or-later Northstar 模块的驱动，GPL 链接，不纳入 |
| `kernel_v25/extapp/ocntools.cfg` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/samples/demo.png` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/samples/desktop.bmp` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/samples/photo32.bmp` | 二进制/产物/构建脚本/资产或非纳入类型 |
| `kernel_v25/extapp/so_stub.c` | 宿主桩（待主代理裁定，先不拷） |
| `kernel_v25/include/crypto.h` | API 头关联 crypto.c TweetNaCl 派生段，整组不纳入 |
| `kernel_v25/include/ssh.h` | 配对 ssh.c 的 SSH-2 服务端 API 头，随 ssh.c 整组不纳入 |
| `kernel_v25/include/tls.h` | 关联 tls.c TLS 客户端，不纳入 |
| `kernel_v25/include/tls_aes.h` | 关联 tls_aes.c，不纳入 |
| `kernel_v25/include/tls_roots.h` | 关联 tls_roots.c 根证书表 |
| `kernel_v25/src/_layout_dummy.c` | 布局回归占位翻译单元 |
| `kernel_v25/src/_layout_dummy2.c` | 布局回归占位翻译单元 |
| `kernel_v25/src/builtin_tads_extra.inc` | 内嵌位图/拼音/数据大表（font_ascii/font_hz/pinyin/builtin_tads/install_boot 等） |
| `kernel_v25/src/cpu.s` | 汇编启动文件，非纳入 .c/.h 范围 |
| `kernel_v25/src/crypto.c` | 整文件混 TweetNaCl PD 段（报告 §2-5），不纳入 |
| `kernel_v25/src/font_ascii.inc` | 内嵌位图/拼音/数据大表（font_ascii/font_hz/pinyin/builtin_tads/install_boot 等） |
| `kernel_v25/src/font_hz.inc` | 内嵌位图/拼音/数据大表（font_ascii/font_hz/pinyin/builtin_tads/install_boot 等） |
| `kernel_v25/src/install_boot.inc` | 内嵌位图/拼音/数据大表（font_ascii/font_hz/pinyin/builtin_tads/install_boot 等） |
| `kernel_v25/src/pinyin.inc` | 内嵌位图/拼音/数据大表（font_ascii/font_hz/pinyin/builtin_tads/install_boot 等） |
| `kernel_v25/src/ssh.c` | 移植自 deliverables/ssh-prototype/sshd_min.py 原型，且依赖 crypto.c TweetNaCl 派生段 |
| `kernel_v25/src/third_party/tiny-aes/LICENSE` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/tiny-aes/aes.c` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/tiny-aes/aes.h` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/curve-specific.inc` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/platform-specific.inc` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/types.h` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/uECC.c` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/uECC.h` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/third_party/uecc/uECC_vli.h` | 第三方组件目录（uECC BSD-2 / tiny-AES Unlicense），按审计报告 §2 不纳入展示仓 |
| `kernel_v25/src/tls.c` | 耦合 vendored micro-ecc / tiny-AES 与 crypto 派生段 |
| `kernel_v25/src/tls_aes.c` | 封装 vendored tiny-AES-c；Poly1305 状态布局参考 PD poly1305-donna-32 |
| `kernel_v25/src/tls_roots.c` | 第三方 CA 根证书表 |

| `kernel_v25/include/ahci.h` | 头注引用上游 CatOS-Next SATA_SMP 笔记（寄存器偏移/启动序列），归属口径待法务确认，保守排除 |
| `kernel_v25/include/tls_p384.h` | 头注 SPDX 仍标 BSD-2-Clause 未与主仓 .c 更正同步；随 P-384 模块整组不纳入；主仓 backlog 修标签 |
| `kernel_v25/src/ahci.c` | 寄存器表/启动序列参考上游 CatOS-Next 笔记；虽声明未拷贝上游代码，归属口径待确认，保守排除 |
| `kernel_v25/src/cc_self.c` | 与 `cc.c` 同源的自举副本，重复翻译单元、非发货产物，不纳入 |
| `kernel_v25/src/render_font.c` | 渲染层与已排除的 Unifont/IBM VGA 位图 `.inc` 资产紧耦合，不纳入 |
| `kernel_v25/src/shell.c` | 命令链机制段（约 8079 行）参考上游提交 077fd14 后重写；该段归属口径未确认，保守排除 |
| `kernel_v25/src/tls_p384.c` | 自研 P-384 ECDSA（审计 §4 已更正 SPDX），但随 TLS/crypto 簇一并排除，与配对头保持一致 |

## 3. 裁定记录（原 REVIEW-NEEDED 全部排除）

2026-12-27 主代理复核：上述 6 个存疑文件**全部不纳入**展示仓，理由见 §2。原则：上游归属口径未书面确认、配对头许可标签未同步、或与已排除第三方资产紧耦合的文件，一律保守排除，不在展示仓内承担归属风险。

主仓遗留待办：`kernel_v25/include/tls_p384.h` 的 SPDX 标签由 BSD-2-Clause 同步更正为 Apache-2.0 自研（与 `tls_p384.c` 一致）。

## 4. 扫描口径

- 扫描范围：`kernel_v25/src/`、`kernel_v25/include/`、`include/`、`kernel_v25/extapp/` 下 `.c/.h/.cc`；逐文件读取前 30 行头注。
- 关键词命中：GPL / BSD / MIT / public domain / TweetNaCl / uECC / tiny-AES / stb / upstream / copied from / based on / adapted / derived / SPDX / vendored / Northstar。
- 敏感信息：全文件检索 GitHub PAT 前缀、访问令牌、私钥 PEM 头、硬编码 password/api_key/secret；纳入文件内未命中凭证类串（10.0.2.x 为 QEMU NAT 默认地址，非内网凭据）。
- 许可审计事实依据：主仓 `artifacts/review/v298-license/REPORT.md` §2 九类三方组件清单与 §2.1 自研位置核对。
