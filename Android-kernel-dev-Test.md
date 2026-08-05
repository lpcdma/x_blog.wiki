# giuliac 独立内核模块编译

本文记录如何在 Linux x86_64 主机上，不下载 LineageOS ROM 源码、不运行 Soong/Kati/Ninja，也不依赖已编译 ROM 或 IMG，独立编译适用于 giuliac 的 `hello.ko`。

## 1. 最终结果

- 模块：`out/module/hello.ko`
- 架构：AArch64
- 内核版本：`6.1.174-g638ecc425319`
- vermagic：`6.1.174-g638ecc425319 SMP preempt mod_unload modversions aarch64`
- 当前 SHA-256：`abe7e0f282edb0717067d9ee3d79de2d24f3eb8f73104fcb1796c2e96e24cb69`

只有设备正在运行完全匹配的内核时，才能可靠加载该模块：

```bash
adb shell uname -r
```

预期为：

```text
6.1.174-g638ecc425319
```

## 2. 主机基础依赖

主机只需提供以下基础命令：

- `bash`
- `git`
- `python3`
- `perl`
- `openssl`
- `grep`、`sed`、`find`、`cp`、`sha256sum`、`nproc`

Clang、Make、Bison、Flex、M4、Pahole、OpenSSL/libelf 开发文件及 glibc sysroot 均从 Android 预编译仓库获取，无需使用系统编译器。

建议资源：

- 可用磁盘至少 15 GB，建议 20 GB
- 内存至少 16 GB
- 默认并发为 16，可通过 `JOBS` 调整

当前占用大致如下：

| 内容 | 大小 |
|---|---:|
| 内核源码 | 1.7 GB |
| SM8650 模块源码 | 425 MB |
| SM8650 设备树 | 50 MB |
| Clang | 4.7 GB |
| Build Tools | 236 MB |
| Kernel Build Tools | 334 MB |
| Host GCC/sysroot | 254 MB |
| 内核输出目录 | 3.5 GB |

## 3. 需要下载的仓库

本次使用的固定提交如下：

| 本地目录 | 仓库 | 提交 |
|---|---|---|
| `deps/kernel-sm8650` | `https://github.com/LineageOS/android_kernel_oneplus_sm8650` | `638ecc42531912963b2a0d9eddf6b1ae3be9bb37` |
| `deps/sm8650-modules` | `https://github.com/LineageOS/android_kernel_oneplus_sm8650-modules` | `ec04e4f8d5c96d6beb41626d3e5af4f10e0ac189` |
| `deps/sm8650-devicetrees` | `https://github.com/LineageOS/android_kernel_oneplus_sm8650-devicetrees` | `788a0e614d3e6abff95b818cc1b40ca0f744e543` |
| `deps/clang` | `https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86` | `9916fb51ccb914d62d35ad9a7b9b21d2ef046928` |
| `deps/build-tools` | `https://android.googlesource.com/platform/prebuilts/build-tools` | `412724a805835d89234d67c363f7ada7f5f8a67f` |
| `deps/kernel-build-tools` | `https://android.googlesource.com/kernel/prebuilts/build-tools` | `811c6e2938d53b3c318d7635b03931601a68c765` |
| `deps/host-gcc` | `https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/host/x86_64-linux-glibc2.17-4.8` | `c11702cc105d1eddfabf15f9da1b48d74815e875` |

其中：

- `kernel-sm8650` 是主内核源码。
- `sm8650-modules` 和 `sm8650-devicetrees` 必须与主内核放在同级目录，因为主内核仓库中的符号链接会引用它们。
- Clang 实际使用 `clang-r563880c`。
- `build-tools` 提供 Make、Bison、Flex、M4 等工具。
- `kernel-build-tools` 提供 Pahole、OpenSSL/libelf 头文件和主机库。
- `host-gcc` 主要提供主机程序编译所需的 glibc sysroot。

## 4. 下载命令

进入项目目录：

