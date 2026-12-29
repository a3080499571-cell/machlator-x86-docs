# AArchX → Android 移植状态（Phase 1 进度）

> **注**：本文件是 Phase 1 阶段的逐文件状态记录（到里程碑 35 左右）；里程碑 36–72 及最新三端验证以 [PROGRESS.md](<PROGRESS.md>) 为准。

> 源码仓库/分支/sha、文件清单、构建与测试 → [SOURCES.md](<SOURCES.md>)

## 当前结果：14/14 模块按 aarch64（Android/Linux）目标编译通过

用 `clang -target aarch64-linux-gnu -march=armv8.1-a -O2` 逐个编译（本机无 NDK，用 Linux aarch64 头代替；
Android 用 bionic，等价）：

| 模块 | 大小 | 状态 |
|---|---:|---|
| decode.c | 93 KB | ✅ 原始文件只依赖 types.h |
| a64emit.c | 44 KB | ✅ |
| flags.c / flags_live.c | 5.7 / 3.5 KB | ✅ |
| interp.c / interp_sse.c / interp_ext.c | 84 / 77 / 24 KB | ✅ |
| x87.c | 33 KB | ✅ |
| jit.c | 1.24 MB | ✅ 补 macOS API 兼容垫片后通过 |
| mem.c / cpu.c / loader.c / tcache.c / vm.c | 83 / 15 / 12 / 82 / 232 KB | ✅ 补垫片 + ucontext 映射 |

## 新增：include/ocerz/android_compat.h（449 行）

只在 `!__APPLE__` 生效，**不破坏 macOS 构建**。内容：

- JIT 写保护：`pthread_jit_write_protect_np`/`MAP_JIT` → 空操作
- 指令缓存：`sys_icache_invalidate` → `__builtin___clear_cache`
- 时间：`clock_gettime_nsec_np`/`mach_absolute_time`/`mach_timebase_info` → `clock_gettime`
- 线程：`pthread_threadid_np` → `SYS_gettid`；`pthread_setname_np` 1参→2参
- 锁：`os_unfair_lock_*` → `pthread_mutex_*`
- Mach VM：`mach_vm_allocate`→`mmap(MAP_FIXED_NOREPLACE)`；`mach_vm_deallocate`/`mach_vm_remap`/`mach_vm_region*` → 桩（返回失败）
- 线程诊断：`thread_suspend`/`thread_get_state`/`thread_record` → 桩
- **ucontext 映射（本轮重点）**：
  - Linux 的 `uc_mcontext` 是值不是指针 → `OCERZ_MC(u) = &(u)->uc_mcontext`
  - `__ss.__pc/__sp/__lr/__fp` → `mcontext_t` 的 `pc/sp/regs[30]/regs[29]`
  - `__ss.__x[]` → `mcontext.regs[]`（Linux aarch64 的 regs[31]）
  - `__es.__esr` → 遍历 `mcontext.__reserved` 的 ESR 记录（`ESR_MAGIC=0x45535201`）
  - `__ns.__v` → 遍历 FPSIMD 记录（`FPSIMD_MAGIC=0x46508001`）取 `vregs[]`
- 格式定义：Mach-O 结构体/常量（`fat_header`、`mach_header_64`…）供 loader.c 用
- 其它：`SIGINFO`/`SIGEMT`/`MINCORE_INCORE`/`statfs`/`reallocf`/`Dl_info`/`kinfo_proc`/`minherit`、LZ4 raw `compression_*` 桩、`mach_port_*` 桩

## 改了哪些源文件

