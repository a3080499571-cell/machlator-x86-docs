# Machlator x86_64 翻译层 · 源码文档

> 更新：2026-12-28 · 记录「源码在哪、改了哪些、怎么编、怎么测」。
> **先看讲解**（为什么这么移植、怎么剥壳、四层接口）→ [PORTING.md](<PORTING.md>)。
> **要照着 review / 重建**：源码树在本仓库 `runtime/third_party/aarchx/`（AArchX 移植层）与 `runtime/x86/`（桥）。
> 进度/里程碑见 [PROGRESS.md](<PROGRESS.md>)。

> **最新增量（2026-12-28，里程碑 67–72 + 三端验证补记）**：本轮新增/更新
> `src/android_run.c`（LC_MAIN 入口寄存器 + exit stub）、`src/android_syscall.c`（readv/writev、
> chflags/fchflags/sync/flock、stat64 系列别名、kevent64、+ 之前的 sendmsg/recvmsg、ioctl/fcntl/sockopt
> Darwin 号映射，BSD case 共 100 个）、`src/android_dylib.c`（LC_RPATH/@rpath、递归依赖加载）、
> `src/android_imports.c`（`bind_imports_at` 带 slide）、`src/mem.c`（Linux 上 commpage mmap）、
> `include/ocerz/android_compat.h`（sysctlbyname 桩）、`src/android_objc.c`/`android_objc_enc.c`
> （category/protocol、+load、long double/fpret、Super_stret/Super2_stret）、
> 新测试 `test_syscalls2..15`、`test_machtrap`、`test_kqueue`、`test_kevent64`、`test_rpath`、
> `test_objc_cat`、`test_objc_load`、`test_objc_fpret`、`test_objc_superstret`、`test_initfunc`、
> `test_commpage`、`test_lcmain`、`test_dylib_chain`、`test_ld`、`test_sysctl2`、`test_mmapwr`
> 及对应 `tests/android/src/x86_*`、`tests/android/data/*`、`.github/workflows/android-compile.yml`
> （android-build 也编/传这 29 个 bionic 测试，VMOS 真机 29/30 通过，`test_syscalls7` 是 VMOS 上
> getrusage 全零的环境行为）；`android-port` head `e50344b25d4c`。

## 0. 文档仓库（本仓库）

**https://github.com/a3080499571-cell/machlator-x86-docs** —— 公开的工程文档（本仓库）。

- 代码在两个公开 fork 的分支上：Machlator 的 `x86-package`、AArchX 的 `android-port`。
- 开发期间还有一份私有的工作主仓库（文档+源码快照），这里的内容同步自它；对 review 而言不需要它。
- 本仓库目录：`README.md`、`PORTING.md`、`PROGRESS.md`、`SOURCES.md`、`PROJECT-PLAN.md`、`aarchx/ANDROID-PORT-STATUS.md`、`aarchx/STRIP-LIST.md`，以及源码树 `runtime/third_party/aarchx/`、`runtime/x86/`。

## 1. 仓库与分支

本地工作区是副本、**没有 .git**；真正的历史在 GitHub fork 上，每推一次就是一个 commit：

| 仓库 | 分支 | 当前 head | 来源 |
|---|---|---|---|
| `a3080499571-cell/AArchX` | `android-port` | `e50344b25d4c` | fork 自 `mont127/AArchX` 主分支 `95aec7dc9da` |
| `a3080499571-cell/Machlator` | `x86-package` | `b107f05990ad` | fork 自 `K1rAQu/Machlator` 的 `main` |

取源码：

```bash
# AArchX 移植侧（翻译内核 + Android 胶水）
git clone -b android-port https://github.com/a3080499571-cell/AArchX.git

# Machlator 侧（x86 接入 + vendored AArchX）
git clone -b x86-package https://github.com/a3080499571-cell/Machlator.git
```

