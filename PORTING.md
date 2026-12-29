# 我们是怎么移植的 · 移植讲解

> 面向：一个第一次看这个项目的人，或者一个 AI。读完这篇应该能画出整条链路、说出每层在干什么、为什么这么切。
> 细节：源码全文 [FULL-SOURCE.md](<FULL-SOURCE.md>)；进度 [PROGRESS.md](<PROGRESS.md>)；位置 [SOURCES.md](<SOURCES.md>)。

---

## 0. 一句话

**把 AArchX（一个 macOS 上的 x86_64→arm64 翻译器）的翻译内核剥出来，搬到 Android，接到 Machlator 现有的 macOS 平台层上。**
这样纯 Intel（x86_64）的 Mac 游戏也能进 Machlator 的 "能起就起" 池子，而不是只有 arm64 游戏。

```
        原 arm64 游戏（Machlator 一直支持的）
           └─ Machlator 平台层 ──→ Android

        纯 x86_64 游戏（新增的）
           └─ AArchX 翻译内核（搬过来的）──┐
                                          ├─→ Machlator 平台层 ──→ Android
                                          桥（我们写的）──┘
```

翻译层是**一次性基建**：不是逐游戏适配，做完之后所有 x86_64 Mac 游戏都走同一条路。

---

## 1. 起点：为什么是 AArchX

| 候选 | 结论 |
|---|---|
| **AArchX**（`mont127/AArchX`，前身 Ocerz） | ✅ **选它**。x86_64→arm64 全栈：解码 → IR → arm64 代码生成 → JIT → 信号/线程/内存序；C 写的，一行行能读；LGPL-2.1；纯算法部分（decode/a64emit/flags/interp/x87）**零 macOS 依赖**，能整个拿走 |
| Cross86（Rust） | ✗ 用过（Phase 0 的可行性验证跑过 CI），后来放弃：翻译核心是 Rust，要嵌进 C++ 的 Machlator 得跨 FFI；而且它只有 Linux/Windows 前端，没有 Mach-O。**只借了它的 TSO 三档策略思路**（`Relaxed`/`AcqRel`/`Adaptive`），没用它的代码 |
| FEXCore / Box64 | ✗ 不合适（FEX 是 x86→ARM 的 Linux 方案，Box64 偏 32 位） |

一句话：**AArchX 的"翻译"部分能直接拿来，只有"macOS 外壳"要剥。**

---

## 2. 剥壳：留什么、丢什么

AArchX 原来是一个 macOS 上的命令行工具（跑 x86_64 的 macOS 二进制）。我们只要它的翻译能力，不要它的 macOS 外壳——因为 **Machlator 已经有自己的 macOS 平台层**（Darwin/ObjC/AppKit/Metal→Vulkan）。

```
AArchX 原样                          我们留的                    我们丢的（Machlator 自己有）
├─ decode.c         x86→IR        ├─ 翻译内核（纯算法）      ┌─ syscall.c      XNU syscall 实现
├─ a64emit.c        IR→arm64      │   decode/a64emit/flags  │  └→ Machlator 的 Darwin 层
├─ flags*.c         标志位         │   interp*/x87/jit       ├─ dyld.c / dyldapi.c  Apple 共享缓存
├─ interp*.c        参考解释器     │   leaf.s / abicall.s    │  └→ Machlator 的 loader
├─ x87.c            软浮点         │                        ├─ bridge.c / sysbridge.c  native mode
├─ jit.c            JIT（**混 macOS API**）                  ├─ objcbridge.c / objcclass.c
│                     └→ 垫片替换   └─ 剥掉 macOS 外壳         │  └→ Machlator 的 ObjC runtime
├─ vm.c / mem.c     内存映射       改 API，不变翻译逻辑       ├─ cache*.c / vdylib.c / apidb.c  翻译缓存
│                     └→ mmap       │                        ├─ m32_*.c  32 位 i386（~18k 行；已放弃，不做）
└─ …                (5 万行左右)   └─ …                     └─ main.c / report.c  CLI 外壳
```

**剥壳的三种手法**（对应 11 个改过的文件 + 6 个新文件）：