```bash
mkdir -p /data/workspace/kerdelDev/deps
cd /data/workspace/kerdelDev/deps
```

下载三个内核仓库：

```bash
git clone --depth 1 --branch lineage-23.2 \
  https://github.com/LineageOS/android_kernel_oneplus_sm8650 \
  kernel-sm8650

git clone --depth 1 --branch lineage-23.2 \
  https://github.com/LineageOS/android_kernel_oneplus_sm8650-modules \
  sm8650-modules

git clone --depth 1 --branch lineage-23.2 \
  https://github.com/LineageOS/android_kernel_oneplus_sm8650-devicetrees \
  sm8650-devicetrees
```

为了确保与本文完全一致，可检查提交：

```bash
git -C kernel-sm8650 rev-parse HEAD
git -C sm8650-modules rev-parse HEAD
git -C sm8650-devicetrees rev-parse HEAD
```

下载 Clang，并只检出所需版本：

```bash
git clone --filter=blob:none --no-checkout \
  https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86 \
  clang
cd clang
git sparse-checkout init --cone
git sparse-checkout set clang-r563880c
git checkout 9916fb51ccb914d62d35ad9a7b9b21d2ef046928
cd ..
```

下载 Build Tools：

```bash
git clone --filter=blob:none --no-checkout \
  https://android.googlesource.com/platform/prebuilts/build-tools \
  build-tools
cd build-tools
git sparse-checkout init --cone
git sparse-checkout set linux-x86/bin common/bison
git checkout 412724a805835d89234d67c363f7ada7f5f8a67f
cd ..
```

下载 Kernel Build Tools：

```bash
git clone --filter=blob:none --no-checkout \
  https://android.googlesource.com/kernel/prebuilts/build-tools \
  kernel-build-tools
cd kernel-build-tools
git sparse-checkout init --cone
git sparse-checkout set linux-x86
git checkout 811c6e2938d53b3c318d7635b03931601a68c765
cd ..
```

下载主机 glibc sysroot：

```bash
git clone \
  https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/host/x86_64-linux-glibc2.17-4.8 \
  host-gcc
cd host-gcc
git checkout c11702cc105d1eddfabf15f9da1b48d74815e875
cd ..
```

检查关键工具：

```bash
./clang/clang-r563880c/bin/clang --version
./build-tools/linux-x86/bin/make --version
./build-tools/linux-x86/bin/bison --version
./kernel-build-tools/linux-x86/bin/pahole --version
```

## 5. 项目文件

目录结构：

```text
/data/workspace/kerdelDev/
├── Makefile
├── hello.c
├── giuliac.fragment
├── build.sh
├── deps/
│   ├── kernel-sm8650/
│   ├── sm8650-modules/
│   ├── sm8650-devicetrees/
│   ├── clang/
│   ├── build-tools/
│   ├── kernel-build-tools/
│   └── host-gcc/
└── out/
    ├── kernel/
    └── module/
```

### `hello.c`

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/init.h>
#include <linux/module.h>

static int __init hello_init(void)
{
	pr_info("hello world\n");
	return 0;
}