> **注意**：本地 `/root/workspace/machlator-zh/ci-base/src` 里
> `tools/build_apk.py`、`THIRD_PARTY_NOTICES.md`、`runtime/third_party/README.md`
> 是措辞略旧的副本，**以 fork 上的版本为准**（fork 上那份实际构建通过、并过了 APK 检查）。
> `.github/workflows/zh-check.yml` 只在 fork 上有（本地没有）。

## 2. AArchX 侧：哪些是新增、哪些是改既有文件

### 2.1 新增文件（Android 专属，`#if !__APPLE__` 或独立文件）

| 文件 | 行数 | 作用 |
|---|---:|---|
| `include/ocerz/android_compat.h` | 537 | macOS API 的 Linux/Android 垫片：`MAP_JIT` / `pthread_jit_write_protect_np` / `clock_gettime_nsec_np` / `mach_*` / `os_unfair_lock` / `pthread_threadid_np` / `sysctlbyname` 桩（CPU 数/内存/boottime，供 commpage）等 |
| `src/android_stubs.c` | 104 | 给故意丢弃的模块写 **weak 桩**：`ocerz_*` / `m32_*` / blocks / bridge 等 |
| `src/android_syscall.c` | 2391 | **Android syscall 层**（BSD case **100 个** + Mach trap 子集 + class 3 桥）：Darwin 号/结构/flags 映射（open/fcntl/ioctl/sockopt/stat/statfs/sigaction/msghdr…）、信号投递、线程、kqueue/kevent(64)、sendmsg/recvmsg、readv/writev 等 |
| `src/android_bridge.c` | 1662 | **ABI 桥**（syscall class 3 + 动态桥表）+ Itanium 异常 unwinder（`__cxa_*` / `_Unwind_Resume` / landing pad）+ ObjC/block 桥条目 |
| `src/android_imports.c` | 843 | **guest 导入绑定**：间接符号表（`__la_symbol_ptr`/`__got`/`__stubs`）+ classic bind + chained fixups（PTR_64/64_OFFSET）+ TLV 描述符；`ocerz_android_bind_imports_at(path, slide, …)` 给 dylib 绑定带 slide |
| `src/android_run.c` | 392 | C ABI 入口 `ocerz_android_run`：mem/vm init → load_image → 加载 dylib → bind imports → ObjC 注册 → setup_stack/+load → **C++ 静态构造器** → **LC_MAIN 入口（argc/argv/envp/apple/progvars + exit stub）** → vm_run；初始化 commpage |
| `src/android_dylib.c` | 459 | `LC_LOAD_DYLIB`/WEAK/REEXPORT + `LC_RPATH`/`@rpath`/`@loader_path`/`@executable_path`，export trie 建符号表；**递归加载依赖链**（A→B→C），每个 dylib 的 ObjC 注册与 selref 重写 |
| `src/android_objc.c` | 1559 | ObjC 消息桥：`objc_msgSend`/`Super`/`Super2`/`stret`/`fpret`/`Super_stret`/`Super2_stret`，`__objc_classlist` guest 类注册、category/protocol（`__objc_catlist`/`__objc_protolist`）、`+load` |
| `src/android_objc_enc.c` | 688 | ObjC type encoding → ABI notation（含 `D` long double）、format string → variadic 类型类 |
| `src/blocks.c` | 1091 | block 运行时 Android 移植（host block 运行时经桥表、block class 走 data 符号、`_Block_tryRetain` 本地 CAS） |
| `tools/leaf2elf.py` / `tools/macho2elf.py` | 26 / 46 | Mach-O 语法 asm → ELF（去下划线、`@PAGEOFF`/`@PAGE` → `:lo12:`、符号 hidden） |
| `scripts/build-android.sh` | 36 | 一条命令：编 28 个 `.c`（`SRCS`）+ 两个 `.s` 转 ELF + 链接 `libocerz.so` |
| `tests/android/*.c`（63 个 `test_*` + smoke/run_*） | — | 全部测试驱动（syscalls2–15、objc_*、exc、dylib/rpath/chaintest、machtrap、kqueue/kevent64、rpath、lcmain、commpage、initfunc、ld、sysctl2、mmapwr…） |
| `tests/android/src/*`、`tests/android/data/*` | — | 对应 x86_64 Mach-O 镜像与源（`x86_*`、`dytest/`、`rpattest/`、`chaintest/`、`chained/`、`tls/`、`rebase_dylib/`、`loopbench/`、`manyblocks/`） |
| `.github/workflows/android-compile.yml` | — | 3 个 job：`android-build`（NDK r27c 编 `libocerz.so` + 63 个 bionic 测试 + 上传 artifact）、`linux-arm-run`（本机/云端 ARM64 Linux 跑全套断言）、`coremark-bench` |