| 手法 | 用在哪 | 具体 |
|---|---|---|
| **垫片（shim）** | `include/ocerz/android_compat.h`（491 行） | 把 macOS API 写成 Linux/Android 的等价物：`MAP_JIT` → `mmap`、`pthread_jit_write_protect_np` → 空操作、`sys_icache_invalidate` → `__builtin___clear_cache`、`clock_gettime_nsec_np` → `clock_gettime`、`mach_*` → 桩、`os_unfair_lock` → `pthread_mutex`、ucontext 字段映射… 全部 `#if !__APPLE__`，**不动 macOS 构建** |
| **条件编译** | `jit.c` `vm.c` `mem.c` `cpu.c` `loader.c` `interp_ext.c` `tcache.c` `abi.c` `types.h` | 头文件 `#if defined(__APPLE__)` 包一下；`execinfo.h` 按 Android API 级别 gate（见 §7 坑） |
| **弱桩（weak）** | `src/android_stubs.c`（104 行） | 被丢掉的模块（bridge、blocks…）还被 `abi.c` 引用 → 写 `__attribute__((weak))` 空桩，链接时填上，不真调用 |

外加两个"自写的小功能"填补 AArchX 原来靠 macOS 提供的东西：

| 新文件 | 替代了什么 |
|---|---|
| `src/android_syscall.c`（约 340 行） | AArchX 的 `syscall.c`（9,327 行，全 XNU）。我们只写最小集：`exit/read/write/close/lseek` + `mmap/munmap/mprotect/madvise` + `bsdthread_create/register/terminate`，其余 `ENOSYS` |
| `src/android_run.c` / `android_bridge.c` / `android_imports.c` | AArchX 的 `bridge.c` / `objcbridge.c` / `dyld` 的三小块替代（见 §4） |

---

## 3. 架构：五层，一条竖线

```
                      x86_64 Mach-O（游戏可执行文件）
                                │
   ①  loader.c（AArchX 原样）  │  读段 → ocerz_mem 映射（guest 地址空间）
                                │  ocerz_load_image / ocerz_setup_stack
                                ▼
   ②  JIT（AArchX，剥壳后）    │  decode → a64emit → arm64 代码写进 mmap(RWX)
                                │  ocerz_jit_step：翻译块并执行
                                ▼
   ③  syscall（自写）          │  guest 执行 syscall → ocerz_handle_syscall
      android_syscall.c        │  class 2 = BSD 号（write/exit/…）
                                │  class 3 = **我们的 ABI 桥**（见 ④）
                                ▼
   ④  ABI 桥（自写）           │  guest 用 x86 调用约定 → 我们按签名搬到 arm64 寄存器
      android_bridge.c         │  → 调宿主 C 函数（Machlator 的 shim）→ 结果写回 rax/xmm0
      android_imports.c        │  导入绑定：Mach-O 的 __la_symbol_ptr/__got 槽 → 我们写的 x86 stub
      （复用 abi.c）            │  → 该 stub 就是 "mov eax,(3<<24)|n; syscall; ret"
                                ▼
   ⑤  Machlator 平台层（现成，不动）
      Darwin 层 / ObjC runtime / Foundation / AppKit / Metal→Vulkan / AIR→SPIR-V
```

**关键点：guest 从头到尾以为自己在跑 macOS**——它看到的 syscall 号是 Darwin 的，它调的函数名是 `_write`、`_malloc`、`objc_msgSend`；我们只是把这些在底下接进了 Machlator。

---

## 4. 四个"接口点"（最值得看的部分）

为什么只有这四个？因为 AArchX 与 Machlator 之间只有这四条边。

### ① guest 内存：`ocerz_mem_init(lo, hi)`

- AArchX 自己管一套 guest 地址空间：`ocerz_mem_init(0x100000000, 0x900000000)` 先 `mmap(PROT_NONE)` 预留 32 GB 虚拟地址（**只占虚地址，RSS 很小**），再用 `ocerz_map_anywhere` 从里面分配。
- guest 地址 → 宿主地址：`ocerz_g2h(gaddr)` = `gaddr + ocerz_guest_base`。**所有跨边界的指针都要过它**（`abi.c` 的 `'p'` 类、syscall 的缓冲区都自动做）。
- Machlator 那边的内存是 **identity**（guest 地址 == 宿主地址）；我们这边不是——所以**两边地址不能直接互传**（见 §7 坑）。

### ② 系统调用：`ocerz_handle_syscall(vm, cpu)`

- guest 执行 `syscall` 指令 → AArchX 调 `ocerz_handle_syscall`。原版是 9,327 行的 XNU 实现；我们换成 257 行的最小集：
  - **class 2（BSD）**：`exit(1)`、`read(3)`、`write(4)`、`close(6)`、`lseek(199)` → 直接 `syscall(SYS_xxx)`；`mmap(197)`/`munmap(73)`/`mprotect(74)`/`madvise(75)` 走 `ocerz_mem` 的 guest arena（匿名映射；文件映射 `ENOSYS`）；其余 `ENOSYS`
  - **class 1（Mach trap）**：返回 -1（Android 没有 Mach）
  - **class 3**：→ 我们的 ABI 桥（④）
