# Machlator x86_64 翻译层 · 项目进度文档

> 更新：2026-12-28（最新：里程碑 72「dylib 递归依赖 + dylib import 绑定加 slide」；41–72 三端验证见文末补记）· 本文件是「做到哪了」的唯一进度口径；方案见 [PROJECT-PLAN.md](<PROJECT-PLAN.md>)，怎么移植的讲解见 [PORTING.md](<PORTING.md>)；源码见 [SOURCES.md](<SOURCES.md>)（**完整源码全文**：[FULL-SOURCE.md](<FULL-SOURCE.md>)），AArchX 剥离与逐文件状态见 [STRIP-LIST.md](<aarchx/STRIP-LIST.md>)、[ANDROID-PORT-STATUS.md](<aarchx/ANDROID-PORT-STATUS.md>)。

## 一句话

把 **AArchX 的 x86_64→ARM64 翻译内核** 移植到 Android，接进 **Machlator 的 macOS 平台层**（Darwin/ObjC/AppKit + Metal→Vulkan），让纯 x86_64 的 Mac 游戏也走"能起就起"的 TRY 池子——**已走到「真机跑通 x86_64 Mach-O、syscall、TSO 三档、线程、ABI 桥、导入绑定、Machlator 符号批量注册，并打进 APK」；还没有跑过真正的 x86 游戏**。

```
x86_64 游戏
  └─ frontend-macho（自研：Mach-O 解析，已写）
       └─ AArchX JIT（decode/a64emit/flags/interp/jit：已剥 macOS 壳、编到 Android）
            └─ ABI 桥 + Machlator 平台层（Darwin/ObjC/Metal→Vulkan，现成）
                 └─ APK
```

## 源码

仓库 / 分支 / sha、文件清单、构建与测试方式、关键设计点 → **[SOURCES.md](<SOURCES.md>)**

所有自研代码全文 + 改过的既有文件 diff（照着能重建） → **[FULL-SOURCE.md](<FULL-SOURCE.md>)**

## 现状总表（已完成 ✅ / 进行中 🚧 / 未开始 ⏳）