> **注**：`leaf2elf.py` 是早期版本，现在都用 `macho2elf.py`；两个可以合并，但为了不破坏已跑通的流程暂时都留着。

### 2.2 改过的既有文件

| 文件 | 改动 |
|---|---|
| `include/ocerz/vm.h` | 加 `int tso_mode` 字段 + `OCERZ_TSO_ADAPTIVE/RELAXED/ORDERED` 常量 |
| `include/ocerz/jit.h` | 声明 `ocerz_jit_set_tso_mode(vm, mode)` / `ocerz_jit_tso_mode(vm)` |
| `include/ocerz/types.h` | `__stderrp` → 非 Apple 用 `stderr` |
| `src/jit.c` | 头文件条件编译；`execinfo` 在 `API>=33` 包含；实现 tso_mode；`jit_create` 按模式定 plain/ordered；`thread_appears` / `guest_suspends` / `fork_appears` / `start_ordered` 对 RELAXED 早退 |
| `src/vm.c` | 62 处 Apple ucontext 字段访问→访问器；`__sigreturn` → `sigaltstack` 等价（`ocerz_reset_alt_stack`）；Mach 端口诊断块 `#if __APPLE__` 隔离；dyld slide 条件；`execinfo` 条件 |
| `src/mem.c` | `ocerz_low_fill_host_holes()`（macOS 低地址影子）在非 Apple 直接 return；`identity_arena` 的 low-shadow 检查仅 `__APPLE__`；`ocerz_commpage_init` 在 Linux 把 commpage 模板 mmap 到宿主同址 0x7fffffe00000（失败回退 calloc） |
| `src/cpu.c` | 条件包含、`KERN_*` 常量由垫片提供 |
| `src/loader.c` | `mach-o/*.h` 条件包含，结构体由垫片提供 |
| `src/interp_ext.c` | `mach/mach_time.h` → 条件 |
| `src/tcache.c` | `mach-o/dyld.h` / `os/lock.h` / `compression.h` → 条件；`OS_UNFAIR_LOCK_INIT` 赋值 → `pthread_mutex_init` |
| `src/abi.c` | `mach/mach_time.h` 条件编译；`_dyld_get_shared_cache_range` 走垫片桩 |

## 3. Machlator 侧

### 3.1 新增

| 文件 | 行数 | 作用 |
|---|---:|---|
| `runtime/x86/x86_bridge.hpp` | 30 | `x86::attach(resolver)` / `attached()` / `stats()` |
| `runtime/x86/x86_bridge.cpp` | 106 | `dlopen("libocerz.so")` → 取 `ocerz_android_bridge_register_named` → 遍历 `resolver.host_symbol_snapshot()` 注册（通用签名 `l(LLLLLL)`，6 个 64 位整数参数，rax 返回） |
| `runtime/third_party/aarchx/` | 66 文件 | **vendored AArchX**（24 个 .c + 2 个 .s + 40 个头 + `tools/macho2elf.py` + `LICENSE`） |

### 3.2 改过

