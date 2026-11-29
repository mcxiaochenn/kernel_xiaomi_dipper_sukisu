# kernel_xiaomi_dipper_sukisu — miui-12.5.2 分支

为 **官方 MIUI 12.5.2 稳定版（dipper / 小米 8，线刷包 `dipper_images_V12.5.2.0.QEACNXM_20211028.0000.00_10.0_cn`）** 构建集成 [SukiSU](https://sukisu.org/zh/) + SUSFS 的内核（**4.9.186-perf**），编译、打包、发布全部走 GitHub Actions，本地零编译。

本分支对应 boot.img 内核实测身份：`Linux version 4.9.186-perf-g10af704 (builder@c5-miui-ota-bd38.bj) (gcc version 4.9.x 20150123 (prerelease) (GCC) ) #1 SMP PREEMPT Thu Oct 28 15:12:35 CST 2021`

## 与 miui-20.9.4 分支的差异

| | miui-20.9.4（Simplicity） | miui-12.5.2（官方稳定版，本分支） |
|---|---|---|
| 目标 ROM | MIUI 20.9.4 dev + Simplicity-Auto | 官方 V12.5.2.0.QEACNXM 线刷包 |
| 原厂内核 | `4.9.186-perf-g83532fd` | `4.9.186-perf-g10af704` |
| ramdisk / boot 头 | Simplicity zip 内 `boot.img` | 官方线刷包 `images/boot.img`（ramdisk 796434 字节，os_version 335544652） |
| cmdline | 带 `androidboot.selinux=permissive` | 不带（官方是 **enforcing**） |
| dtb `fsmgr_flags` | `wait`（靠 `0006` patch 改） | `wait,verify`（官方原值，**不需要**该 patch） |
| 内核 patch | 6 个（含 0006） | 5 个（去掉 0006；fsmgr 保持开源树默认的 `wait,verify`，与官方 dtb 一致） |

> 官方内核配置与开源树 `dipper_user_defconfig` 实测只差 21 项（4 项 MIUI 私有 `RTMM`/`KTRACE`/`EXT4_FS_ES_BARRIER`/`SCSI_UFS_MONITOR` + 2 项 value diff），所以其余 patch（KSU hooks、SUSFS、module CRC 放宽、techpack 接线）全部原样复用。


- 内核源：[MiCode/Xiaomi_Kernel_OpenSource](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) `dipper-q-oss` 分支（Android Q，基线 `LA.UM.8.3.r1-05800-sdm845.0`，pin 到 `dcfb1676`）
- SukiSU：[SukiSU-Ultra/SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra) `builtin` 分支（手动 hooks 路线，适合非 GKI 4.x 内核）
- 工具链：AOSP GCC 4.9 prebuilt（LineageOS 镜像，与 MIUI 原厂构建同代工具链）
- 集成方式：内核源码内置（`CONFIG_KSU=y` + `CONFIG_KSU_SUSFS=y`），不含 KPM

> master 分支是 PixelExperience 14.0（4.9.337）产品线，与本分支是**不同的内核树**，patch 不通用。本分支所有 kernel patch 已针对 `dipper-q-oss` 4.9.186 重新适配并做过 clean-room 应用验证。

## 与 master 的差异

| | master（PE 14.0） | 本分支（miui-20.9.4） |
|---|---|---|
| 内核树 | PE `kernel_xiaomi_sdm845@4.9.337` | MiCode `dipper-q-oss@4.9.186` |
| defconfig | `dipper_defconfig` | `dipper_user_defconfig`（`-perf` 后缀与实机一致） |
| 工具链 | AOSP Clang r487747c | AOSP GCC 4.9 |
| ramdisk/boot 头 | PE 官方包 | Simplicity ROM 包 boot.img 提取 |
| 产品线 | 基础 root + SUSFS 双线 | 仅 SUSFS 线（`build.yml` 在本分支已移除，避免与 master 定时任务重复发布） |
| tag 格式 | `v1.0.x` / `susfs-v1.0.x` | `miui-20.9.4-*` |

## 4.9.186 适配要点（相对 PE 4.9.337 的重新适配）

`patches/susfs-49-v2.4.0.patch`（susfs v2.4.0 内核树侧，源自 [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) 的 4.9 适配）对本树的 5 处形态差异手动适配后重新生成：

1. `fs/namei.c` — 外部声明块锚点（本树无 `trace/events/namei.h`，改锚到 `mount.h` 之后）
2. `fs/readdir.c` — `verify_dirent_name()` 是 4.9.337 stable backport，本树没有；`filldir`/`filldir64` 的 `struct inode *inode` 声明改为插在 `reclen` 声明之后
3. `fs/notify/fdinfo.c` — `inotify_fdinfo` 本树用 `mark->mask & IN_ALL_EVENTS` + `ignored_mask:%x` 形态（4.9.337 是 `inotify_mark_user_mask()`），spoof 分支输出格式同步适配
4. `fs/proc/cmdline.c` — 本树用 `saved_command_line`（PE 树有 `new_command_line` 定制实现）
5. `security/selinux/avc.c` — `avc_dump_query` 本树是 4 参数老式签名（无 `struct selinux_state *`，4.17+ 才有），spoof 块插入点适配

`patches/ksu-49-compat.patch`（SukiSU 侧）在 PE 线基础上新增 `current_sid()` 兼容 shim（4.9 `objsec.h` 无此 helper，SukiSU `selinux.c` 依赖它做 zygote/init 域判定）。

## 不需要 dtb `fsmgr_flags` patch 的原因

`miui-20.9.4`（Simplicity）分支需要 `0006-dts-fsmgr-wait.patch`，把 `sdm845.dtsi` 里 `/firmware/android/fstab/{system,vendor}` 的 `fsmgr_flags` 从 `wait,verify` 改成 `wait`，因为 Simplicity 改过系统分区、没有 legacy verity 元数据。

本分支不需要：直接解析官方 `images/boot.img` 的 dtb，fstab 的 `fsmgr_flags` 实测就是 `wait,verify`，系统分区带完整 verity 元数据，保持校验反而更正确。所以 patch 列表里没有 0006。

## 关键适配：放宽厂商模块 modversion 校验（不改必无音频/无 WiFi）

`patches/0007-module-relax-modversions.patch` 把 `kernel/module.c` 的 `check_version()` 在 CRC 不一致时的行为从「拒绝加载」改成「告警并接受」（累计只打 32 条日志避免刷屏）。

**为什么必须**：`/vendor/lib/modules/` 下 14 个 `.ko`（`wcd-core`、`snd-soc-wcd934x`、`wcd-dsp-glink`、`qca_cld3_wlan`、`exfat` 等）是 MIUI 用**私有内核树**编译的。MIUI 私有补丁（`CONFIG_RTMM`/`MILLET`/`KTRACE`/`KPERFEVENTS` 等，开源 drop 里根本没有对应 Kconfig）改动了核心结构布局，导致 `module_layout` 等符号的 CRC 与开源树编译的内核永远对不上。MIUI 内核里这些模块能加载，是因为它就是那棵树编的。

现象链（实机确认）：模块全部加载失败 → 音频 ASoC 驱动没注册 → ADSP 子系统始终不被 `subsys_get("adsp")` 拉起（`adsp = OFFLINING`，dmesg 无 `adsp: loading from ...`）→ `audioserver` 的 `TimeCheckThread` 报 `TimeCheck timeout for IAudioFlinger command 22` 反复 abort → 每 9 秒重启一次。WiFi（`wlan` 模块）与 exfat 同样失效。

判定方法（A/B 对照，保留备查）：

```bash
# 厂商模块的 vermagic 里嵌的是 MIUI 的 release 串
for m in /vendor/lib/modules/*.ko; do grep -a -o '4\.9\.186[^ ]*' "$m" | head -1; done
# 4.9.186-perf-g83532fd   ← MIUI 内部 commit，开源树不存在（本树是 gdcfb1676）

dmesg | grep -i 'disagrees about version of symbol'
# wcd-core: disagrees about version of symbol module_layout ...

# 对照：原厂内核下 adsp 是 ONLINE，audioserver 零重启
for x in /sys/bus/msm_subsys/devices/*/name; do echo -n "$(cat $x)="; cat "$(dirname $x)/state"; done
```

风险与边界：CRC 放宽后模块按符号名绑定，若 MIUI 私有补丁真的改过某个模块用到的**结构体布局**，可能出现运行期异常。本机实测音频/WiFi 正常；如遇异常，可回归「用本树 `make modules` 编译的 `.ko` 覆盖 `/vendor/lib/modules`」的方案。

## 关键适配：移植 techpack/audio（否则无音频、系统崩溃循环）

**问题**：`dipper-q-oss` 这个开源 drop 把 `techpack/audio/` 整个删了（内核仓库 `.gitignore` 里就写着 `techpack/audio/`，目录只剩 `techpack/stub`），而 Qualcomm 音频栈的**内建部分**（`dsp/q6afe.c`、`dsp/q6asm.c`、`ipc/apr*.c`、`asoc/msm-pcm-*.c`、`soc/soundwire.c` …）全在里面。缺了它，`/vendor/lib/modules` 的音频模块拿不到 `afe_set_lpass_clock_v2`、`swr_read` 这类符号，`modules.dep` 依赖链一断，整条音频栈不注册，audio HAL 初始化失败，`audioserver` 的 `TimeCheckThread` 每 9 秒 abort 一次，最后把 framework 拖进重启循环。

**做法**：本仓库带一份 `techpack/` 覆盖层（整套 `techpack/audio` + `techpack/Kbuild` + `techpack/Kconfig`），取自 **LineageOS `android_kernel_xiaomi_sdm845` 的 `lineage-17.1` 分支**（同机型、Android 10 / Q 代，与 MIUI 20.9.4 同代）。CI 在 `Checkout this repo` 之后跑：

```bash
rm -rf techpack/audio
cp -a this-repo/techpack/. techpack/
```

`patches/0008-arm64-kconfig-source-techpack.patch` 只干一件事：在 `arch/arm64/Kconfig` 末尾加一行 `source "techpack/Kconfig"`（开源 drop 里连这个 source 都没有）。

三个 upstream symlink（`include/soc/internal.h`、`soc/core.h`、`soc/pinctrl-utils.h`）在仓库里换成了等价的 `#include` shim 文件，Windows/Linux 都能用。

**配置**：`config/ksu-susfs.fragment` 里那一段 audio 开关全部 `=y`（照抄 Lineage 的 `dipper_defconfig`）。全内建的好处是这些符号由内核直接导出，MIUI 的 `.ko` 即使加载失败也不影响出声。

**验证判据**（实机）：

```bash
# 1) ADSP 必须 ONLINE（不是 OFFLINING）
for x in /sys/bus/msm_subsys/devices/*/name; do echo -n "$(cat $x)="; cat "$(dirname $x)/state"; done

# 2) audioserver 不能有重启记录
dmesg | grep -c audioserver

# 3) 声卡设备与混音器存在
cat /proc/asound/cards; ls /dev/snd/
```


## 产物与刷入

文件命名（设备 + 内核版本 + 作者 + SukiSU + SUSFS + UTC 时间戳）：

```
boot_dipper-<内核版本>-by-<作者>-sukisu-<SukiSU版本>-susfs-<SUSFS版本>-<UTC时间戳>Z
例：boot_dipper-4.9.186-perf-gdcfb1676-by-mcxiaochenn-sukisu-4bec532d-susfs-v2.4.0-20261129-0110Z.img
```

内核 release 串被 `config/ksu-susfs.fragment` 里的 `CONFIG_LOCALVERSION="-perf-gdcfb1676"` + 关掉 `CONFIG_LOCALVERSION_AUTO` 固定下来，`uname -r` 稳定输出 `4.9.186-perf-gdcfb1676`，不会再带 setlocalversion 的 `-dirty`。

| 产物 | 用法 |
|---|---|
| `*.zip` | AnyKernel3 卡刷包，Recovery 下刷入（推荐，自动处理 vbmeta） |
| `*.img` | 裸镜像，`fastboot flash boot`（救砖用；如 vbmeta 报警，另刷 `vbmeta.img` 或加 `--disable-verification`） |
| `SHA256SUMS` | 校验和 |

刷入前提：Bootloader 已解锁（**保持解锁，不回锁**）+ 刷有本 ROM 包（内核与 ROM 的 ramdisk/vendor 配套，勿跨 ROM 混刷）。

> ROM 包来源：MI_8_DEV-20200904-20.9.4-10.0-933b0367-Simplicity-Auto.zip（其 boot.img 内核为 MIUI 官方 4.9.186-perf，root 由卡刷脚本自动装 Magisk 20.4；本内核产品线以 SukiSU+SUSFS 替代之）

### 刷入与激活 root

```bash
# 1. 刷内核（bootloader 解锁状态）
fastboot flash boot boot_dipper-*.img
fastboot reboot

# 2. 打开开发者选项里的「USB 安装」（MIUI 必做，否则 INSTALL_FAILED_USER_RESTRICTED）
#    设置 → 更多设置 → 开发者选项 → 通过 USB 安装应用

# 3. 装 SukiSU Manager（v3.0.0 对应 builtin 4bec532d）
adb install -r SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk

# 4. 打开 Manager，Superuser 页点允许授予 root；SUSFS 状态页应显示 v2.4.0
```

MIUI 的「USB 安装」开关有时要求登录小米账号，登不上就改用卡刷包（Recovery 里刷 zip），或把 APK 拷到手机里用文件管理器点安装。

### 实机验证结果（小米 8 / 官方 MIUI 12.5.2）

| 项目 | 结果 |
|---|---|
| ROM | 官方线刷包 V12.5.2.0.QEACNXM，`sys.boot_completed=1` |
| 内核 | `4.9.186-perf-gdcfb1676`，`fastboot flash boot` 后 20 秒内 boot_completed=1，一次成功 |
| SELinux | **Enforcing**（官方强制模式保持；`getenforce` = Enforcing，`verifiedbootstate=orange`、`flash.locked=0` 未回锁） |
| SukiSU | `KernelSU: feature: feature management initialized`、`extension: registered handler for susfs (id=4, caps=0x10, min_api=0)`、`version_spoof (id=5)` |
| SUSFS | `susfs is initialized! version: v2.4.0`；enforcing 下 `avc: denied` 仅 8 条且**无一条与 ksu/susfs 相关** |
| 音频 | `sdm845-tavil-snd-card` 注册（56 个 pcm 设备）；audioserver 仅 boot 阶段重启 1 次 |
| WiFi | `wlan` 模块正常加载 |
| 稳定性 | uptime 11 分钟无重启，`DeadSystemException` = 0，`bootanim` = stopped |

> 关键结论：官方 ROM 的 SELinux **enforcing** 不需要额外 sepolicy 补丁——KernelSU 走内核内 extension（`precompiled_sepolicy` 里 `ksu` 出现 0 次也能工作），SUSFS 的 hook 在 enforcing 下没有被拒。

### 已知问题

1. **Manager 装不上（`INSTALL_FAILED_USER_RESTRICTED`）**：官方 MIUI 默认禁止 adb 安装，需要开发者选项里打开「USB 调试（安全设置）」（通常要登录小米账号）。也可以直接把 APK 拷到手机里点装。内核侧 KSU 已就绪，Manager 授权后 root 即可用。
2. **vendor 音频模块被拒**：本内核把 techpack 音频驱动 builtin，MIUI 的 10 个音频 `.ko` 加载时报 `exports duplicate symbol ... (owned by kernel)`。功能等价（声卡注册、HAL 正常），属预期行为。
3. **首次开机 adb 接口就绪慢**：线刷后第一次开机，USB 从 MTP-only 切到带 ADB 大约要 9 分钟（首次枚举/授权时机），与本内核无关。
4. **`init ... cannot setexeccon('u:r:qti-testscripts:s0')`**：MIUI init 自身问题，原厂内核同样会报，可忽略。

## 仓库结构

```
.github/workflows/build-susfs.yml   # SUSFS 线：构建 + 打包 + 发布（手动触发）
config/ksu-susfs.fragment           # CONFIG_KSU + CONFIG_KSU_SUSFS 全家桶
patches/
  0001..0005-ksu-*-hook.patch       # 4.9 内核手动 hooks（execve/faccessat/stat/sys_reboot/setresuid）
  susfs-49-v2.4.0.patch             # SUSFS v2.4.0 内核树侧补丁（4.9.186 重新适配）
  ksu-49-compat.patch               # SukiSU 侧 4.9 兼容（含 current_sid shim）
ramdisk/
  ramdisk.cpio.gz                   # 从 Simplicity ROM boot.img 提取的 ramdisk
  boot_header.json                  # boot.img 头参数（同上，精确提取）
scripts/
  integrate.sh                      # pin 住的 SukiSU 内核接线（不执行远端 setup.sh）
  repack_boot.py                    # mkbootimg 等价重打包 boot.img
```

## CI 构建流程

1. 拉内核源（MiCode `dipper-q-oss@dcfb1676`）→ 合并 `dipper_user_defconfig` + `config/ksu-susfs.fragment`
2. `scripts/integrate.sh` 克隆 SukiSU 到 `KernelSU/`，symlink `drivers/kernelsu`，接好 Makefile/Kconfig
3. `git apply patches/000*.patch`（5 条手动 hooks）+ `patches/susfs-*.patch`；SukiSU 侧 `git -C KernelSU apply patches/ksu-*.patch`
4. AOSP GCC 4.9 + ccache 编译 `Image.gz-dtb`
5. 打包 AnyKernel3 zip + `repack_boot.py` 重打包 boot.img + SHA256SUMS
6. 触发时带 `release_tag` 则发 Release（tag 一经发布不覆盖）

构建缓存三层：GCC 工具链（`aosp-gcc-4.9-*`）、ccache（`ccache-*-gcc49-*`）、apt archives。

## 手动构建

Actions → **Build and Release (SUSFS / miui-20.9.4)** → Run workflow：

- `ksu_ref`：SukiSU 的 commit/分支/tag，留空用 `builtin`
- `release_tag`：填 `miui-20.9.4-susfs-v1.0.0` 这类 tag 则构建后发 Release；留空只出 artifact

## 已知限制

- boot.img 未做 AVB 签名（解锁 BL 直刷无碍；AnyKernel3 的 `patch_vbmeta_flag=auto` 会顺手处理）
- susfs 上游（kutemeikito/susfs4ksu）无 4.9 分支，4.9 的内核树侧移植属社区适配——本分支 patch 为针对本树的二次适配，SUSFS 功能以实机验证为准
- 本分支无定时任务，SukiSU `builtin` 更新后需手动触发

## 修订记录

- **miui-20.9.4 分支建立**：针对 MiCode `dipper-q-oss` 4.9.186 树重新适配 susfs v2.4.0（5 处形态差异）+ SukiSU `current_sid` 4.9 shim，工具链换 AOSP GCC 4.9，ramdisk/boot 头换 Simplicity ROM 实物提取，clean-room 验证 6 个 patch 全部干净应用
- **音频栈打通（实机验证）**：从 LineageOS `lineage-17.1` 移植整套 Q 代 `techpack/audio`（仓库 `techpack/` 覆盖层 + CI 覆盖步骤），补 `arch/arm64/Kconfig` 的 `source techpack/Kconfig`，并清理开源树里两条指向 techpack 的残留 Makefile 规则。结果：`adsp=ONLINE`、`sdm845-tavil-snd-card` 注册、WCD9340 正常 probe、audioserver 无重启
- **修 boot 失败**：`patches/0006-dts-fsmgr-wait.patch` 把 `sdm845.dtsi` 的 `/firmware/android/fstab/{system,vendor}` `fsmgr_flags` 从 `wait,verify` 改成 `wait`（MIUI 分区完整性由 AVB 负责，legacy dm-verity 会让 first-stage init 挂载失败并被 bootloader 弹回 fastboot）
- **修厂商模块加载**：`patches/0007-module-relax-modversions.patch` 放宽 `check_version()` 的 modversion CRC 校验（MIUI 私有内核树与开源 drop 的结构体布局不同，CRC 永远对不上，不放宽则 wlan/exfat 等全部拒绝加载）- **miui-12.5.2 分支（官方稳定版）**：ramdisk/boot 头换官方线刷包 `images/boot.img` 实物（ramdisk 796434B、os_version 335544652、cmdline 不带 permissive），去掉 fsmgr patch（官方 dtb 本来就是 `wait,verify`），workflow 分支名动态化。**实机验证：官方 ROM 保持 SELinux Enforcing 下 SukiSU+SUSFS 正常初始化，音频/WiFi/稳定性全部通过**