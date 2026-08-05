# Chaquopy 17.0.0 源码构建指南

本文记录从获取 Chaquopy `17.0.0` 源码到完成 Release 构建的完整流程。

所有下载、SDK、JDK、Python、缓存、临时文件和构建产物均位于：

```text
/data/workspace/chaquopy
```

## 1. 构建结果

本流程已经在 Linux 上验证：

```text
BUILD SUCCESSFUL in 4m 7s
49 actionable tasks: 49 executed
```

最终 Maven 仓库位于：

```text
/data/workspace/chaquopy/maven
```

主要产物包括：

```text
maven/com/chaquo/python/gradle/17.0.0/gradle-17.0.0.jar
maven/com/chaquo/python/runtime/chaquopy_java/17.0.0/chaquopy_java-17.0.0.jar
maven/com/chaquo/python/runtime/bootstrap/17.0.0/
maven/com/chaquo/python/runtime/chaquopy/17.0.0/
maven/com/chaquo/python/runtime/libchaquopy_java/17.0.0/
```

## 2. 系统前置工具

系统需要预先提供以下命令：

```text
bash
git
curl
wget
tar
unzip
```

本流程不会使用系统包管理器，避免向 `/data/workspace/chaquopy` 之外写入文件。

磁盘建议至少预留 10 GB。

## 3. 获取源码

如果 `/data/workspace/chaquopy` 尚不存在：

```bash
mkdir -p /data/workspace/chaquopy
cd /data/workspace/chaquopy
git clone --branch 17.0.0 --depth 1 \
    https://github.com/chaquo/chaquopy.git .
```

验证版本：

```bash
cd /data/workspace/chaquopy
git describe --tags --exact-match
cat VERSION.txt
```

两条命令均应输出：

```text
17.0.0
```

对应提交为：

```text
e01057c72fdd737f202bd1be1de85af51e06cad0
```

## 4. 配置目录隔离环境

后续命令建议在同一个 Bash 会话中执行：

```bash
cd /data/workspace/chaquopy
ROOT="$PWD"

export HOME="$ROOT/.home"
export XDG_CACHE_HOME="$ROOT/.cache"
export TMPDIR="$ROOT/.tmp"
export TMP="$ROOT/.tmp"
export TEMP="$ROOT/.tmp"
export GRADLE_USER_HOME="$ROOT/.gradle-user-home"
export ANDROID_HOME="$ROOT/.android-sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export ANDROID_USER_HOME="$ROOT/.android-home"

mkdir -p \
    "$HOME" \
    "$XDG_CACHE_HOME" \
    "$TMPDIR" \
    "$GRADLE_USER_HOME" \
    "$ANDROID_USER_HOME" \
    "$ROOT/.tools/bin" \
    "$ROOT/.python" \
    "$ROOT/.jdks" \
    "$ROOT/.gradle-project-cache/product"
```

## 5. 安装 Python 3.10 至 3.14

安装 `uv` 到项目目录：

```bash
export UV_INSTALL_DIR="$ROOT/.tools/bin"
export UV_NO_MODIFY_PATH=1
curl -LsSf https://astral.sh/uv/install.sh | sh

export PATH="$ROOT/.tools/bin:$PATH"
uv --version
```

安装 Chaquopy 17.0.0 支持的 Python 版本：

```bash
export UV_CACHE_DIR="$ROOT/.cache/uv"
export UV_PYTHON_INSTALL_DIR="$ROOT/.python"
export UV_PYTHON_BIN_DIR="$ROOT/.tools/bin"

uv python install 3.10 3.11 3.12 3.13 3.14
```

验证：

```bash
for version in 3.10 3.11 3.12 3.13 3.14; do
    "python$version" --version
done
```

创建构建虚拟环境并安装指定版本的 Cython：

```bash
uv venv --python 3.10 "$ROOT/.venv-build"
uv pip install \
    --python "$ROOT/.venv-build/bin/python" \
    -r "$ROOT/product/runtime/requirements-build.txt"

"$ROOT/.venv-build/bin/cython" --version
```

应输出：

```text
Cython version 3.0.11
```

## 6. 安装 JDK

Gradle 构建使用 JDK 11，host runtime 使用 JDK 8，Android SDK Manager 使用 JDK 17。

### JDK 8

```bash
mkdir -p "$ROOT/.jdks/jdk8"
curl -fL --retry 3 \
    https://api.adoptium.net/v3/binary/latest/8/ga/linux/x64/jdk/hotspot/normal/eclipse \
    -o "$TMPDIR/jdk8.tar.gz"
tar -xzf "$TMPDIR/jdk8.tar.gz" \
    --strip-components=1 \
    -C "$ROOT/.jdks/jdk8"
rm "$TMPDIR/jdk8.tar.gz"
```

