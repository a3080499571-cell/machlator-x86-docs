# AArchX → Android 剥离清单（Phase 1）

目标：把 AArchX 的 x86_64→ARM64 翻译内核抽出来，接到 Machlator 平台层上；丢掉它所有 macOS 专有的外壳。

统计口径：`aarchx/src`（= mont127/AArchX `main`，2026-12-23）。
`mac` 列 = 命中 `mach_*`/`pthread_jit*`/`MAP_JIT`/`sysctl`/`dyld_shared_cache`/`OSCacheControl`/`objc_*`/`dispatch_*`/`dlopen|dlsym` 的次数（含注释）。

## 1. 直接可用：纯算法文件（mac 依赖 = 0）

| 文件 | 行数 | 内容 |
|---|---:|---|
| `decode.c` | 4,442 | x86-64 / i386 → 548 操作内部 IR |
| `a64emit.c` + `include/ocerz/a64emit.h` | 1,022 | ARM64 指令发射 |
| `flags.c` | 246 | x86 flags 语义 |
| `flags_live.c` | 312 | flags 按需计算 |
| `interp_sse.c` | 2,542 | SSE 解释器参考执行 |
| `x87.c` | 1,277 | x87 软浮点（用 `<arm_acle.h>`，通用） |
| `interp.c` | 1,947 | 参考解释器主体（只经 `dyldapi` 解析 3 个符号：`_objc_exception_throw`、`_cxa_throw`、`dyldapi_dispatch`） |
| `leaf.s` | 600 | arm64 原地 `strlen`/`memcpy` 等 11 个例程 |
| `abicall.s` | 237 | System V x86-64 ↔ Apple arm64 调用跳板 |

合计约 **12,600 行**，几乎可以直接拿（`interp_ext.c` 的 1 处 `mach/mach_time.h` 改掉即可）。

## 2. 必须剥离/重写的部分

### `jit.c`（33,092 行，核心，但混着 macOS API）

命中：`pthread_jit_write_protect_np` **46 处**、`mach_vm_read_overwrite` 3 处、`mach_absolute_time`（17314/17366 行附近）、`sysctl` 2、`OSCacheControl` 35（含注释）。

| 要改的 | 位置（约） | Android 替代 |
|---|---|---|
| JIT 内存分配 `MAP_PRIVATE\|MAP_ANON\|MAP_JIT` | 29893 | `mmap(PROT_READ\|PROT_WRITE\|PROT_EXEC)` 或 W^X 分页切换（Android 10+ 限制执行权限，需实测） |
| `pthread_jit_write_protect_np(0/1)` 46 处 | 多处 | 删掉 / 换成 `mprotect` 写窗口 |
| `mach_vm_read_overwrite` | 3102、3130 | 直接读（指针解引用 + `process_vm_readv` 或普通 memcpy） |
| `mach_absolute_time` + timebase | 17314–17366 | `clock_gettime(CLOCK_MONOTONIC_RAW)` |
| `sysctl`（hw.cachelinesize 等） | — | `sysconf(_SC_LEVEL1_DCACHE_LINESIZE)` 或从 `/sys` 读 |
| `OSCacheControl` 的 `sys_icache_invalidate` | — | `__builtin___clear_cache` |
| 线程/信号模型（`thread_act` 等） | — | Machlator 已有的 Android 信号处理 |

**翻译逻辑**（块翻译、块链、superblock、寄存器分配、`ocerz_jit_step` / `ocerz_jit_create` / `ocerz_jit_aot` 入口）不依赖 macOS，保持原样。

### `cpu.h`（7767 字节的 CPU/VM 状态）

- 布局要求：`xmm[]` 16 对齐、`ras[]` 紧跟其后（JIT 用 ±504 字节 immediate 偏移直访）——**移植时字段顺序不能动**；
- 结构体里有 Mach 相关字段（`sendring_*`、`last_rcv_name` 等 Mach 端口记录）→ Android 不需要，但为保持 JIT 偏移布局要么保留占位、要么重排（重排就要改 JIT 里所有 immediate offset，风险高）。**建议：保留结构、字段置空/删逻辑，不动偏移。**

### `vm.c`（5,055 行，262 命中）

- 客户地址↔宿主地址映射（4KB guest / 16KB host 页）→ 必须重写：Android 是 4KB 页（本机内核 6.6.127-…-**4k**），简化；
- `mach_vm_*`（73）→ `mmap/mprotect`；
- `dispatch_*`（178）→ 删/换。

### `mem.c`（2,624 行，67 命中）