| 文件 | 改动 |
|---|---|
| `include/ocerz/types.h` | `__stderrp` → `__APPLE__` 条件，非 Apple 用 `stderr` |
| `include/ocerz/android_compat.h` | **新增**（449 行） |
| `src/jit.c` | 头文件条件编译；`MAP_JIT`/`mach_vm_read_overwrite`/`mach_absolute_time`/`thread_info` 等经垫片 |
| `src/mem.c` | 头条件编译；`ocerz_low_fill_host_holes()` 在非 Apple 直接 return（macOS 低地址影子） |
| `src/cpu.c` | 头条件编译；`KERN_*` 常量由垫片提供 |
| `src/interp_ext.c` | `mach/mach_time.h` → 条件包含 |
| `src/loader.c` | `mach-o/*.h` → 条件包含，结构体由垫片提供 |
| `src/tcache.c` | `mach-o/dyld.h`/`os/lock.h`/`compression.h` → 条件；`OS_UNFAIR_LOCK_INIT` 赋值 → `pthread_mutex_init`；`__crc32cd` 需 `-march=armv8.1-a` |
| `src/vm.c` | **62 处 Apple ucontext 字段访问** → 访问器；4 处赋值 → setter；Mach 端口诊断块 `#if __APPLE__` 隔离；`_dyld_get_image_vmaddr_slide` 条件；`mach_mach_vm_size_t` 拼写修正 |

## 已知未完成 / 待做

1. **链接**：还没把这些 `.o` 链成 `.so`（缺 main/顶层 API 胶水、缺 Machlator ABI 桥、缺 Android 入口）
2. **bionic 验证**：目前用 aarch64 Linux 头（glibc）编译；还没用真正的 Android NDK/bionic 编过。需在云端（`nttld/setup-ndk`）跑一遍，并把 `-march=armv8.1-a` 加进编译参数
3. **运行时语义**：`mach_vm_*`/`thread_suspend`/`os_unfair_lock` 是桩（Android 上这些代码路径不会被用，但需逐个游戏验证）；`ocerz_low_base` 在 Android 为 0，走的是"无低地址影子"路径
4. **TSO 三档**：已接入（见文末「TSO 三档」一节；`ocerz_jit_set_tso_mode` + `OCERZ_TSO_MODE`）
5. **许可**：LGPL-2.1 需登记 `THIRD_PARTY_NOTICES.md`

---

## 云端 NDK/bionic 编译验证（2026-12-27）

- 仓库：`a3080499571-cell/AArchX`，分支 `android-port`（fork 自 mont127/AArchX `main`）
- workflow：`.github/workflows/android-compile.yml`，runner `ubuntu-latest` + `nttld/setup-ndk@v1`（NDK r27c）
- 编译器：`aarch64-linux-android24-clang`（Android clang 18.0.3），参数 `-target aarch64-linux-android24 -march=armv8.1-a -O2`
- 结果：**14/14 全部通过（failed=0）**，run 51990357831
  - decode 93576 · a64emit 43968 · flags 5744 · flags_live 3528 · interp 84544
  - interp_sse 74448 · interp_ext 24216 · x87 32808 · jit 1243624 · mem 84328
  - cpu 15808 · loader 11800 · tcache 82568 · vm 234976 字节

### bionic 相比 glibc 额外修了 3 处（都在 android_compat.h 的 `#if __BIONIC__` 里）

| 差异 | 处理 |
|---|---|
| bionic `mcontext_t` 的通用寄存器数组叫 `regs`（非 `__regs`） | `OCERZ_UC` 宏：`defined(__BIONIC__) || defined(__USE_MISC)` → `regs` |
| bionic 已有 `Dl_info`/`dladdr`（dlfcn.h），重复 typedef 报错 | 自定义 `Dl_info` 包进 `#if !defined(__BIONIC__)` |
| bionic 无 `execinfo.h`（`backtrace`/`backtrace_symbols_fd`） | 加同名桩（返回 0），`jit.c`/`vm.c` 的 `#include <execinfo.h>` 条件化 |
| bionic 无 `pthread_setcancelstate` 声明 | 加桩（返回 0）；`PTHREAD_CANCEL_*` 常量补定义 |

### 尚未做