### JDK 11

```bash
mkdir -p "$ROOT/.jdks/jdk11"
curl -fL --retry 3 \
    https://api.adoptium.net/v3/binary/latest/11/ga/linux/x64/jdk/hotspot/normal/eclipse \
    -o "$TMPDIR/jdk11.tar.gz"
tar -xzf "$TMPDIR/jdk11.tar.gz" \
    --strip-components=1 \
    -C "$ROOT/.jdks/jdk11"
rm "$TMPDIR/jdk11.tar.gz"
```

### JDK 17

```bash
mkdir -p "$ROOT/.jdks/jdk17"
curl -fL --retry 3 \
    https://api.adoptium.net/v3/binary/latest/17/ga/linux/x64/jdk/hotspot/normal/eclipse \
    -o "$TMPDIR/jdk17.tar.gz"
tar -xzf "$TMPDIR/jdk17.tar.gz" \
    --strip-components=1 \
    -C "$ROOT/.jdks/jdk17"
rm "$TMPDIR/jdk17.tar.gz"
```

验证：

```bash
"$ROOT/.jdks/jdk8/bin/java" -version
"$ROOT/.jdks/jdk11/bin/java" -version
"$ROOT/.jdks/jdk17/bin/java" -version
```

## 7. 安装 Android SDK、NDK 和 CMake

Chaquopy 17.0.0 需要：

| 组件 | 版本 |
|---|---|
| Android Platform | 36 |
| Android NDK | 27.3.13750724 |
| CMake | 3.22.1 |
| 最低 Android API | 24 |

下载 Android command-line tools：

```bash
mkdir -p "$ANDROID_HOME/cmdline-tools" "$TMPDIR/cmdline-tools"

curl -fL --retry 3 \
    https://dl.google.com/android/repository/commandlinetools-linux-13114758_latest.zip \
    -o "$TMPDIR/commandlinetools.zip"

unzip -q "$TMPDIR/commandlinetools.zip" \
    -d "$TMPDIR/cmdline-tools"

mv "$TMPDIR/cmdline-tools/cmdline-tools" \
    "$ANDROID_HOME/cmdline-tools/latest"

rm "$TMPDIR/commandlinetools.zip"
```

使用 JDK 17 运行 SDK Manager：

```bash
export JAVA_HOME="$ROOT/.jdks/jdk17"
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
export JAVA_TOOL_OPTIONS="-Djava.io.tmpdir=$TMPDIR"

 yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" \
    --sdk_root="$ANDROID_HOME" \
    --licenses >/dev/null

"$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" \
    --sdk_root="$ANDROID_HOME" \
    "platforms;android-36" \
    "cmake;3.22.1" \
    "ndk;27.3.13750724"
```

验证关键文件：

```bash
test -f "$ANDROID_HOME/platforms/android-36/android.jar"
test -x "$ANDROID_HOME/cmake/3.22.1/bin/cmake"
test -f "$ANDROID_HOME/ndk/27.3.13750724/build/cmake/android.toolchain.cmake"
```

## 8. 配置 Gradle 本地路径

创建 `product/local.properties`：

```bash
cat > "$ROOT/product/local.properties" <<EOF
sdk.dir=$ROOT/.android-sdk
chaquopy.java.home.8=$ROOT/.jdks/jdk8
chaquopy.java.home.11=$ROOT/.jdks/jdk11
chaquopy.java.home.17=$ROOT/.jdks/jdk17
EOF
```

## 9. 修正 target 解包临时目录

原始 `target/unpackage-target.sh` 将临时目录硬编码为 `/tmp`。为了保证所有写入均位于项目目录内，需要让它遵循 `TMPDIR`：

```bash
sed -i \
    's|tmp_dir="/tmp/unpackage-target-\$\$"|tmp_dir="${TMPDIR:-/tmp}/unpackage-target-\$\$"|' \
    "$ROOT/target/unpackage-target.sh"

sed -i \
    's|mkdir "$tmp_dir"|mkdir -p "$tmp_dir"|' \
    "$ROOT/target/unpackage-target.sh"
```

## 10. 准备 Android Python target

Chaquopy 官方 CI 使用预构建 Android Python target 作为底层输入，然后从源码编译 Chaquopy Gradle 插件、Java runtime 和 native runtime。

目标版本为：