- **返回约定照抄 Darwin**：成功 `rax = 值`、`PF|AF`；失败 `rax = errno`、`CF|ZF|PF`（`libSystem` 的桩看 CF 判断错误）
- 线程：`bsdthread_create(360)` / `bsdthread_register(366)` / `bsdthread_terminate(361)` —— Darwin 的线程创建路径（`pthread_create` 底下就是这三个）。**新线程 = 复制 guest CPU 状态 + `pthread_create` + `ocerz_vm_run_cpu`**。Linux 的 `clone` 我们没实现（Darwin 的 x86 程序不调它）。

### ③ 导入符号：`android_imports.c`（**这是最关键的一步**）

一个 x86_64 Mach-O 调外部函数（`_write`、`_malloc`）时，编译器生成的是：

```
__stubs:  jmp qword ptr [rip + disp]  ──→  __la_symbol_ptr 槽里的指针（dyld 填的）
```

**AArchX 的 loader 不处理这些**（它原版靠 macOS 的 dyld 填）。我们做的是：

1. 读 `LC_SYMTAB` / `LC_DYSYMTAB`，找出所有**未定义外部符号**（`n_type` = N_UNDF+N_EXT，`n_value` == 0）
2. 拿名字去桥里查（`ocerz_android_bridge_lookup("_write")`）→ 得到入口号 `n`
3. 在**自己 mmap 的一页**里写一个 8 字节的 x86 stub：`mov eax, (3<<24)|n ; syscall ; ret`
4. 把 `__la_symbol_ptr` / `__got` 槽指向这个 stub

于是 guest 调 `_write` 时：跳槽 → 跳我们的 stub → `syscall`（class 3）→ `android_bridge.c` → 宿主函数。

> **坑**：不能改 `__stubs` 的 rel32 跳转——镜像在 `0x100000000` 附近、stub 页在 `0x300804000` 附近，相距 >2GB，rel32 会被截断。而 `__stubs` 本身就是 `jmp [rip+disp]`，**只写槽就够了**。

### ④ ABI 调用约定：`android_bridge.c` + `abi.c`

**x86-64 System V** 与 **Apple arm64** 的调用约定不同：参数在哪些寄存器、浮点参数怎么数、结构体怎么传、谁负责扩展窄整数……

我们不手写这个——**复用 AArchX 的 `abi.c`**（1,989 行，本来是给 native mode 的"调到 Mac 框架"用的）：它用**签名**描述每个函数（如 `l(ll)` = 返回 64 位、两个 64 位参数、`d(d)` = double(double)），然后：

```
读 guest 寄存器（RDI/RSI/RDX/RCX/R8/R9 + XMM0-7 + 栈）
   → 按签名搬到 arm64 寄存器（x0-x7 / v0-v7）
   → 调宿主函数
   → 结果写回 rax / xmm0
```

**入口约定**（我们定的）：`rax = (3<<24) | 入口号`，其余 syscall 参数寄存器就是被调函数的实参。

**注册**：`ocerz_android_bridge_register_named("_write", &darwin_write, "l(iip)")`。

> **坑**：`ocerz_abi_perform` 结束时会把 `cpu->rip` 设为「栈上的返回地址」（它是给 `call` 指令桥设计的）。从 syscall 触发时栈上不是返回地址 → **必须保存/恢复 rip 与 rsp**。

### ④的落地：把 Machlator 的符号表批量灌进来

Machlator 的 `SymbolResolver` 有 739 个 Darwin shim（`_write`、`_malloc`、`objc_msgSend`…）。`runtime/x86/x86_bridge.cpp` 做：

```
dlopen("libocerz.so") → dlsym(ocerz_android_bridge_register_named)
  → resolver.host_symbol_snapshot()  → 逐个 register(name, addr, "l(LLLLLL)")
```

签名统一用 `l(LLLLLL)`（6 个 64 位整数参数，rax 返回）——**不知道真签名时的安全超集**：参数寄存器全传过去，结果从 rax 拿（`printf` 这类变参也吃得住）。

---

### ⑤ ObjC 消息发送：`android_objc.c` + `android_objc_enc.c`（第五个接口点）

`objc_msgSend` 不是普通函数——它是"查表 + 跳到实现，参数寄存器原样不动"的蹦床。签名在调用到达时才知道：