- 还没链接成 `.so`（顶层 C ABI、Android 入口、Machlator ABI 桥）
- 没有在 Android 真机运行（目前只是编译验证）
- LGPL 登记仍待做

---

## 2026-12-27 后续：syscall 层 + x86 程序跑通 + 云端验证

### 新增文件（android-port 分支）

| 文件 | 作用 |
|---|---|
| `src/android_syscall.c` | Darwin BSD 编号的 `exit(1)`/`read(3)`/`write(4)`/`close(6)`/`lseek(199)`；返回值 rax + CF 约定同原版；其余 `ENOSYS`，Mach traps（class 1）返回 -1 |
| `src/android_run.c` | C ABI 入口 `ocerz_android_run(path, argc, argv, envp)`：mem_init → vm_init → load_image → setup_stack → 设 `cpu.rip = image.entry` → vm_run；另给 `ocerz_android_vm()`、`ocerz_android_entry()` |
| `tests/android/run_hello.c` | dlopen 驱动，调 `ocerz_android_run` |
| `tests/android/data/x86_hello` | x86_64 Mach-O：`write(1,msg,len)` + `exit(0)` |
| `stack.c` | 加入构建（之前漏编，`ocerz_setup_stack` 找不到符号） |
| `android_stubs.c` | 移除 `ocerz_handle_syscall` 弱桩（改由 android_syscall.c 提供） |

### 云端 workflow 改为两个 job

- `android-build`（ubuntu-latest + NDK r27c）：编译 `libocerz.so` + 3 个 smoke + 上传 artifact
- `linux-arm-run`（ubuntu-24.04-arm）：构建并**真跑** `x86_hello`，`grep -q "hello from x86_64 on Android"` 断言

### 结果（run 51996862246，两个 job 均 success）

```
hello from x86_64 on Android
[exit code 0]
SMOKE OK
```

### VMOS 真机（Android 15，bionic）复核 hello

```
$ ./run_hello /data/local/tmp/libocerz.so /data/local/tmp/x86_hello
hello from x86_64 on Android
[exit code 0]
```

- `tests/android/run_hello.c` 的默认路径改为 `/data/local/tmp/...`（原先写死本地 proot 的 /tmp）。

### TSO 三档（`OCERZ_TSO_ADAPTIVE` / `RELAXED` / `ORDERED`）

- `include/ocerz/vm.h`：`int tso_mode` 字段 + 三个常量
- `include/ocerz/jit.h` / `src/jit.c`：`ocerz_jit_set_tso_mode(vm, mode)` / `ocerz_jit_tso_mode(vm)`；`jit_create` 按模式定 plain/ordered；`thread_appears`/`guest_suspends`/`fork_appears`/`start_ordered` 对 RELAXED 早退
- `src/android_run.c`：`ocerz_android_set_tso_mode` / `get_tso_mode` / `ordering_state`；`OCERZ_TSO_MODE` 环境变量；默认 plain（补 `jit_plain_mem=1`）
- `tests/android/test_tso.c`：三档测试驱动
- 云端 run 51998682956：三种模式均 `exit=0`，`adaptve/relaxed state=5`（plain+jit）、`ordered state=6`（ordered+jit）
- `tests/android/test_tso_mt.c` 多线程自适应：调 `ocerz_jit_thread_appears` 模拟第二线程；adaptive `5→6`、relaxed `5→5`（云端 run 51999629192，`TSO MT OK`；VMOS 真机同样通过）

### 线程 syscall（bsdthread_create/register/terminate）

- `src/android_syscall.c`：360 bsdthread_create、366 bsdthread_register、361 bsdthread_terminate；用 `ocerz_vm_run_cpu` 起新 guest 线程，`bsdthread_create` 里调 `ocerz_jit_thread_appears`（自适应档切有序）
- `tests/android/data/x86_thr` + `run_thr.c`：真 x86 程序建线程，输出 T1/T2、exit 0
- 云端 run 52000809090（`THREAD OK`）+ VMOS 真机通过