`mach`（38）+ `sysctl`（9）→ 同上。

### 不移植（整块丢弃）

| 文件 | 行数 | 为什么 |
|---|---:|---|
| `syscall.c` | 9,327 | XNU/BSD/Mach syscall 实现（`mach` 419 处）；Machlator 有自己的 Darwin 层 |
| `dyld.c` | 8,658 | Apple 共享缓存 / dyld |
| `dyldapi.c` | 2,748 | dyld API 符号 |
| `bridge.c` / `sysbridge.c` | 6,974 | native mode 调 Mac 框架 ↔ 换成 Machlator 的 shim 桥 |
| `objcbridge.c` / `objcclass.c` | 5,998 | 同上（Machlator 有自己的 ObjC runtime） |
| `cache.c` / `cacheguest.c` / `cache_holder.c` / `apidb.c` / `vdylib.c` / `tcache.c` | 8,337 | Apple 共享缓存与 native mode 的 API 数据库 |
| `m32_*.c`（约 28 个文件） | ~18,000 | 32 位 i386 支持（还牵 macOS 框架）；**已放弃，不做**（2026-12-29 决定） |
| `main.c` / `report.c` | 1,461 | CLI 外壳 |

## 3. 工作量分档

| 档 | 内容 | 相对 |
|---|---|---|
| **可直接编译/拿过来** | decode / a64emit / flags* / interp* / x87 / leaf.s / abicall.s（~12.6k 行） | 1 |
| **改 API 后可用** | `jit.c` 翻译逻辑 + 7 类 macOS API 替换 | 2–3 |
| **重写** | `vm.c` 内存映射（Android 4KB 页，简化）、接入 Machlator 的 loader/signal/线程 | 3–5 |
| **不用** | syscall/dyld/bridge/objcbridge/cache*/m32_* | 0 |

## 4. 接口对接点（设计）

```
frontend-macho（已写）  ── 解析 raw x86_64 Mach-O → 段/入口
        ↓
  [新] vm.c-Android       ── 4KB 页映射、JIT 内存(mmap RWX/mprotect)、SMC 写保护
        ↓
  decode.c → a64emit.c    ── 翻译核心（直接拿）
        ↓
  jit.c 翻译逻辑           ── 块链/superblock/flags 懒算/寄存器分配（改 API）
        ↓
  ABI 桥（自研）           ── 借 abicall.s 的 System V↔Apple arm64 跳板思路
        ↓
  Machlator 平台层         ── Darwin/ObjC/AppKit/Metal→Vulkan（现成）
```

## 5. TSO 三档（Cross86 策略，移植到 AArchX 的 ordered/plain 机制上）

| 档 | 对应 Cross86 | Android 实现 |
|---|---|---|
| Relaxed | `TsoMode::Relaxed` | 编译期不插约束（单线程对） |
| AcqRel | `TsoMode::AcqRel` | 标量 load 用 `LDAPUR`（本机有 LRCPC2 ✔）、store 用 `STLR`；向量用 `DMB`（本机无 LRCPC3） |
| Adaptive | `adaptive_tso` | 单线程→Relaxed；`ocerz_jit_thread_appears` 检测到第二线程→切 ordered |

AArchX 已有现成入口：`ocerz_jit_require_ordered()`、`ocerz_jit_thread_appears()`、`ocerz_jit_hwtso_thread()`（硬件 TSO，Android 上永远失败/忽略）、`ocerz_hwtso_enable()`。

### 本机（SM8750 / Oryon）实际特性

| 特性 | 有吗 | 来源 |
|---|---|---|
| FEAT_LRCPC（`LDAPR`） | ✅ | `cpuinfo lrcpc`、HWCAP bit 15 |
| FEAT_LRCPC2（`LDAPUR`） | ✅ | `cpuinfo ilrcpc`、HWCAP bit 26 |
| FEAT_LSE | ✅ | `cpuinfo atomics` |
| FEAT_LSE2（`uscat`） | ✅ | `cpuinfo uscat` |
| FEAT_LRCPC3（向量 TSO） | ❌ | 无 `lrcpc3` |
| 硬件 TSO 位（ACTLR.TSOEN） | ❌ | 骁龙无 |

## 6. 许可

- AArchX：**LGPL-2.1**（or later）—— 动态库形式链接可接受；修改 AArchX 的文件必须按 LGPL 开源；登记 `THIRD_PARTY_NOTICES.md` 和 APK `assets/licenses/`。
- Cross86（仅借策略思路）：MIT / Apache-2.0，不涉及。