```
guest: rax=(3<<24)|n(动态条目)  rdi=receiver  rsi=SEL  rdx..xmm..=方法自己的参数
  ↓ class 3 → is_msgsend 条目
android_objc.c:
  ① sel_registerName 内部化：__objc_selrefs 槽 → 宿主 runtime 的 SEL 指针（否则 guest 的
     @selector 与宿主 SEL 不是同一地址，按地址比较会失败）
  ② object_getClass(receiver) → class_getInstanceMethod(cls, sel) → method_getTypeEncoding
  ③ encoding → notation（android_objc_enc.c，抽自 objcbridge.c 的 ob_conv/ob_notation）
  ④ ocerz_abi_parse → ocerz_abi_perform(宿主 objc_msgSend)  ← 同 ④ 的 ABI 引擎
```

**identity 内存**：ObjC 对象在**宿主堆**上，guest 要直接解引用 `isa`；于是 guest 地址空间必须是宿主地址空间
（`guest_base == 0`，`OCERZ_IDENTITY` → `ocerz_mem_init_identity_at(镜像 vmaddr, 32GB)`；同时把
`identity_arena` 的 macOS low-shadow 检查放宽到只在 `__APPLE__` 生效）。

**验证**：`test_objc` / `test_objc_fe`（真 selref + msgSend，exit 14）/ `test_objc_cls`（数据符号类对象，exit 8）三件套，本机 + 云端 + **VMOS 真机**都过。

**还差**：`__objc_classlist`（guest 自定义类的注册）、proxy/forwarding、超长参数/结构体返回的完整覆盖。

**数据符号**：类引用（`_OBJC_CLASS_$_NSObject`）不是函数——它的槽里要写**宿主类对象的地址**，不是 stub 地址。所以桥里有一张数据符号表，`_OBJC_CLASS_$_*`/`_OBJC_METACLASS_$_*`/`__NSConcrete*` 那些走 `register_data`；导入绑定时按**间接符号表**（`section.reserved1` + `indirectsyms`）定槽位，不是按未定义符号的先后顺序。

## 5. 一条完整调用链（把上面四步串起来）

guest 里一句 `call _write`（x86 机器码）：

```
x86: call _write
  ↓ （__stubs 的 jmp [rip+disp]）
__la_symbol_ptr[0]  ← 我们写的指针 →  stub 页 0x300804000
  ↓
stub: mov eax, (3<<24)|n ; syscall ; ret
  ↓ （JIT 翻译这段，执行到 syscall）
android_syscall.c: ocerz_handle_syscall  → class 3 → ocerz_android_bridge_call(n)
  ↓
android_bridge.c: ocerz_abi_perform(&sig, fn, cpu)
  ↓  （abi.c：读 RDI/RSI/RDX → 搬到 x0/x1/x2）
Machlator 的 darwin_write(1, buf, len)
  ↓
write(2, ...)  → 看到 "hello from x86_64 on Android"
```

**这就是我们跑通的最小证明**（整条链没有一处是"假设"）：

| 测试 | 证明什么 |
|---|---|
| `x86_hello`（`write` + `exit`） | ② + ③：guest 的 syscall 与输出 |
| `x86_add3`（`ocerz_vm_call` 调一个 x86 函数） | ②：JIT 翻译并返回正确值 6 |
| `x86_bridge2`（class 3 调 add/mul3/half） | ④：ABI 桥（含 double） |
| `x86_imp`（`call _host_add`） | ③：导入绑定 |
| `x86_thr`（`bsdthread_create`） | ②：线程 |
| `test_tso` / `test_tso_mt` | 内存序三档 + 第二线程切有序 |

---

## 6. 为什么这么切（决策表）