### ABI 桥（guest x86 → 宿主 arm64 的函数调用）

- 新增 `src/android_bridge.c`：注册表 + `ocerz_android_bridge_register(fn, notation)` / `ocerz_android_bridge_call`；guest 用 **syscall class 3**（Darwin 的 class 1=Mach, 2=BSD, 0=indirect）调注册的 native 函数
- 复用 `src/abi.c`（签名解析 + 读 guest 寄存器 + 写结果），只把 `mach/mach_time.h` 条件化；`src/abicall.s` 经 `tools/macho2elf.py` 转 ELF 加入构建
- 关键点：`ocerz_abi_perform` 结束时会把 `cpu->rip` 设为栈上的返回地址（为 `call` 指令桥设计），从 syscall 触发时必须保存/恢复 rip 与 rsp
- 测试：`tests/android/test_bridge.c` + `x86_bridge`（add(1,2)→3）、`x86_bridge2`（add/mul3/half 校验→0）
- 云端 run 52002371659（`BRIDGE OK`）+ VMOS 真机都通过

### 打包进 Machlator APK（第 14 项）

- `runtime/third_party/aarchx/`（65 文件，vendored）：23 个 .c + 2 个 .s + 40 个头 + `tools/macho2elf.py` + `LICENSE`
- `tools/build_apk.py`：新增 `build_aarchx(out, version_name)`（`compile_units` + 2 个 asm 转换 + `link_and_strip`）；`main()` 在 `build_lsfg` 之后调用；`LICENSE_FILES` 加 `AArchX-LGPL-2.1.txt`
- `THIRD_PARTY_NOTICES.md` + `runtime/third_party/README.md`：AArchX 条目
- workflow（fork 的 zh-check）加一步：解压 APK 断言 `lib/arm64-v8a/libocerz.so` 与 `assets/licenses/AArchX-LGPL-2.1.txt` 存在
- 云端 run 52006059047 通过，`libocerz.so` 1,661,264 字节（stripped）
- 坑：clang++ 编 .c 要 `-x c`；NDK r26d/API34 有 execinfo.h（桩 gate 在 API<33）；`.s` 不能带 `-x c`
- 未做：Kotlin 侧 x86 分支、APK 运行时 dlopen

### guest 导入绑定（Mach-O import → 桥）

- `src/android_imports.c`（新增）：读 `LC_SYMTAB`/`LC_DYSYMTAB`（section 类型 6/7 = `__got`/`__la_symbol_ptr`），把未定义外部符号按桥 lookup 到的入口号写进槽位，指向 x86 stub（`mov eax,(3<<24)|n; syscall; ret`）
- `src/android_bridge.c`：加 `ocerz_android_bridge_register_named(name, fn, notation)` / `ocerz_android_bridge_lookup(name)`
- `src/android_run.c`：在 `ocerz_vm_run` 之前调 `ocerz_android_bind_imports`
- 测试 `tests/android/test_imports.c` + `data/x86_imp`：x86 程序经 `__stubs` 调 `_host_add(2,3)` → exit 5
- 本机 proot + 云端 run 52009059429（`IMPORTS OK`）+ **VMOS 真机通过**（`[exit code 5]`、`bound 1 imports, 1 unknown`）
- 两个坑：`stub_for` 返回 `int` 截断了 stub 页地址（改 uint64_t）；不要改 `__stubs` 的 rel32（相距 >2GB 被截断）

### 把 Machlator 的 Darwin 符号批量注册进桥