```text
3.10.19-0
3.11.14-0
3.12.12-0
3.13.9-0
3.14.0-0
```

下载并解包：

```bash
cd "$ROOT"
mkdir -p "$ROOT/target/prefix"

for version in $(./target/list-versions.py --build); do
    target_dir="$ROOT/maven/com/chaquo/python/target/$version"
    ./target/download-target.sh "$target_dir"
    ./target/unpackage-target.sh "$target_dir" "$ROOT/target/prefix"
done
```

`download-target.sh` 要求目标版本目录不存在，因此这一步只适用于首次下载。重复构建时不需要再次执行。

验证：

```bash
test -f "$ROOT/target/prefix/arm64-v8a/include/python3.14/Python.h"
test -f "$ROOT/target/prefix/x86_64/include/python3.14/Python.h"
```

## 11. 执行 Release 构建

切换至 JDK 11，并确保 Cython 与多个 Python 解释器在 `PATH` 中：

```bash
cd "$ROOT/product"

export JAVA_HOME="$ROOT/.jdks/jdk11"
export PATH="$ROOT/.venv-build/bin:$ROOT/.tools/bin:$JAVA_HOME/bin:$PATH"
export JAVA_TOOL_OPTIONS="-Djava.io.tmpdir=$TMPDIR"

./gradlew \
    --no-daemon \
    --gradle-user-home "$GRADLE_USER_HOME" \
    --project-cache-dir "$ROOT/.gradle-project-cache/product" \
    publish \
    -PcmakeBuildType=Release
```

成功时末尾应显示：

```text
BUILD SUCCESSFUL
```

## 12. 验证构建产物

```bash
cd "$ROOT"

test -f \
    maven/com/chaquo/python/gradle/17.0.0/gradle-17.0.0.jar

test -f \
    maven/com/chaquo/python/runtime/chaquopy_java/17.0.0/chaquopy_java-17.0.0.jar

test -f \
    maven/com/chaquo/python/runtime/chaquopy/17.0.0/chaquopy-17.0.0-3.14-arm64-v8a.so

echo "关键产物校验通过"
```

列出所有主要产物：

```bash
find "$ROOT/maven/com/chaquo/python" \
    -path '*/17.0.0/*' \
    -type f \
    \( -name '*.jar' \
       -o -name '*.zip' \
       -o -name '*.so' \
       -o -name '*.pom' \
       -o -name '*.module' \) \
    -print | sort
```

查看空间占用：

```bash
du -sh \
    "$ROOT/maven" \
    "$ROOT/product/gradle-plugin/build" \
    "$ROOT/product/runtime/build"
```

本次验证构建的空间占用约为：

```text
139M  maven
9.0M  product/gradle-plugin/build
160M  product/runtime/build
```

## 13. 重新构建

工具链和 Android Python target 已准备完成后，重复构建只需重新设置环境变量，然后再次运行 Gradle：

```bash
cd /data/workspace/chaquopy
ROOT="$PWD"

export HOME="$ROOT/.home"
export XDG_CACHE_HOME="$ROOT/.cache"
export TMPDIR="$ROOT/.tmp"
export TMP="$ROOT/.tmp"
export TEMP="$ROOT/.tmp"
export GRADLE_USER_HOME="$ROOT/.gradle-user-home"
export ANDROID_HOME="$ROOT/.android-sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export ANDROID_USER_HOME="$ROOT/.android-home"
export JAVA_HOME="$ROOT/.jdks/jdk11"
export JAVA_TOOL_OPTIONS="-Djava.io.tmpdir=$TMPDIR"
export PATH="$ROOT/.venv-build/bin:$ROOT/.tools/bin:$JAVA_HOME/bin:$PATH"

cd "$ROOT/product"
./gradlew \
    --no-daemon \
    --gradle-user-home "$GRADLE_USER_HOME" \
    --project-cache-dir "$ROOT/.gradle-project-cache/product" \
    publish \
    -PcmakeBuildType=Release
```

## 14. 说明

本流程与 Chaquopy 仓库 `.github/workflows/ci.yml` 的 product 构建方式一致：

1. 下载官方 Android Python target；
2. 从源码构建 Chaquopy Gradle 插件；
3. 从源码编译 Java runtime；
4. 使用 NDK 和 CMake 从源码编译 Chaquopy native runtime；
5. 将所有产物发布至项目根目录的本地 Maven 仓库。

这里没有重新编译 CPython 本身。如果需要连 Android CPython target 也完全从源码构建，应改用 `target/python/build-and-package.sh`，其耗时和系统构建依赖会显著增加。