| 决定 | 备选 | 为什么这么选 |
|---|---|---|
| 用 AArchX 而不是 Cross86 | Cross86 / FEXCore | C 写的可直接嵌 C++；纯算法部分零依赖；Cross86 是 Rust，FFI 成本高 |
| 剥壳而不是 fork 重写 | 重写 | 5 万行翻译代码重写不现实；剥掉 10 个模块、改 11 个文件就够 |
| 复用 `abi.c` 而不是自写 ABI 转换 | 自写 | 签名解析 + 寄存器搬运 + 结构体传值 1,989 行，自写是重复劳动 |
| 用 **syscall class 3** 当桥入口 | 直接改 guest 代码 / 用 `int 0x80` / 造一个假 dylib | syscall 是 JIT **已经会处理**的指令，不用改 JIT；class 3 是 Darwin 没用的号（class 1=Mach、2=BSD、0=indirect） |
| 改 `__la_symbol_ptr` 槽，不改 `__stubs` | 改跳转 | `__stubs` 的 rel32 跳超不过 2GB（见 §4③） |
| 桥表动态扩容到 4096 | 固定数组 | 原来 64 项；Machlator 739 个符号装不下 |
| 三档内存序（Relaxed/Adaptive/Ordered） | 只做一档 | 这台 SM8750 **没有硬件 TSO**（骁龙），但**有 LRCPC2**（`LDAPUR`，标量 load 用）；ordered 走 LDAPR/STLR，Relaxed 关掉排序做性能对照；Adaptive = 单线程 plain，第二线程出现切 ordered（AArchX 原生行为） |
| 不实现 `clone`，实现 `bsdthread_*` | 两个都做 | Darwin x86 程序的 pthread 走 `bsdthread_create`；`clone` 是 Linux 的 |
| 只做最小 syscall 集 | 一次做完 | 先跑通 hello；之后按需加（现在：exit/read/write/close/lseek + 3 个线程的） |

---

## 7. 关键踩坑（看源码前先知道这几条）

| 坑 | 症状 | 修 |
|---|---|---|
| **`ocerz_abi_perform` 会像 `ret` 一样弹栈** | 桥调用后 `rip` 跳到镜像基址（`0x100000000`） | 保存/恢复 `rip` 与 `rsp`（`android_bridge.c`） |
| **x86 syscall 第 4 参数是 `r10`**（不是 rcx） | `pth=0` → `ocerz_st(0xe0)` 段错误 | 测试汇编里写 `r10` |
| **`bsdthread_terminate` 不能返回 `OCERZ_STEP_EXIT`** | 整个 VM 退出 | 设 `cpu->terminated=1`、返回 `STEP_OK` |
| **stub 页地址被 `int` 截断** | `guest_addr=0x804000`（低 32 位） | `stub_for` 返回 `uint64_t` |
| **`__stubs` 的 rel32 超 2GB** | 崩到 `0x100804000` | 只写 `__la_symbol_ptr` 槽 |
| **`tso_mode` 不能是 `_Atomic int`** | clang 报 atomic 参数错 | 用普通 `int` + `__atomic_*` 内建 |
| **`android_run` 要设 `jit_plain_mem=1`** | Adaptive 却从 ordered 开始 | 补 `main.c` 的那行 |
| **`execinfo.h` 按 API 级别** | NDK r26d/API34 有 `backtrace`，我们的静态桩冲突 | 桩 gate 在 `API<33` |
| **guest 地址 vs 宿主地址** | Machlator 是 identity 映射，AArchX 有 `guest_base` 偏移 | `ocerz_g2h()` / `ocerz_h2g()` 跨边界转换；`abi.c` 的 `'p'` 类已自动做 |
| **clang++ 编 `.c`** | `-std=gnu11 not allowed with C++` | 加 `-x c`；但 `.s` 不能带 `-x c`（要分开标志） |
| **两份源码漂移** | AArchX fork 与 Machlator vendored 的 3 个文件不一致 | 同步（2026-12-27） |

---

## 7.5 已知 bug（CoreMark 抓到）

- **桥第 4 个参数（rcx）曾被 `syscall` 覆盖**（已修，里程碑 37）：x86 `syscall` 把返回地址写进 rcx，
  而 rcx 是第 4 个整数参数。stub 现为 `mov r10,rcx; mov eax,(3<<24)|n; syscall; mov rcx,r10; ret`，
  桥入口再 `rcx = r10`。回归：`tests/android/test_arg6.c`（host_sum6(1..6)=21）。
- **JIT hoist handoff 误译（已修，里程碑 39）**：`body_entry_for` 让链到目标跳过 body 开头 JMEMBASE 重算，跨 call 不成立；一个翻转 jcc 的 side 边走到它就会算错 CoreMark crcstate。修法：默认关 handoff（`OCERZ_HOIST_HANDOFF=1` 才开；实测关更快 26.2k vs 24.5k）。默认 JIT 现在 CoreMark「Correct operation validated」。

## 8. 现在到哪一步（诚实版）

