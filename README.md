# Machlator x86_64 翻译层 · 文档入口

> **笔记（2026-12-30）**：这份文档是 **Machlator 视角** 的工程记录（当前状态）。
> **移植项目本身现在在独立仓库：[a3080499571-cell/AArchX-Android](https://github.com/a3080499571-cell/AArchX-Android)**
> （LGPL-2.1，含源码树、`docs/android.md`、`docs/TRACKING.md`、`tests/android/`）。
> 这里保留的是当时的文档与剥离出来的旧快照；新工作去新仓库。


给 Machlator 加一条 **x86_64 → arm64 翻译前端**，让纯 Intel 的 Mac 游戏也进"能起就起"的池子。
这个仓库是公开的工程文档 + 剥离出来的源码树。

> **状态**：这是工程开发过程中的文档（工作笔记，**工程版，可能有 bug/笔误/数字过时**）。
> **代码**：公开 fork 的 `x86-package` 分支 —— https://github.com/a3080499571-cell/Machlator
> 翻译器：https://github.com/a3080499571-cell/AArchX 的 `android-port` 分支

## 读的顺序

| 顺序 | 文档 | 是什么 | 什么时候读 |
|---|---|---|---|
| 1 | **[PORTING.md](<PORTING.md>)** | **移植讲解**：为什么这么移植、怎么剥壳、五层架构、四个接口点、完整调用链、决策表、坑、阅读顺序 | **先读这篇** |
| 2 | [PROGRESS.md](<PROGRESS.md>) | 做到哪了：里程碑表（带证据：run 号 / 真机输出）、踩坑、下一步 | 想知道"现在什么状态" |
| 3 | `runtime/third_party/aarchx/` · `runtime/x86/` | **剥离出来的源码树**：AArchX → Android 的移植层（28 个 .c/.s + 40 个头 + `macho2elf.py` + LICENSE）与 x86 桥（`x86_bridge.cpp`、`x86_sig.hpp`），即 Machlator fork `x86-package` 里 vendored 的那一份 | 要照着 review / 重建 |
| 4 | [SOURCES.md](<SOURCES.md>) | 源码位置：仓库/分支/sha、文件清单、构建与测试命令 | 要 clone / 要跑 |
| 5 | [aarchx/STRIP-LIST.md](<aarchx/STRIP-LIST.md>) · [aarchx/ANDROID-PORT-STATUS.md](<aarchx/ANDROID-PORT-STATUS.md>) | AArchX 剥离清单（留/丢）、逐文件状态 | 要看 AArchX 那侧的细节 |
| — | [PROJECT-PLAN.md](<PROJECT-PLAN.md>) | 当初的方案（**Cross86 路线，已放弃**；顶部有"方案 vs 实际"对照） | 只想看历史 |

## 现状（一句话）

已做到：真机跑通 x86_64 Mach-O、syscall（100 个 case，含文件/目录/网络/信号/线程/时间/fcntl/ioctl/poll/getcwd + kqueue/kevent64、Mach trap、sendmsg/recvmsg、readv/writev；Darwin 的 sockopt/fcntl/ioctl 号与 flag 已映射）、TSO 三档、ABI 桥、导入绑定（间接符号表 + chained fixups + classic rebase）、数据符号、`LC_LOAD_DYLIB`（`@rpath` + 递归依赖链，dylib import 带 slide）、**LC_MAIN 真实入口**（寄存器传 argc/argv/envp/apple/progvars + exit stub）、**commpage**（Linux 映射到 0x7fffffe00000）、**C++ 静态构造器**、**Mach trap 常用子集**、**签名层（类型推导 + 结构体 + 回调 + 变参 + long double）**、**ObjC 消息桥**（msgSend / super / stret / fpret / `Super_stret`/`Super2_stret` / forwardingTarget / `__objc_classlist` 类注册 / category+protocol / `+load` / block 桥）、**C++ / ObjC 异常**（Itanium unwinder：`__unwind_info` + LSDA + landing pad，catch 基类）、**磁盘翻译缓存**（`thnlsz`），并打进 APK。
**还没有跑过真正的 x86 游戏**；ObjC 的 category（`__objc_catlist`）/ protocol（`__objc_protolist`）/ `forwardInvocation:`（慢转发，里程碑 75）都已做；tier（分层编译）在 Android 上由计数器触发驱动（里程碑 87–89），PSC 间接跳转缓存已扩到 64 列（90–91，+1.36%），PSC 池泄漏已修（93）；superblock 嵌套布局已实现（`OCERZ_TIER_NEST`，默认关，94）；之后把 5 项测试全量跑到云端全绿：BiNit 全量 1,687,916 条 FAIL 0（99，修 3 个真 bug）、bintests 57/57 个 64 位 PE FAIL 0 + 新增 64 位单指令 interp-vs-JIT 差分 `tests/diff64.c`（1,623,601 条 DIFF 0，100）、FOCACCIA 语料 216→374（362 条 FAIL 0，101）、`actions/cache` 缓存语料（102，最终 run 52386587574）。详见 PORTING.md §8 与 [PROGRESS.md](<PROGRESS.md>)。