| # | 里程碑 | 状态 | 证据 |
|---|---|---|---|
| 1 | Cross86 可行性（ARM64 Linux CI） | ✅ | run 51969298028（已让位给 AArchX 路线） |
| 2 | Cross86 核心 Android cdylib 编译 | ✅ | run 51972600401 |
| 3 | **x86_64 Mach-O 解析器**（frontend-macho，C 侧 Rust 版） | ✅ | 5 测通过；云端 macho-check run 51975874807 |
| 4 | AArchX 剥 macOS 壳（`android_compat.h` + 条件编译） | ✅ | 14/14 模块 glibc 编译通过 |
| 5 | **NDK/bionic 编译**（真 Android 工具链） | ✅ | run 51990357831（14/14，failed=0） |
| 6 | 链接 `libocerz.so`（弱桩 + leaf ELF 转换） | ✅ | 云端 run 51991675701 |
| 7 | 本机 proot：dlopen + vm_init + jit_create | ✅ | add3→6 |
| 8 | **VMOS Android 15 真机：dlopen + vm_init + jit_create** | ✅ | `dlopen OK / vm_init -> 0 / jit_create -> 0x753f31be10` |
| 9 | **VMOS 真机：加载 x86_64 Mach-O 并执行 x86 函数** | ✅ | `add3(1,2,3) -> 6` |
| 10 | Android 上 JIT 可执行内存 / W^X | ✅ | `mmap(PROT_EXEC)`、`mprotect(RX)` 均成功并执行出 42 |
| 11 | x86 程序跑 **syscall**（write/exit/read/close/lseek） | ✅ | `src/android_syscall.c`；本机 proot 输出 `hello from x86_64 on Android`，exit 0 |
| 11b | **云端 ARM64 真跑 hello**（ubuntu-24.04-arm job） | ✅ | run 51996862246：`hello from x86_64 on Android` + `SMOKE OK` |
| 11c | **VMOS Android 15 真机：跑 x86_hello 输出 hello、exit 0** | ✅ | `./run_hello /data/local/tmp/libocerz.so /data/local/tmp/x86_hello` → `hello from x86_64 on Android` / `[exit code 0]` |
| 12 | **TSO 三档接入（Relaxed / Adaptive / Ordered）** | ✅ | `ocerz_jit_set_tso_mode` + `OCERZ_TSO_MODE` 环境变量 + `ocerz_android_set_tso_mode`；三种模式都跑出 hello、exit 0（云端 run 51998682956） |
| 12b | **多线程自适应验证**（adaptive 第二线程→切 ordered） | ✅ | `tests/android/test_tso_mt.c`：adaptive before=5 after=6、relaxed 5→5；云端 run 51999629192 + VMOS 真机 |
| 12c | **x86 程序真的建线程**（`bsdthread_create` 路径） | ✅ | `x86_thr` 输出 `T1`/`T2`、exit 0；本机 proot + 云端 run 52000809090（`THREAD OK`）+ VMOS 真机 |
| 13 | **ABI 桥（guest x86 ↔ 宿主 arm64 调用约定）** | ✅（桥本身；还没接 Machlator 的框架） | `src/android_bridge.c` + `src/abi.c`（复用）+ `src/abicall.s`→ELF；guest 经 syscall class 3 调 native；`add(1,2)=3`/`mul3(2,3,4)=24`/`half(5.0)=2.5`；云端 run 52002371659 + VMOS 真机 |
| 14 | **打包进 APK**（`build_aarchx` + 许可） | ✅（打包成功；Kotlin 分支未写） | `runtime/third_party/aarchx/` vendored（65 文件）；`build_apk.py` 加 `build_aarchx()`；`libocerz.so` 1,661,264 字节进 `lib/arm64-v8a/`；`assets/licenses/AArchX-LGPL-2.1.txt`；云端 run 52006059047 |
| 15 | LGPL-2.1 登记 | ✅ | `THIRD_PARTY_NOTICES.md` 有 AArchX 小节；APK 含 `assets/licenses/AArchX-LGPL-2.1.txt`（run 52006059047 断言过） |
| 16 | **guest 导入绑定**（Mach-O import → 桥） | ✅ | `src/android_imports.c`：读 LC_SYMTAB/LC_DYSYMTAB，把 `__la_symbol_ptr`/`__got` 槽指向 x86 stub（`mov eax,(3<<24)|n; syscall; ret`）；`x86_imp` 调 `_host_add(2,3)`→exit 5；本机 proot + 云端 run 52009059429（`IMPORTS OK`）+ **VMOS 真机** |
| 17 | **把 Machlator 的 Darwin 符号批量注册进桥** | ✅ | `runtime/x86/x86_bridge.{hpp,cpp}`：dlopen libocerz.so + `SymbolResolver::host_symbol_snapshot()` 遍历——739 个 host 符号全注册（签名 `l(LLLLLL)` 通用）；桥表改动态扩容（4096）；`test_bulk` 500 符号 + 导入绑定仍通；云端 run 52040441626（`BULK OK`）+ APK 构建 run 52039534195 |
| 18 | **ObjC 消息桥**（guest `objc_msgSend` → 宿主 ObjC runtime） | ✅ | `src/android_objc.c` + `android_objc_enc.c`（encoding→notation 抽自 objcbridge.c）；`__objc_selrefs` 内部化 + 按方法 encoding 读签名 + `ocerz_abi_perform` 调 `objc_msgSend`；identity arena（`OCERZ_IDENTITY`，放宽 low-shadow 检查）；`x86_objc` exit 14；本机 + 云端 run 52047482952（`OBJC FE OK`）+ **VMOS 真机** |
| 19 | **数据符号绑定**（类对象 / 全局块，不是函数） | ✅ | `android_bridge.c` 加数据符号表（`ocerz_android_bridge_register_data` / `lookup_data`）；`android_imports.c` 用**间接符号表**（section reserved1 + indirectsyms）定槽位并区分函数/数据；`x86_objc_cls` 读 `_OBJC_CLASS_$_FooClass` → exit 8；云端 run 52049349297（`OBJC CLS OK`） + **VMOS 真机** |
| 20 | **修注册顺序 bug**（Machlator 先注册 generic `_objc_msgSend` → 动态条目失效） | ✅ | `register_msgsend` 升级已存在条目；`objc_register` 不再早退；`test_objc_order` 按 Machlator 的注册顺序（全 generic）跑 `x86_objc` → exit 14；云端 run 52051109416（`OBJC ORDER OK`） |
| 21 | **mmap / munmap / mprotect / madvise**（Darwin 编号 197/73/74/75） | ✅ | `android_syscall.c`：匿名映射走 `ocerz_map_anywhere`/`ocerz_map_fixed`（guest arena）；文件映射返回 ENOSYS（不撒谎）；`x86_mmap` mmap 一页写 0x5a 读回 → exit 90；云端 run 52055736379（`MMAP OK`）+ **VMOS 真机** |
| 22 | **按类型推导 ABI 签名**（不再全用 generic `l(LLLLLL)`） | ✅ | `runtime/x86/x86_sig.hpp`：C++ 模板从函数指针类型推 notation（`i(pil)`/`d(d)`/`p(pL)`/`f(fu)`…，结构体/变参回落 nullptr）；10 个 `reg` lambda（darwin_crt 739 + libc++/curl/Security/IOSurface/OpenGL/libobjc）注册时带上；`SymbolResolver` 存 `host_notations_` + `host_symbol_notated_snapshot()`；x86 浮点测试 `d(d)` → exit 10（generic 是 20 错）；本机验证 + 云端 APK run 52060139047 |
| 23 | **文件 syscall**（open/stat/fstat/lstat/access）+ **信号 syscall**（sigaction/sigprocmask/sigaltstack/kill） | ✅ | `android_syscall.c`：Darwin O_* → Linux 转换、Darwin 144 字节 `struct stat` 布局转换（`write_darwin_stat`）、aarch64 用 `newfstatat`；signals 记录到 `cpu->sig_mask`/`sig_altstack_*`；`x86_io`（open/write/close/stat → exit 2，文件内容 hi）；云端 run 52061929845（`IO OK`）+ **VMOS 真机** |
| 24 | **generic 签名 `L` 做 g2h**（指针参数） | ✅ | `android_bridge.c`：generic 条目（`l(LLLLLL)`）里落在 guest arena 的参数做 `ocerz_g2h`，返回值做 `h2g`（identity 下 no-op）；`x86_ptrtest` 非 identity 下宿主收到 `'hi'`（之前 `''`）；云端 run 52061929845（`PTR OK`）+ **VMOS 真机** |
| 25 | **`LC_LOAD_DYLIB`**（加载捆绑 dylib + 导出表） | ✅ | `src/android_dylib.c`（新增）：读 LC_LOAD_DYLIB/`WEAK`/`REEXPORT` → 在 main 目录找（`@rpath`/`@loader_path` 展开）→ `ocerz_load_dylib`（vmaddr 0 要 slide 到任意区：`ocerz_map_anywhere`）→ 走 export trie 建符号表；`loader.h` 加 `filetype`/`load_base` 字段 + `ocerz_load_dylib`；导入绑定 dylib 导出优先于桥；`x86 main_dylib` 调 dylib 的 `dylib_add(20,22)` → exit 42；云端 run 52063576892（`DYLIB OK`）+ **VMOS 真机** |
| 26 | **签名层彻底做完**：结构体按值 + 回调 + 引用 + 变参 | ✅ | `x86_sig.hpp` 重写：`emit<>` 处理标量/引用(`p`)/函数指针(`c{...}`)/结构体(`{}`，靠 `struct_of<>` 特化)/变参(`is_variadic_v` + `variadic_named_notation_of` + `variadic_mode_of`)；`DarwinMachTimespec` → `{ui}`；`android_bridge.c` 加 **变参条目**（mode 1 尾随 int / 2 printf 格式串 / 3 scanf 指针，`ocerz_abi_va_start/va_arg` 读 x86 varargs 放到 arm64 栈）；`SymbolResolver` 记 `variadic`；`x86_bridge` 注册 variadic；`android_objc_enc.c` 抽 `ocerz_objc_format_classes`；`x86_vararg`(exit 4) + `x86_va1`(exit 169)；云端 run 52066646442（`VARARG OK`/`VA1 OK`）；**VMOS Android 15 真机复验通过**；Machlator APK 构建 run 52067484488 成功 |
| 27 | **syscall 文件 mmap + 目录**（t5wky7，Tiber） | ✅ | `android_syscall.c`：mmap 文件映射不再是 ENOSYS（MAP_PRIVATE / 只读 MAP_SHARED 把文件读进 guest arena，`MAP_SHARED`+可写返回 EINVAL）；`getdirentries64`(344)/`getdirentries`(196) 把 Linux dirent64 转 Darwin dirent（1044 字节）；`mkdir`/`rmdir`/`unlink`/`chdir`；`x86_mmapfile`(exit 65 'A')、`x86_dirent`(exit 1)；本机 + 云端 run 52073498547（`MMAPFILE OK`/`DIRENT OK`）+ **VMOS 真机**（exit 65 / exit 1） |
| 28 | **syscall 网络**（t0j3jj 网络半边，Tiber） | ✅ | `android_syscall.c`：socket 97 / connect 98 / bind 104 / listen 106 / accept 30 / sendto 133 / recvfrom 29 / getsockname 32 / getpeername 31；sockaddr 按 Darwin 布局转换（长度字节+family 字节，Darwin AF_INET6 30→Linux 10）；`x86_socket` socket+connect 到 127.0.0.1:8129 → exit 1；**独立分支 tiber-net** run 52074776990（`SOCKET OK`）+ **VMOS 真机**（exit 1 已连接） |
| 33 | **信号投递**（t0j3jj 信号半边，Tiber） | ✅ | `android_syscall.c`：`ocerz_signal_deliver` / `ocerz_guest_deliver_pending`（强符号，替掉 `android_stubs.c` 的 WEAK 桩）；**Darwin sigframe**（mcontext 1032 / ucontext 768 / siginfo 104）、`sigtramp`（`ocerz_map_anywhere` 页 + x86 桩，调 handler→`sigreturn`）、`sigaction`(46) 真注册（handler/mask/flags/tramp；tramp 为 0 时填我们的）、`sigreturn`(184)、`sigpending`(52)、`kill`(37) 自投递（先 `ret_ok` 再建帧，frame 的 rax 才是返回值）；`x86_sig`（装 SIGUSR1→kill 自己→handler 设 flag=42→exit 42）；本机 + 独立分支 `tiber-sig` run 52089112210（`SIG OK`）+ 其它测试不回归 |
| 34 | **信号边角**（t0j3jj 补充，Tiber） | ✅ | `android_syscall.c`：`sigsuspend`(111)、`sigwait`(330)、`pthread_kill`(328) + 线程表（`android_thr_add/del/find`，bsdthread_create 登记 `pth→cpu`、worker 退出删除）；跨线程投递设目标 `cpu->sig_pending`；`kill` 改为**先判 mask 再看默认动作**（被 block 的 SIGUSR2 不再误杀）；`my_pth` 从 `gs_base` 的 TSD 自指针读（之前读错偏移）；4 个新测试 `x86_sigsusp`(7) / `x86_sigwait`(31) / `x86_pthkill`(9) / `x86_pthkill3`(9 主→子)；顺带修 `x86_socket.s` 的 sockaddr 布局（多一个 `.short 0` 让 port 落 offset 4，connect 去了 31.193.127.0:0）；本机 + 独立分支 `tiber-sig2` run 52094865176（`SIG-sigsusp/sigwait/pthkill/pthkill3 OK`）+ **VMOS 真机** 5 个全过 |
| 35 | **C++ / Objective-C 异常**（tdylv2，Tiber） | ✅ | `android_bridge.c`：Itanium ABI 异常unwinder：`__cxa_allocate_exception/free/throw/begin_catch/end_catch/rethrow`、`_Unwind_Resume`、`__gxx_personality_v0`/`__objc_personality_v0`（返 CONTINUE_UNWIND）、`_objc_exception_throw/begin_catch/end_catch` 10 个 exc 桥条目（`exc_kind` 分发，`ocerz_android_exc_register()` 由 `ocerz_android_objc_register` 首调）；**布局**：`__unwind_info` compact 表（index→compressed page→encoding→LSDA）→ LSDA（lpstart/ttype/类型表 pcrel|indirect|sdata4，零指针= catch-all）→ landing pad（rax=异常指针，rdx=selector 1-based；cleanup pad 走 `_Unwind_Resume` 两阶段）；`__cxa_exception` 128B 头贴对象前、异常对象 `ocerz_map_anywhere`；基础类型 typeinfo（`__ZTIi`…21 个）+ typeinfo vtable 数据符号 + `_OBJC_EHTYPE_id` 经 `register_data`；`ocerz_android_exc_register` 每次 run 重置缓存。测试 `tests/android/test_exc.c` 4 镜像：x86_exc(7 三帧 throw/catch)、x86_exc2(5 析构 cleanup)、x86_exc3(30 类型不匹配+rethrow+catch(...))、x86_exc_objc(52 = 0x1234 & 0xff)；**踩坑**：`entry_off` 用 `uint32_t` 截断 `0x1000007a0`→`0x7a0` 崩；arena 模式写异常头要用 `ocerz_g2h`；catch-all 类型条目 0 被 pcrel 修饰后 deref（libcxxabi 的 `if(result)` 短路）；guest 内存读要 `ocerz_addr_readable` 守卫；**测试驱动 dlclose 崩**（新 tcache 后台线程仍持有库内代码）→ dlopen 一次不 close。本机 4 测全过 + 11 项回归（信号5/dirent/socket/io/mmap/mmapfile/dylib_run）全过；云端 run 52109722687 两 job success（`EXC OK`）；**VMOS Android 15 真机** `./test_exc ./libocerz.so ./data` → `[exc] 7 / [exc2] 5 / [exc3] 30 / [exc_objc] 52 / EXC OK`（run 52110998574 的 artifact；测试驱动每镜像 fork 子进程——同一进程连跑 4 个 run 在 Android arena 模式下会崩 `bind_imports`）；`android-port` head `afa823859c82` |
| 36 | **清理：catch 基类 + 多次 run + bind 到 `__const`**（Tiber） | ✅ | `android_bridge.c`：catch 匹配改成沿 `__si_class_type_info` 的 base 链（`tinfo_base` 比对 vptr=`base+16`，`__vmi`/普通 `class_type_info` 走名字回落）；`android_imports.c`：classic bind 范围从 `__objc_data` 扩到 `__const`（typeinfo vptr 槽此前一直是 `0x10`，catch 一直只靠名字）；`stub_for` 写 stub 前 `ocerz_mem_disarm_range`（W^X armed 页）+ `ocerz_android_bind_imports` 每次 run 重置 stub 游标并 `ocerz_jit_invalidate_range`——修掉同进程第二次 `ocerz_android_run` 在 `bind_imports` 写 stub 页 fault 的崩溃。新测试 `x86_exc5`（throw Derived→catch Base，6）、`tests/android/test_multi_run.c`（同进程连跑 4 镜像，`MULTI OK`）。本机 5 测 + 10 回归全过；云端 run 52116049703 两 job success（`EXC OK` + `MULTI RUN OK`）；**VMOS 真机** `EXC OK` + `MULTI OK`；`android-port` head `eb9f2241259b` |
| 37 | **桥参数 rcx 被 syscall 覆盖（CoreMark 抓到的真 bug）+ CoreMark 基准**（Tiber） | ✅ | 根因：x86 `syscall` 把返回地址写进 rcx，而 rcx 正是第 4 个整数参数寄存器；桥 stub 原来是 `mov eax;syscall;ret`，所有 4+ 参数宿主函数从第 4 个起收到的是返回地址（`printf("%d %d %d",1,2,3)` → `1 2 688135`；此前测试最多 3 参所以从未暴露）。修：`android_imports.c` stub 改成 `49 89 ca`(mov r10,rcx) + `b8 imm32` + `0f 05` + `4c 89 d1`(mov rcx,r10) + `c3`，`android_bridge_call` 入口 `rcx = r10` 还原后再读参。新测试 `test_arg6.c`（`host_sum6(1..6)` = 21）+ `x86_arg6`。**CoreMark 基准**（`tests/bench/coremark/`，CoreMark 1.0 源码 + 3 个 port：mach-O guest / freestanding x86_64 ELF for qemu / native posix）：`bench_local.sh <IT> <libocerz.so>` 三路对比。IT=1000 云端 run **52123474594**（3 job success）：AArchX 21739 iter/s，qemu-x86_64-static 5525，native aarch64 32237。**发现 JIT bug**：默认 JIT 的 CoreMark crcstate 错（0x8e3a→0x9422/0x3009/0x7b5a，随构建不同），`OCERZ_NO_SUPERBLOCK=1` 或全解释器（`OCERZ_INTERP_LO/HI`）或原生/qemu 都是对的 0x8e3a → 指向 superblock 优化误译（待修，未在本次修）；`x86_arg6` **VMOS Android 15 真机** `./test_arg6 ./libocerz.so ./data/x86_arg6 x` → `host_sum6(1,2,3,4,5,6)`、`[arg6 exit 21] want 21`（rc=0）。`android-port` head `92b2b9a94108` |
| 38 | **CoreMark 有效分（ITERATIONS=400000，≥10s）云端三路对比**（Tiber） | ✅ | run **52124790185**（3 job success；`bench_it=400000` input）：默认 JIT **19810.8 iter/s**（20.2s，crcstate 0x0eae 仍错 = superblock bug）、`OCERZ_NO_SUPERBLOCK=1` **18305.8**（21.9s，**crcstate 0x8e3a 正确 → Correct operation validated**）、`qemu-x86_64-static` **4730.1**（84.6s）、native aarch64 gcc **31885.2**（12.5s）。即：正确路径 ≈ native 的 **57%**，≈ qemu 的 **3.9×**。顺带修 `bench_local.sh` native 路（posix port 是 SEED_ARG，必须传 `0x0 0x0 0x66 <IT>` 迭代才对；之前不传 → 自动定 600000，不公平）；workflow_dispatch 加 `bench_it` input。`android-port` head `d449bd2c2340` |
| 39 | **修 CoreMark crcstate 误译 = hoist handoff 默认关闭**（Tiber） | ✅ | 根因（由 flip 定位到）：`body_entry_for` 的 "hoist handoff" 让链到的目标块跳过 body 开头的 JMEMBASE（x17）重算，假设源块留下了同样的 hoist_sig；跨 call 不成立（被调块自己的 hoist 可能是 0 且能改 x17），翻转的 jcc 让源块变成双出口后经 `chain_cond_short` 走到这条 handoff 就误译。反证：`OCERZ_NO_HOIST_HANDOFF=1` 或 `OCERZ_HOIST_HANDOFF` 不设（默认）→ 0x8e3a；强制 `OCERZ_FLIP_JCC=0x10000108f` + 允许 handoff → 0x263c。**测量后按 Carmack 思路直接默认关掉**：IT=5000 各 5 次，关 26.2k vs 开 24.5k iter/s（无损失，反略快）。改动：`jit.c` `body_entry_for` 改为默认不 handoff（`OCERZ_HOIST_HANDOFF=1` 才开）+ 注释；workflow 的 coremark-bench 恢复 `crcstate 0x8e3a` 与 `Correct operation validated` 断言。验证：本机 IT=300000 默认 JIT → 24504 iter/s、crcstate 0x8e3a、Correct operation validated；回归 sig×5/io/mmap/dirent/socket/mmapfile/exc/arg6/multi_run 全过；**云端 run 52137070123**（3 job success，bench_it=400000）：默认 JIT **19776.5**（20.2s，crcstate 0x8e3a ✅ Correct operation validated），NO_SUPERBLOCK=1 18314，qemu 4728，native 31880。`android-port` head `937c38075993` |
| 40 | **六方 CoreMark 对比（云端 ubuntu-24.04-arm）**（Tiber） | ✅ | run **52143744154**（3 job success，bench_it=20000，同一份 CoreMark 源、同 IT、同 seed）：native aarch64 **32051**；**AArchX 默认 JIT 23725**（≈native 74%，crcstate 0x8e3a）；AArchX+NO_SUPERBLOCK 20101；**cross86 26702**（≈native 83%）；**FEX-static 24845**（≈native 78%）；qemu 5576；**box64 406**（Ubuntu 0.2.6 包对静态 glibc ELF 极慢，疑未走 dynarec 或旧版；待复核）。新文件 `bench6.sh`（[1]AArchX [2]qemu [3]native [4]box64 [5]FEX [6]cross86），`bench_local.sh` 加 glibc 链接的 x86_64 ELF（`$OUT/x86_elf/coremark_glibc_x86`）给 box64/FEX/cross86 用 + 600s 超时；workflow 装 `box64 gcc-x86-64-linux-gnu nasm`、下 `FEX-static`（PeronGH/FEX-static FEX-cortex-a72）、源码 cargo build `asLody/cross86` 的 `loader-linux`。`android-port` head `0f40f7fb714c` |
| 41 | **JIT 三项优化 + 云端复验**（Tiber） | ✅ | ① 最热循环的 `add x15,x0,r + ldr/str [x15]` 折叠成 `ldr/str [x0,r]`（emit_plain_mem_fast / emit_mem_load_plain 的 plain 无位移 base-only 路径，`JGB` 当寄存器偏移的基址）；最热块 0x1240 的 body 20→18 words（后进一步 →15）。② `test r,r` 后接 je/jne 融合成 `cbnz`（emit_cmp_test_jcc 的 generic 分支，7 处 record 点补 `a64_ands_reg` 占位）→ 最热循环 6→5 指令。③ 安全重开 hoist handoff：call/ret 结尾的块与 flipped 块 `hoist_sig=0`（`g_blk_flipped` 在 decode 翻转处置位），`OCERZ_NO_HOIST_HANDOFF` 恢复默认开。本地 A/B（taskset -c 7，IT=5000，交替 5 轮）30.0k→32.6k iter/s（+8.7%）；**云端 run 52155196838**（3 job success，bench_it=20000）：默认 JIT **26560**（crcstate 0x8e3a）、NO_SUPERBLOCK 22422、qemu 5556、native 32051、box64 405。回归：sig/sigsusp/sigwait/pthkill/pthkill3/io/mmap/dirent/socket/mmapfile/arg6/exc/multi_run 全过（TIER=2 与默认两套）。`android-port` head `8301316d61fe` |
| 42 | **ObjC category + protocol**（Tiber） | ✅ | `android_objc.c`：`__objc_catlist` / `__objc_catlist2` → `objc_register_categories()`，实例方法/类方法走 `class_replaceMethod`（新增 + 覆盖同名，照 macOS 侧语义），protocol 走 `class_addProtocol`（guest 类 base_protocols 与 category 的 protocols）；`__objc_protorefs` 指针重写为宿主 protocol（`objc_getProtocol` 按名）。新测试 `test_objc_cat`（源 `x86_objc_cat*.m/.s` + 镜像 `data/x86_objc_cat`）：TagusCat + 两个 category（Extra 带 TagusProto、Override 覆盖 base:）→ `extra(7)=17`、`classExtra(7)=27`、`base(7)=9`、`proto_added=1`。本机 + **云端 run 52157961137**（3 job success，`OBJC CAT OK`）全过；回归 sig/io/mm/arg6/exc/multi/objc_class 全部通过。`android-port` head `14a9c57e8fe3` |
| 43 | **syscall 补 12 个（26→38 号/46 个 case → 共 54）**（Tiber） | ✅ | `android_syscall.c`：getpid(20)/getppid(39)/getuid(24)/geteuid(25)/getgid(47)/getegid(43)/getdtablesize(89)、dup(41)/dup2(90)/pipe(42)、gettimeofday(116，Darwin timeval 16B + timezone)、fcntl(92，F_GETFL/F_SETFL/F_DUPFD)、ioctl(54)。新测试 `test_syscalls2` + 镜像 `x86_syscalls2`（getpid≠0、gettimeofday tv_sec≠0、getuid 高位为 0、fcntl(1,F_GETFL)≥0）→ `[exit 0] want 0`。本地 CoreMark 默认 JIT 34013/s、crcstate 0x8e3a；**云端 run 52158758001**（3 job success）全过；回归 io/mmap/arg6/exc/multi/objc_cat/objc_class 全过。`android-port` head `a8a87fab1e5d` |
| 44 | **异常边角：`__cxa_call_unexpected` / `std::terminate` / `__cxa_pure_virtual` / `set_terminate`**（Tiber） | ✅ | `android_bridge.c` 新增 4 个桥条目（`___cxa_call_unexpected`、`___cxa_call_terminate`、`__ZSt9terminatev`、`__ZSt14set_terminatePFvvE`、`___cxa_pure_virtual`）；`__cxa_call_unexpected` 重抛当前异常、`std::terminate`/`pure_virtual` 走 `OCERZ_STEP_FATAL`（exit 125，同 native abort 语义）。新测试：`x86_exc6`（`throw()` 内抛 → Clang 走 terminate → 125）、`x86_exc_unexp`（无活动异常调 `__cxa_call_unexpected` → 125）；`test_exc` 加两例（7 例全过：7/5/30/52/6/125/125）。**云端 run 52160356270**（3 job success）全过；回归 sig/io/mmap/arg6/multi/objc_cat/objc_class/syscalls2 全过。`android-port` head `1c4280bb35fd` |
| 45 | **签名边角：long double（D）**（Tiber） | ✅ | `runtime/x86/x86_sig.hpp`（Machlator）：`class_of<long double>` → `D`（之前是 `?` 回落 generic）；`abi.c` 早已支持 D（x86 参数从 16 字节对齐栈槽读 f80→double、返回写 x87 ST0 / arm64 传 double）。新测试 `test_ld` + 镜像 `x86_ld`（guest `host_ld(3.5L)` 得 4.5L 判断 → exit 4）；本地 `[ld] exit 4 want 4`；**云端 run 52161868004**（3 job success）全过；AArchX `android-port` head `9c7111ab847e`，Machlator `x86-package` head `77141860bf00` |
| 46 | **syscall 补 poll(230) / getcwd(326) / issetugid(327)**（Tiber） | ✅ | `android_syscall.c` 共 **57 个 case**；`getcwd` 写 Darwin `__getcwd` 语义（含 ERANGE）、`poll` 转 Darwin pollfd（fd/events/revents 8 字节）、`issetugid`→0。新测试 `test_syscalls3` + 镜像 `x86_syscalls3`（getcwd 非空 + poll(1,POLLOUT,0)≥0 + issetugid 0 → exit 0）。本地通过；**云端 run 52162858454**（3 job success）全过。`android-port` head `fc5c7ada8fb8` |
| 47 | **syscall 补 select(93)**（Tiber） | ✅ | `android_syscall.c`（现 **58 个 case**）：Darwin 32 位字 fd_set 与 Linux 64 位字位序相同（128 字节），直接 memcpy 互转；timeout 走 `struct timeval`；`test_syscalls4` + 镜像 `x86_syscalls4`（fd 1 的写集 + 0 timeout → select≥1）→ exit 0。本地回归 exc/syscalls3/io/mmap/multi 全过、CoreMark crcstate 0x8e3a；**云端 run 52164642999**（3 job success）全过。`android-port` head `6622b811f858` |
| 48 | **syscall 再补 8 个：getrlimit/setrlimit(194/195)、ftruncate(201)、rename(128)、chmod(15)、umask(60)、fsync(95)、pread/pwrite(153/154)**（Tiber） | ✅ | `android_syscall.c` 共 **67 个 case**（Darwin RLIMIT 号→Linux 映射：CORE 4/CPU 5/FSIZE 1/DATA 2/STACK 3/RSS 6/NPROC 7/NOFILE 8/MEMLOCK 9/CPU 0）。新测试 `test_syscalls5` + 镜像 `x86_syscalls5`（getrlimit(8) rlim_cur>0、umask 设 022 再取回 022）→ exit 0。本地 exc/syscalls3/4 回归 + CoreMark crcstate 0x8e3a；**云端 run 52165306646**（3 job success）全过。`android-port` head `e0523572449e` |
| 49 | **可写 MAP_SHARED 文件映射 + msync(65)**（Tiber） | ✅ | `android_syscall.c`：共享映射表（g/len/fd/off，32 槽），`msync(65)` 与 `munmap(73)` 用 `pwrite` 回写；`MAP_SHARED\|PROT_WRITE` 不再返回 EINVAL。新测试 `test_mmapwr` + 镜像 `x86_mmapwr`（mmap 写 0x5a → msync → munmap → 宿主读文件首字节应为 90）→ `want 90` 通过。本地 exc/io/mmap/mmapfile/multi 回归 + CoreMark 0x8e3a；**云端 run 52166017550**（3 job success）全过。`android-port` head `dc2b6ab86c79` |
| 50 | **syscall 补 sysctl(202)**（Tiber） | ✅ | `android_syscall.c`（现 **69 个 case**）：常见 MIB `kern.osrelease/ostype/hostname`、`hw.machine/model/ncpu/availcpu/pagesize/memsize`；字符串 NUL 终止 + oldlenp=strlen+1、数字按自然宽度、oldp=NULL 查大小、短缓冲截断并 ENOMEM（对齐 Machlator 宿主 libc 桥语义）。新测试 `test_sysctl2` + 镜像 `x86_sysctl2`（hw.machine 非空 + hw.pagesize>0）→ exit 0。本地 exc/syscalls3 回归 + CoreMark 0x8e3a；**云端 run 52166754338**（3 job success）全过。`android-port` head `07991792dfb9` |
| 51 | **syscall 补 socketpair(135) / setsockopt(105) / getsockopt(118) / shutdown(134)**（Tiber） | ✅ | `android_syscall.c`（现 **73 个 case**）：Darwin SOL_SOCKET=0xffff 映射到 Linux；socketpair 两个 32 位 fd 写回；getsockopt 回写 lenp。新测试 `test_syscalls6` + 镜像 `x86_syscalls6`（socketpair → write/read 'A' → shutdown）→ exit 0。本地 socket/syscalls3/exc 回归 + CoreMark 0x8e3a；**云端 run 52167419125**（3 job success）全过。`android-port` head `fc1f79d6a0e9` |
| 52 | **syscall 补 getrusage(117) / utimes(138) / futimes(139)**（Tiber） | ✅ | `android_syscall.c`（现 **76 个 case**）：getrusage 写 Darwin 64 位 struct rusage（两个 16 字节 timeval + 14 个 long）；utimes/futimes 把 Darwin timeval 转 timespec 走 utimensat/futimens。新测试 `test_syscalls7` + 镜像 `x86_syscalls7`（getrusage SELF → ru_maxrss>0）→ exit 0。本地 syscalls3/6/exc 回归 + CoreMark 0x8e3a；**云端 run 52168081120**（3 job success）全过。`android-port` head `a3df7752acf9` |
| 53 | **ObjC `+load`**（Tiber） | ✅ | `android_objc.c`：`ocerz_android_objc_run_loads(path, slide)`——解析 `__objc_nlclslist`（类 → class_ro_t→base_methods 的 `load`，找 IMP 走 metaclass/instance 方法表）与 `__objc_nlcatlist`（category 的 class_methods 的 `load`），用 `ocerz_vm_call(vm, imp, {recv, sel}, 2, vm->stack_hi)` 在 `setup_stack` 之后、`vm_run` 之前调用（`android_run.c` 接入）。新测试 `test_objc_load` + 镜像 `x86_objc_load`（类的 +load 置 flag，_start 读 flag 退出 42）→ `exit code 42`。本地 cat/class/exc/ld 回归 + CoreMark 0x8e3a；**云端 run 52169056333**（3 job success）全过。`android-port` head `ec408c370600` |
| 54 | **dylib 的 ObjC 处理**（Tiber） | ✅ | `android_dylib.c`：`ocerz_android_load_dylibs` 加载每个 dylib 后调 `ocerz_android_bind_imports`（绑该 dylib 的导入）+ `ocerz_android_objc_register_classes(path, img.slide)`（注册其 `__objc_classlist`）+ `ocerz_android_objc_fix_selrefs(path, img.slide)`（重写其 `__objc_selrefs`）。回归 dylib_run（exit 42）、objc_cat、objc_class、objc_load（42）、exc（EXC OK）、CoreMark 0x8e3a；**云端 run 52195222219**（3 job success）全过。`android-port` head `8a2f03534b9b` |
| 55 | **syscall 补 8 个：readlink(58)/symlink(57)/chown(16)/fchown(123)/fchmod(124)/getentropy(500)/statfs(157)/fstatfs(158)**（Tiber） | ✅ | `android_syscall.c` 共 **84 个 case**；`getentropy` 走 `/dev/urandom`（bionic API 24 没有 `getentropy`，首次推送 android-build 因此失败，已改并重跑）；`statfs` 写 Darwin 2160 字节结构。新测试 `test_syscalls8` + 镜像 `x86_syscalls8`（getentropy 16B + statfs("/") f_bsize>0）→ exit 0。本地 syscalls3/exc/dylib_run 回归 + CoreMark 0x8e3a；**云端 run 52198741520**（3 job success）全过。`android-port` head `75a7a0e26b24` |
| 56 | **Mach trap（class 1）常用子集**（Tiber） | ✅ | `android_syscall.c`：原先 class 1 一律返回 -1，现在 `thread_self_trap(27)`=gettid、`task_self_trap(28)`/`host_self_trap(29)`=0x0b03、`mach_reply_port(26)`/`thread_get_special_reply_port(50)`、`mach_port_allocate(16)`、port dealloc/mod_refs(18/19)、信号量 33/34/36/37/38、swtch(59/60/61)、`mach_timebase_info_trap(89)` 写 1/1、`mach_msg_trap(31)`/`mach_msg2_trap(47)` 按 option 返回 MACH_SEND_INVALID_DEST(0x10000003) / 0x10004003（对齐 Machlator 的 shim 语义）；rax=kern_return_t，仅 AF 置位。新测试 `test_machtrap` + 镜像 `x86_machtrap`（27/28≠0、89 写 1/1、31 send+recv→0x10000003）→ exit 0。本地 syscalls3/6/exc 回归 + CoreMark 0x8e3a；**云端 run 52199504301**（3 job success）全过。`android-port` head `a3e10c86e418` |
| 57 | **syscall 补 kqueue(362) / kevent(363)**（Tiber） | ✅ | `android_syscall.c`（现 **86 个 case**）：kqueue 直接用 `epoll_create1` 的 fd 作为句柄（不会与真实 fd 撞号，close 时清表）；`kevent` 解析 Darwin 32 字节 kevent，EVFILT_READ/WRITE→epoll、EVFILT_TIMER（SECONDS/USECONDS/NSECONDS/ABSOLUTE/MACHTIME、ONESHOT/周期）、EVFILT_USER；不服务的 filter 回 EV_ERROR（xnu 语义）；timeout 支持省缺/0/-1。新测试 `test_kqueue` + 镜像 `x86_kqueue`（kqueue+pipe+write+kevent(READ) 得 ident=read fd）→ exit 0。本地 syscalls3/exc/dylib_run 回归 + CoreMark 0x8e3a；**云端 run 52200452495**（3 job success）全过。`android-port` head `005cfdba6b8a` |
| 58 | **dylib 的 LC_RPATH / @rpath / @loader_path 解析**（Tiber） | ✅ | `android_dylib.c`：`scan_rpaths()` 读主镜像与每个已加载 dylib 的 `LC_RPATH`（@loader_path/@executable_path 展开为声明它的镜像目录），`resolve_dylib()` 按顺序试 `@rpath/<rest>`、`@loader_path/<rest>`、相对子目录、绝对路径。新测试 `test_rpath` + 镜像目录 `data/rpattest/{main_rpath,Frameworks/libfoo.dylib}`（`-rpath @loader_path/Frameworks`，库装名为 `@rpath/libfoo.dylib`）→ exit 112。本地 dylib_run/exc 回归 + CoreMark 0x8e3a；**云端 run 52201633399**（3 job success）全过。`android-port` head `cbe5e90063bd` |
| 59 | **ObjC `long double`：encoding `D` 与 `_objc_msgSend_fpret`**（Tiber） | ✅ | `android_objc_enc.c`：type encoding 的 `D` 在顶层（返回值/参数）生成 notation `D`（结构体成员仍拒）；`android_objc.c`：注册 `_objc_msgSend_fpret`（kind 5），返回值 `D` 由 `ocerz_abi_write_result` 写 guest x87 ST0。新测试 `test_objc_fpret` + 镜像 `x86_objc_fpret`（selref + fpret，期望 ST0=3.5→exit 3）→ `exit 3` 通过。本地 cat/load/ld/exc 回归 + CoreMark 0x8e3a；**云端 run 52202892310**（3 job success）全过。`android-port` head `4ccf836e2212` |
| 60 | **执行 C++ 静态构造器（`__mod_init_func` / `__init_offsets`）**（Tiber） | ✅ | `android_run.c`：`android_run_init_funcs()` 遍历段内 `S_MOD_INIT_FUNC_POINTERS`(9) 与 `S_INIT_FUNC_OFFSETS`(22)，在 `setup_stack` 之后、`+load` 之后、`vm_run` 之前用 `ocerz_vm_call` 调用每个构造器。此前 Android 上所有 C++ 全局构造器都没跑过（iostream/std::string/静态表全零）。新测试 `test_initfunc` + 镜像 `x86_init`（`__attribute__((constructor))` 置 g_v=42，`_start` 读它）→ `exit 42`。本地 exc/objc_load/dylib_run/objc_cat 回归 + CoreMark 0x8e3a；**云端 run 52204862012**（3 job success）全过。`android-port` head `d7538cda76f0` |
| 61 | **commpage 在 Android 上真正可用**（Tiber） | ✅ | 三处：① `android_run.c` 在 mem/vm 初始化后调 `ocerz_commpage_init()`（原先只有未编译的 dyld.c 调它，Android 上 commpage 为 NULL）；② `mem.c` 在 Linux 把 commpage 模板 `mmap` 到宿主同址 `0x7fffffe00000`（MAP_FIXED_NOREPLACE，失败回退 calloc）——low 模式 `wine_guard` 快路径直接按 guest 地址读它，不映射就 SIGSEGV；③ `android_compat.h` 的 `sysctlbyname` 桩从恒 -1 改为真答 `hw.logicalcpu_max/activecpu/physicalcpu_max`、`hw.memsize`、`kern.boottime`（CPU 数/内存/boottime 不再为 0）。新测试 `test_commpage` + 镜像 `x86_commpage`（读 `0x7fffffe00012` 的 cpu count 字节）→ `exit 8`。本地 exc/objc_load 回归 + CoreMark 0x8e3a；**云端 run 52209075872**（3 job success）全过。`android-port` head `afe86c570aef` |
| 62 | **ObjC `_objc_msgSendSuper_stret` / `_objc_msgSendSuper2_stret`**（Tiber） | ✅ | `android_objc.c`：注册两个 super 大结构体返回入口（kind 6/7）；stret 时 x86_64 参数是 `rdi=隐藏返回缓冲、rsi=objc_super*、rdx=sel`（与普通 super 的 `rdi=super*、rsi=sel` 不同），据此读 objc_super 并在 kind 7 走 `class_getSuperclass`。新测试 `test_objc_superstret` + 镜像 `x86_objc_superstret`（Super_stret(7)→11、Super2_stret(20)→24，合计 exit 35）→ `exit code 35`。本地 objc_cat/objc_class/objc_load/objc_fpret/objc_super/exc 回归 + CoreMark 0x8e3a；**云端 run 52215268065**（3 job success）全过。`android-port` head `01fc1a2e5a5b` |
| 63 | **Darwin socket option 号映射（raw `setsockopt`/`getsockopt`）**（Tiber） | ✅ | `android_syscall.c`：新增 `darwin_sockopt_to_linux()`——SOL_SOCKET(0xffff) 的 SO_*（DEBUG/REUSEADDR/KEEPALIVE/DONTROUTE/BROADCAST/LINGER/OOBINLINE/REUSEPORT/SNDBUF/RCVBUF/SNDLOWAT/RCVLOWAT/SNDTIMEO/RCVTIMEO/ERROR/TYPE）、TCP_*（NODELAY/MAXSEG/KEEPALIVE→KEEPIDLE/KEEPINTVL/KEEPCNT/NOTSENT_LOWAT）、IP_*（TOS/TTL/MULTICAST_*/ADD/DROP_MEMBERSHIP）、IPv6_*（UNICAST_HOPS/MULTICAST_*/JOIN/LEAVE_GROUP/V6ONLY）按 Machlator `darwin_sockopt_to_host` 映射；Darwin-only 选项 setsockopt 忽略返回 0、getsockopt 返 ENOPROTOOPT，SO_NREAD(0x1020) 用 FIONREAD；SO_SNDTIMEO/RCVTIMEO 的 Darwin timeval（int64+int32+pad）转 Linux timeval。新测试 `test_syscalls9` + 镜像 `x86_syscalls9`（SO_REUSEADDR(4) 设 1、SO_TYPE(0x1008) 读回 SOCK_STREAM=1）→ exit 0。本地 syscalls3/6/exc 回归 + CoreMark 0x8e3a；**云端 run 52216230841**（3 job success）全过。`android-port` head `abd32d4c7b36` |
| 64 | **修 fcntl F_GETFD bug + Darwin fcntl 命令号/flock 映射**（Tiber） | ✅ | `android_syscall.c`：原来 `cmd == 1`（F_GETFD）被错当 `F_DUPFD`（fcntl(fd,F_GETFD) 会漏一个 fd）；现在 F_DUPFD 0 / F_GETFD 1 / F_SETFD 2 / F_GETFL 3 / F_SETFL 4 各归其位，F_GETOWN(5)/F_SETOWN(6) 换成 Linux 的 9/8，F_GETLK(7)/F_SETLK(8)/F_SETLKW(9) 换成 Linux 5/6/7 并转换 `struct flock`（Darwin 24B `{l_start,l_len,l_pid,l_type,l_whence}` ↔ Linux 32B `{l_type,l_whence,l_start,l_len,l_pid}`，锁类型 Darwin RDLCK1/WRLCK3/UNLCK2 ↔ Linux 0/1/2），F_DUPFD_CLOEXEC(67)→1030，F_NOCACHE(48)/F_RDAHEAD(45) 忽略返回 0。新测试 `test_syscalls10` + 镜像 `x86_syscalls10`（F_GETFD==0、F_SETLK WRLCK、F_GETLK 回 UNLCK、解锁）→ exit 0；**旧 .so 同测试 exit 2（证实 bug）**。本地 syscalls3/6/exc 回归 + CoreMark 0x8e3a；**云端 run 52216976369**（3 job success）全过。`android-port` head `e37e3068b030` |
| 65 | **Darwin ioctl 请求码映射 + F_GETFL/F_SETFL flag 值映射**（Tiber） | ✅ | `android_syscall.c`：ioctl(54) 把 Darwin 请求码 `FIONBIO 0x8004667e`/`FIONREAD 0x4004667f`/`TIOCGWINSZ 0x40087468`/`FIOCLEX 0x20006601`/`FIONCLEX 0x20006602` 映射到 Linux 对应值；映射请求的第三个参数是 guest 指针，转成宿主地址再调 host ioctl（否则 EFAULT）。`fcntl(F_GETFL)` 返回值按 `linux_to_darwin_open_flags()` 转回 Darwin flag（O_NONBLOCK 0x4 而非 Linux 0x800、O_APPEND 0x8、O_DIRECTORY 0x100000），`F_SETFL` 按 Darwin flag 转 Linux。新测试 `test_syscalls11` + 镜像 `x86_syscalls11`（FIONBIO 置非阻塞 → F_GETFL 看到 0x4 → F_SETFL(0) 清掉）→ exit 0；**旧 .so 同测试 exit 2**。本地 syscalls3/9/10/exc 回归 + CoreMark 0x8e3a；**云端 run 52217775048**（3 job success）全过。`android-port` head `ab5f8f5164c3` |
| 66 | **syscall 补 raw `sendmsg(28)` / `recvmsg(27)`**（Tiber） | ✅ | `android_syscall.c`（BSD case **88 个**）：解析 Darwin 48 字节 `struct msghdr`（msg_name/namelen/iov/iovlen/control/controllen/flags 偏移与 Linux aarch64 56 字节不同），iovec 数组的 base 指针经 `guest_ptr` 转宿主地址，地址走 `sockaddr_to_host/guest`，recvmsg 回写 namelen/flags/controllen。新测试 `test_syscalls12` + 镜像 `x86_syscalls12`（socketpair → sendmsg "A" → recvmsg 读回 'A'）→ exit 0；**旧 .so 同测试 exit 2（ENOSYS）**。本地 syscalls3/6/exc/socket 回归 + CoreMark 0x8e3a；**云端 run 52218504459**（3 job success）全过。`android-port` head `d7d1b135e726` |
| 67 | **LC_MAIN 真实入口（main(argc, argv, envp, apple, progvars)）**（Tiber） | ✅ | `android_run.c`：原来只 `ocerz_setup_stack` 后 `rip=entry`（测试 `_start` 能用，但真实 macOS 可执行文件的入口是 `main`，rdi/rsi 是垃圾、返回值无去处——新测试旧 `.so` 直接 SIGSEGV）。现在按 `stack.c` 布局（`[mh, argc, argv…, NULL, envp…, NULL, apple, NULL]`）算出 argc/argv/envp/apple，设 `rdi/rsi/rdx/rcx`、`r8=program_vars{mh,&argc,&argv,&envp,&apple}`（在栈上构造），把一段 x86 exit stub（`mov edi,eax; mov eax,0x2000001; syscall`）放在新映射页并作为返回地址压栈，再走 `ocerz_vm_run`（保持 install_handlers 等 VM 级初始化；先试的 `ocerz_vm_call` 方式因缺 handlers 让 commpage 测试段错误，已弃）。新测试 `test_lcmain` + 镜像 `x86_lcmain`（main 校验 argc==1、argv[0] 以 `/` 开头）→ exit 42。本地 objc_cat/class/load/fpret/superstret、syscalls3/9/10/11/12、commpage、initfunc、ld、dylib_run、exc 全过 + CoreMark 0x8e3a；**云端 run 52220270811**（3 job success）全过。`android-port` head `63683ef6aa30` |
| 68 | **syscall 补 raw `readv(120)` / `writev(121)`**（Tiber） | ✅ | `android_syscall.c`（BSD case **90 个**）：struct iovec 在 Darwin x86_64 与 Linux aarch64 都是 16 字节 `{void *base; size_t len}`，逐个把 base 经 `guest_ptr` 转宿主地址后调用 Linux `SYS_readv/SYS_writev`；iovcnt 上限 1024（>16 用 malloc）。新测试 `test_syscalls13` + 镜像 `x86_syscalls13`（pipe + writev 2 段 "AB"/"CD" → 4，readv 读回两段校验）→ exit 0；**旧 .so 同测试 exit 2（ENOSYS）**。本地 syscalls3/12/exc 回归 + CoreMark 0x8e3a；**云端 run 52221031417**（3 job success）全过。`android-port` head `e4bee9011019` |
| 69 | **syscall 补 `chflags(34)` / `fchflags(35)` / `sync(36)` / `flock(131)`**（Tiber） | ✅ | `android_syscall.c`（BSD case **94 个**）：`chflags` 路径存在即返回 0（Darwin 的 UF_*/SF_* 在 Linux 无对应，作为 no-op）；`fchflags` 先 fcntl(fd,F_GETFL) 验 fd；`sync` 调 Linux sync()；`flock` 调 Linux `SYS_flock`（LOCK_SH/EX/NB/UN 的值两平台相同）。新测试 `test_syscalls14` + 镜像 `x86_syscalls14`（open → flock EX|NB、UN → chflags/fchflags(0) → sync）→ exit 0；**旧 .so 同测试 exit 2（flock ENOSYS）**（顺便修了测试：Darwin syscall 出错是 CF 置位+rax=errno 正值，不能只 `js`）。本地 syscalls13/exc 回归 + CoreMark 0x8e3a；**云端 run 52222054766**（3 job success）全过。`android-port` head `a94ca4dce828` |
| 70 | **syscall 补 `stat64(338)`/`fstat64(339)`/`lstat64(340)`/`statfs64(345)`/`fstatfs64(346)` 别名**（Tiber） | ✅ | `android_syscall.c`（BSD case **99 个**）：这五个是 10.4-era 的老名字，复用同一实现——stat/lstat 走 `newfstatat`（lstat/lstat64 带 `AT_SYMLINK_NOFOLLOW`）、fstat 走 `SYS_fstat`、statfs/fstatfs 走 Linux `statfs/fstatfs`（Darwin 2160 字节结构）。新测试 `test_syscalls15` + 镜像 `x86_syscalls15`（写 5 字节 "hello" 后 stat64/fstat64(检查 st_size@96=5)/lstat64/statfs64("/")/fstatfs64）→ exit 0；**旧 .so 同测试 exit 3（stat64 ENOSYS）**。本地 syscalls14/exc 回归 + CoreMark 0x8e3a；**云端 run 52222704818**（3 job success）全过。`android-port` head `3f43d1d99972` |
| 71 | **syscall 补 `kevent64(369)`**（Tiber） | ✅ | `android_syscall.c`（BSD case **100 个**）：把 kevent 的公共逻辑抽成 `okq_kevent_run(k, chg, nch, evl, nev, rec, immediate, timeout)`（返回事件数或 -errno）；363 传 32 字节记录、369 传 48 字节 `struct kevent64_s`（ext[2] 在 32..47）、flags 的 `KEVENT_FLAG_IMMEDIATE(1)` 表示不阻塞；369 的第 7 参数 timeout 从 `[rsp+8]` 读（`ocerz_ld(cpu->gpr[OCERZ_RSP]+8,8)`）。新测试 `test_kevent64` + 镜像 `x86_kevent64`（kqueue + pipe + write，kevent64 注册 EVFILT_READ、再用 IMMEDIATE 轮询取回 ident=read fd）→ exit 0；**旧 .so 同测试 exit 4（369 ENOSYS）**。本地 kqueue/syscalls13/14/15/lcmain/exc 回归 + CoreMark 0x8e3a；**云端 run 52223813098**（3 job success）全过。`android-port` head `34b8504e5c4f` |
| 72 | **dylib 递归依赖（main→mid→leaf）+ dylib import 绑定加 slide**（Tiber） | ✅ | `android_dylib.c`：`ocerz_android_load_dylibs` 改成 `load_one_dylib`/`load_dylib_deps` 递归（depth 16），先导出一张 dylib 的符号、递归加载它的 `LC_LOAD_DYLIB`（A→B→C），返回后再绑定它自己的 import / 注册 ObjC（原实现只扫 main 一层，且撞见 import 的 dylib 会崩）；`@executable_path` 改用主镜像目录 `g_exe_dir`。`android_imports.c`：新增 `ocerz_android_bind_imports_at(path, add_slide, unknown)`，把 dylib 加载区偏移（`img.slide`）加到 indirect slot、经典 bind slot、`__objc_data/__const` 范围与 chained fixups 的 image_base 上（原 `(void)slide` 直接把 vmaddr 当地址，dylib 一有 import 就写错地址 SIGSEGV）；旧名 `ocerz_android_bind_imports` 保留为主镜像 wrapper。新测试 `test_dylib_chain` + `data/chaintest/{main_chain, libmid.dylib, libleaf.dylib}` → exit 131（10+20+100+1）；**旧 .so 同测试 SIGSEGV(139)**。本地 dytest/rpath/exc 回归 + CoreMark 0x8e3a；**云端 run 52224885725**（3 job success）全过。`android-port` head `d7ccd7533dd5` |
| 73 | **dylib 的 `+load` / C++ 静态构造器执行**（中等项 #1） | ✅ | `android_dylib.c`：`struct android_dylib` 加 `slide`；新增 `ocerz_android_dylib_run_inits()`（倒序＝依赖先于依赖者：先各 dylib 的 `ocerz_android_objc_run_loads`，再各 dylib 的静态构造器）。`android_run.c`：`android_run_init_funcs` 改名导出 `ocerz_android_run_init_funcs`；`setup_stack` 之后先调 `ocerz_android_dylib_run_inits()`，再跑主镜像的 +load / 静态构造器。此前只有主镜像跑 +load 与 `__mod_init_func`，dylib 里的一律不跑。新测试 `test_dylib_init` + `data/dinittest/{main_dinit, libdinit.dylib}`（dylib 的 ObjC `+load` 置 20、`__attribute__((constructor))` 置 22，`dinit_get()` 返回两者之和；volatile 防止 clang 把构造器折叠掉）→ exit 42；**旧 .so 同测试 exit 0**。本地 dylib_chain/dylib_run/rpath/objc_load/objc_cat/lcmain/commpage/initfunc/exc 回归 + CoreMark 0x8e3a；**云端 run 52229234312**（3 job success）全过。`android-port` head `b3e6907be058` |
| 74 | **guest 方法类型缓存（Machlator `method_getTypeEncoding` 固定 `"v@:"` 的生产隐患）**（中等项 #2 前置） | ✅ | 发现：Machlator runtime 的 `method_getTypeEncoding` 永远返回 `"v@:"`（`ReflMethod` 不存 types），所以 bridge 的 `signature_for_class` 对 guest 类的带参方法会拿错签名（只传 recv/sel，参数丢）。`android_objc.c`：新增 `oc_type_remember/oc_type_lookup` 表，在 `objc_register_method_list_ex` 用注册时读到的真实 encoding 记下（key = host 类+sel；类方法在 metaclass 上同样覆盖）；`signature_for_class` 先沿 `class_getSuperclass` 查缓存，再退回宿主 `method_getTypeEncoding`。新测试 `test_objc_sig` + 镜像 `x86_objc_sig`（fake host 返回 `v@:`，guest class 的 `-add:` 带参调用 `objcMsgSend(obj,"add:",5)`）→ 新 `.so` exit 8；**旧 .so exit 0（参数丢）**。本地 objc_cat/load/fpret/superstret/class/super、dylib_init、lcmain、exc 回归 + CoreMark 0x8e3a；**云端 run 52230822692**（3 job success）全过。`android-port` head `3b698d043556` |
| 75 | **ObjC `forwardInvocation:` 慢转发**（中等项 #2 完成） | ✅ | `android_objc.c`：桥接初始化时在宿主 runtime 上创建最小 `NSMethodSignature` / `NSInvocation` 两个类（`objc_allocateClassPair` + `class_addMethod`，方法为宿主 C 函数：`+signatureWithObjCTypes:`、`numberOfArguments`、`getArgumentTypeAtIndex:`、`methodReturnType`、`methodReturnLength`、`frameLength`、`isOneway`；`+invocationWithMethodSignature:`、`methodSignature`、`selector`/`setSelector:`、`target`/`setTarget:`、`getArgument:atIndex:`、`setArgument:atIndex:`、`invoke`、`invokeWithTarget:`、`returnValue`、`setReturnValue:`、`retainArguments`），并注册类符号 `_OBJC_CLASS_$_NSMethodSignature`/`_OBJC_CLASS_$_NSInvocation`；`ocerz_android_objc_msgsend_kind`：无方法签名且 kind==1 且类实现 `forwardInvocation:` 时走 `slow_forward_send()`——调 `-methodSignatureForSelector:` 取签名 → `ff_inv_new` 记快照（寄存器/栈参数）→ 调 `-forwardInvocation:` → 把 invocation 的返回值写回原消息的 rax/xmm0。`android_imports.c`：classic bind range 加 `__objc_classrefs`（否则 `[NSMethodSignature ...]` 这类类引用是未绑定槽 → nil）。测试 `test_objc_forward` + 镜像 `x86_objc_forward`（fake runtime 真实 dispatch，`method_getTypeEncoding` 固定 `v@:`；proxy `-calc:21` → methodSignature `q24@0:8q16` → forwardInvocation 里 `getArgument:2` 得 21、`setReturnValue` 42）→ exit 42；**旧 .so exit 0**。本地 objc 全套（sig/cat/load/fpret/superstret/class/super）+ dylib_init/chain + exc 回归 + CoreMark 0x8e3a；**云端 run 52232705155**（3 job success）全过。`android-port` head `4f2f853b703c` |
| 76 | **异常剩余：`std::set_terminate` handler + `_Unwind_RaiseException` foreign exception**（中等项 #3 完成） | ✅ | `android_bridge.c`：① 发现 `std::set_terminate` 的 Mach-O 符号是 `__ZSt13set_terminatePFvvE`（桥里原来错登记为 `14`）——改正，并把 handler 存进 `g_terminate_handler`（`set_terminate` 返回旧 handler）；`ANDROID_EXC_TERMINATE` 若装了 handler 就 `ocerz_vm_call(vm, handler, NULL, 0, rsp)` 调它（handler 自己 exit 则按 exit code 走 `OCERZ_STEP_EXIT`，返回则照旧 FATAL）。② 注册新的桥条目 `__Unwind_RaiseException`（`ANDROID_EXC_RAISE`）：`ocerz_android_foreign_raise()` 用 guest 的 `_Unwind_Exception *` 当 thrown、`exceptionType = NULL` → LSDA 扫描只匹配 `catch(...)` 与 cleanup（typed catch 不匹配 `catch_matches(ti, 0)==0`），找不到 catcher 时按 ABI 返回 `_URC_END_OF_STACK(5)` 给调用者（不再 FATAL）。新测试 `test_exc_term` + `x86_exc_term`（set_terminate(my_term) 后 std::terminate；handler 里 syscall exit 77）→ exit 77；`test_exc_foreign` + `x86_exc_foreign`（`_Unwind_RaiseException` 带 "foreign" class，`catch(int)` 不应命中、`catch(...)` 命中）→ exit 42；**旧 .so 两个都崩**。本地 test_exc(含 exc6=125)/objc_forward/dylib_init/CoreMark 0x8e3a 回归全过；**云端 run 52235221035**（3 job success）。`android-port` head `a8f292c93f74` |
| 77 | **guest `exit()` 与 `__cxa_atexit`：LC_MAIN 的 main 返回走桥的 `_exit` 条目**（中等项 #4 完成） | ✅ | 核实：Machlator 的 `_exit`（C `exit()`）shim 已经会跑 `__cxa_atexit` 链（`guest_exit` → `exit_handlers`）；缺口在 **LC_MAIN 下 main 返回**——之前我们的 exit stub 直接 `syscall exit(1)`，绕过了 exit shim，故 `__cxa_atexit` 链与 C++ 静态对象析构跑不到。`android_run.c`：构建 exit stub 时 `ocerz_android_bridge_lookup("_exit")`，有该桥条目就编成 `mov edi,eax; mov eax,(3<<24)|entry; syscall; hlt`（调 Machlator exit shim → 跑 atexit → 真正结束），没有时退回原来的 raw exit syscall stub（测试/无宿主场景不变）。新测试 `test_exit_main` + `x86_exit_main`（`main` 返回 7；fake bridge 注册 `_exit` 条目，打印 `EXIT SHIM 7` 后 `_exit(0)`）→ 新 .so 输出 `EXIT SHIM 7`；**旧 .so 输出 `[result 7] _exit shim was NOT called`**。本地 lcmain/dylib_init/objc_forward/exc_term/exc_foreign/test_exc/commpage 回归 + CoreMark 0x8e3a 全过；**云端 run 52235993224**（3 job success）。`android-port` head `2dc652f54fc3` |
| 78 | **签名：union / 未列出结构体**（中等项 #5 完成；Machlator `x86_sig.hpp`） | ✅ | `runtime/x86/x86_sig.hpp`：新增 `union_of<>`（与 `struct_of<>` 同形：`known` + `str()`）；`emit` 在 `class_of`/`struct_of` 之后：若 `union_of<U>::known` 用它；否则对 `is_class_v || is_union_v` 的**未列出结构体/union 按 `sizeof(U)` 回退**为整数字节类 `{l…}`（8/4/2/1：`l i h b`，>16 eightbyte 或空 → `?` 回退 generic）；**返回值也走 `emit`**（原来 `signature_of`/callback/variadic_named 用 `class_of<remove_cv_t<R>>`，未列出结构体返回值直接 `?`；顺带让返回引用也变 `p`）。本地 g++ C++17 单测（/tmp/sig_test.cpp）：`int(S8,S16,U8)`→`i({l}{ll}{l})`、`long(USpecial)`→`l({d})`、`long(S12)`→`l({li})`、`long(S24)`→`l({lll})`、`void(float)`→`v(f)`、`long(long double)`→`l(D)`、`int(int,char*)`→`i(ip)`、返回 S16→`{ll}()`、variadic→nullptr —— 9/9 通过。**云端 Machlator zh-check run 52240151026**（APK 构建，head `a6810415e5c4`）success。Machlator `x86-package` head `a6810415e5c4` |
| 79 | **chained fixups 的 pointer_format 核对**（中等项 #6 完成） | ✅（核对：x86_64 用户态只有 2/6，非缺口） | 读了 Apple 的 `mach-o/fixup-chains.h`：pointer_format 1/7/9/10/12/13/14 是 arm64e；3/4/5 是 32-bit；8/11 是 kernel cache；**x86_64 用户态可执行/dylib 只会用 2 (`DYLD_CHAINED_PTR_64`) 与 6 (`_64_OFFSET`)** —— 两者 `android_imports.c`（主镜像，含 bind/rebase、`START_MULTI` 溢出表、imports 格式 1/2/3）和 `loader.c`（dylib 的 rebase）都已支持。改动：`chained_walk_chain` 遇到非 2/6 的 pointer_format 时一次性打警告（`ocerz: chained fixups: pointer_format %u is not an x86_64 user format (2/6); skipped`），便于诊断而不是静默跳过。本地：`test_chained` → `CHAINED OK`、`test_rebase_dylib` → `REBASE OK`、dylib_init/objc_forward/exc_term/CoreMark 0x8e3a 回归全过；**云端 run 52241602303**（3 job success）。`android-port` head `0b5302803dbc` |
| 80 | **已知隐患：宿主类方法签名**（Machlator `method_getTypeEncoding` 固定 `"v@:"` → 带参宿主方法调用丢参数） | ✅ | `android_objc.c` 的 `signature_for_class`：缓存（guest 类）未命中、用宿主 `method_getTypeEncoding` 拿到占位 `"v@:"` 时，新增 `signature_from_placeholder()`——按 selector 的冒号个数推参数个数（22 兼容：`l(p`+n×`l`+`)`，self/_cmd 用 `p`、参数与返回值默认整数（identity 模式下与指针同值直通））。覆盖 Machlator 自己注册的宿主类方法（NSObject、MTL*、框架类）；带浮点/结构体参数的宿主方法仍会误调（无 encoding 可判，限制已写注释）。测试 `test_objc_hostsig` + 镜像 `x86_objc_hostsig`（fake 宿主返回 `v@:`；guest `objc_msgSend(obj, "calc:with:", 3, 4)` → host 方法 `3*10+4=34`）→ 新 .so exit 34；**旧 .so exit 0（参数丢失）**。本地 objc_sig/forward/cat/load/fpret/superstret、dylib_init、exc_term、test_exc、objc_class/super、CoreMark 0x8e3a 回归全过；**云端 run 52245535186**（3 job success）。`android-port` head `b38b5813c1a3` |
| 81 | **低优先项核对：hoist handoff（读源码）** | ✅（早已在里程碑 41 安全重开；本次只修过时注释/清单） | 逐段读 `src/jit.c`：`body_entry_for()` 默认 `on = getenv("OCERZ_NO_HOIST_HANDOFF") ? 0 : 1`（默认开）；块构建处对含 `OCERZ_OP_CALL/RET/CALLF/RETF` 的块与 `g_blk_flipped` 块强制 `hoist_sig = 0`；`body_noreload` 是跳过 `emit_reload_mem_base()`（JMEMBASE/JMEMBASE2/JMEMBASE3/JMEMAUX）的那个入口；触发条件 `on && src_sig && t->hoist_sig == src_sig && t->body_noreload && ((src_sig>>24)&0xff)==0`（≤2 个 hoist 基址）。里程碑 39 曾默认关；里程碑 41「安全重开」已把上述 hoist_sig 清零条件加上并恢复默认开——所以「下一步」里的 item 4 是过期文案。本次：把 `body_entry_for` 那段仍写着「stays off unless OCERZ_HOIST_HANDOFF=1」的过时注释改成现状（`OCERZ_NO_HOIST_HANDOFF=1` 关）；PROGRESS「下一步」删掉该项。本地验证：默认 / `OCERZ_NO_HOIST_HANDOFF=1` 各跑 CoreMark IT=5000 → crcstate 均 `0x8e3a`，Total ticks 183 vs 193（默认更快）。FULL-SOURCE jit.c diff 重新生成（149 行）、校验 28/28；**云端 run 52251312961**（3 job success）；`android-port` head `c9c77bfb5273` |
| 82 | **云端六方 CoreMark A/B（IT=300000，valid ≥10s）** | ✅ | run **52252401872**（android-port head `c9c77bfb5273`，3 job success，bench_it=300000）：native aarch64 gcc -O2 **32199.21** iter/s；**AArchX 默认 JIT 26963.87**（crcstate 0x8e3a，Correct operation validated）＝ native 的 **83.7%**；cross86 26797.68（83.2%）；FEX 24912.81（77.4%）；AArchX `OCERZ_NO_SUPERBLOCK=1` 22463.50（69.8%）；qemu-x86_64-static 5532.71（17.2%）；box64 v0.2.6 在 600s 超时无输出（IT=20000 时曾 405 iter/s）。AArchX 略快于 cross86（+0.6%）、比 FEX 快 8.2%、是 qemu 的 4.9×；离 native 还差 16.3% |
| 83 | **翻译开销测量（本机绑 cpu7，CoreMark IT=300000，OCERZ_PERFSTAT=1）** | ✅ | 读数：t=12.5s，**blocks=415（compiled=415）**、static_insns/blk=12.54；executed insns total=134.86B，slow(exec_one)=22（0.00%）、inlined=100.00%；block_execs=10.70B（857M/s）；avg executed insns/block=12.60；HOTBLOCK #1 `0x100001240` 6 insns/81 words(含 53-word prologue)/execs=1.77B，body 4 words + cbnz 融合。结论：**翻译开销可忽略**（整程序 415 块），「后台并行翻译」对这 16.3% 差距没帮助；差距在执行效率（块边界/发射密度），`OCERZ_GUESTPROF` 在 Android 因 thread_info 桩不可用（g_gp_samples=0，不打印）。jitdis 0x1240：prologue 53 words（一次性），body 热路径 ~5 words |
| 84 | **ret-seam flags 保守规则的成本量化（云端交错 A/B）** | ✅（+2.60%；不做推测机制） | 代码核查：热块 `0x3470`（1.28B execs）的 jcc 出口多写 3 条 store（`stp cc_src,cc_dst,[x20,#152]; mov #258; str cc_op,[x20,#168]`）来自 ret-seam 保守规则——分支目标 `0x35f0` 以 `ret` 结尾且无 flag 生产者 → `XLIVE_RETDEP` → 前驱 `cmp` 被 `ret_flag_producer()` 判成“可能用 flags 返回答案”→ `OCERZ_FL_ALL` 判活。开关 `OCERZ_RET_FLAGS_DEAD=1` 下 jcc 从 4 words 变 1 word（`beq`）、块 98→94 words、crcstate 仍 0x8e3a。手机端 A/B 噪声太大（我之前把空闲 `scaling_cur_freq`=1.0GHz 误判为降频；实际跑时 4.32GHz；波动来自调频/后台 app），改到云端：**run 52275413287**（分支 `tiber-retdead-ab`，head `1af58516bd8f`，bench_it=300000）5 对交错：base 中位数 **22416.50** vs RET_DEAD **22999.08** → **+2.60%**（5 对各 +2.3%~+2.7%，非常一致）。评估：收益仅 ~2.6%，而默认死要配合“发现真需要 flags 的 outliner 场景再回收重编”的验证机制（`ret_flag_producer` 就是为 clang outliner 保留的），成本收益不划算，**暂不实现**；A/B 用的 workflow 改动留在临时分支，未合并 android-port |
| 85 | **云端开关 A/B：间接跳转分派 / 布局 / 分层编译（CoreMark IT=300000，3 轮交错）** | ✅ | run **52279179428**（临时分支 `tiber-ab-toggles`，head `8dec0cccb7a9`，3 job success；把 coremark-bench 的 bench6 换成 bench_local + 开关循环）：base 中位 **22413.1**；`OCERZ_TIER=0`（关二层重排）22413.1（0%）；`OCERZ_TIER=0 OCERZ_SPLIT=1`（只开冷热 split）**22612.5（+0.9%）**；`OCERZ_NO_IND_WIDE=1` 22235.4（−0.8%）；`OCERZ_NO_IND_SHARE=1` 22223.9（−0.84%）；`OCERZ_NO_IND_TREG=1` 22251.9（−0.72%）；`OCERZ_NO_PSC=1` **19685.0（−12.2%）**；同 run bench_local：默认 22419.8、`OCERZ_NO_SUPERBLOCK=1` 20860.9（−6.9%）、qemu 4747.2、native 31918.3。结论：CoreMark 只有 415 块，二层重排/tier 无差别（它面向大游戏：220→239 FPS，见 two-tiers 注释）；per-site cache（PSC）最关键；IND_WIDE/SHARE/TREG 各约 1%；split 布局 +0.9%。这些开关不改语义、不影响兼容性；老手机（小缓存/小内存）可能从 split/tier 布局受益更多（本机 SM8750 大缓存看不出）。ab-toggles 实验 workflow 未合入 android-port（head 仍 `c9c77bfb5273`） |
| 86 | **云端 xbench A/B：采样/分层编译的收益（OCERZ_TIER=2 强制晋升）** | ✅（小 workload 看不出收益） | run **52282417815**（临时分支 `tiber-ab-toggles` head `9b9d6c7d9e5e`，3 job success；新增 `tests/bench/run_guest.c` 通用 guest 驱动跑 xbench）。11 个 kernel × 2 rep，base vs `OCERZ_TIER=2`（stress 强制晋升，等价“采样把全部块判热”的极端）vs `OCERZ_TIER=0 OCERZ_SPLIT=1`：绝大多数 kernel 三项持平（±1%）；**icall** base 449/610ms → tier2 432/432ms（约 −3.8% 时间，且没有 610 的离群）、**qsort** 449/455 → 439/439（约 −2.9%）、**vm** split 302/301 vs base 305/305（≈−1%）、**mixed** 779/779 → 797/797（**+2.3% 变慢**）；chase 噪声大（467/590→517/496）。所有 kernel 输出校验值三种模式一致。结论：xbench 每个 kernel 都是小循环、全部装得进 cache，**分层布局的收益在这里几乎为 0**；tier 的目标是“大游戏 300k 块中 45k 热块散落在几百 MB arena”的场景（注释记录 220→239 FPS），老手机小缓存才可能受益，但当前没有老手机可测。同时确认 Android 采样器失效（`thread_info`/`thread_get_state` 桩返回 −1），默认 `OCERZ_TIER` 开着会挡掉第一层 split |
| 87 | **计数器驱动的 tier 触发（Android/非 Apple）——接通** | ✅ | `include/ocerz/cpu.h`：`OcerzCPU` 尾部加 `tier_budget`（偏移 8224）+ pad；`src/jit.c`：① `tier_tick_on()`（仅非 `__APPLE__`；`OCERZ_TIER_BUDGET` 默认 1<<20，`OCERZ_NO_TIER_COUNTER=1` 关）；② 回边（`emit_body_chain_tail` 的 backward 出口 + 全部直接跳 `g_loop_entry` 的自循环分支，改为 `loop_jump_target()`；自循环块在 prologue 后发 tick stub：`ldr/sub/str w10,[x20,#8224]` + `cbz` 到慢路径 + `b g_loop_entry`）；③ 回边 jcc/side 边的 `cond_short_site` 直链禁用（`side_stub_has_work` 对 backward side 返回 1），不让短链绕过 tick；④ `ocerz_jit_step` 开头：`cpu->tier_budget == 0` → 重置并 `ocerz_jit_tier_feed(vm,&pc,1)`（pc 为 b->hot 或 b->code）。**关键坑（查了多轮）**：慢路径必须返回 `OCERZ_STEP_PROFILE`(4)——返回 `OCERZ_STEP_OK`(0) 会进 arena 内 dispatcher（dstub），永远不回 `ocerz_jit_step`；共享 epilogue 也是 x0==0 → `br dstub`、x0!=0 → `ret`。验证（本机绑 cpu7）：trivial 自循环 guest（`dec rcx; jnz` 20000 次）TIER_LOG `groups=1 blocks=2 samples=4`；CoreMark IT=300000 `crcstate 0x8e3a`、`Correct operation validated`、`groups=9 blocks=198 samples=2568`、~26171 iter/s（IT=300000，约 10-11s）；回归 objc_sig/objc_forward/exc_term/dylib_init 全过（`OCERZ_TIER_BUDGET` 4k 明显慢，1M 起与关计数器相当；本机噪声大）。**云端 run 52293886887**（分支 `tiber-tier-counter`，head `c2c355804d2d`，bench_it=300000）：3 job success；默认 JIT 21208.9、NO_SUPERBLOCK 18988.5、native 31870.8、qemu 4742.0、FEX 20833.3、cross86 22741.1，均 validated。`android-port` head `c2c355804d2d`。`tests/bench/run_guest.c`（通用 guest 驱动）一并提交 |
| 88 | **tier tick 稳态减负：已晋升 / 不可晋升块不再发 tick** | ✅ | 4 处 tick 条件加 `!g_tier2 && g_pin_class == 3`（`cond_short_site`、`side_stub_has_work`、`emit_body_chain_tail`、自循环 tick stub）：tier2 晋升后的块不再带 4 条 tick 指令（`tier_feed` 本来就对 `x->tier` 直接 continue，之前白跑）；pin_class!=3 的块也不会被晋升，同样不铺 tick。本机验证：CoreMark IT=300000 `crcstate 0x8e3a`、`Correct operation validated`、`groups=8 blocks=201`（晋升仍发生），22204 iter/s；trivial guest budget=64 时晋升成功（groups=1 blocks=2），tier2 块确认无 tick 序列。**云端 run 52298203408**（分支 `tiber-tier2-skip`，head `7a40b274d2b0`，bench_it=300000）：3 job success；默认 JIT **26971.1**（与未加计数器的 26964 打平，validated 0x8e3a）、NO_SUPERBLOCK 21320.4、native 32223.4、qemu 5560.4、FEX 24923.2、cross86 26888.9。`android-port` head `7a40b274d2b0` |
| 89 | **非 macOS 不启动 mach 采样线程** | ✅ | `src/vm.c` `tier_start()`：`#if defined(__APPLE__)` 才创建 `tier_sampler_main` 线程并打 "sampler started" 日志；非 Apple 保留 `OCERZ_TIER_LOG` 的 atexit 统计注册但不启线程（Android/Linux 的 `thread_info`/`thread_get_state` 桩返回 −1、采不到样，此前每 500µs 空转；tier 晋升已由计数器触发驱动）。本机验证：CoreMark IT=300000 `crcstate 0x8e3a`、validated、`groups=8 blocks=201`、29449 iter/s；trivial guest `OCERZ_TIER_BUDGET=64` → `groups=1 blocks=2`。**云端 run 52301491989**（分支 `tiber-sampler-off`，head `74b8de245bd3`，bench_it=300000）：3 job success；`android-port` head `74b8de245bd3` |
| 90 | **PSC 间接跳转 per-site cache 32→64 列 + ubfx 宽度 5→6** | ✅（+1.36%） | `include/ocerz/vm.h` `OCERZ_PSC_COLS` 32→64（`OcerzVM.psc_gen[64]`）；`src/jit.c` `PSC_N` 64、`emit_psc_col()` 两处 `a64_ubfx(... 2, 5)` → width 6（列索引 bits 2..7）；`psc_cols()` 用 `PSC_N-1` 自动跟上。本地：CoreMark IT=300000 `crcstate 0x8e3a`、validated、24711 iter/s；极简 guest exit 0。**云端 run 52305302637**（分支 `tiber-psc64`，head `a5056bc42863`；同 run 内重编 PSC32 副本，5 对交错 CoreMark IT=300000）：psc32 22480.3/22477.0/22482.0/22477.0/22478.6 → 中位 **22478.6**；psc64 22787.7/22784.2/22784.2/22779.0/22760.0 → 中位 **22784.2**，**+1.36%**（5 对一致）；同 run bench6：psc64 默认 22777.3 validated、NO_SUPERBLOCK 21004.0、native 31887.8、qemu 4759.1、FEX 20862.3、cross86 22758.3。A/B 的 workflow 步骤只在实验分支，未进 android-port；`android-port` head `0f002666f826` |
| 91 | **修 PSC 列位图宽度（32→64 后 `1u<<col` 是 UB）** | ✅ | 里程碑 90 把 `PSC_N` 改成 64 后，`psc_cols()` 的 `uint32_t c = 1u << ((key>>2)&(PSC_N-1))` 与 `psc_retire_cols(vm, uint32_t cols)` 还在用 32 位掩码：col≥32 时移位越界（UB），retire 会 bump 错列、列≥32 的缓存项在 retire 后不失效。修复：`psc_cols()` 返回 `uint64_t`、`1ull << ...`；`psc_retire_cols(..., uint64_t cols)`；`uint32_t cols` → `uint64_t cols`。本地：CoreMark IT=300000 `crcstate 0x8e3a`、validated、25058 iter/s；objc_sig/objc_forward/exc_term/dylib_init 全过；xbench icall exit 0；极简 guest exit 0。`android-port` head `fe104b1b6dd2`（代码生成不变，仅 host 侧位图类型） |
| 92 | **IBTC / 共享目标缓存实验：ind_wide 2^16→2^18（含列 shift 修正）** | ⚪ 无收益，未采纳（已回退） | 云端 run **52312017131**（分支 `tiber-ibtc18`，head `90266a94c355`，bench_it=300000）：同 run 内重编 wide16 副本，5 对交错：wide16 27252.9/27240.5/27220.8/27240.5/27235.6 → 中位 **27240.5**；wide18 27228.2/27248.0/27240.5/27240.5/27235.6 → 中位 **27240.5**（0.0%）。另本机 xbench icall 开/关 ind_wide 无差别（470/441/462 vs 433/456/462 ms）。此前开关 A/B：`OCERZ_NO_IND_WIDE=1` 在 CoreMark 上仅 −0.79%，共享目标缓存不是瓶颈；16→18 位要 4 倍内存（1MB×2→4MB×2）且无收益，故未采纳，本地已回退到 wide16/shift5 原状；`android-port` head 仍 `fe104b1b6dd2` |
| 93 | **修 PSC 池 mmap 泄漏（flush 时 munmap 旧池块）** | ✅ | `psc_alloc()`：4MB 池块装满换新块时，旧块指针被直接覆盖（`g_psc_pool = new`），旧 mmap 永久泄漏（每个 4MB；64 列后每块只放 4096 张表，32 列时 8192）。修复：记下所有池块 `g_psc_pools[]`；新增 `psc_release_pools()` 在 `jit_arena_reset_locked()`（JIT flush，所有翻译代码已丢弃）里 `munmap` 全部池块并清空 `g_psc_pool/used/cap`。本地：CoreMark IT=300000 `crcstate 0x8e3a`、validated；用 `OCERZ_JIT_CODE_KB=512` 跑 CoreMark 强制 flush（`JIT arena flushed (flush #1, 0 failed)`）仍 validated、exit 0（munmap→重新 mmap 路径走通）；极简 guest exit 0。**云端 run 52316961996**（分支 `tiber-psc-pool`，head `a0d6d191bb0c`，bench_it=300000）：3 job success；`android-port` head `a0d6d191bb0c` |
| 94 | **Superblock 嵌套布局（tier2 重排顺序 DFS / fall-through 优先）** | ✅ 已实现（默认关，`OCERZ_TIER_NEST=1` 开启）；小基准量不出收益 | `src/jit.c`：新增 `tier_nest_on()`（`OCERZ_TIER_NEST=1`，默认 0）和 `tier_nest_order()`；`tier_promote()` 在收集完 group、填好 `rips/tops/has/ents` 后，若开启则把块序从“函数内地址升序”改为深度优先遍历（从每个未访问块出发，按 `edges[]` 顺序即 fall-through 优先），使依次执行的块在 tier2 窗口里物理相邻（嵌套 superblock 的布局效果）；随后沿用原 retire + 重翻流程。本地：`OCERZ_TIER=2 OCERZ_TIER_NEST=1` 下 CoreMark `crcstate 0x8e3a`、validated；极简 guest、xbench icall、test_objc_sig、test_exc_term 全过；不开 nest 时行为不变。**云端 run 52320663810**（分支 `tiber-tier-nest`，head `6cbb1c91def5`，bench_it=300000）：3 job success；`android-port` head `6cbb1c91def5`。注：CoreMark/xbench 这类小负载（所有块都装得进 cache）量不到布局收益；真实大游戏才可能受益（北航 2026 在 QEMU/SPEC2006 上 +3.07%），所以默认关，等有真游戏样本再评。 |
| 95 | **云端最后一次基线与真机严格 A/B（PSC64）** | ✅ | **云端 run 52324422321**（`android-port` head `6cbb1c91def5`，bench_it=300000）：3 job success；默认 JIT **22779.0** validated（crcstate 0x8e3a）、NO_SUPERBLOCK 21088.1、native 31908.1（AArchX = native 的 71.4%）、qemu 4760.2、FEX 20850.7、cross86 22754.9（AArchX +0.1%）、box64 仍 600s 超时。**真机严格 A/B**（本机骁龙，`taskset -c 7`，CoreMark IT=300000，5 轮交错，同源码仅 PSC_N 32/64 与 ubfx 5/6 不同）：psc32 31185.0/30797.7/30788.2/30703.1/30656.0 → 中位 **30788.2**；psc64 31315.2/31188.3/31276.1/31188.3/25879.9(离群) → 中位 **31188.3**，**+1.30%**（逐对中位 +1.27%），与云端 +1.36% 一致。**bug 检查**：本机回归 objc_sig/objc_forward/exc_term/dylib_init/objc_cat/objc_fpret/objc_superstret 全过；极简 guest exit 0；`OCERZ_JIT_CODE_KB=512` 强 flush 的 CoreMark flushed×1、validated；云端 3 job success |
| 96 | **BiNit 指令级差分（第 1 项）：接入 + 修 CMPXCHG flags bug** | ✅ | 拿到 [BiNit](https://binit.wazab.in) 数据集（224 指令 / 11557 用例 / 1,718,948 状态结果，真机 i7-1165G7；`instructions/test_cases/test_results.parquet`）。新增 `tests/binit/binit_harness.c`（进程内单指令：把 opcode 放 0x666666660ff9..0x666666661000（结束于 ENTRY 页边界，后面 `jmp DONE`），灌 BiNit 初态（rax/rbx/rcx/rdx/r8/r9/rbp/rsp + rflags + mem0_value），`ocerz_jit_step` 单步，比较 8 个 GPR、flags（按 undefined_flags 掩码）和 mem0；支持 `BINIT_INTERP=1` 走解释器）与 `tests/binit/export.py`（导出 state_index 样本；过滤：异常结果、cmpxchg16b（数据集只存 8 字节 mem0_value，高 8 字节未记录）、shld/shrd 16-bit 且 count≥16（SDM 未定义，硬件结果为 i7 特定值））。**发现并修复真 bug：CMPXCHG 的 flags 方向**——硬件（qemu 验证 + BiNit 数据集）是 `acc - dest`，我们 `interp.c` 与 `jit.c` 内联 RMW 路径写成了 `dest - acc`（CF/PF/AF/SF/OF 全错）；修复 `interp.c` `ocerz_flags_sub(cpu,size,acc,seen,0,acc-seen)`、`jit.c` `emit_defer_flags(..., acc, JT0)`。修复前 BiNit FAIL 29（12 条 cmpxchg 类 + 7 条 cmpxchg16b 数据集局限 + 6 条 shld/shrd UB + 4 条 …）；修复后 13 FAIL 全是已知数据集局限，加过滤后 **FAIL 0**（TOTAL 11483，UNSUP 99=特权/未实现指令，ERR 27=停机类）。新增云端 job **binit-check**（在 `android-compile.yml`）：下载三个 parquet、编译 translator + harness、导出 state_index=0、断言 `FAIL 0`；**云端 run 52333465797**（分支 `tiber-binit`，head `f3040d03029e`）：4 job 全 success，日志 `wrote 11483` / `TOTAL 11483 FAIL 0 UNSUP 99 ERR 27 TRAP 0` / `BINIT OK`；`android-port` → `f3040d03029e`。FULL-SOURCE 新增 `src/interp.c` 段与 `tests/binit/*` 段，校验 **29/29** |
| 97 | **bintests 语料 decode 差分（第 2 项）** | ✅（无 decode bug） | 语料：[aftermathlabs/bintests](https://github.com/aftermathlabs/bintests)（PE，LFS：`64bit/` 51、`benchmark/` 4、`misc/` 624；下载 <2MB 的 36 个 64 位 PE，约 19MB，经 media.githubusercontent.com/media 取 LFS 实体）。工具：`tests/bintests/bt_insnlist.py`（llvm-objdump -d 导出指令边界 `addr hex mnem`，合并独立前缀行、丢弃 `<unknown>`）＋ `tests/bintests/bt_diff.c`（只链 `decode.o`，自含 `ocerz_stderr`/`ocerz_guest_base` 等桩；每个指令字节序列喂 `ocerz_decode`，断言 rc==OCERZ_OK、`len`==objdump 长度、`rip` 保持；SKIP 设计不支持的 legacy/特权 opcode：ENTER/XLAT/IN/OUT/INS/OUTS/CLI/STI/SGDT/SLDT/WBINVD/SYSRET/LAR/LSL、64 位下非法的 0xd5(aam/aad 前缀字节)、objdump 单列的前缀行 addr32/rep/段前缀）。本机全量：36 个 PE、**1,456,412 条指令，FAIL 0**（跳过 1,000+ 条设计不支持/前缀假阳性）。新增云端 job **bintests-check**（`android-compile.yml`，10 个代表 PE：md5/sha1/rc4/aes_encrypt/nested_collided/f32_eq/i64_to_f64/coremark64/aesgcmtest/asn1_decode_test）：**云端 run 52341457320**（分支 `tiber-bintests`，head `016bdcd7fad7`）：5 job 全 success，日志 10 个 PE 均 `FAIL 0`、`BINTESTS OK`；`android-port` → `016bdcd7fad7`。注：本次无 decode bug；bintests 是 PE（Windows），只用于 decode/语料差分，不用于执行（Android 端跑 Mach-O）。FULL-SOURCE 新增 `tests/bintests/*` 段，校验 29/29 |
| 98 | **FOCACCIA 符号校验（第 3 项）** | ✅（无 CONFIRMED 错误） | [TUM-DSE/focaccia](https://github.com/TUM-DSE/focaccia)（BSD-3，Python，miasm 符号执行做 oracle）。接入：`tests/focaccia/fxstep.c`（AArchX JIT 单步一条 x86_64 指令，输出 before/after 16 GPR + flags + 16 字节内存操作数 JSON；**代码必须放在低地址**（miasm 的 MemoryBinstream `__len__` 是 0xFFFFFFFF，>4GB 反汇编失败）；写码前先 `ocerz_mem_disarm_all` 再 `ocerz_jit_invalidate_all`，否则 SMC 写保护会崩）＋ `tests/focaccia/focaccia_check.py`（用 Focaccia 的 `DisassemblyContext`/`run_instruction`/`SymbolicTransform`/`compare_symbolic` 对每条指令做符号校验，miasm 不支持的 LZCNT/TZCNT/POPCNT 等跳过）＋ `tests/focaccia/gen_corpus.py`（216 条低地址语料：ALU 8/16/32/64、shift/rot、mul/div、imul、neg/not/inc/dec、bswap/movzx/movsx/movsxd/lea/xchg、bt/bts/btr/btc、cmov/setcc、内存操作数形式）＋ `tests/focaccia/run_focaccia.sh`。**本机**：`TOTAL 209 FAIL 0 SKIPPED 7`（跳过的 7 条是 miasm 不支持的 lzcnt/tzcnt/popcnt 等；无 CONFIRMED 错误）；**云端 run 52348161358**（分支 `tiber-focaccia`，head `5f3db6c2d7e9`）：6 job 全 success（新增 `focaccia-check`，日志 `TOTAL 209 FAIL 0 SKIPPED 7` / `FOCACCIA OK`）；`android-port` → `5f3db6c2d7e9`。注：这是符号 oracle 级差分（miasm 生成符号变换 → 与 AArchX 实测状态比对），不是进程/RR 级复现器；FOCACCIA 的 LLDB/RR 路径需要 x86_64 主机与调试器，手机上不适用。FULL-SOURCE 新增 `tests/focaccia/*` 段，校验 29/29 |
| 99 | **BiNit 全量（1.69M 状态）云端 4 分片跑完 + 修 3 个真 bug** | ✅ | `tests/binit/export.py` 改为流式（test_cases 进 dict、test_results `fetchmany(50000)`——一次性 join 1.72M 行在云端 OOM 12.4GiB），`--all/--state/--shard K/N/--limit`；`binit-check` 改为 4 分片 matrix（按 `test_case_id % 4`）。**云端 run 52370932410**（分支 `tiber-binit-full`，head `7f6e699354b1`）：9 job 全 success，4 个 binit 分片 532262/375519/368497/411638 = **1,687,916 条 FAIL 0**（EXC_WANT==EXC_GOT；过滤掉 SDM 未定义与数据集 8 字节窗口外的状态）。**真 bug 1**：cmpxchg 寄存器形式（dest==acc，如 `cmpxchg al,bl`）匹配时 `write_op(dst,src)` 后又 `write_acc(acc)` 把结果覆盖；且 flags 仍用 `d-acc`（方向错）→ 192 条（tc 3932/3940/3948/3956）。修 `interp.c`。**真 bug 2**：32 位 cmpxchg 内存形式匹配时仍重写累加器（`write_acc(acc)`）把 RAX 高 32 位清零（应保留）→ 24 条（tc 3951 等）。修 `interp.c`（`if (!ok) write_acc`）与 `jit.c` 内联（`a64_csel(1, hax, hax, uxtw(JT0), EQ)`）。**真 bug 3**：shld/shrd count=0 时直接 return 不写回（32 位目的应零扩展）→ 24 条（tc 9511/10039 等）。修 `interp.c` op_shiftd 与 `jit.c` emit_shiftd / emit_shiftd32 的 cnt==0 分支。**过滤**：16 位 shld/shrd 且 count（立即数或 CL）≥16 属 SDM 未定义；bt/bts/btr/btc 内存形式位偏移 >=64 超出数据集记录的 8 字节 `mem0_value` 窗口（`_is_word_dest` 修正后覆盖寄存器形式）。`android-port` head `7f6e699354b1`；FULL-SOURCE jit.c 401 行 / interp.c 24 行 diff，校验 29/29 |
| 100 | **bintests 全量 57 PE 云端全绿 + 新增 `tests/diff64.c`（64 位单指令 interp-vs-JIT）接入云端** | ✅ | `tests/bintests/lfs64.txt` 57 个 64 位 PE（原 59 个 64bit/benchmark/misc LFS PE，剔除 2 个 32 位 coremark32/zasm_benchmarks32；32 位模式已放弃）。`bintests-check` 改为云端 runner 下载全部 57 PE（`run_one.sh`，`xargs -P 8`）→ `llvm-objdump` → `bt_insnlist.py` → `bt_diff`。**run 52383478197**（分支 `tiber-bintests-full`，head `be5f9d7e4c35`）：9 job 全 success，`bintests-check`: **FAIL 0，57/57 files OK**。修正：`bt_insnlist.py` 改流式（17M 指令 PE 不再有 GB 级缓冲/runner OOM）；前缀行按 token 数合并（`47 f0` lock / `48 48` rex64 / `47 66` data16）；`bt_diff.c` 跳过 EVEX(0x62)=AVX-512（AArchX 无 EVEX 解码）、解码器拒绝记 UNSUP 不计 FAIL、`66+REX` 的 objdump 长度歧义记 oracle 跳过、并跳过 ADX/SHA/XOP/3DNow/特权/调试寄存器/16位跳转等不在范围内的指令；`FAIL` 只统计长度/rip 不一致。**`tests/diff64.c`**：读 binit 导出格式（同一 `cases.txt`），每条 x86-64 指令用同一初态分别跑 `ocerz_interp_step` 与 `ocerz_jit_step`，比 16 GPR + 物化后 RFLAGS（用数据集 `undef` mask 只比已定义标志）+ RIP + 16 字节 mem0；JIT 返回 `EUNSUP` 时像 dispatcher 一样回退解释器；跳过异常行。接入 4 分片 `binit-check`：**TOTAL 1,623,601 DIFF 0 SKIPPED 64,315**。首版暴露 229 DIFF：`andn` 的 PF/AF 是未定义标志（未用 undef mask）+ `syscall` 异常行两侧停止方式不同（未跳异常行）→ 修正后 0。`android-port` head `be5f9d7e4c35` |
| 101 | **FOCACCIA 语料扩大 216 → 374 条，云端全绿（含生成器 cc 编码 bug 修复）** | ✅ | `tests/focaccia/gen_corpus.py`：**修 bug** —— `cmovcc`/`setcc` 在 cc=8..15 时用 `cc & 7` 生成，跟 0..7 撞成同一编码（0F 40..47 / 0F 90..97），8..15 从没测过 → 改 `0x40+cc` / `0x90+cc`（0F 48..4F / 0F 98..9F）。**新增覆盖**：rotate/shift（rol/ror/shl/shr/sar × 8/16/32/64 × 1/imm/cl，含 count 0）、bsf/bsr、shld/shrd（count=1——SDM 只有 count=1 时 OF 有定义）、8 位 mul/imul/div/idiv、16/32/64 idiv、xadd/cmpxchg 寄存器形式（8/16/32/64，匹配/不匹配）、内存 unary（neg/not/inc/dec × 4 宽度）、test 内存、bt/bts/btr/btc 立即数内存形式、32 位写零扩展（mov/add/xor）、disp8/disp32/SIB/abs32 寻址。**云端 run 52385548732**（分支 `tiber-focaccia-expand`，head `a856bdd14f7c`）：9 job 全 success，focaccia-check: `wrote 374 cases` → `TOTAL 362 FAIL 0 SKIPPED 12` → FOCACCIA OK（12 条 miasm 解不了）。本地同数字验证过（`fxstep` 0 error）。`android-port` head `a856bdd14f7c` |
| 102 | **5 项全量云端最终验证 + actions/cache（BiNit parquet / FOCACCIA 源码 / pip）** | ✅ | workflow 给 `binit-check` 加 `actions/cache`（`/tmp/binit` 3.9MB parquet，key `binit-parquet-20261229`），给 `focaccia-check` 缓存 `/tmp/focaccia-main` + `/root/.cache/pip`（key `focaccia-main-pip-20261229`，不存在时才下载）。**run 52386587574**（分支 `tiber-cache`，head `e50344b25d4c`）：9 job 全 success —— `binit-check`(0..3) BiNit 全量 1,687,916 条 FAIL 0 + diff64 1,623,601 条 DIFF 0；`bintests-check` 57/57 PE FAIL 0；`focaccia-check` 374→362 条 FAIL 0；其余（android-build/linux-arm-run/coremark-bench）成功。`android-port` head `e50344b25d4c` |
| 103 | **打包 APK：vendored aarchx 同步到 android-port e50344b25d4c + 云端 zh-check 构建成功** | ✅ | Machlator `x86-package`（head `113238138e84`，分支 `x86-aarchx-sync`）：`runtime/third_party/aarchx/` 同步 —— **15 改 + 4 新**（`android_objc.c`/`android_objc_enc.c`/`android_dylib.c`/`blocks.c` 新增；`interp.c`/`jit.c`/`mem.c`/`loader.c`/`tcache.c`/`vm.c`/`android_syscall.c`/`android_run.c`/`android_bridge.c`/`android_imports.c` + 5 个头更新）。machlator `zh-check` 云端 **run 52428599149** success（job `apk`）：`build_apk.py --keep-version --accept-licenses`，artifact `machlator-zh-check-apk` → `Machlator.apk` 27,156,574 字节（versionName 0.6.19 / versionCode 520），`lib/arm64-v8a/libocerz.so` **1,816,992 字节**（旧 1,661,264），`assets/licenses/AArchX-LGPL-2.1.txt` 在。APK 已落 `/sdcard/Download/DSH-Go/Machlator-0.6.19-x86-sync.apk`。 |
| 104 | **重打 APK：合并上游 K1rAQu/Machlator main（0.6.51）后重新构建** | ✅ | 用户指出 103 版基于 fork 的旧基线（0.6.19, 12-26）；上游 main 已到 `ac616106d7f0`（**0.6.51**，领先 85 提交）。把手动三方合并（base 7a1c18eb / ours 113238138e84 / theirs ac616106）结果提交为 merge commit **ddc8851df1**（parents: x86-package + ac616106）：从上游取 439 个文件，22 个冲突文件 3-way 解决（`MacBundle.kt` 保留上游 arm64Slice/imports 并接上 x86 的 `runnableFileType`；`run_store_files_test.py` 取上游顺序）。`zh-check` 云端 **run 52431859264** success（job `apk`）→ `Machlator.apk` 28,209,708 字节，**versionName 0.6.51 / versionCode 552**，`lib/arm64-v8a/libocerz.so` 1,816,992 字节，许可在。`x86-package` head `ddc8851df1`。APK：`/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-sync.apk`。 |
| 105 | **CoreMark 正式跑分（bench_it=300000，修完 99/100 的 bug 后）** | ✅ | AArchX `android-port` `e50344b25d4c`，**run 52438092214**（coremark-bench job success，`COREMARK BENCH OK`，AArchX 两次都 `Correct operation validated` / `crcstate 0x8e3a`）。**AArchX 默认 JIT 22,780.77 iter/s**；`OCERZ_NO_SUPERBLOCK=1` 21,088.15（superblock +8.0%）；native aarch64 gcc -O2 31,887.76（AArchX = 71.4%）；FEX 20,857.96；cross86 22,761.76；qemu-x86_64-static 4,759.86；box64 300000 档 10 分钟未跑完无结果。注：99/100 的修复是 cmpxchg / shld / cmpxchg 32 位等冷门指令的正确性修复，CoreMark 不经过，无法从对比体现性能变化（之前都是 bench_it=1000 的冒烟档，与 300000 档不可比）。 |
| 106 | **修商店“仅限 Intel，需要 Rosetta”误判：i386+x86_64 universal 现在走翻译器** | ✅ | 用户截图里 Hue（`i386 + x86_64` universal）被显示“仅限 Intel，需要 Rosetta：无法在此运行”且装不了（Metro LL 是纯 `i386`，确实不能跑——32 位不翻）。原因：`MacBundle.Info.runsHere` 与 `StoreDownload.look` 的 `pureX86` 要求 `cpuTypes` 全部 == x86_64；ocерz loader 其实会从 fat 包选 x86_64 切片。修：`runsHere = hasArm64 || hasX86_64`；`pureX86 = isMachO && hasX86_64 && !hasArm64`。分支 `x86-universal-fix`（提交 `9981b2cbaf97`），zh-check **run 52437968872** success；APK 28,209,708 字节（0.6.51 / 552），`libocerz.so` 1,816,992。已快进到 `x86-package` head `9981b2cbaf97`；APK：`/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-universal.apk`。 |
| 107 | **固定 zh-check 签名（work/debug.keystore 入库）** | ✅ | 起因：zh-check 每次在新 runner 上现场生成 debug.keystore，每版签名都不同，用户无法覆盖安装（手机上装的仍是 10:50 的 0.6.51-x86-sync，lastUpdateTime 证实；universal 修复版没装上）。上游签名是 GitHub Secret `MACHLATOR_KEYSTORE`，不在仓库里，跟不了。做法：本地生成固定 debug keystore（alias androiddebugkey，RSA2048，storepass android，CN=Machlator Debug）→ 提交 `work/debug.keystore`（x86-package，提交 `d7b79186ffbd`）；build_apk.py 存在该文件即使用。**zh-check run 52441137316** success；APK 27,078,590 字节（zip）/ 28,209,708（Machlator.apk），签名 SHA-256 `45:EB:C5:8F:...:A0:43` 与 keystore 一致。文件：`/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-universal-fixedkey.apk`。装这一次要卸载旧版（清数据），之后各版可覆盖安装。 |
| 108 | **Hue 启动崩溃修根因：import stub 表 256 → 8192 + 未绑定符号诊断 + 600 导入耦合自检** | ✅ | 现象：真机点开始游戏立刻退。日志（`/storage/emulated/0/Games/Hue/logs/machlator_20261229_114012.log`）：`ocerz: DECODE-NULL rip=0` → `fatal: decode failed at rip=0` → SIGSEGV；blockhist `0x100001f00(entry)→_main 0x10108c380→…→0x10113a87a(__stubs #668)→0x10113ad68(__stub_helper)→0`。**根因**：`src/android_imports.c` 的 `stub_for()` 只有一页 16 字节 stub（**256 项**），Hue 有 1887 个 indirect 符号（`__la_symbol_ptr` 878 个）；第 256 项后 `stub_for` 返回 0 → 绑定循环 break → 剩余槽位仍是 `__stub_helper` thunk。撞到的第 668 个是 `_setrlimit`：`jmp [dyld_stub_binder@got]` = 0 → rip 0。（耦合是真的：libocerz 已加载、桥注册 4545/5567、`ocerz_android_run` 进了游戏代码跑了很深的调用链——问题在 import 绑定的容量。）**修**：`ANDROID_STUB_MAX 8192`（128 KiB），`stub_page_writable` 的 disarm 范围与 JIT invalidate 范围改为整张表 → AArchX `android-port` `59b750609f38`。**诊断**：`log_unbound()` 打出前 64 个未绑定导入名；`ocerz_android_bridge_register_named` 解析 notation 失败打名字+notation（前 64）→ `fdb61456ead2`。**耦合自检**（加进 linux-arm-run）：`tests/android/test_many_imports.c` + `src/x86_many_imp.s`（600 个 `_host_N` 导入，入口调 `_host_500`，期望 exit 8）；本地跑：`bound 600 imports, 1 unknown`（唯一的 unknown 是 `dyld_stub_binder`）、`[exit code 8] MANY IMPORTS OK`。Machlator `x86-package` → `64c973f728cf`（vendored 同步 `android_imports.c` + `android_bridge.c`）；zh-check **run 52445012181** success；`libocerz.so` 1,817,504 字节；APK：`/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-importfix.apk`（28,209,708 B，固定签名）。**遗留**：桥注册 1022 个失败现在有名字了但还没看；未绑定符号（除 dyld_stub_binder）再撞到仍会 rip 0。 |
| 109 | **Hue 还是进不去：根因是 fat (universal i386+x86_64) Mach-O 的导入没绑（bind_imports thin-only 检查直接 return 0）** | ✅ | 查日志：仍 `DECODE-NULL rip=0` → `__stub_helper` → 0，且**没有** "bound N imports" 行。`ocerz_android_bind_imports_at` 读文件头要求 `mh.magic == 0xfeedfacf`（thin Mach-O）；Hue 是 `0xcafebabe` fat（i386+x86_64）→ 直接 return 0、一个导入都没绑；同样问题在 `android_objc.c`(3 处)、`android_dylib.c`(4 处)、`android_run.c`(2 处)、`android_bridge.c`(1 处)、`android_imports.c`(2 处)。**修**：`loader.c` 新增导出 `ocerz_macho_slice_off(fd,&slice)`（thin→0，fat→x86_64 切片偏移）；上述 12 处读 Mach-O 头的地方都改为按 slice 偏移 pread（含 symtab/strtab/indirect/chained/bind opcodes/trie）。本地自检：thin 与 **fat** 版 600-import 夹具（`_host_500`→exit 8）都 `bound 600 imports, 1 unknown` → `MANY IMPORTS OK`；CI linux-arm-run 加 fat 步骤。AArchX `android-port` `f105a6db7f7e`；Machlator `x86-package` `02388896b884`；zh-check **run 52446963997** success；APK `/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-fatfix.apk`（28,209,708 B，libocerz.so 1,818,744 B，固定签名）。另：上游 Machlator 0.6.51 本身不含 x86_64 翻译（只有 arm64；Rosetta 只是提示）；x86_64 路径（program_image kX86_64 / game_runner x86 分支 / x86_bridge / MacBundle runsHere）是我们 fork 的接入。 |
| 110 | **783 个 unknown / 1022 个注册失败的根因：ANDROID_BRIDGE_MAX=4096 表满（一个上限，不是几百个 bug）** | ✅ | fat 修复后日志：`bound 1197 imports, 783 unknown`、`bridge: 4545 of 5567 registered (449 data, 1726 notated, 12 variadic, 1022 failed)`、`ocerz: unbound import: _pthread_* / _printf / _proc_name ...`；崩在 `ocerz_android_run_init_funcs`（C++ 静态初始化）里的 `__stub_helper`→0。算术对上了：`ocerz_android_bridge_register_named` 条目 4545−449(data，走另一张表)=**4096 = ANDROID_BRIDGE_MAX**；之后的 1022 个（按名字排序靠后的 `_pthread_*` 等）被 `entries_reserve()` 拒绝。**修**：`ANDROID_BRIDGE_MAX 4096 → 65536`（AArchX `android-port` `83b7e743508a`）；Machlator `x86-package` `db799733649b`；zh-check **run 52449899985** success；APK `/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-bridgecap.apk`（28,209,708 B，libocerz.so 1,818,744 B）。另在 `x86_bridge.cpp` 加了前 64 个注册失败（符号名+notation）的 MLR_LOGI 日志。（不是 GPU 驱动：Vulkan/Adreno 830 初始化日志全过，崩在翻译器的静态构造函数里。） |
| 111 | **x86 桥接入 resolver 动态解析（GL lazy provider / unresolved 兜底）+ ANDROID_BRIDGE_MAX 验证** | ✅ | bridgecap 版日志：`bridge: 5567 of 5567 symbols registered (449 data, 1726 notated, 27 variadic, 0 failed)`；`bound 1412 imports, 363 unknown`；随后 `[E/MLR_CRT] Unexpected call to dyld_stub_binder (lazy bind should be eager)` → SIGABRT。363 个 unknown 是 OpenGL `_gl*` 与 AppKit/Carbon 事件（`_GetApplicationEventTarget`、`_UTTypeConformsTo`…）：arm64 路径用 `SymbolResolver::resolve` 动态解析（lazy provider / unresolved handler），x86 桥只有启动时快照。**修**：AArchX `android_bridge.c` 加 `ocerz_android_bridge_set_resolver()` + `ocerz_android_bridge_lookup_or_resolve()`；import 绑定（classic + chained）改用它；Machlator `x86_bridge.cpp` 在 attach 后把回调设为 `resolver.resolve("", name, false, loader::ImportUse::kCall)` 并把结果登记为新桥条目 → AArchX `android-port` `34a052bad3d7`；Machlator `x86-package` `b8b22acea4e1`。zh-check **run 52454099346** success；APK `/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-resolver.apk`（28,209,708 B，libocerz.so 1,819,280 B）。 |
| 112 | **Hue 类注册崩溃修根因：动态解析把 `_OBJC_CLASS_$_NSTableView` 当函数绑成 stub → 成了 `ScreenSelectorTableView` 的 superclass** | ✅ | resolver 版日志：`bound 1637 imports, 0 unknown` → `objc_registerClassPair(ScreenSelector)` 后 SIGSEGV；崩溃点 `libocerz objc_register_classes → libmachlator log_msg`，`x0=0x30014cbb8ca8949`（stub 页地址），`x6+0x20="ScreenSelectorTableView"`（其 superclass 字段）。**根因**：`ocerz_android_bridge_lookup_or_resolve` 把动态解析出的 **数据符号**（ObjC 类对象 `_OBJC_CLASS_$_NSTableView`、常量）也当函数 `stub_for(entry)` 绑成了 stub 地址；guest 读 `__got` 得到 stub 而不是类对象 → 类注册时把它当父类。**修**（两侧对齐）：AArchX `android_bridge.c` 的解析回调 typedef 加 `int *is_data`；`lookup_or_resolve` 对数据符号 `register_data` 后返回 **-2**，四条绑定路径（chained / indirect symtab / 两条 classic bind opcode）遇 -2 把 **地址** 写进槽；Machlator `x86_bridge.cpp` 的 `resolve_dynamic` 对 `_OBJC_CLASS_$_`/`_OBJC_METACLASS_$_`/`__NSConcrete*`/`__dispatch_main_q`/`__objc_empty_cache` 用 `ImportUse::kAddress` 解析并置 `is_data=1`。AArchX `android-port` `2f01d97673c3`；Machlator `x86-package` `b107f05990ad`；zh-check **run 52461356146** success；APK `/sdcard/Download/DSH-Go/Machlator-0.6.51-x86-dataresolve.apk`（28,209,708 B，libocerz.so 1,819,568 B）。本地编译 android_bridge.c / android_imports.c 通过。 |
| 27 | **guest ObjC 类注册**（`__objc_classlist`） | ✅ | `android_objc.c` 遍历 `__objc_classlist`，解析 `RawObjcClass`/`class_ro_t`/method list/ivar list，用 `objc_allocateClassPair` + `class_addIvar` + `class_addMethod` + `objc_registerClassPair` 重建到宿主 runtime；IMP 经 `ocerz_abi_callback_intern` 变回调；`android_imports.c` 补 classic bind opcode 到 `__objc_data`（superclass/metaclass/cache 绑定）；`android_run.c` 先绑导入再注册类；新增 `x86_objc_class`（TagusRoot/TagusSub/TagusNS）+ `test_objc_class`；本机 + 云端 run 52073156994（`OBJC CLASS OK`）+ **VMOS Android 15 真机** `callbacks add=10 twice=14 plusOne=8`、exit 0 |
| 28 | **Machlator 启动接入**（ti99ei，3） | ✅ | `ProgramKind::kX86_64`（program_image）；`game_runner` 按类型分流、`run_x86_main` 调 `ocerz_android_run`、argv 收集抽为 `collect_game_argv()`；`x86::run()` 设 `OCERZ_IDENTITY=1` / `OCERZ_TSO_MODE=adaptive`；vendored `android_run.c` 补 `OCERZ_IDENTITY` 读取 + identity arena、`mem.c` low-shadow 检查仅 `__APPLE__`；本机 harness（真实 `x86_bridge.cpp` + `symbol_resolver.cpp` + vendored `libocerz.so`）跑 `x86_hello` → `hello from x86_64 on Android`、exit 0，三档 TSO 都过；云端 APK run 52073942782 成功（commit `f0a32df6`） |
| 29 | **ObjC super/super2 + stret + forwarding**（td53i7） | ✅ | `android_bridge.c` 的 `objc_kind` 扩展为 msgSend / Super / Super2 / stret；`android_objc.c` 用 `class_getSuperclass` + `objc_super` 解析父类方法签名，`_objc_msgSend_stret` 走 ABI 结构体返回（guest rdi 为返回缓冲），缺失方法时先调 `forwardingTargetForSelector:` 重发；修 `android_imports.c` 的 `stub_for` 槽位递增 bug；新增 `test_objc_super`（Super/Super2/forwarding/methodSignatureForSelector）与 `test_objc_stret`（40 字节结构体返回）；本机 + 独立仓库云端 run 52075407014（`OBJC SUPER OK`/`OBJC STRET OK`）+ **VMOS Android 15 真机** exit 0 / exit 11 |
| 30 | **ObjC block 桥**（tg18bg，3） | ✅ | `blocks.c` Android 移植：宿主 `__Block_copy`/`__Block_release`/`__Block_object_assign` 经桥表调用、三个 block class 走 `lookup_data`、`_Block_tryRetain` 本地 CAS、guest encoding 走 `ocerz_android_objc_notation`；`android_bridge.c` 加 `block_kind`（1 invoke 蹦床 / 2 copy / 3 object_assign）、`ocerz_android_bridge_register_block`、`ocerz_android_block_trampoline`；`build-android.sh` 的 SRCS 加 `blocks`；新增 `test_block.c` + `src/x86_block.c`/`x86_block_start.s` + `data/x86_block`（guest 栈 block 宿主调用 → 17，native global block guest 调用 → 15，exit 32）；本机全套 OK、云端 AArchX run 52077282645 成功、**VMOS Android 15 真机 BLOCK OK**；分支 `block-bridge` 已合回 `android-port`（1546140f） |
| 31 | **加载器补全**（t6l3c4，3） | ✅ | `loader.c` 经典 LC_DYLD_INFO rebase opcode（按 slide 修 pointer/ABS32/PCREL32）+ dylib chained rebase（PTR_64/64_OFFSET）；`android_imports.c` 主镜像 LC_DYLD_CHAINED_FIXUPS（rebase+bind，imports 格式 1/2/3，name_offset=v>>9）在间接符号绑定前应用；`__thread_vars` TLV 描述符 → `__tlv_bootstrap` stub + 每线程 TLS 块（`tlv_get` 按 pthread_self 惰性分配、拷 `__thread_data` 模板）；新测试 `test_rebase_dylib`（exit 42）、`test_chained`（exit 5，含函数+数据 chained bind）、`test_tls`（exit 42）；本机全套 OK、云端 run 52082512880 成功、**VMOS Android 15 真机三项全过**；合并 `android-port`（37b51df0） |
| 32 | **Kotlin x86 分支**（tv5kbl，Tiber） | ✅ | `MacBundle.kt`：`MachO.runsHere`（arm64 或纯 x86_64）、新增 `runnableFileType`（arm64 优先否则 x86_64，用于 launchTargets 与 launcher 判定）；`StoreDownload.kt`：`pureX86 → REASON_X86_64`、rank 改成 arm64 native(5) > 带翻译器 wrapper(4) > 包 arm64(3) > 纯 x86(2)；`StoreListing.kt` `State.ARM` 映射、`DmgInstaller.kt` 放行纯 x86、`MainActivity.kt` 分支按钮可点、`StoreTab.kt` 用 runsHere；`tests/test_library/LibraryTest.kt` 断言更新；本机 Kotlin PC 测试 **StoreLogicTest 141 / LibraryTest 95 / StoreFilesTest 全过**；云端 APK run 52083026988 success |
| 32 | **性能与缓存**（thnlsz，3） | ✅ | Android 磁盘翻译缓存接通：`tcache.c` 强符号 `ocerz_cache_region()`（按注册范围，覆盖弱桩）+ `ocerz_android_tcache_add_image()`，`android_run.c` 注册主镜像宿主范围；指纹加 ELF GNU build-id（无 Mach-O LC_UUID）。前提 identity 内存（`guest_base==0`，Machlator `OCERZ_IDENTITY=1`）；非 identity 默认路径不变。基准（本机 aarch64）：`x86_loop` 50M xorshift exit 100：off 101.32/106.51/102.33 ms，cold 104.80（saved=5），warm 102.32/103.36/100.90（loaded=5）；`x86_many`（33 块）：cold 8.47 ms（saved=33）→ warm 1.84–2.15 ms（loaded=33），约 4×；`x86_hello` 5.6→1.3 ms。**VMOS Android 15**：loop off 101.07/cold 103.40/warm 112.49 ms；many cold 7.44 ms（saved=33）→ warm 2.43 ms（loaded=33）。本机全套 OK、云端 run 52105061215 成功；合并 `android-port`（ab640f6c） |

## 已完成的具体改动（文件级）

### AArchX（fork `a3080499571-cell/AArchX`，分支 `android-port`）

| 文件 | 作用 |
|---|---|
| `include/ocerz/android_compat.h`（新增，~460 行，`#if !__APPLE__`） | macOS API 的 Linux/Android 垫片：`MAP_JIT`/`pthread_jit_write_protect_np`/`sys_icache_invalidate`/`clock_gettime_nsec_np`/`mach_*`/`os_unfair_lock`/`compression_*`/`Dl_info`/`kinfo_proc`/`minherit`/`SIGINFO`/`SIGEMT`/`pthread_setcancelstate` 等；**ucontext 映射**（`OCERZ_UC`→`regs`、`OCERZ_MC`、ESR/FPSIMD 记录解析、访问器 `ocerz_uc_*`）；Mach-O 格式定义 |
| `src/vm.c` | 62 处 Apple ucontext 字段访问→访问器；`__sigreturn` → `sigaltstack` 等价；Mach 端口诊断块 `#if __APPLE__` 隔离；dyld slide 条件 |
| `src/jit.c` | 头文件条件编译（`mach/mach.h` 等）、`execinfo` 条件化 |
| `src/mem.c` | 低地址影子填充（macOS 专用）在非 Apple 直接 return |
| `src/cpu.c` / `src/loader.c` / `src/interp_ext.c` / `src/tcache.c` / `include/ocerz/types.h` | 条件包含、常量/结构定义补全（`__stderrp`→`stderr` 等） |
| `src/android_stubs.c`（新增） | 给**故意丢弃的模块**写 weak 桩：`ocerz_*` 43 个 + `m32_*` 6 个（`m32_active`/`m32_fastcall`/`m32_leaf_for`/`m32_leaf_tramp`/`m32_raw_syscall`/`m32_trap_slot`）；签名已与头文件对齐 |
| `tools/leaf2elf.py`（新增） | `leaf.s` 是 Mach-O 汇编语法 → 去下划线、`@PAGE/@PAGEOFF`→`/ :lo12:`、符号 `.hidden` |
| `scripts/build-android.sh`（新增） | 一条命令：编译 20 个模块（含 stack / android_stubs / android_syscall / android_run / globals）+ leaf 转 ELF + 链接 `libocerz.so` |
| `tests/android/smoke_android.c` | dlopen + `ocerz_vm_init`/`ocerz_jit_create` 冒烟 |
| `tests/android/smoke_exec.c` | 加载 `x86_add3` → `ocerz_vm_call` → 断言返回值 6 |
| `tests/android/data/x86_add3` | 5 条 x86 指令的 Mach-O（`leaq (%rdi,%rsi),%rax; addq %rdx,%rax; ret`） |
| `src/android_syscall.c`（新增） | Android 最小 syscall 层：Darwin BSD 编号 `exit(1)`/`read(3)`/`write(4)`/`close(6)`/`lseek(199)`；返回约定同原版（成功 rax=值、PF\|AF；失败 rax=errno、CF\|ZF\|PF）；`bsdthread_create(360)`/`bsdthread_register(366)`/`bsdthread_terminate(361)`；其余返回 `ENOSYS`；class 1（Mach traps）返回 -1 |
| `src/android_bridge.c`（新增） | ABI 桥：guest 用 syscall **class 3** 调注册的 arm64 原生函数。`ocerz_android_bridge_register(fn, notation)` 注册（签名按 abi.c 的表示法如 `l(ll)`、`d(d)`）；`ocerz_android_bridge_call` 调 `ocerz_abi_perform` 并保存/恢复 rip+rsp（perform 本会像 `ret` 一样弹栈） |
| `src/android_imports.c`（新增） | guest 导入绑定：读 `LC_SYMTAB`/`LC_DYSYMTAB` 找未定义外部符号，按桥 lookup 到的入口号写 `__la_symbol_ptr`/`__got` 槽指向 x86 stub（`mov eax,(3<<24)|n; syscall; ret`）；**不要改 `__stubs` 的 rel32 跳转**（镜像到 stub 页相距 >2GB，会被截断） |
| `src/android_bridge.c` | 桥表改**动态扩容**（`realloc`，上限 4096）——原固定 64 项，Machlator 739 个符号装不下 |
| `tests/android/test_bulk.c` | 批量注册测试：500 个符号注册 + `_host_add` 仍能 lookup/绑定 |
| `src/android_objc.c`（新增） | ObjC 消息桥：`ocerz_android_objc_msgsend`（读 rdi/rsi → `object_getClass`/`class_getInstanceMethod`/`method_getTypeEncoding` → 取得 notation → `ocerz_abi_perform` 调宿主 `objc_msgSend`）；`ocerz_android_objc_fix_selrefs`（`__objc_selrefs` 槽 → 宿主 `sel_registerName` 指针）；`ocerz_android_objc_register`（把 `_objc_msgSend` 注册成动态条目） |
| `src/android_bridge.c` | 加**数据符号表**（`ocerz_android_bridge_register_data` / `ocerz_android_bridge_lookup_data`）——类对象（`_OBJC_CLASS_$_*`）、全局块这些不是函数，槽里直接写宿主地址 |
| `src/android_imports.c` | **重写**：用**间接符号表**（section `reserved1` + `LC_DYSYMTAB.indirectsyms`）定槽位（原来按“未定义符号顺序”是错的）；数据符号直接写地址、函数写 x86 stub |
| Machlator `runtime/x86/x86_bridge.cpp` | 注册时把 `_OBJC_CLASS_$_*` / `_OBJC_METACLASS_$_*` / `__NSConcrete*` / `__dispatch_main_q` / `__objc_empty_cache` 走 `register_data`；`Stats.data` 计数 |
| `src/android_objc_enc.c`（新增） | ObjC type encoding → ABI notation（抽自 objcbridge.c 的 `ob_conv`/`ob_notation`，入口 `ocerz_android_objc_notation`） |
| `src/android_bridge.c` | 加 `is_msgsend` 动态条目（`ocerz_android_bridge_register_msgsend`）+ `ocerz_android_bridge_fn` accessor |
| `src/android_run.c` | `OCERZ_IDENTITY`（identity arena，按镜像 vmaddr 的 `ocerz_mem_init_identity_at`）；load 之后调 `ocerz_android_objc_register` / `fix_selrefs` |
| `src/mem.c` | `identity_arena` 的 `OCERZ_LOW_LIMIT` 检查只在 `__APPLE__` 生效（Android 无 low shadow） |
| `runtime/x86/x86_bridge.hpp` / `.cpp`（Machlator，新增） | `x86::attach(resolver)`：dlopen(`libocerz.so`) → `ocerz_android_bridge_register_named`；签名用通用 `l(LLLLLL)`（6 个 64 位整数参数，rax 返回）；`attached()` / `stats()` |
| `runtime/loader/symbol_resolver.{hpp,cpp}`（Machlator） | 加 `host_symbol_snapshot()`：读锁下拷出 host 符号表（name → addr），按名排序 |
| `runtime/game/game_runner.cpp`（Machlator） | 在 `frameworks::register_host_net_shims(resolver)` 之后调 `x86::attach(resolver)` |
| `android-app/CMakeLists.txt`（Machlator） | 源列表加 `runtime/x86/x86_bridge.cpp` |
| `src/android_bridge.c` | 加 `ocerz_android_bridge_register_named(name, fn, notation)`（按 Mach-O 导入名，如 `_host_add` 注册）与 `ocerz_android_bridge_lookup(name)` |
| `tests/android/test_imports.c` + `data/x86_imp` | 导入绑定测试：注册 `_host_add`，x86 程序 call 它得到 5 |
| `src/abi.c` | **已纳入构建**（原来没编）：只差 `mach/mach_time.h` → 条件编译；ABI 引擎（签名解析、读 guest 寄存器、写结果） |
| `src/abicall.s` → ELF | `tools/macho2elf.py` 转（去 `_` 前缀、`@PAGE/@PAGEOFF`、`.section __TEXT`→`.text`、`.alt_entry`/`.subsections_via_symbols` 删除、全局符号 `.hidden`） |
| `tools/macho2elf.py`（新增） | 通用 Mach-O→ELF 汇编转换（比 `leaf2elf.py` 更全，替代它） |
| `tests/android/test_bridge.c` | 注册 `add`/`mul3`/`half` 三个 C 函数，跑 `x86_bridge2` 并看 exit code |
| `tests/android/data/x86_bridge` / `x86_bridge2` | x86 桥测试镜像：`add(1,2)`→exit 3；`add`/`mul3`/`half` 校验全对→exit 0 |
| `tests/android/run_thr.c` | 线程测试驱动 |
| `tests/android/data/x86_thr` | x86_64 Mach-O：主线程写 T1 → bsdthread_register/create → 等 → exit；新线程写 T2 → bsdthread_terminate |
| `src/android_run.c`（新增） | C ABI 入口：`ocerz_android_run(path, argc, argv, envp)` 内部做 mem_init/vm_init/load_image/setup_stack、设 `cpu.rip = image.entry`、调 `vm_run`；另有 `ocerz_android_vm()`、`ocerz_android_entry()` |
| `include/ocerz/vm.h` | 新增 `int tso_mode` 字段 + `OCERZ_TSO_ADAPTIVE/RELAXED/ORDERED` 常量 |
| `include/ocerz/jit.h` | 新增 `ocerz_jit_set_tso_mode(vm, mode)` / `ocerz_jit_tso_mode(vm)` 声明 |
| `src/jit.c` | 实现 set/get tso_mode；`jit_create` 按模式定 plain/ordered；`thread_appears`/`guest_suspends`/`fork_appears`/`start_ordered` 对 RELAXED 早退（不再切有序） |
| `src/android_run.c` | 加 `ocerz_android_set_tso_mode/get_tso_mode/ordering_state`；`OCERZ_TSO_MODE` 环境变量；默认 plain（补上 main.c 的 `jit_plain_mem=1`）；ORDERED 从 ordered 开始 |
| `tests/android/test_tso.c` | 三档测试驱动：打印 `mode/get/state/exit` |
| `tests/android/test_tso_mt.c` | 多线程自适应测试：调 `ocerz_jit_thread_appears` 模拟第二线程，断言 adaptive 5→6、relaxed 5→5 |
| `tests/android/run_hello.c` | dlopen `libocerz.so` → 调 `ocerz_android_run("x86_hello")` 的测试驱动 |
| `tests/android/data/x86_hello` | x86_64 Mach-O：`write(1,msg,len)` + `exit(0)`（raw syscall 0x2000004 / 0x2000001） |
| `.github/workflows/android-compile.yml` | 两个 job：`android-build`（NDK r27c 编译 `libocerz.so` + 3 个 smoke + 上传 artifact）、`linux-arm-run`（ubuntu-24.04-arm 上构建并真跑 `x86_hello`，`grep -q` 断言） |

### Machlator 侧（fork `a3080499571-cell/Machlator`，分支 `x86-package`）

- `runtime/third_party/aarchx/`：vendored AArchX（66 文件，LGPL-2.1）
- `tools/build_apk.py`：`build_aarchx()` + `LICENSE_FILES` 加 AArchX
- `runtime/x86/x86_bridge.{hpp,cpp}`：`x86::attach(resolver)` 把 host 符号表注册进桥
- `runtime/loader/symbol_resolver.{hpp,cpp}`：`host_symbol_snapshot()`
- `runtime/game/game_runner.cpp`：`x86::attach(resolver)` 调用点
- `android-app/CMakeLists.txt`：`runtime/x86/x86_bridge.cpp`
- `THIRD_PARTY_NOTICES.md` / `runtime/third_party/README.md`：AArchX 条目
- **未改**：`libmachlator.so` 的其余部分、23 个 CONFIRMED 适配
- `frontend-macho`（Rust，x86_64 Mach-O 解析器）：在 `cross86-test` 分支里，是 C 版 loader.c 的对照实现

## 真机运行的具体证据

VMOS+ 的 Android 15 虚拟机（`u:r:magisk:s0`，4 KB 页，SELinux Enforcing）：

```
$ /data/local/tmp/mmtest2
mmap=OK addr=515382874112
exec=42
mprotect(RX)= 0
exec_after_mprotect= 42

$ /data/local/tmp/smoke_android
dlopen OK
vm_init -> 0
jit_create -> 0x753f31be10

$ /data/local/tmp/smoke_exec
entry=0x100000330 pie=1
stack=0x300000000
add3(1,2,3) -> 6 (want 6)
exit=0
```

本机 proot（手机上的 aarch64 Linux，同架构）跑 x86_hello：

```
$ ./run_hello2
hello from x86_64 on Android
[exit code 0]
```

云端 ARM64 Linux 真跑（run 51996862246，job `linux-arm-run`）：

```
hello from x86_64 on Android
[exit code 0]
SMOKE OK
```

VMOS Android 15 真机（`run_hello`，libocerz.so 走 bionic syscall）：

```
$ ./run_hello /data/local/tmp/libocerz.so /data/local/tmp/x86_hello
hello from x86_64 on Android
[exit code 0]
```

TSO 三档（云端 run 51998682956，linux-arm-run；state：bit0 plain、bit1 ordered_required、bit2 jit）：

```
mode=adaptive get=0 state=5 exit=0
mode=relaxed  get=1 state=5 exit=0
mode=ordered  get=2 state=6 exit=0
TSO OK
```

多线程自适应（`test_tso_mt`：run 后调 `ocerz_jit_thread_appears`，模拟第二线程出现）：

```
mode=adaptive get=0 before=5 after=6 exit=0     (plain → ordered)
mode=relaxed  get=1 before=5 after=5 exit=0     (保持 plain)
mode=ordered  get=2 before=6 after=6 exit=0
```

云端 run 51999629192（`TSO MT OK`）与 VMOS 真机结果一致。

x86 程序建线程（`run_thr x86_thr`，主线程 T1、新线程 T2）：

```
T1
T2
[exit code 0]
```

本机 proot、云端 run 52000809090（`THREAD OK`）、VMOS Android 15 真机都通过。

ABI 桥（`test_bridge x86_bridge2`：guest 经 syscall class 3 调 arm64 原生函数）：

```
numbers: add=0 mul=1 half=2 (count=3)
[exit code 0]
```

三个桥接调用都对了：`add(1,2)=3`、`mul3(2,3,4)=24`、`half(5.0)=2.5`（double 经 xmm0）。
本机 proot、云端 run 52002371659（`BRIDGE OK`）、VMOS Android 15 真机都通过。

guest 导入绑定（`test_imports x86_imp`：x86 程序经自己的 `__stubs`/`__la_symbol_ptr` 调宿主注册的 `_host_add`）：

```
ocerz: bound 1 imports, 1 unknown
registered _host_add as entry 0
[exit code 5] (want 5 = 2+3)
```

本机 proot 通过；云端 run 52009059429（`IMPORTS OK`）通过；**VMOS Android 15 真机通过**（`[exit code 5]`、`bound 1 imports, 1 unknown`）。

批量注册（`test_bulk`：500 个符号注册 + 再走导入绑定）：

```
bulk: ok=500 fail=0 count=500
register _host_add -> 500 (lookup 500)
[exit code 5] want 5
```

云端 run 52040441626（`BULK OK`）。Machlator 侧：`x86_bridge.cpp` 在 `game_runner.cpp` 里 `register_host_net_shims` 之后调 `x86::attach(resolver)`，把 `SymbolResolver` 的 host 符号表快照逐个 `ocerz_android_bridge_register_named`。

ObjC 消息桥端到端（`test_objc_fe x86_objc`：guest 从自己的 `__objc_selrefs` 取 selector 调 `_objc_msgSend`，宿主假 runtime 的 `intValue` 实现返回 `x*2`）：

```
ocerz: objc msgSend bridge entry 4
ocerz: objc selrefs rewritten: 1
ocerz: bound 1 imports, 1 unknown
[exit code 14] want 14
```

本机 + 云端 run 52047482952（`OBJC FE OK`）。

数据符号绑定（`test_objc_cls x86_objc_cls`：guest 从 `__got` 读 `_OBJC_CLASS_$_FooClass` 的地址当 receiver）：

```
ocerz: bound 2 imports, 1 unknown
rt_impl self=0x7a1f05c010 want=0x7a1f05c010 x=5
[exit code 8] want 8 (5+3)
```

本机 + 云端 run 52049349297（`OBJC CLS OK`）。

注册顺序回归（`test_objc_order`：Machlator 的 x86_bridge 先把全部 host 符号按 generic `l(LLLLLL)` 注册，含 `_objc_msgSend`，再跑 ObjC 消息）：

```
ocerz: objc msgSend bridge entry 0
ocerz: objc selrefs rewritten: 1
ocerz: bound 1 imports, 1 unknown
[exit code 14] want 14
```

云端 run 52051109416（`OBJC ORDER OK`）。

mmap 系列（`test_mmap x86_mmap`：guest mmap 一页 → 写 0x5a → 读回 → munmap → 以读回值为退出码）：

```
[exit 90] want 0x5a=90
```

云端 run 52055736379（`MMAP OK`）；**VMOS Android 15 真机**同样 `[exit 90] want 0x5a=90`。

签名推导（`test_fp2`：宿主 `double host_half(double)` 的类型 → `d(d)`，x86 guest 传 2.5）：

```
_host_half     d(d)
_host_add      l(ll)
_host_put      i(pi)
[exit 10] want 10 (= int(2.5/2)*10)
```

同样程序用 generic `l(LLLLLL)` 注册时 exit 20（错）。云端 APK run 52060139047 构建通过。

文件 syscall（`x86_io`：open(O_CREAT|O_TRUNC|O_WRONLY) → write "hi" → close → stat → st_size）：

```
[exit 2] want 2 (file size 'hi')     # 文件 /tmp/x86_io.txt 内容 hi
```

generic 签名指针（`x86_ptrtest`：`l(LLLLLL)` 注册 `host_take(void*,long)`，非 identity）：

```
[exit 2] host saw 'hi' (want 'hi')
```

云端 run 52061929845（`IO OK`、`PTR OK`）。

VMOS Android 15 真机（三个都过）：
```
=== test_io ===   [exit 2] want 2 (file size 'hi')   rc=0
=== test_ptr2 === [exit 2] host saw 'hi' (want 'hi')  rc=0
ls -l /tmp/x86_io.txt -> -rw-r--r-- 1 root root 2      ; od -c: h i
```

`LC_LOAD_DYLIB`（`test_dylib_run main_dylib`：main 有 LC_LOAD_DYLIB @rpath/libmine.dylib，调 dylib_add(20,22)）：

```
ocerz: dylib /tmp/dytest/libmine.dylib -> base=0x300000000 exports=1
ocerz: dylib /tmp/dytest/libSystem.B.dylib -> base=0x300008000 exports=2
ocerz: 2 dylibs loaded, 2 exports indexed
ocerz: bound 2 imports, 0 unknown
[exit 42] want 42 (20+22 from the dylib)  dylibs=2
```

云端 run 52063576892（`DYLIB OK`）。

VMOS Android 15 真机：
```
$ ./test_dylib_run /data/local/tmp/libocerz.so /data/local/tmp/dytest/main_dylib
ocerz: dylib /data/local/tmp/dytest/libmine.dylib -> base=0x300000000 exports=1
ocerz: dylib /data/local/tmp/dytest/libSystem.B.dylib -> base=0x300008000 exports=2
ocerz: 2 dylibs loaded, 2 exports indexed
ocerz: bound 2 imports, 0 unknown
[exit 42] want 42 (20+22 from the dylib)  dylibs=2   rc=0
```
（注：`/data/local/tmp/dytest` 是 vmos_exec 以 root 建的，adb push 的 shell 用户写不进 →
`chmod 777` 后推成功。）

VMOS Android 15 真机（2026-12-27）三个 ObjC 测试都过：

```
test_objc      -> rc=0 got_arg=42 rax=142
test_objc_fe   -> [exit code 14] want 14    (objc msgSend bridge entry 4; selrefs rewritten: 1)
test_objc_cls  -> rt_impl self=0x3138004050 want=0x3138004050 x=5 ; [exit code 8] want 8 (5+3)
```

VMOS Android 15 真机（信号边角，2026-12-27）：

```
=== sig ===       [exit 42] want 42 (handler ran)                       rc=0
=== sigsusp ===   [exit 7]  want 7 (handler ran through sigsuspend)      rc=0
=== sigwait ===   [exit 31] want 31 (sigwait number)                     rc=0
=== pthkill ===   [exit 9]  want 9 (self pthread_kill with real pth)     rc=0
=== pthkill3 ===  [exit 9]  want 9 (main->child pthread_kill)            rc=0
```

云端：独立分支 `tiber-sig2` run 52094865176 → `SIG-sigsusp OK` / `SIG-sigwait OK` / `SIG-pthkill OK` / `SIG-pthkill3 OK`，旧测试不回归。

信号投递（`x86_sig`：sigaction(SIGUSR1)+kill(self) → handler 设 flag=42 → exit 42）：

```
[exit 42] want 42 (handler ran)
```

本机 + 独立分支 `tiber-sig` 云端 run 52089112210（`SIG OK`，旧测试全部不回归）。

VMOS Android 15 真机（t5wky7 + t0j3jj 网络，2026-12-27）：

```
=== test_mmapfile ===  [exit 65] want 65 ('A')        rc=0   ; /tmp/x86_mmfile.txt = "ABCdef"
=== test_dirent ===    [exit 1] want 1 (found 'afile') rc=0   ; /tmp/x86_dirtest/afile.txt 存在
=== test_socket ===    [exit 1] want 1 (connected)     rc=0
```

syscall 文件目录（`x86_mmapfile` / `x86_dirent`，t5wky7）：

```
[exit 65] want 65 ('A')          # mmap 一个文本文件，取第一字节
[exit 1] want 1 (found 'afile')  # getdirentries64 列出目录，找到 afile.txt
```

本机 + 云端 run 52073498547（`MMAPFILE OK` / `DIRENT OK`）。

VMOS Android 15 真机（2026-12-27）变参测试通过（bionic 版产物来自 AArchX run 52066646442）：

```
$ cd /data/local/tmp/aarchx-va
$ ./test_vararg ./libocerz.so ./x86_vararg
register_variadic -> 0
  host_vfmt -> '7 hi' (4)
[exit 4] want 4 ('7 hi')
rc=0

$ ./test_va1 ./libocerz.so ./x86_va1
register_variadic -> 0
  host_open args: p='abcde' flags=0x200 mode=0644
[exit 169] want 425&255=169
rc=0
```

签名层收尾后的 Machlator APK 云端构建：run 52067484488（`zh-check`，`apk` job success）。

VMOS Android 15 真机（2026-12-27）guest ObjC 类注册通过（bionic 产物来自 AArchX run 52073156994）：

```
$ cd /data/local/tmp/aarchx-cls
$ ./test_objc_class ./libocerz.so ./x86_objc_class
allocate class TagusRoot super=0x0 extra=0
add ivar cls=0x3418005060 name=value size=8 align=3 type=q
add method cls=0x3418005060 sel=0x3418004c5c imp=0x747de3ec14 types=q24@0:8q16
register class 0x3418005060
allocate class TagusSub super=0x3418005060 extra=0
add method cls=0x34180050b0 sel=0x3418004c9c imp=0x747de3ec1c types=q24@0:8q16
register class 0x34180050b0
allocate class TagusNS super=0x3418004b58 extra=0
add method cls=0x3418005100 sel=0x3418004cdc imp=0x747de3ec24 types=q24@0:8q16
register class 0x3418005100
host_check classes=3 root=0x3418005060 sub=0x34180050b0 ns=0x3418005100
callbacks add=10(want 10) twice=14(want 14) plusOne=8(want 8)
[exit code 0] want 0
rc=0
```

同机回归：`test_objc_fe` 仍 `[exit code 14]`、`test_objc_cls` 仍 `[exit code 8]`，均 `rc=0`。

VMOS Android 15 真机（2026-12-27）ObjC super/super2/forwarding 与 stret 通过（bionic 产物来自独立仓库 run 52075407014）：

```
$ cd /data/local/tmp/aarchx-var
$ ./test_objc_super ./libocerz.so ./x86_objc_super
msgSendSuper2 sup=0x100002018 sel=0x3bb0004d0c arg=7
msgSendSuper sup=0x100002018 sel=0x3bb0004d0c arg=7
msgSend recv=0x1000 sel=... arg=...        # forwardingTargetForSelector:
msgSend recv=0x2000 sel=... arg=5          # re-sent forward:
msgSend recv=0x1000 sel=... arg=...        # methodSignatureForSelector:
[exit code 0] want 0
rc=0

$ ./test_objc_stret ./libocerz.so ./x86_objc_stret
[exit code 11] want 11 (7+4 from the fifth long)
rc=0
```

内存占用（本机 proot 实测）：`OCERZ_JIT_CODE_KB=65536` → VmSize 180 MB / VmRSS 4.3 MB；默认 1 GB JIT 区也只是虚拟预留（VmRSS 4.2 MB）。

## 三端验证补记（2026-12-28 · 里程碑 41–72）

**结论：本机 proot + 云端 CI 两者的断言全过；VMOS Android 15 真机为补验，30 个测试过 29 个。**

- `android-build` job 原先只编 34 个老测试；本次把里程碑 41–72 新增的 29 个测试驱动也加入 bionic 编译与 artifact 上传（`tiber-bionic-tests` 分支，run **52226157572** 首次，run **52226716763** 补上 `out/test_*` 上传清单，3 job success），artifact `android-aarchx` 现含 63 个 `test_*` + 全部数据。
- VMOS Android 15（`u:r:magisk:s0`，guest ADB 127.0.0.1:5666）：把 artifact 解包推到 `/data/local/tmp/vmosv`，对 41–72 的测试逐个跑（与 CI 同断言）：
  - **PASS（29）**：commpage(exit 8)、dylib_chain(131)、initfunc(42)、kevent64(0)、kqueue(0)、lcmain(42)、ld(4)、machtrap(0)、mmapwr(90)、objc_cat(0)、objc_fpret(3)、objc_load(42)、objc_superstret(35)、rpath(112)、syscalls2–6、8–15(0)、sysctl2(0)、exc(EXC OK)。
  - **FAIL（1）**：`test_syscalls7` — VMOS 上 `getrusage(117)` 成功但整个 `struct rusage` 全零（`ru_maxrss==0`，连 utime/stime 也是 0）。本机 proot、云端 `linux-arm-run` 同测试 exit 0。在 VMOS 上 dump guest 侧 144 字节也确认全零；bionic `getrusage` 反汇编是正常的 `x8=165` 包装。判断为 VMOS 虚拟机自身环境对 `getrusage` 的行为（非 AArchX 代码路径差异），按用户意见不继续深究。
- 源码头：`android-port` head 合入含 CI 补全的提交 `156e7ecc9a92`（workflow 改动：android-build 编/传 29 个新测试驱动 + 23 个数据路径）。

## 打包（第 14 项）

- `runtime/third_party/aarchx/`（65 文件）：23 个 .c（decode/a64emit/flags*/interp*/x87/jit/mem/cpu/loader/tcache/vm/globals/stack/abi/android_*）+ 2 个 .s（leaf/abicall）+ 40 个头 + `tools/macho2elf.py` + `LICENSE`
- `tools/build_apk.py`：新增 `build_aarchx(out, version_name)`；`main()` 在 `build_lsfg` 之后调用；`LICENSE_FILES` 加 `AArchX-LGPL-2.1.txt`
- `THIRD_PARTY_NOTICES.md` 加 “AArchX: LGPL-2.1-or-later” 小节；`runtime/third_party/README.md` 表格加一行
- 云端 run 52006059047（zh-check）：APK 里确认有 `lib/arm64-v8a/libocerz.so` 与 `assets/licenses/AArchX-LGPL-2.1.txt`
- 还没做：Kotlin 侧 x86 分支（`MacBundle.kt` 的 `hasArm64` 判定、StoreListing 状态），以及 APK 运行时 `dlopen("libocerz.so")`

## 踩过的坑（可复用）

| 坑 | 原因 / 修法 |
|---|---|
| `undefined symbol: m32_active` | 只给 `ocerz_*` 打了弱桩，漏了 `m32_*` 六个（无 `ocerz_` 前缀） |
| `undefined symbol: __sigreturn` | macOS XNU 专有，`vm.c` 改 `sigaltstack` 等价 |
| `undefined symbol: __udivti3` / `llrint` / `atexit` | 链接时带 `libgcc`、`-lm`；用 clang 驱动链接（自动带 crt）解决 `atexit` |
| `R_AARCH64_ADR_PREL_PG_HI21 cannot be used against symbol` | 编译要 `-fPIC`；`leaf.s` 的符号要 `.hidden` |
| VMOS 第一次 `SIGSEGV`、`icount=0` | `ocerz_vm_call` 的 `stack_top` 要 **guest 地址**（用 `ocerz_map_anywhere` 分配），我传了宿主指针 |
| `dlopen FAIL /tmp/libocerz9.so not found` | 本地 proot 版路径写死，改回 `/data/local/tmp/...` |
| `run_hello` 在 VMOS 报 `library "/tmp/libocerz_sys.so" not found` | 测试驱动默认路径也是本地 proot 的 /tmp；改成 `/data/local/tmp/...`（或命令行传 `run_hello <so> <镜像>`） |
| leaf2elf 转换出非法语法 | `@PAGE` 是 `@PAGEOFF` 的前缀，替换顺序要 PAGEOFF 先 |
| bionic：`mcontext_t` 字段名、`Dl_info` 重定义、无 `execinfo.h`、无 `pthread_setcancelstate` | 全在 `android_compat.h` 的 `#if __BIONIC__` 里处理 |
| `ocerz_setup_stack` 找不到符号 | `stack.c` 没在构建列表里（漏编），加进去即可 |
| 跑 hello 时 `guest_rip=0` 再崩（icount=0） | `vm_run` 前必须 `vm.cpu.rip = image.entry`（main.c 里有）；结构体字段外部改不到 → 写了库内 C ABI 入口 `src/android_run.c` |
| syscall 弱桩返回 0（OCERZ_STEP_OK）会“空转” | 原弱桩让 guest 的 write/exit 什么都不做、继续往下跑；换真实现后 `exit(1)` 返回 `OCERZ_STEP_EXIT` |
| `_Atomic int*` 传给 `__atomic_load_n` 编译报错 | clang 不接受对 `_Atomic int*` 用 `__atomic_*` 内建；把 `tso_mode` 改普通 `int` 并用内建即可；`jit_plain_mem`/`jit_ordered_required` 直接读 |
| adaptive 模式初始却是 ordered | `android_run` 的 `memset` 后没设 `jit_plain_mem=1`（main.c 有这行）；补上后 adaptive/relaxed 从 plain 开始（state=5），ordered 从 ordered 开始（state=6） |
| x86 syscall 第 4 参数用 rcx | 错；syscall ABI 是 **r10**，写错导致 `pth=0` → `ocerz_st(0xe0)` 段错误 |
| `bsdthread_terminate` 返回 `OCERZ_STEP_EXIT` | 那会结束整个 VM；应设 `cpu->terminated=1` 返回 `OCERZ_STEP_OK`，只结束该线程 |
| `WILD-WORKER-TERMINATE` 警告 | 主线程 exit 时新线程还在收尾（竞态）；测试里等 done_flag + 延时后消失，非创建失败 |
| `ocerz_abi_perform` 返回后 rip 变 0x100000000 | 它是给 `call` 指令桥用的：结束时 `cpu->rip = ocerz_ld(rsp,8)`（像 `ret`）。从 syscall 触发时要保存/恢复 rip 与 rsp |
| `undefined symbol: _dyld_get_shared_cache_range` | abi.c 引用；`android_compat.h` 加桩返回 0 |
| `abicall.s` 的 `ocerz_abi_callback_bank` 重定位失败 | 全局符号要 `.hidden`（`macho2elf.py` 对所有 `.globl` 加 hidden） |
| `linux-arm-run` 又缺 `ocerz_android_bridge_call` | workflow 里那个 job 自己手写的模块列表，没跟上 build-android.sh；补 `abi`+`android_bridge` 与 `abicall.s` 转换 |
| 打包时 `-std=gnu11 not allowed with C++` | `compile_units` 用 `CLANGXX`（clang++），编译 `.c` 要加 `-x c` |
| 导入绑定后 guest 崩在 guest_addr=0x804000 | `stub_for` 返回 `int`，把 stub 页地址 `0x300804000` 截成低 32 位 → 改 `uint64_t` |
| ObjC 桥段错误（fake `OcerzCPU` 越界 / guest 地址 `memset`） | `ocerz_abi_write_result` 会 `ocerz_ld(rsp,8)` → cpu 的 guest rsp 必须是可读的 guest 地址（0 会崩）；fake cpu 用 `sizeof(OcerzCPU)`=8224 字节的零缓冲 |
| 槽位→符号的对应「按未定义符号序号」是错的 | 应读**间接符号表**（`section_64.reserved1` 是 indirectsyms 的起始下标，`LC_DYSYMTAB.indirectsymoff`）；已重写 `android_imports.c` |
| **Machlator 先批量注册 generic 的 `_objc_msgSend` → 动态条目失效** | `ocerz_android_objc_register` 查 `lookup("_objc_msgSend")` 命中就返回，从没建按 encoding 的动态条目 → guest 的 ObjC 消息一直走 generic 签名（参数/浮点返回全错）。修：`register_msgsend` 把已有同名条目**升级**为动态条目，`objc_register` 不再早退 |
| 数据符号（类对象）被当函数绑成 stub | guest 读 `__got` 得到的是 stub 地址而不是类对象；加数据符号表，槽里直接写宿主地址（需 identity 内存） |
| identity arena 在 0x100000000 建不起来 | `identity_arena` 有 `lo < OCERZ_LOW_LIMIT`（0x300000000）的 macOS low-shadow 检查；Android 无 low shadow → 只在 `__APPLE__` 生效 |
| `objc_msgSend` 的签名在调用到达时才知道 | 桥里加 `is_msgsend` 动态条目：从 `object_getClass`→`class_getInstanceMethod`→`method_getTypeEncoding` 取 encoding，再 parse 成 `OcerzAbiSig` |
| guest 的 `@selector` 与宿主 SEL 不是同一地址 | `__objc_selrefs` 槽在被 guest 用之前重写成宿主 `sel_registerName()` 的指针（`fix_selrefs`） |
| `x86_bridge.hpp`: `class loader::SymbolResolver` 前置声明 | 编译报 `undeclared identifier 'loader'`；改为 `#include "../loader/symbol_resolver.hpp"` |
| 批量注册 bound 0（旧 .o） | 链接用的 `android_bridge.o` 还是旧版（固定 64 项）；重编后 500 个 ok |
| 改 `__stubs` 的 rel32 跳转后崩到 0x100804000 | 镜像（0x1000004d0）到 stub 页（0x300804000）相距 >2GB，rel32 被截断；`__stubs` 本来就是 `jmp *[rip+disp]`，**只要写槽位** |
| `static declaration of backtrace follows non-static` | Machlator 用 NDK r26d/API 34，bionic 从 **API 33** 起就有 `execinfo.h`；把静态桩 gate 在 `API<33`，`jit.c`/`vm.c` 在 API≥33 时 `#include <execinfo.h>` |
| `.s` 汇编被 `-x c` 当 C 解析 | 分开标志：C 用 `-x c -std=gnu11`，汇编只带 `ARCH_FLAGS` 等 |
| fork 的 `build_apk.py` 与本地不是同一版（少一行 `JAVA_OPTS`） | 别用本地版覆盖——先取 fork 版本、在它上面重新打补丁 |

## 测试覆盖现状（2026-12-29 核对，重要）

这次接的三套门禁（BiNit / bintests / FOCACCIA）**都不是全量**，别把“全绿”当“没 bug”：

| 门禁 | 实际跑了什么 | 没跑什么 |
|---|---|---|
| BiNit（job `binit-check`） | **全量**：1,718,948 条 test_result 过滤后 1,687,916 条（4 分片 `--all --shard K/4`，含 38,204 条异常期望；run 52370932410 全部 FAIL 0） | 过滤掉的：cmpxchg16b（数据集只存 8 字节 mem0）、16 位 shld/shrd count≥16（SDM 未定义）、bt*/bts/btr/btc 内存形式位偏移 ≥64（超出数据集 8 字节窗口）；`undefined_flags` 的位不判；SSE/AVX/x87 不在数据集范围 |
| bintests（job `bintests-check`） | **全量 57 个 64 位 PE 云端全跑（FAIL 0，57/57，run 52383478197）**：runner 下载 → objdump → `bt_insnlist.py` → `bt_diff`（decode 边界+长度）；跳过 EVEX/AVX-512、ADX/SHA/XOP 等不在范围内的指令（UNSUP 不计 FAIL；`FAIL` 只算长度/rip 不一致） | 32 位 PE 2 个（coremark32/zasm_benchmarks32）已剔除（32 位模式已放弃）；**不执行**（只查 decode） |
| diff64（`tests/diff64.c`，并入 `binit-check` 4 分片） | **全量 1,623,601 条有终态的 x86-64 行**：同初态 interp vs JIT，比 16 GPR + 已定义 RFLAGS + RIP + mem0 16B；DIFF 0（run 52383478197） | 异常行 64,315 条跳过（两侧停止方式可不同）；没有 SSE/AVX 专用比较 |
| FOCACCIA（job `focaccia-check`） | **374 条语料 → 362 条符号校验（miasm 不支持 12 条），FAIL 0（run 52385548732）**；`gen_corpus` cmovcc/setcc cc 8..15 编码 bug 已修 | 不是进程/RR 级；LLDB/RR 路径要 x86_64 主机+调试器，手机上跑不了；语料是人写的，覆盖面远小于 BiNit |

**没有被这三套门禁覆盖的大块**：异常路径、未定义 flag、SSE/AVX/x87、32 位模式、自修改代码、并发/TSO、syscall/ObjC 桥/dlopen、JIT 块切换/flush/tier2 晋升/retire 失效。
（2026-12-29 用户问“是不是没放开全量”——确实没有：BiNit 只用了 0.67% 的状态，bintests 只做了 decode，FOCACCIA 只有 216 条。）

## 下一步（按顺序，已更新 2026-12-28）

1. **真游戏**：还没跑过任何一款真正的 x86_64 游戏（本地尚无样本）
2. **打包**：Machlator 的 `runtime/third_party/aarchx/` 是 vendored 副本，落后 fork（22 文件:缺 android_objc/android_objc_enc/android_dylib/blocks，另 6 个同名不同）→ 先同步 vendored 再走 `build_apk.py` 云端打包
3. **（已放弃，不再做）32 位 i386**：见下面的「决定」——`m32*.c` 不编入 Android 构建，Machlator 只路由 `kArm64`/`kX86_64`
4. **（低优先）非 x86_64 的 chained fixups pointer_format**（arm64e / 32-bit / kernel cache）——x86_64 用户态不需要（里程碑 79 核对；`loader.c` 与 `android_imports.c` 都只接受 cputype x86_64，这些格式不可达）

> 注：旧清单里的「hoist handoff 重开」实际已在里程碑 41 安全重开（默认开，`OCERZ_NO_HOIST_HANDOFF=1` 关闭），里程碑 81 读源码核对并删掉了过期文案。

> 2026-12-29 决定：**32 位 i386 已放弃，不做**——目标只有 x86_64 Mac 游戏（`m32*.c` 不编入 Android 构建，Machlator 只路由 `kArm64`/`kX86_64`；`docs/m32.md` 是上游文档，与本项目无关）。此前“下一步/先不做/留作后续”的表述一律按此为准。
> 2026-12-28 决定：**两层编译（OCERZ_TIER）保持默认开启**——目标是用手机跑大游戏（它的价值就在「几千热函数散在几百 MB JIT arena」的场景），**不要**为了省一个空转线程把它默认关掉。待办：① 给 Android 做低开销采样器（信号采样 <1%，或循环头计数几乎零开销）真正接通 tier；② 打包时把 `OCERZ_TIER` / `OCERZ_SPLIT` 做成用户可开关的设置项。
> 2026-12-28 待办（用户：先别打包，只记文档）：**打包时的开关**——AArchX tier 相关开关目前只是 `OCERZ_*` 环境变量，Machlator 打包侧尚未暴露；以后打包时做成 per-game 用户开关：
> `OCERZ_TIER`（两层编译总开关，默认开）、`OCERZ_SPLIT`（第一层冷热 split，仅在 `OCERZ_TIER=0` 时生效）、`OCERZ_NO_TIER_COUNTER`（关计数器触发）、`OCERZ_TIER_BUDGET`（计数器预算，默认 `1<<20`）。
> 落点：`runtime/game/game_runner.cpp` 的 `take_user_env()`（玩家变量，launch script 之后 `setenv`，user 覆盖 script）。状态：未做，等打包同步时一起做。

## 许可## 许可

AArchX：**LGPL-2.1 or later**（动态库链接可接受；改过的文件按 LGPL 开源；需登记 `THIRD_PARTY_NOTICES.md` 与 APK `assets/licenses/`）。