- `src/android_bridge.c`：桥表改动态扩容（`realloc`，上限 4096），原来固定 64 项
- Machlator 侧 `runtime/x86/x86_bridge.{hpp,cpp}`：`x86::attach(resolver)` → dlopen(`libocerz.so`) → 遍历 `SymbolResolver::host_symbol_snapshot()` 逐个注册（签名通用 `l(LLLLLL)`）
- `runtime/loader/symbol_resolver.{hpp,cpp}`：加 `host_symbol_snapshot()`（读锁下拷出 host 符号表，按名排序）
- `runtime/game/game_runner.cpp`：`register_host_net_shims` 之后调 `x86::attach(resolver)`
- 测试 `tests/android/test_bulk.c`：500 符号注册 + `_host_add` lookup/绑定仍通；云端 run 52040441626（`BULK OK`）
- Machlator APK 构建 run 52039534195 success（`x86_bridge.cpp` 编进 libmachlator.so；`libocerz.so` 1,664,456 字节）

### 仍在进行/未做

- TSO 三档：已完成（见上）
- ABI 桥 + Machlator 平台层：未开始
- APK 打包（build_apk.py + Kotlin 分支）：未开始
- LGPL-2.1 登记：未开始

## 2026-12-27 续：里程碑 18–26（ObjC 桥 → 签名层 → 文件 syscall → dylib → 变参）

| # | 里程碑 | 关键文件 | 证据 |
|---|---|---|---|
| 18 | ObjC 消息桥（guest `objc_msgSend` → 宿主） | `src/android_objc.c`、`src/android_objc_enc.c`、`android_run.c`（identity arena + selref 修复） | run 52047482952 `OBJC FE OK`；VMOS 真机 exit 14 |
| 19 | 数据符号表（`_OBJC_CLASS_$_*` 不是函数） | `android_bridge.c` 的 `register_data`/`lookup_data`；`android_imports.c` 改**间接符号表**定槽位 | run 52049349297 `OBJC CLS OK`；VMOS 真机 exit 8 |
| 20 | 修注册顺序 bug（Machlator 先注册 generic `_objc_msgSend`） | `android_bridge.c` `register_msgsend` 升级已有条目；`android_objc.c` `_register` 不再早退 | run 52051109416 `OBJC ORDER OK`；VMOS 真机 exit 14 |
| 21 | mmap / munmap / mprotect / madvise（Darwin 197/73/74/75） | `android_syscall.c`（`DARWIN_MAP_*` 与 Linux 不同：`MAP_ANON 0x1000`） | run 52055736379 `MMAP OK`；VMOS 真机 exit 90 |
| 22 | 按类型推导 ABI 签名 | `runtime/x86/x86_sig.hpp`（C++ 模板）、`symbol_resolver` 的 `host_notations_`、10 个 `reg` lambda | 本机浮点 exit 10（generic 是 20 错）；APK run 52060139047 |
| 23 | 文件 syscall（open/stat/fstat/lstat/access）+ 信号（仅记录） | `android_syscall.c`：Darwin `O_*`→Linux、144 字节 Darwin `struct stat`、aarch64 用 `newfstatat`；`cpu->sig_mask`/`sig_altstack_*` | run 52061929845 `IO OK`；VMOS 真机 exit 2 |
| 24 | generic 签名里 `L` 做 g2h（指针参数） | `android_bridge.c`：guest arena 内的参数 `ocerz_g2h`、返回值 `h2g` | run 52061929845 `PTR OK`；VMOS 真机 `saw 'hi'` |
| 25 | `LC_LOAD_DYLIB`（+WEAK/REEXPORT） | `src/android_dylib.c`、`loader.h` 的 `filetype`/`load_base` + `ocerz_load_dylib`、`android_imports.c` dylib 优先 | run 52063576892 `DYLIB OK`；VMOS 真机 exit 42 |
| 26 | 签名层补完：结构体按值、回调、引用、变参 | `x86_sig.hpp`（`struct_of<>`、`emit<>`、`is_variadic_v`、`variadic_named_notation_of`、`variadic_mode_of`）；`android_bridge.c` 的 variadic 条目（mode 1/2/3）；`android_objc_enc.c` 抽 `ocerz_objc_format_classes` | run 52066646442 `VARARG OK` / `VA1 OK` |