| 文件 | 改动 |
|---|---|
| `runtime/loader/symbol_resolver.{hpp,cpp}` | 加 `host_symbol_snapshot()`：读锁下拷出 host 符号表（name → addr），按名排序 |
| `runtime/game/game_runner.cpp` | `#include "../x86/x86_bridge.hpp"`；在 `frameworks::register_host_net_shims(resolver)` 之后调 `x86::attach(resolver)` |
| `tools/build_apk.py` | 新增 `build_aarchx(out, version_name)`（`compile_units` + 2 个 asm 转换 + `link_and_strip`）；`main()` 在 `build_lsfg` 之后调用；`LICENSE_FILES` 加 `AArchX-LGPL-2.1.txt` |
| `android-app/CMakeLists.txt` | 源列表加 `runtime/x86/x86_bridge.cpp` |
| `THIRD_PARTY_NOTICES.md` | 新增 “AArchX: LGPL-2.1-or-later” 小节（含改动说明） |
| `runtime/third_party/README.md` | 表格加 `aarchx/` 一行 |
| `.github/workflows/zh-check.yml`（仅 fork） | 加一步：解压 APK 断言 `lib/arm64-v8a/libocerz.so` 与 `assets/licenses/AArchX-LGPL-2.1.txt` 存在 |
| `runtime/x86/x86_sig.hpp` | `class_of<long double>` → `D`（ABI notation 的 long double 类；其余标量/结构体/回调/变参原本已有） |
| `runtime/game/program_image.{hpp,cpp}` | `ProgramKind` 加 `kX86_64`：纯 x86_64 可执行 Mach-O；universal 含 arm64 仍 `kArm64` |
| `runtime/game/game_runner.cpp` | `startable_program()`（arm64 / x86_64）；`collect_game_argv()` 两条路径共用；`run_x86_main()` 调 `x86::run`（exec longjmp 支持）；主循环按 `probe_program` 分流 |
| `runtime/x86/x86_bridge.{hpp,cpp}` | 新增 `x86::run()`：`dlsym("ocerz_android_run")`，调用前设 `OCERZ_IDENTITY=1`、`OCERZ_TSO_MODE=adaptive`（已有值保留） |
| `runtime/third_party/aarchx/src/android_run.c` | vendored 版补 `OCERZ_IDENTITY` 读取、`ocerz_android_set_identity()`、`image_low_vmaddr()`、identity arena |
| `runtime/third_party/aarchx/src/mem.c` | `identity_arena()` 的 low-shadow 检查仅 `__APPLE__` |
| `tests/test_loader/program_image_test.cpp` | x86_64 预期改为 `kX86_64` |
| `runtime/third_party/aarchx/src/blocks.c`（vendored 同步时） | Android 移植：宿主 block 运行时经桥表、class 走 data 符号、`_Block_tryRetain` 本地 CAS |
| `runtime/third_party/aarchx/src/android_bridge.c` | `block_kind` 条目（invoke 蹦床 / copy / object_assign）+ `ocerz_android_block_trampoline` |
| `tests/android/test_block.c` + `src/x86_block.c` + `data/x86_block` | guest↔host block 双向测试（exit 32） |
| `src/loader.c` | 经典 rebase opcode（pointer/ABS32/PCREL32，按 slide）；dylib chained rebase；调用 TLV 注册 |
| `src/android_imports.c` | 主镜像 chained fixups（rebase+bind，imports 1/2/3，PTR_64/64_OFFSET）；TLV 描述符注册与每线程访问器 `tlv_get` |
| `include/ocerz/loader.h` | 声明 `ocerz_android_tlv_register`（非 Apple） |
| `tests/android/test_rebase_dylib.c` + `data/rebase_dylib/` | dylib 指针 rebase（slide）→ exit 42 |
| `tests/android/test_chained.c` + `data/chained/` | chained rebase + 函数/数据 chained bind → exit 5 |
| `tests/android/test_tls.c` + `data/tls/` | `__thread` data/bss 模板与读写 → exit 42 |
| `src/tcache.c` | Android 可缓存范围 `ocerz_cache_region()` + 注册接口；ELF build-id 进缓存指纹 |
| `src/android_run.c` | 加载主镜像后注册其宿主范围给磁盘翻译缓存 |
| `include/ocerz/tcache.h` | 声明 `ocerz_android_tcache_add_image` |
| `tests/android/test_cache.c` + `data/loopbench/` + `data/manyblocks/` | 循环基准与磁盘缓存冷/热命中对比测试 |

