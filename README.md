# Machlator x86_64 翻译层 · 文档入口

给 Machlator 加一条 **x86_64 → arm64 翻译前端**，让纯 Intel 的 Mac 游戏也进"能起就起"的池子。
这个目录是这一路的工作现场（不是 git 仓库——真正的提交在 GitHub fork 上，见 [SOURCES.md](<SOURCES.md>)）。

> **状态**：这是工程开发过程中的文档（工作笔记，**工程版，可能有 bug/笔误/数字过时**）。
> **代码**：公开 fork 的 `x86-package` 分支 —— https://github.com/a3080499571-cell/Machlator
> 翻译器：https://github.com/a3080499571-cell/AArchX 的 `android-port` 分支

## 读的顺序

| 顺序 | 文档 | 是什么 | 什么时候读 |
|---|---|---|---|
| 1 | **[PORTING.md](<PORTING.md>)** | **移植讲解**：为什么这么移植、怎么剥壳、五层架构、四个接口点、完整调用链、决策表、坑、阅读顺序 | **先读这篇** |
| 2 | [PROGRESS.md](<PROGRESS.md>) | 做到哪了：里程碑表（带证据：run 号 / 真机输出）、踩坑、下一步 | 想知道"现在什么状态" |
| 3 | [FULL-SOURCE.md](<FULL-SOURCE.md>) | 完整源码：A 新增文件全文 / B 既有文件 diff / C Machlator 侧 / D 镜像源与构建 / E 重建验证 | 要照着重建、要 review |
| 4 | [SOURCES.md](<SOURCES.md>) | 源码位置：仓库/分支/sha、文件清单、构建与测试命令 | 要 clone / 要跑 |
| 5 | [aarchx/STRIP-LIST.md](<aarchx/STRIP-LIST.md>) · [aarchx/ANDROID-PORT-STATUS.md](<aarchx/ANDROID-PORT-STATUS.md>) | AArchX 剥离清单（留/丢）、逐文件状态 | 要看 AArchX 那侧的细节 |
| — | [PROJECT-PLAN.md](<PROJECT-PLAN.md>) | 当初的方案（**Cross86 路线，已放弃**；顶部有"方案 vs 实际"对照） | 只想看历史 |

## 现状（一句话）

已做到：真机跑通 x86_64 Mach-O、syscall（100 个 case，含文件/目录/网络/信号/线程/时间/fcntl/ioctl/poll/getcwd + kqueue/kevent64、Mach trap、sendmsg/recvmsg、readv/writev；Darwin 的 sockopt/fcntl/ioctl 号与 flag 已映射）、TSO 三档、ABI 桥、导入绑定（间接符号表 + chained fixups + classic rebase）、数据符号、`LC_LOAD_DYLIB`（`@rpath` + 递归依赖链，dylib import 带 slide）、**LC_MAIN 真实入口**（寄存器传 argc/argv/envp/apple/progvars + exit stub）、**commpage**（Linux 映射到 0x7fffffe00000）、**C++ 静态构造器**、**Mach trap 常用子集**、**签名层（类型推导 + 结构体 + 回调 + 变参 + long double）**、**ObjC 消息桥**（msgSend / super / stret / fpret / `Super_stret`/`Super2_stret` / forwardingTarget / `__objc_classlist` 类注册 / category+protocol / `+load` / block 桥）、**C++ / ObjC 异常**（Itanium unwinder：`__unwind_info` + LSDA + landing pad，catch 基类）、**磁盘翻译缓存**（`thnlsz`），并打进 APK。
**还没有跑过真正的 x86 游戏**；ObjC 的 category（`__objc_catlist`）/ protocol（`__objc_protolist`）/ `forwardInvocation:`（慢转发，里程碑 75）都已做；tier（分层编译）在 Android 上由计数器触发驱动（里程碑 87–89），PSC 间接跳转缓存已扩到 64 列（90–91，+1.36%），PSC 池泄漏已修（93）；superblock 嵌套布局已实现（`OCERZ_TIER_NEST`，默认关，94）；之后把 5 项测试全量跑到云端全绿：BiNit 全量 1,687,916 条 FAIL 0（99，修 3 个真 bug）、bintests 57/57 个 64 位 PE FAIL 0 + 新增 64 位单指令 interp-vs-JIT 差分 `tests/diff64.c`（1,623,601 条 DIFF 0，100）、FOCACCIA 语料 216→374（362 条 FAIL 0，101）、`actions/cache` 缓存语料（102，最终 run 52386587574）。详见 PORTING.md §8 与 [PROGRESS.md](<PROGRESS.md>)。

## 维护约定

每做完一步能验证的进展，按 **[PORTING.md §10](<PORTING.md>)** 的清单立刻改文档：
PORTING（§8 挪状态 / 新接口点 / 新坑 / 决策 / 阅读顺序）→ PROGRESS → FULL-SOURCE（重生成 diff 并跑 `verify_full_source.py` 到 28/28）→ SOURCES。
写完自查 4 条（PORTING.md §10）。

## 校验

```bash
python3 verify_full_source.py      # FULL-SOURCE.md 里 28 段 diff 能 patch 回原文 → 28/28 OK
```