**变参真机复验**（VMOS Android 15）：`test_vararg` exit 4（`host_vfmt -> '7 hi'`）、`test_va1` exit 169（`host_open args: p='abcde' flags=0x200 mode=0644`）——✅ 通过。

**签名层现状**：标量/指针/引用/回调 `c{...}`/结构体 `{ui}`/变参（mode 1 尾随 int、2 printf 格式串、3 scanf 指针）都能推；`union`、`long double`、未列出的结构体回落 generic。

## 2026-12-27 续：里程碑 27（guest ObjC 类注册 `__objc_classlist`）

- `src/android_objc.c` 新增 `ocerz_android_objc_register_classes(path, slide)`：遍历 `__objc_classlist`，解析 `RawObjcClass` → `class_ro_t` → name / method list / ivar list；递归处理 guest 类之间的 superclass；用 `objc_allocateClassPair` / `class_addIvar` / `class_addMethod` / `objc_registerClassPair` 重建到宿主 runtime；方法 IMP 经 `ocerz_abi_callback_intern` 变回调 trampoline，metaclass 方法也注册。
- `src/android_imports.c` 补 classic bind opcode（`LC_DYLD_INFO_ONLY`）到 `__objc_data` 的绑定：guest 类的 superclass / metaclass / cache 槽可指向宿主类（如 `_OBJC_CLASS_$_NSObject`）。
- `src/android_run.c` 调整顺序：`load_image` → `load_dylibs` → `bind_imports` → `objc_register` / `register_classes` / `fix_selrefs` → `setup_stack` → `vm_run`。
- 新增测试：`tests/android/test_objc_class.c` + `tests/android/src/x86_objc_class.{m,s}` + `tests/android/data/x86_objc_class`（TagusRoot / TagusSub / TagusNS 三个 guest 类；`host_check` 在 VM 运行时调回 guest 方法）。
- 本机 + 云端 run `52073156994`（`OBJC CLASS OK`）+ VMOS Android 15 真机：`callbacks add=10(want 10) twice=14(want 14) plusOne=8(want 8)`、`[exit code 0]`、`rc=0`；同机 `test_objc_fe`（exit 14）、`test_objc_cls`（exit 8）回归通过。
- 仍缺：category、protocol、forwarding、`_objc_msgSend_stret`、super 变体、block（`blocks.c` 弱桩）。

## 2026-12-27 续：里程碑 29（ObjC super/super2、stret、forwarding）

- `src/android_bridge.c`：桥条目的 `objc_kind` 扩展为 1 msgSend / 2 msgSendSuper / 3 msgSendSuper2 / 4 msgSend_stret；`ocerz_android_bridge_register_objc(name, kind)` 可把已有同名 generic 条目升级为动态条目。
- `src/android_objc.c`：`objc_msgSendSuper` 用 `struct objc_super` 的 `super_class` 查方法；`objc_msgSendSuper2` 用 `class_getSuperclass(super_class)` 再查；方法签名解析后交给宿主 `_objc_msgSendSuper` / `_objc_msgSendSuper2`。`_objc_msgSend_stret` 用 guest rdi 作为返回缓冲区，ABI 引擎把大结构体返回值写回该缓冲区。`objc_msgSend` 找不到方法时先调 `forwardingTargetForSelector:`，拿到目标对象后重发。
- `src/android_imports.c`：修复 `stub_for` 没有递增槽位导致多个导入共用同一 stub 的 bug。
- `src/android_run.c`：调整顺序为 `objc_register`（动态桥条目）→ `bind_imports` → `register_classes` / `fix_selrefs` → `setup_stack`。
- 新增测试：`test_objc_super`（Super / Super2 / forwarding / methodSignatureForSelector）+ `test_objc_stret`（40 字节结构体返回）+ `x86_objc_super.s` / `x86_objc_stret.s` / 对应镜像。
- 本机 + 独立仓库 `AArchX-cloud-scratch-tagus` run `52075407014`（`OBJC SUPER OK` / `OBJC STRET OK`）+ VMOS Android 15 真机（super exit 0，stret exit 11）。
- 仍缺：category、protocol、`forwardInvocation:`、block。
| 33 | 信号投递（sigframe + sigtramp + sigreturn + kill） | `android_syscall.c`、`tests/android/test_sig.c`、`x86_sig` | 独立分支 `tiber-sig` run 52089112210（`SIG OK`） |
| 34 | 信号边角（sigsuspend/sigwait/pthread_kill + 线程表） | `android_syscall.c`、4 个新测试 | 独立分支 `tiber-sig2` run 52094865176 + VMOS 真机 5 个全过 |
| 35 | C++ / ObjC 异常（Itanium unwinder over compact __unwind_info + LSDA + cxa/objc 桥） | `android_bridge.c`、`android_objc.c`、`tests/android/test_exc.c`、`x86_exc`×4 | 独立分支 `tiber-exc` run 52109722687 / 52110998574（`EXC OK`）+ VMOS 真机 `EXC OK`（exc=7, exc2=5, exc3=30, objc=52） |

