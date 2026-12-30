# platina-droidspace-ksu

为 **Xiaomi Mi 8 Lite (platina)** 编译的自定义内核与可刷入 boot 镜像,内置以下能力:

- **Droidspace 容器支持**(完整内核配置)
- **UFW / Fail2ban 防火墙支持**(内核模块全部内置)
- **内置KernelSU（版本为 32733，UAPI 7）**
---

## 适用设备与 ROM

| 项目 | 说明 |
|---|---|
| 设备 | Xiaomi Mi 8 Lite(代号 platina,SDM660 平台) |
| ROM | Project Infinity X(Android 16 / 内核 4.19),官方发布帖见[链接](https://xdaforums.com/t/rom-unofficial-project-infinity-x-android-16-4-19-mi-8-lite-platina.4761644/) |
| 内核基线 | [sabarop/kernel_xiaomi_sdm660](https://github.com/sabarop/kernel_xiaomi_sdm660) 分支 `lineage-23.2-ksu`(Linux 4.19.325-cip133-st17),基线提交 `6ad212dfc` |
| 版本号 | `4.19.325-cip133-st17-perf`(与 ROM 官方内核一致的版本串,保证系统模块兼容) |

> 内核已实测:正常开机、日常使用稳定、Droidspace 需求检查全部通过。
> 本 boot 镜像未包含 Magisk 等第三方 root 补丁,root 统一由 **KernelSU** 提供。

---

## 文件清单

| 文件 | 用途 |
|---|---|
| `platina-droidspace-ksu-boot.img` | **刷入用 boot 镜像**(内核 + ROM 原版 ramdisk),绝大多数用户只需要这个 |
| `platina-droidspace-Image.gz-dtb` | 纯内核镜像(含 platina 设备树),供 AnyKernel3 或自行打包使用 |
| `kernel-package/` | 开发者用:重新编译所需的全部补丁、配置片段与脚本 |

---

## ⚠️ KernelSU 兼容性(重要)

本内核内置的 **KernelSU 驱动版本为 `32733-7`**(来自 [rsuntk/KernelSU](https://github.com/rsuntk/KernelSU),
并移植官方 PR `#4067` 的完整 UAPI `7` 实现:`uid_policy` 快照与变更通知;
`CONFIG_KSU_LSM_SECURITY_HOOKS=y` + `CONFIG_KSU_TAMPER_SYSCALL_TABLE=y`):

- **完全匹配(无提示,全功能)**:**KernelSU Manager `v3.3.2` (`32767-7`)** —
  `kernelUAPIVersion == managerUAPIVersion == 7`,自动安装 **`ksud 3.3.2 (uapi: 7)`**,
  首页、超级用户、模块管理与安装全部正常。

> 注:官方 `tiann/KernelSU` v3.3+ 强依赖 `CONFIG_KPROBES` 与 GKI `preinit`,不直接适用于本 4.19 non-GKI 内核,
> 故本版基于社区 4.19 兼容实现 `rsuntk/KernelSU` 并补齐 UAPI `7`。
> (`dmesg` 中可能出现一次 `0x80004b17` 提示,对应可选的 `CHECK_FASTBOOTD`,不影响任何功能。)

---

## 刷入方法

**准备**:手机解锁 Bootloader,进入 fastboot 模式(关机后长按「电源 + 音量下」),
用数据线连接电脑,电脑需安装 [platform-tools](https://developer.android.com/tools/releases/platform-tools)。

```bash
# 1. 临时启动测试(推荐先用这个,不写入、可安全验证)
fastboot boot platina-droidspace-ksu-boot.img

# 2. 确认正常后,再决定是否永久刷入
fastboot flash boot platina-droidspace-ksu-boot.img
fastboot reboot
```

**回退**:将你的 ROM 原版 boot.img 重新刷回即可:

```bash
fastboot flash boot 原版boot.img
```

---

## 刷入后验证

1. **确认内核已生效**

   ```bash
   adb shell uname -r
   # 期望输出: 4.19.325-cip133-st17-perf
   ```

2. **配置 KernelSU 获取 root**

   - 安装 [KernelSU Manager](https://github.com/tiann/KernelSU/releases)(兼容版本见上文「KernelSU 兼容性」)。
   - 打开 Manager 完成初始化后:

   ```bash
   adb shell su -c id     # 期望输出含 uid=0(root)
   ```

3. **Droidspace 需求检查**

   打开 Droidspace App →「需求检查」,核心项目应全部为绿色通过。

4. **防火墙验证(容器内)**

   在容器(NAT 模式)内运行 `ufw status` 与 fail2ban,确认防火墙规则正常生效。

---

## 注意事项

- **刷入本 boot 镜像前,请先卸载/清理设备上的 Magisk**(Magisk App、`/product/bin/magisk*`、
  `su` 链接、`/data/adb/magisk`),否则会与内核内置的 KernelSU 冲突。
- 刷机有风险,请自行备份数据;建议先 `fastboot boot` 临时验证再永久刷入。

---

## 已知问题(Droidspace 容器侧,与内核无关)

以下为本项目实测过程中遇到的 **Droidspace 容器功能限制**,属上游平台问题,
与本内核改动无关(用原版内核同样存在)。

1. **完整硬件访问(`enable_hw_access=1`)会导致整机卡死循环**
   症状:拔 USB / 插充电器 / 使用容器期间,手机偶发黑屏、电源键无响应、
   界面闪一下又黑,甚至 USB 失联直到重启。
   **规避:容器设置改为 `enable_hw_access=0` + 仅开启「GPU 访问(隔离 /dev 镜像)」**,
   该组合实测稳定,桌面(纯软件渲染)正常。
2. **VirGL 3D 硬件加速不可用**
   原因:本机 4.19 CAF 内核无 `/dev/dri` render 节点,
   宿主亦无 virgl_test_server;`enable_virgl=1` 会使桌面会话崩溃
   (virpipe 无渲染设备)。**规避:保持 `enable_virgl=0`**,容器内为纯软件渲染(llvmpipe)。

> 注:以上两条属本设备(平台/内核/容器)特有现象,已在设备侧用上述规避方案解决,
> 与内核及上游无关。

---

## 更新记录

- **v1.1.2(推荐)** — 修复 `v1.1.1` 开启 `CONFIG_MEMCG=y` 在内存回收压力下触发
  `mem_cgroup_update_lru_size: lru_size -1` → `kswapd0` `free_pcppages_bulk`（`LIST_POISON1`）内核 Panic 的稳定性问题
  （关闭 `CONFIG_MEMCG`，与设备原版稳定内核一致，并同步更新 `kernel-package/buildfix.config`）。
  实测 **Android `Clang 11.0.1` + GNU `ld 2.27`**、`KernelSU 32733-7`、`ksud 3.3.2 (uapi: 7)`、
  `Zygisk Next 1.5.4` 与全部模块开启稳定运行。
- **v1.1.1** — 补齐 **UAPI `7`**（移植 `tiann/KernelSU` PR `#4067`：`uid_policy.{h,c}`、
  `KSU_IOCTL_GET_UID_POLICY_SNAPSHOT`、`KSU_IOCTL_GET_UID_POLICY_EVENT_FD`），
  解决 `v1.1.0`（UAPI `6`）在 Manager `v3.3.2`（`32767-7`）下因 `6 != 7` 仍提示「需要更新内核」并隐藏模块/超级用户页的问题；
  同时改用 **Android `Clang 11.0.1` (`r383902`) + GNU `ld 2.27`** 编译（镜像头 `00007f14` 与 `v1.0.1` 完全一致，体积 `20.6 MiB`），
  实测 `ksud 3.3.2 (uapi: 7)` + 全部 10 个模块开启稳定运行。
- **v1.1.0** — 将内置 KernelSU 驱动从 `32334` 升级至 `32733-6`（`rsuntk/KernelSU` v3.3.1+）。
- **v1.0.1** — 修复锁屏/灭屏后屏幕残留微弱亮光的问题
  (启用内核 WLED 背光驱动 `CONFIG_BACKLIGHT_QCOM_SPMI_WLED`,
  对应 ROM 内核中的 `CONFIG_LEDS_QPNP_WLED`),并同步更新了构建配置 `buildfix.config`。
- **v1.0.0** — 初版:完整 Droidspace + UFW/Fail2ban + KernelSU 支持。

---

## 开发者:重新编译

`kernel-package/` 包含编译所需的全部补丁、配置片段与脚本,在 sabarop 内核树上即可复现。

> **关于可刷 boot.img**:仓库附带的 `platina-droidspace-ksu-boot.img` 可直接刷入。
> 若要自己重打 boot.img,需要该 ROM 的**原版 boot.img**(其 ramdisk 作为引导壳),
> 可从 [Project Infinity X 原包](https://xdaforums.com/t/rom-unofficial-project-infinity-x-android-16-4-19-mi-8-lite-platina.4761644/) 得到;
> 然后运行 `kernel-package/make-boot-img.sh <原版boot.img> <Image.gz-dtb> [输出]`。
> ramdisk 的作用与为何用原版,见 README「常见问题」。

### 依赖

| 依赖 | 说明 |
|---|---|
| 内核源码 | `sabarop/kernel_xiaomi_sdm660` 分支 `lineage-23.2-ksu`,检出基线提交 `6ad212dfc` |
| 编译器 | AOSP 预编译 clang-r416183b(clang 12.0.5),[下载地址](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+archive/refs/heads/android12-release/clang-r416183b.tar.gz) |
| 其它 | GNU aarch64 binutils(汇编 / 链接) |

### 步骤

```bash
# 0) 准备内核树
git clone -b lineage-23.2-ksu https://github.com/sabarop/kernel_xiaomi_sdm660 ~/kernel_xiaomi_sdm660
cd ~/kernel_xiaomi_sdm660 && git checkout 6ad212dfc

# 1) 应用补丁、安装配置片段并合并(.config 基座默认使用 vendor/sdm660_defconfig;
#    如需 1:1 复现本镜像的版本串与模块兼容,请改用 kernel-package/rom-base.config 作基座)
bash <本仓库>/kernel-package/apply-droidspace.sh ~/kernel_xiaomi_sdm660 <本仓库>

# 2) 编译(clang 必须以命令行参数传入)
export ARCH=arm64
TC=~/toolchains/clang-r416183b/bin/clang
make -j16 O=out CC=$TC CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu-

# 产物: out/arch/arm64/boot/Image.gz-dtb
```

`kernel-package/` 文件说明:

| 文件 | 说明 |
|---|---|
| `droidspace.config` | Droidspace + UFW/Fail2ban 配置片段 |
| `buildfix.config` | 编译与开机必需修正(如 RD_LZ4、PSI、MODULES、CONFIG_BUG 等) |
| `rom-base.config` | ROM 官方内核的完整 .config(取自设备 `/proc/config.gz`) |
| `0001-cgroup-noprefix-compat-links-4.19.patch` | Droidspaces 官方 cgroup 补丁(适配 4.19) |
| `0002-extract-cert-openssl3-compat.patch` | 兼容 host OpenSSL ≥ 3.5(无 `openssl/engine.h`) |
| `0003-mmap-lock-writeonce-buildfix.patch` | 修正内核源码中的 mmap_lock / WRITE_ONCE 兼容问题 |
| `apply-droidspace.sh` | 一键完成打补丁、安装片段、合并配置与校验 |
| `check-droidspace-config.sh` | 校验合并后的 `.config` 是否满足 Droidspace 要求 |
| `build-droidspace-kernel.sh` | 独立编译脚本 |

### 说明:对内核源码的适配改动

为使该内核能在现代编译环境(Fedora 等,OpenSSL ≥ 3.5、clang)下独立编译,
并在本项目 ROM 上稳定开机,对源码与配置做了少量必要适配,全部以补丁 / 配置片段
形式提供,内容与理由见各文件内注释。

---

## 许可证(License)

本项目为聚合仓库,各组成部分遵循各自许可证:

- **内核与内核补丁**:GPL-2.0(与上游 Linux / [sabarop/kernel_xiaomi_sdm660](https://github.com/sabarop/kernel_xiaomi_sdm660) 一致,见 `LICENSE-GPL-2.0`);
- **本仓库自有内容**(Droidspace 配置、构建/校验脚本、打包):GPL-3.0(见 `LICENSE`);
- KernelSU 按 [tiann/KernelSU](https://github.com/tiann/KernelSU) 自身许可,详见 `NOTICE`。

第三方仓库与文档版权归其各自作者所有。

---

## 致谢与来源

- 内核: [sabarop/kernel_xiaomi_sdm660](https://github.com/sabarop/kernel_xiaomi_sdm660)(`lineage-23.2-ksu`)
- ROM: [Project Infinity X (Android 16 / 4.19)](https://xdaforums.com/t/rom-unofficial-project-infinity-x-android-16-4-19-mi-8-lite-platina.4761644/)
- Droidspace: [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)
- KernelSU: [tiann/KernelSU](https://github.com/tiann/KernelSU) / [rsuntk/KernelSU](https://github.com/rsuntk/KernelSU)(4.19 兼容)
- 本内核排障由 **DeepSeek** 协助完成

---

*仅供个人学习与测试使用,刷机风险自负。*