✅ **已完成**（真机 / 云端都验过）：
- x86_64 Mach-O 加载 → JIT 翻译 → 执行（`x86_add3`→6、`x86_hello`→hello）
- syscall 最小集（含线程 `bsdthread_create`）
- TSO 三档 + 多线程自适应
- ABI 桥（class 3 → 宿主函数，含 double）
- guest 导入绑定（Mach-O 导入 → 桥）
- Machlator 的 739 个 Darwin shim 批量注册进桥
- 打进 APK（`libocerz.so` 1.66 MB，`assets/licenses/AArchX-LGPL-2.1.txt`）

✅ **已完成**（续）：
- **ObjC 消息桥**：guest 的 `objc_msgSend` → 宿主 runtime（`__objc_selrefs` 内部化 + 按方法 encoding 读签名 + identity arena）
- **C++ / ObjC 异常**：`android_bridge.c` 的 Itanium unwinder（compact `__unwind_info` → LSDA → landing pad；cleanup pad 走 `_Unwind_Resume` 两阶段；`__cxa_*` 与 `objc_exception_throw` 桥条目）——本机 + 云端 run 52109722687 `EXC OK`

❌ **还没有**（所以现在还不能跑真正的 x86 游戏）——按层列：

| 层 | 缺什么 |
|---|---|
| **Machlator 接入** | ✅ 启动接入（ti99ei）：`ProgramKind::kX86_64`、`game_runner` 分流 `run_x86_main` → `ocerz_android_run`、`x86::run` 设 `OCERZ_IDENTITY` / `OCERZ_TSO_MODE`。✅ Kotlin x86 分支（tv5kbl）：`MachO.runsHere` / `runnableFileType`、`StoreDownload` 的 rank 与 `REASON_X86_64`、UI 状态映射、`LibraryTest` 断言。**仍差**：真机跑一款 x86 游戏 |
| **签名** | ✅ 已完成：`x86_sig.hpp` 从 C++ 类型推导 notation——标量、指针、引用、回调 `c{...}`、结构体按值 `{ui}`（`struct_of<>` 特化）、变参（`variadic_named_notation_of` + `variadic_mode_of`，桥里有 variadic 条目：mode 1 尾随 int / 2 printf 格式串 / 3 scanf 指针）；generic 的 `L` 做 g2h。本机/云端 + **VMOS Android 15 真机** `VARARG OK` / `VA1 OK`；Machlator APK run `52067484488` 成功。✅ `long double`（`class_of<long double>` → `D`，`test_ld` 通过）。**`union_of<>` 与未列出结构体/union 的按大小整数回退（`{l…}`；>16 eightbyte 仍回退 generic）已做，里程碑 78 |
| **加载器** | ✅ 已加 `LC_LOAD_DYLIB`（+ WEAK / REEXPORT；LC_RPATH/@rpath/@loader_path 解析，里程碑 58）：解析依赖名 → 在 main 目录找 → `ocerz_load_dylib`（vmaddr 0 要 slide）→ export trie 建符号表（`src/android_dylib.c`；**递归加载依赖链**、dylib import 绑定带 slide，里程碑 72；**dylib 的 `+load` 与 C++ 静态构造器**在 setup_stack 之后按依赖顺序执行，里程碑 73）。✅ 另有：classic rebase opcode（`apply_classic_rebase`）、chained fixups（`apply_chained_rebase` / `apply_chained_fixups`，PTR_64/64_OFFSET）、TLS/TLV（`__thread_vars` 描述符 + 每线程块 + 首次使用拷模板，`test_tls`）、`__objc_classlist` guest 类注册（`android_objc.c`）。**仍差**：`union`、未列出的结构体（签名层回落 generic）；chained fixups 的 pointer_format 只支持 x86_64 用户态的 2/6（其它格式属 arm64e/32-bit/kernel cache，里程碑 79 核对） |
| **syscall** | 100 个 case：readlink/symlink/chown/fchown/fchmod/getentropy/statfs + getrusage/utimes/futimes + socketpair/setsockopt/getsockopt/shutdown + getrlimit/setrlimit/ftruncate/rename/chmod/umask/fsync/pread/pwrite + select + poll/getcwd/issetugid + exit/read/write/close/lseek + dup/dup2/pipe + getpid/getppid/getuid/geteuid/getgid/getegid/getdtablesize + gettimeofday + fcntl + ioctl + mmap/munmap/mprotect/madvise + **open/stat/fstat/lstat/access** + 信号（**sigaction/sigprocmask/sigaltstack/kill 真投递**：sigframe + sigtramp + sigreturn） + 3 个线程 + `getdirentries64/196` + `mkdir/rmdir/unlink/chdir`；**Mach trap 常用子集**（thread/task/host self、reply port、mach_msg send/recv、timebase）；**kqueue(362)/kevent(363)** 走 epoll（READ/WRITE/TIMER/USER）；**文件 mmap 已做**（MAP_PRIVATE / 只读 MAP_SHARED / 可写 MAP_SHARED + msync 回写，里程碑 49）；**网络已做**（socket/connect/bind/listen/accept/sendto/recvfrom/getsockname/getpeername，Darwin sockaddr 转换）；**信号已做**（sigframe 1032/768/104 + sigtramp + sigreturn + kill + sigsuspend 111 + sigwait 330 + pthread_kill 328 跨线程 + 线程表） |
| **ObjC** | 已做 `objc_msgSend` + selref + 数据符号 + **`__objc_classlist` guest 类注册**（`objc_allocateClassPair` / `class_addIvar` / `class_addMethod` / `objc_registerClassPair`，IMP 经 `ocerz_abi_callback_intern`；`__objc_data` 的 superclass/metaclass/cache 走 bind opcode）+ **`objc_msgSendSuper`/`Super2`** + **`objc_msgSend_stret`**（大结构体返回写入 guest 缓冲）+ **`objc_msgSend_fpret`**（long double 返回写 x87 ST0，里程碑 59）+ **`objc_msgSendSuper_stret`/`Super2_stret`**（super 的大结构体返回，kind 6/7，里程碑 62）+ **`forwardingTargetForSelector:` 快速转发**。✅ category（`__objc_catlist`/`__objc_catlist2` → `objc_register_categories`，方法走 `class_replaceMethod`，protocol 走 `class_addProtocol`，`__objc_protorefs` 重写成宿主 protocol）、✅ `+load`（`__objc_nlclslist`/`__objc_nlcatlist` → `ocerz_android_objc_run_loads`，`vm_call` 在 main 前执行）、✅ protocol（class 的 base_protocols 与 category 的 protocols，`test_objc_cat` 通过）。`forwardInvocation:` 慢转发已做（里程碑 75：宿主最小 NSMethodSignature/NSInvocation 类 + 寄存器快照 invocation）。block 桥已做（`blocks.c` 强符号：invoke/copy/object_assign，`test_block` 通过）。**方法类型缓存**：注册 guest 类时记下真实 encoding（Machlator 的 `method_getTypeEncoding` 固定 `v@:`），里程碑 74；宿主类占位 `"v@:"` 时按 selector 冒号数推签名（里程碑 80，仅整数/指针参数准确，浮点/结构体仍受限） |
| **异常** | ✅ 已做（tdylv2）：`android_bridge.c` 自带 Itanium unwinder（`__unwind_info` compact 表 → LSDA → landing pad，两阶段；`__cxa_allocate_exception/free/throw/begin_catch/end_catch/rethrow`、`_Unwind_Resume`、`__gxx_personality_v0`/`__objc_personality_v0` 返 CONTINUE_UNWIND、`_objc_exception_throw/begin_catch/end_catch`；基础类型 typeinfo + typeinfo vtable + `_OBJC_EHTYPE_id` 走 data 表）。本机/云端 `EXC OK`（exc1=7、exc2=5 cleanup、exc3=30 不匹配+rethrow+catch(...)、objc=0x34）。✅ catch 基类已做（`__si_class_type_info` base 链；classic bind 扩到 `__const` 后 vptr 才正确）；✅ 边角已做（里程碑 44）：`__cxa_call_unexpected`（重抛当前异常）、`__cxa_call_terminate`/`__ZSt9terminatev`/`___cxa_pure_virtual`（`OCERZ_STEP_FATAL`，exit 125）、`__ZSt14set_terminatePFvvE`；`test_exc` 加 `exc6`（throw() spec → terminate）与 `exc_unexp`。`std::set_terminate` 定制 handler 与 `_Unwind_RaiseException` foreign exception（只匹配 catch(...)/cleanup）已做，里程碑 76 |
| **性能** | ✅ 磁盘翻译缓存已接通（`thnlsz`，里程碑 32 第二行）：`ocerz_cache_region()` 强符号 + `ocerz_android_tcache_add_image()`，ELF build-id 指纹；基准 `x86_loop` 50M xorshift off≈101ms / cold≈105ms / warm≈102ms，`x86_many` 33 块 cold 8.47ms → warm 1.84–2.15ms（约 4×）；VMOS 真机同量级。**仍差**：默认 `adaptive` 未按游戏调；**2026-12-28 追加（里程碑 87–93）**：计数器驱动 tier（`OcerzCPU.tier_budget`，回边 tick + `OCERZ_STEP_PROFILE` 回 C 层 → `ocerz_jit_tier_feed`；`OCERZ_NO_TIER_COUNTER=1` 关、`OCERZ_TIER_BUDGET` 默认 1<<20，里程碑 87）＋tier2/不可晋升块跳过 tick（88）＋非 macOS 不启 mach 采样线程（89）＋PSC per-site 间接跳转缓存 32→64 列（云端同 run A/B +1.36%，90）＋列位图 uint64 修复（91）＋`ind_wide` 16→18 实验无收益回退（92）＋PSC 池 flush 时 munmap 修 4MB 泄漏（93）。＋superblock 嵌套布局（`OCERZ_TIER_NEST=1`，tier2 重排改为 DFS / fall-through 优先；默认关，94）。＋BiNit 指令级差分（`tests/binit/`，云端 job `binit-check`，11483 条 state_index=0 样本 FAIL 0；发现并修 CMPXCHG flags 方向 bug，96）。＋FOCACCIA 符号校验（`tests/focaccia/`，云端 job `focaccia-check`，209 条 FAIL 0；98）。＋BiNit 全量 1,687,916 条（4 分片）FAIL 0，修 cmpxchg 寄存器形式 / cmpxchg 32 位匹配清高位 / shld/shrd count=0 3 个真 bug（99）；＋bintests 全量 57 个 64 位 PE FAIL 0（100）；＋`tests/diff64.c` 64 位单指令 interp-vs-JIT 差分（1,623,601 条 DIFF 0，100）；＋FOCACCIA 语料 216→374（362 条 FAIL 0，101）；＋`actions/cache`（102）。 |
| **真游戏** | 一个都没跑过 |