## 2026-12-27 续：里程碑 35（C++ / Objective-C 异常，tdylv2）

- `src/android_bridge.c`：自带 Itanium ABI unwinder（不调 guest 的 personality）——
  `__unwind_info` compact 表（top index → compressed/regular page → encoding → LSDA 索引）
  → 帧步进（RBP_FRAME / STACK_IMMD / STACK_IND，x86_64 位域）→ LSDA（lpstart / ttype 编码 / call-site 表 / action 链 / 类型表 pcrel|indirect|sdata4，零指针=catch-all）→ landing pad（rax=异常指针，rdx=1-based selector）；cleanup landing pad（ttype 0）走两阶段：先进入 cleanup（析构），其 `_Unwind_Resume` 续到 catcher。
- 桥条目（`exc_kind` 分发 + `ocerz_android_exc_register()`，由 `ocerz_android_objc_register` 首调）：`___cxa_allocate_exception/free/throw/begin_catch/end_catch/rethrow`、`__Unwind_Resume`、`___gxx_personality_v0`/`___objc_personality_v0`（返 8 CONTINUE_UNWIND）、`_objc_exception_throw/begin_catch/end_catch`。
- 数据：`__cxa_exception` 128 B 头贴对象前（对象 `ocerz_map_anywhere`）；基础类型 typeinfo（`__ZTIi` 等 21 个）+ typeinfo vtable（`__ZTVN10__cxxabiv1...`）+ `_OBJC_EHTYPE_id` 经 `register_data`。
- 踩坑：`entry_off` 用 `uint32_t` 截断 `0x1000007a0`→`0x7a0`；arena 模式写异常头要用 `ocerz_g2h`；catch-all 的类型条目 0 不能做 pcrel/indirect（libcxxabi 的 `if(result)`）；guest 读要 `ocerz_addr_readable` 守卫；测试驱动不能 dlclose（新 tcache 后台线程仍持有库内代码）；同一进程连跑多个 `ocerz_android_run` 在 Android arena 模式下会崩 `bind_imports` → 每镜像 fork 子进程。
- 测试：`tests/android/test_exc.c`（4 镜像，fork 子进程）：x86_exc=7、x86_exc2=5（cleanup 析构）、x86_exc3=30（类型不匹配 + rethrow + catch(...)）、x86_exc_objc=52（0x1234 & 0xff）。
- 验证：本机 4 测 + 11 项回归全过；云端 run 52109722687 两 job success，run 52110998574（fork 版）两 job success；VMOS Android 15 真机 `EXC OK`。`android-port` head `66495830747c`。
- 仍缺：catch 基类（目前按 typeinfo 名字串比较，不是类继承链走查）、`__cxa_call_unexpected`、exception spec、foreign exception、`std::terminate` 定制。
