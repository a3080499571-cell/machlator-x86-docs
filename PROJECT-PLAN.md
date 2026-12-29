# Machlator x86_64 Mac 游戏翻译层 — 项目方案

> ⚠️ **本文写于方案阶段，里面的 Cross86 路线后来被放弃**：实际实现用的是 **AArchX**（x86_64→arm64 翻译内核），
> 只借了 Cross86 的 TSO 三档策略思路。**要看实际怎么做的，读 [PORTING.md](<PORTING.md>)**；
> 本文保留作为"当初为什么这么想"的历史记录。差异要点：
>
> | 本文（方案） | 实际（已完成） |
> |---|---|
> | Cross86（Rust）当翻译核心 | **AArchX**（C，`mont127/AArchX`）的内核 |
> | 写新的 x86_64 Mach-O loader | 用 AArchX 的 `loader.c`（原样） |
> | 自写 ABI thunk | 复用 AArchX 的 `abi.c` + `abicall.s` |
> | 桥 = Cross86 的 native call 接口 | 桥 = **syscall class 3** + `android_bridge.c` |
> | Phase 1 要 2–4 周 | 已完成到"打进 APK"（见 [PROGRESS.md](<PROGRESS.md>)） |

> 目标：给 Machlator 现有的 macOS 兼容平台层增加一个 **x86_64 代码翻译前端**，让纯 Intel（x86_64）Mac 游戏和 arm64 游戏一样"能起就起"，进入同一个 TRY 池子。
> 翻译层是**一次性基础建设**，不是逐游戏适配。

---

## 1. 一句话结论

Machlator 已经有完整通用的 macOS 兼容层（arm64 Mach-O 加载 + Darwin/ObjC/AppKit 框架 + Metal→Vulkan + AIR→SPIR-V）。现在唯一卡住纯 x86_64 Mac 游戏的，是 `hasArm64` 这一道门槛。方案是：用 **Cross86**（Rust，x86/x86-64→ARM64 动态二进制翻译）把 x86_64 代码翻译成 arm64，再让它进入**同一个平台层**。翻译层做完后，所有 x86_64 Mac 游戏都能直接尝试运行；逐游戏修补只在"运行暴露问题后"发生，和现有 arm64 游戏的维护方式完全一样。

---

## 2. 现状与认知对齐（关键，避免再次跑偏）

### 2.1 Machlator 已有什么

| 层 | 内容 | 是否与 CPU 架构有关 |
|---|---|---|
| Mach-O 加载器 | `runtime/loader`：目前只认 arm64（`kCpuTypeArm64`） | **有关**（需加 x86_64 slice） |
| Darwin 系统层 | syscall、signal、线程、文件 | 无关，直接复用 |
| Objective-C runtime | `runtime/objc` | 无关（但 ABI 需桥接） |
| 框架层 | Foundation/AppKit/GameController/IOKit/CoreAudio… | 无关，直接复用 |
| Metal→Vulkan | `runtime/graphics`：AIR→SPIR-V 着色器翻译 + 管线缓存 | 无关，直接复用 |
| 内存/游戏 profile | `runtime/profiles` | 无关（按 bundleId 挂） |

### 2.2 "23 个已适配" 的真实含义

- **不是白名单**。它们是 `GameLibrary.CONFIRMED` 里的 bundleId 集合，只用于显示 "SUPPORTED" 徽章。
- **不在名单里的 arm64 游戏 = TRY 状态**，一样会尝试运行（README 明确写 "Most other Unity games start without problems"）。
- 所以"逐游戏适配"从来不是**启动前置门槛**，而是**运行失败后的修补**（补 API、修着色器、调内存）。

### 2.3 x86 层的定位

```
所有 Mac 游戏
  ├─ arm64 / universal  → 现有平台层（能起就起）
  └─ 纯 x86_64         → Cross86 翻译 → 同一平台层（能起就起）
```

翻译层**不挑游戏**，只做"x86_64 指令 → arm64 指令"。做完后 x86 游戏与 arm64 游戏进入同一 TRY 池子。

---

## 3. 技术选型：Cross86