static void __exit hello_exit(void)
{
	pr_info("hello world: goodbye\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("kerdelDev");
MODULE_DESCRIPTION("Minimal hello world module for giuliac");
```

### `Makefile`

```makefile
obj-m += hello.o
```

### `giuliac.fragment`

```text
CONFIG_OPLUS_DEVICE_DTBS=y
CONFIG_GIULIA_DTB=y
CONFIG_GIULIAC_DTB=y
# CONFIG_IKHEADERS is not set
```

`CONFIG_IKHEADERS` 仅生成内核头文件归档，编译这个外置模块并不需要，因此关闭它以避免额外的 `cpio` 主机依赖。

## 6. 内核配置合并顺序

构建使用以下配置：

1. `arch/arm64/configs/gki_defconfig`
2. `arch/arm64/configs/vendor/pineapple_GKI.config`
3. `arch/arm64/configs/vendor/oplus/pineapple_GKI.config`
4. 项目中的 `giuliac.fragment`
5. `olddefconfig`

最终配置保存在：

```text
out/kernel/.config
```

## 7. 编译过程

直接执行已有脚本：

```bash
cd /data/workspace/kerdelDev
chmod +x build.sh
./build.sh
```

默认使用 16 个并发任务。内存不足时可降低并发：

```bash
JOBS=8 ./build.sh
```

脚本主要执行以下步骤：

1. 设置 AArch64、LLVM 和主机工具链环境。
2. 生成 `gki_defconfig`。
3. 合并 Pineapple、OnePlus 和 giuliac 配置。
4. 执行 `olddefconfig`。
5. 编译 `vmlinux modules`，生成完整 `Module.symvers`。
6. 通过 `make M=/data/workspace/kerdelDev modules` 编译外置模块。
7. 将最终模块复制到 `out/module/hello.ko`。
8. 使用 `llvm-readelf` 验证架构、vermagic 和模块信息。
9. 计算 SHA-256。

这里不能只执行 `modules_prepare`：该内核启用了 `CONFIG_MODVERSIONS`，模块需要完整内核编译生成的 `Module.symvers`，否则模块的符号 CRC 可能无法匹配运行内核。

第一次构建会编译完整内核符号，耗时较长；之后修改 `hello.c` 再运行 `./build.sh` 会复用 `out/kernel` 中的中间产物。

## 8. 验证模块

```bash
cd /data/workspace/kerdelDev

deps/clang/clang-r563880c/bin/llvm-readelf \
  -h out/module/hello.ko | grep -E 'Class:|Type:|Machine:'

deps/clang/clang-r563880c/bin/llvm-readelf \
  -p .modinfo out/module/hello.ko

sha256sum out/module/hello.ko
```

预期关键内容：

```text
Machine: AArch64
license=GPL
description=Minimal hello world module for giuliac
vermagic=6.1.174-g638ecc425319 SMP preempt mod_unload modversions aarch64
name=hello
```

## 9. 在 Android 设备上测试

推送模块：

```bash
adb push /data/workspace/kerdelDev/out/module/hello.ko /data/local/tmp/hello.ko
```

加载并查看日志：

```bash
adb shell su -c 'insmod /data/local/tmp/hello.ko'
adb shell su -c 'dmesg | grep -i "hello world" | tail -n 10'
```

确认模块状态：

```bash
adb shell su -c 'grep "^hello " /proc/modules'
```

卸载并查看退出日志：

```bash
adb shell su -c 'rmmod hello'
adb shell su -c 'dmesg | grep -i "hello world" | tail -n 10'
```

连续加载、卸载 10 次：

```bash
adb shell su -c 'i=1; while [ "$i" -le 10 ]; do insmod /data/local/tmp/hello.ko || exit 1; sleep 1; rmmod hello || exit 1; sleep 1; i=$((i + 1)); done'
```

## 10. 常见错误

### `Invalid module format`

设备运行内核与编译模块使用的源码、配置、提交或 `Module.symvers` 不匹配。先检查：

```bash
adb shell uname -r
adb shell su -c 'dmesg | tail -n 50'
```

### `Required key not available`

运行内核强制要求模块签名，需要使用其信任的私钥签名模块；仅有公开发布的 IMG 无法还原签名私钥。

### `Operation not permitted`

设备没有真正的 root 权限，或者内核/SELinux 策略禁止加载外置模块。

### `Unknown symbol`

通常表示 `Module.symvers`、内核配置或源码提交与设备运行内核不一致。

## 11. 是否需要下载官方 ROM 或 IMG

本流程不需要：

- LineageOS ROM 完整源码
- 官方安装 ZIP
- `boot.img`
- `vendor_boot.img`
- `dtbo.img`

只有在需要核对设备实际运行内核、提取 ramdisk、查看启动配置或重新打包启动镜像时，才需要从 LineageOS 官方构建页面下载对应构建。仅生成 `.ko` 不需要 IMG。