---

## 9. 想看源码从哪开始（阅读顺序）

| 顺序 | 文件 | 为什么 |
|---|---|---|
| 1 | `include/ocerz/android_compat.h` | 看"macOS → Android 垫片"长什么样（491 行，一眼看出剥了什么） |
| 2 | `src/android_syscall.c` | 看 guest 的 syscall 怎么接（257 行，最直白） |
| 3 | `src/android_bridge.c` | 看 ABI 桥（134 行） |
| 4 | `src/android_imports.c` | 看导入绑定（228 行，最关键的一步） |
| 5 | `runtime/x86/x86_bridge.cpp` | 看 Machlator 侧怎么灌符号（106 行） |
| 6 | `include/ocerz/abi.h` 的注释 | 看 ABI 引擎怎么读签名（设计文档就在注释里） |
| 7 | 再看 `src/jit.c`、`src/vm.c` 的 diff（B 节） | 看剥壳改了哪 11 个文件的哪些行 |

---

## 10. 每突破一步怎么补这份文档（约定）

**这一条是给以后的我（或任何接手的人 / AI）看的。** 上下文会被压缩，所以约定写在文件里。

**每做完一步能验证的进展**，按下面这张表**立刻**改（不要等"以后统一整理"）：

| 改哪 | 改什么 |
|---|---|
| **PORTING.md**（本文） | ① §8 的 ✅/❌ 清单里把那一条挪过去 ② 如果是**新的接口点 / 新机制**：在 §4 加一小节或扩写 ③ 有新坑：加进 §7 表 ④ 有新的"为什么这么选"：加进 §6 决策表 ⑤ 新文件：加进 §9 阅读顺序 |
| **PROGRESS.md** | 现状总表加一行（带证据：run 号 / 真机输出），踩坑表加新坑，下一步改状态 |
| **FULL-SOURCE.md** | 新文件 → A 节全文；改了既有文件 → B 节 diff 重新生成；然后跑 `python3 verify_full_source.py` 必须 **18/18 通过** |
| **SOURCES.md** | 只改仓库/分支/sha；文件清单若有新增，补一行 |

**判据（写完自查）**：
1. 一个**没看过代码的人**，只看 PORTING.md，能不能说出「数据从哪走到哪、每层在干什么、为什么这么切」？
2. FULL-SOURCE.md 的校验脚本还过不过（`18/18`）？
3. §8 的 ❌ 里有没有应该已经划掉的（别留着过时的话）？
4. 三份文档之间有没有矛盾（**同一件事只写一处，别处引过去**）？

**提交上游前的最终形态**：PORTING.md 就是那份"这项改动是什么、为什么、怎么做的"说明文档（**先读这篇**），
FULL-SOURCE.md 是可复现的全部源码，PROGRESS.md 是证据台账。三者一起提交。