| 维度 | 结论 |
|---|---|
| 项目 | [asLody/cross86](https://github.com/asLody/cross86) |
| 能力 | x86 & x86-64 → ARM64 动态二进制翻译，纯 Rust |
| 覆盖 | x87、AVX2、x86 内存序（TSO）、自修改代码、共享代码缓存 |
| 许可 | MIT / Apache-2.0 双许可 |
| 结构 | `x86-lifter` → `aarch64-ir` → `aarch64-codegen`/`backend-aarch64`（翻译核心，no_std，与 OS 无关）；`runtime`（JIT 编排）；`frontends/`（Linux/Windows 前端）|
| 缺什么 | **没有 Mach-O 前端、没有 Android 前端**——这是我们要写的 |

选它而非 FEXCore/Box64 的理由：纯 Rust 便于嵌入、许可证宽松、明确支持 x87/AVX2/TSO（旧 Mac 游戏的关键难点）、活跃维护（2026-12 仍在更新）。

---

## 4. 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│  Machlator 现有平台层（复用，架构无关）                         │
│  Darwin syscall · ObjC runtime · AppKit/Foundation/Metal…   │
│  Metal→Vulkan · AIR→SPIR-V · profiles                        │
└──────────────────────────▲──────────────────────────────────┘
                           │  arm64 代码（翻译后的）
┌──────────────────────────┴──────────────────────────────────┐
│  新增：x86_64 前端（本项目要做）                               │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────┐  │
│  │ Mach-O 加载器  │→ │ Cross86 翻译   │→ │ ABI 桥接层   │  │
│  │ (x86_64 slice) │  │ x86→arm64 JIT  │  │ x86↔arm64 调用│  │
│  └────────────────┘  └────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
                           ▲
                   纯 x86_64 游戏二进制
```

核心接口是 **C ABI 一层**：Cross86 是 Rust，Machlator runtime 是 C++。方案：Cross86 核心编译成 `libcross86.so`（用 `extern "C"` 导出入口），`libmachlator.so` 通过 `dlopen` 调用（仿照现有 `libmlr_lsfg.so` 的加载方式）。

---

## 5. 分阶段实施计划

### Phase 0 — 可行性验证（已完成 ✅）

| 项 | 状态 |
|---|---|
| Cross86 ARM64 Linux CI（loader-linux + guest 测试 + ISA 测试）| ✅ run 51969298028 |
| Android 交叉编译（`android-smoke` cdylib，runtime+backend 链接成功）| ✅ run 51972600401 |
| 结论 | 翻译核心跨 OS 可用，Android 目标可编 `.so` |

### Phase 1 — ABI 桥与最小链路（目标：跑通一个命令行 x86_64 Mach-O）

目标：一条最细的管道证明"x86_64 Mach-O → 翻译 → 调用 Darwin shim → 返回"。

任务：
1. **x86_64 Mach-O 加载器**：扩展 Machlator 的 `macho_parser` / `MacBundle`，支持 `CPU_X86_64` slice、dyld chained fixups、重定位、TLS、ObjC sections。参考 Cross86 `frontend-linux/elf.rs` 与 Machlator 现有 loader。
2. **翻译器接入**：把 Cross86 的 `backend-aarch64` 接到加载器后；定义"翻译单元 → 可执行内存" 的接口。
3. **ABI thunk 层**：System V AMD64 ↔ AArch64 的调用约定桥（参数、栈对齐、结构体传值/返回、varargs、xmm）。这是 Opp/ObjC 消息分发的关键。
4. **冒烟测试**：一个 x86_64 命令行程序，`printf`/文件读写/`objc_msgSend` 都各打一个洞，跑通。

**验收标准**：一个不含图形的最小 x86_64 Mach-O 命令行程序，在 Android 上经翻译执行，能正确读写文件并输出结果。**估算：2–4 周（单线程业余）**。

### Phase 2 — 图形游戏最小可玩（目标：进一个最简单的 x86_64 Metal 游戏菜单）

任务：
1. 完成 Metal/ObjC 的 ABI 桥（此前只有命令行的洞）。
2. 处理游戏进程模型：线程、signal、`SIGSEGV`（Machlator 已有 fault 处理）、TLS、栈。
3. 接 JIT 内存权限与 Android W^X 约束。
4. 选一个**小而简单**的 x86_64 Metal 游戏作靶（候选：老独立 Unity 游戏或小 Mac 移植）。

**验收标准**：游戏能进入菜单、有画面、能响应输入。**估算：4–8 周。**

### Phase 3 — 并入 Machlator 打包与产品化

任务：
1. `tools/build_apk.py` 增加 `build_cross86()`，把 `libcross86.so` 打进 APK。
2. `MacBundle.kt` / `StoreListing` / `StoreTab` 增加 x86_64 分支与状态文案。
3. `THIRD_PARTY_NOTICES.md` + `assets/licenses/` 加 Cross86 的 MIT/Apache-2.0 声明。
4. Docker/CI：在 `toolchain.py` 或 workflow 中管理 Rust Android 工具链。

**验收标准**：普通 APK 内转发运行一个 x86_64 Mac 游戏，全程无需手动编译。**估算：2–3 周。**

### Phase 4 — 性能与正确性调优（持续）

- TSO 策略（`CROSS86_TSO_MODE`）：骁龙无硬件 TSO，软件模拟是性能大头；先测正确性，再按游戏调 `AcqRel`/关闭开关。
- x87 精度、AVX2 覆盖、动态缓存热路径。
- 逐游戏修复：未实现 API、着色器、内存（与 arm64 主线同节奏，**非前置门槛**）。

---

## 6. 性能预期（诚实版）

| 场景 | 预期 |
|---|---|
| GPU 瓶颈游戏 | FPS 损失可能 10–20% |
| CPU 瓶颈游戏 | 20–35% 或更多（软件 TSO 是大头）|
| 参照：Rosetta 2（硬件 TSO）| 78–79% Geekbench，即损失 ~21% |
| 参照：Box64 纯 CPU | ~57%，即损失 ~43% |

结论：**别按 10–15% 设期望，准备 20–35% CPU 开销**。真机的降频/功耗墙会放大这个数。GL/GPU 受限的老游戏可能不错，CPU 密集的老游戏要降低预期。

---

## 7. 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| 骁龙无硬件 TSO | 正确性/性能 | 用 Cross86 的 TSO 开关策略，先正确后调优 |
| 32 位 i386 老游戏 | 仍需另一套 32 位翻译 | **已放弃（2026-12-29 决定）**，只做 x86_64 |
| x86 游戏全新地雷（缺失 API/着色器）| 打磨耗时 | 与 arm64 主线同节奏，按 issue+日志修，非前置 |
| Rust↔C++ ABI / 构建链 | 集成复杂度 | 用 C ABI 薄封装，dlopen 加载，独立 .so |
| 与上游 Machlator 维护者范围冲突 | 是否接受该架构 | 先 RFC issue 讨论，不动主线；作为 fork 实验先跑通 |
| 无现成 Mach-O x86 前端可抄 | 开发量 | 参考 Cross86 ELF 前端 + Machlator 现有 loader |

---

## 8. 已完成记录（可复现）

| 仓库/分支 | 内容 |
|---|---|
| `a3080499571-cell/Machlator` · `zh-cn-polish-clean` | 中文精修 16 条 + localizedProblem 修复 + follow_system 补漏（PR 向 EasonZys26#1）|
| `a3080499571-cell/Machlator` · `ci-checks` | Checks workflow + CONTRIBUTING（PR K1rAQu#201）|
| `a3080499571-cell/cross86` · `android-check` | android-smoke cdylib + android-check workflow |
| `a3080499571-cell/cross86` · main | ci-verify workflow（ARM64 Linux 验证）|

---

## 9. 下一步（立即执行项）

1. **Phase 1 起步**：写 x86_64 Mach-O 加载器的最小实现（先解析 header + 一个最简单的 LC_SEGMENT_64 + 代码段，交给 Cross86 翻译）。
2. 在 Machlator fork 上开 RFC issue，说明"加翻译层，不动现有 23 个适配"的方案，探测维护者态度。
3. 并行：把 android-smoke 的 `.so` 真机 `dlopen` 验证（抢在 Phase 1 前面确认 Android 加载路径）。

**建议先做第 2 条（RFC 定位单），因为它影响后面投入是否进入主线；Phase 1 代码可先在 fork 演进，不阻塞。**