### 3.3 没动

- `libmachlator.so` 的其余部分（Darwin 层、ObjC runtime、Metal→Vulkan、23 个 CONFIRMED 适配）
- `frontend-macho`（Rust，x86_64 Mach-O 解析器）：在 `cross86-test` 分支里，是 C 版 `loader.c` 的对照实现

## 4. 怎么编 / 怎么测

| 目标 | 命令 |
|---|---|
| `libocerz.so`（AArchX 移植） | `bash scripts/build-android.sh <ndk> <outdir>`（AArchX 仓库）；云端 `android-compile.yml` 的 `android-build` job 用 NDK r27c |
| 全链测试（本机/云端 ARM64 Linux） | `linux-arm-run` job：`run_hello` → `TSO OK` → `TSO MT OK` → `THREAD OK` → `BRIDGE OK` → `IMPORTS OK` → `BULK OK` |
| Machlator APK | `python3 tools/build_apk.py --keep-version --accept-licenses`（fork 的 `zh-check.yml` 在云上跑） |

> **注意**：`android-build`（NDK r27c，API 24）与 Machlator 的 `build_aarchx`（NDK r26d，API 34）用的**不是同一套工具链**。
> 两处都编过 `libocerz.so`，各自的上文已分别验证。

## 5. 本地工作区的对应位置

| 内容 | 路径 |
|---|---|
| AArchX 移植源码（与 fork `android-port` 一致） | `aarchx/src/` |
| 项目进度 | `PROGRESS.md` |
| 方案 | `PROJECT-PLAN.md` |
| AArchX 剥离清单 / 逐文件状态 | `aarchx/STRIP-LIST.md`、`ANDROID-PORT-STATUS.md` |
| Machlator 副本（含 vendored aarchx） | `/root/workspace/machlator-zh/ci-base/src/` |
| 之前的中文翻译分支副本 | `/root/workspace/machlator-zh/`（`zh-check.yml` 等） |

## 6. 关键设计点（读源码前先看这几条）

1. **guest 用 syscall class 3 调宿主**：`rax = (3<<24) | entry_index`，其余寄存器是函数实参；`android_syscall.c` 的 class 3 分支 → `android_bridge.c` 的 `_call` → `ocerz_abi_perform`（`abi.c`）做 System V x86 → Apple arm64 的调用约定转换。
2. **`ocerz_abi_perform` 结束时会把 `cpu->rip` 设为栈上的返回地址**（它是给 `call` 指令桥设计的）。从 syscall 触发时必须保存/恢复 rip 与 rsp——`android_bridge.c` 里做了。
3. **导入绑定要写槽位、不要改 `__stubs`**：镜像在 `0x100000000` 附近、stub 页在 `0x300804000` 附近，rel32 跳转超出 ±2GB 会被截断。`__stubs` 本身是 `jmp qword ptr [rip+disp]`，所以只写 `__la_symbol_ptr` / `__got` 槽就够了。
4. **x86 syscall 第 4 个参数在 `r10`**（不是 rcx）；写错会让 `pth=0` → `ocerz_st(0xe0)` 段错误。
5. **`bsdthread_terminate` 不能返回 `OCERZ_STEP_EXIT`**（那是整个 VM 退出）；设 `cpu->terminated=1` 才只结束该线程。
6. **AArchX 的 ordered 内存序 = LDAPR/STLR + granule 测试**（对标 Cross86 的 `AcqRel`）；SM8750 有 LRCPC2、无 LRCPC3、无硬件 TSO。
7. **`tso_mode` 是普通 `int`**（不是 `_Atomic int`）：clang 不接受对 `_Atomic int*` 用 `__atomic_load_n`。
8. **`android_run` 里默认要设 `jit_plain_mem = 1`**（`main.c` 有这行）；不设的话 adaptive 会从 ordered 开始。
