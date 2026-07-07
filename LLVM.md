# Windows 编译 Android lldb-server 成功流程

本文记录在 Windows 平台从 `llvmorg-22.1.8` 源码成功编译 Android `arm64-v8a` 版本 `lldb-server` 的核心命令。

## 环境

- 源码目录：`C:\Users\john\Desktop\un4\llvm-project`
- LLVM 源码版本：`llvmorg-22.1.8`
- Android NDK：`D:\Android\android-ndk-r30-beta1`
- Android SDK：`D:\Android\Sdk`
- CMake：`D:\Android\Sdk\cmake\4.1.2`
- Ninja：`D:\Android\Sdk\cmake\4.1.2\bin\ninja.exe`
- Windows LLVM：`D:\LLVM`
- 目标 ABI：`arm64-v8a`
- Android API：`android-23`
- 目标三元组：`aarch64-linux-android`

## 编译思路

交叉编译 Android 版 `lldb-server` 时，`llvm-tblgen.exe`、`clang-tblgen.exe`、`lldb-tblgen.exe` 必须先在 Windows 宿主机上生成。

所以流程分为两步：

1. 编译 Windows 宿主工具 `tblgen`。
2. 使用 NDK toolchain 配置并编译 Android `lldb-server`。

## 1. 配置 Windows 宿主工具

在 `C:\Users\john\Desktop\un4\llvm-project` 目录执行：

```powershell
if (Test-Path 'build-host-tools') { Remove-Item -Recurse -Force 'build-host-tools' }

$args = @(
  '-S','llvm',
  '-B','build-host-tools',
  '-G','Ninja',
  '-DCMAKE_BUILD_TYPE=Release',
  '-DCMAKE_C_COMPILER=D:/LLVM/bin/clang-cl.exe',
  '-DCMAKE_CXX_COMPILER=D:/LLVM/bin/clang-cl.exe',
  '-DCMAKE_LINKER=D:/LLVM/bin/lld-link.exe',
  '-DCMAKE_AR=D:/LLVM/bin/llvm-lib.exe',
  '-DCMAKE_RC_COMPILER=D:/LLVM/bin/llvm-rc.exe',
  '-DCMAKE_MT=D:/LLVM/bin/llvm-mt.exe',
  '-DLLVM_ENABLE_PROJECTS=clang;lldb',
  '-DLLVM_TARGETS_TO_BUILD=AArch64',
  '-DLLVM_INCLUDE_TESTS=OFF',
  '-DLLVM_INCLUDE_EXAMPLES=OFF',
  '-DLLVM_INCLUDE_BENCHMARKS=OFF',
  '-DLLVM_INCLUDE_DOCS=OFF',
  '-DLLVM_ENABLE_ZLIB=OFF',
  '-DLLVM_ENABLE_ZSTD=OFF',
  '-DLLVM_DISABLE_ASSEMBLY_FILES=ON',
  '-DCMAKE_MAKE_PROGRAM=D:/Android/Sdk/cmake/4.1.2/bin/ninja.exe'
)

$p = Start-Process `
  -FilePath 'D:\Android\Sdk\cmake\4.1.2\bin\cmake.exe' `
  -ArgumentList $args `
  -WorkingDirectory 'C:\Users\john\Desktop\un4\llvm-project' `
  -RedirectStandardOutput 'configure-host.out.log' `
  -RedirectStandardError 'configure-host.err.log' `
  -PassThru

Set-Content 'configure-host.pid' $p.Id
```

## 2. 编译 Windows 宿主 tblgen 工具

```powershell
$args = @(
  '--build','build-host-tools',
  '--target','llvm-tblgen','clang-tblgen','lldb-tblgen',
  '-j','8'
)

$p = Start-Process `
  -FilePath 'D:\Android\Sdk\cmake\4.1.2\bin\cmake.exe' `
  -ArgumentList $args `
  -WorkingDirectory 'C:\Users\john\Desktop\un4\llvm-project' `
  -RedirectStandardOutput 'build-host-tools.out.log' `
  -RedirectStandardError 'build-host-tools.err.log' `
  -PassThru

Set-Content 'build-host-tools.pid' $p.Id
```

生成的宿主工具位于：

```text
build-host-tools\bin\llvm-tblgen.exe
build-host-tools\bin\clang-tblgen.exe
build-host-tools\bin\lldb-tblgen.exe
```

## 3. 配置 Android arm64-v8a 构建目录

```powershell
if (Test-Path 'build-android-lldb-server-arm64') { Remove-Item -Recurse -Force 'build-android-lldb-server-arm64' }

$args = @(
  '-S','llvm',
  '-B','build-android-lldb-server-arm64',
  '-G','Ninja',
  '-DCMAKE_TOOLCHAIN_FILE=D:/Android/android-ndk-r30-beta1/build/cmake/android.toolchain.cmake',
  '-DANDROID_ABI=arm64-v8a',
  '-DANDROID_PLATFORM=android-23',
  '-DANDROID_STL=c++_static',
  '-DCMAKE_BUILD_TYPE=Release',
  '-DLLVM_ENABLE_PROJECTS=clang;lldb',
  '-DLLVM_TARGETS_TO_BUILD=AArch64',
  '-DLLVM_HOST_TRIPLE=aarch64-linux-android',
  '-DLLVM_DEFAULT_TARGET_TRIPLE=aarch64-linux-android',
  '-DLLVM_TABLEGEN=C:/Users/john/Desktop/un4/llvm-project/build-host-tools/bin/llvm-tblgen.exe',
  '-DCLANG_TABLEGEN=C:/Users/john/Desktop/un4/llvm-project/build-host-tools/bin/clang-tblgen.exe',
  '-DLLDB_TABLEGEN=C:/Users/john/Desktop/un4/llvm-project/build-host-tools/bin/lldb-tblgen.exe',
  '-DLLVM_NATIVE_TOOL_DIR=C:/Users/john/Desktop/un4/llvm-project/build-host-tools/bin',
  '-DLLVM_INCLUDE_TESTS=OFF',
  '-DLLVM_INCLUDE_EXAMPLES=OFF',
  '-DLLVM_INCLUDE_BENCHMARKS=OFF',
  '-DLLVM_INCLUDE_DOCS=OFF',
  '-DLLVM_ENABLE_ZLIB=OFF',
  '-DLLVM_ENABLE_ZSTD=OFF',
  '-DLLVM_ENABLE_TERMINFO=OFF',
  '-DLLDB_ENABLE_PYTHON=OFF',
  '-DLLDB_ENABLE_LUA=OFF',
  '-DLLDB_ENABLE_CURSES=OFF',
  '-DLLDB_ENABLE_LIBEDIT=OFF',
  '-DLLDB_ENABLE_LZMA=OFF',
  '-DLLDB_ENABLE_LIBXML2=OFF',
  '-DLLDB_ENABLE_LZ4=OFF',
  '-DCMAKE_MAKE_PROGRAM=D:/Android/Sdk/cmake/4.1.2/bin/ninja.exe'
)

$p = Start-Process `
  -FilePath 'D:\Android\Sdk\cmake\4.1.2\bin\cmake.exe' `
  -ArgumentList $args `
  -WorkingDirectory 'C:\Users\john\Desktop\un4\llvm-project' `
  -RedirectStandardOutput 'configure-android-arm64.out.log' `
  -RedirectStandardError 'configure-android-arm64.err.log' `
  -PassThru

Set-Content 'configure-android-arm64.pid' $p.Id
```

## 4. 编译 Android lldb-server

使用低并发编译，最终成功完成：

```powershell
$args = @(
  '--build','build-android-lldb-server-arm64',
  '--target','lldb-server',
  '-j','1'
)

$p = Start-Process `
  -FilePath 'D:\Android\Sdk\cmake\4.1.2\bin\cmake.exe' `
  -ArgumentList $args `
  -WorkingDirectory 'C:\Users\john\Desktop\un4\llvm-project' `
  -RedirectStandardOutput 'build-android-arm64-lldb-server.out.log' `
  -RedirectStandardError 'build-android-arm64-lldb-server.err.log' `
  -PassThru

Set-Content 'build-android-arm64-lldb-server.pid' $p.Id
```

### LLDB Android
```
command alias cmd platform shell
platform select remote-android
platform connect connect://localhost:30333
cmd ps -A | grep cf 
platform process attach -p 

```
### LLVM

### lldb pyton laod pdb
```
# 无法单独加载pdb只能通过加载可执行文件和pdb同目录的方式加载
import sys
sys.path.append('C:\\Users\\john\\Downloads\\LLVM-19.1.0-Windows-X64\\lib\\site-packages')
import lldb

debugger = lldb.SBDebugger.Create()

target = debugger.CreateTarget("C:\\Users\\john\\Desktop\\un1\\lldb_test\\x64\\Debug\\lldb_test.exe")

module_count = target.GetNumModules()

print(module_count)

for i in range(module_count):
    module = target.GetModuleAtIndex(i)
    print(module.GetTypes().GetSize())
    person = module.FindFirstType("Person")

    print("Methods:")
    functions = person.GetNumberOfMemberFunctions()
    print(functions)
    for i in range(person.GetNumberOfMemberFunctions()):
        method = person.GetMemberFunctionAtIndex(i)
        print(f"Name: {method.GetName()}")
    print("Fields:")
    fields = person.GetNumberOfFields()
    print(fields)
    for i in range(person.GetNumberOfFields()):
        field = person.GetFieldAtIndex(i)
        print(dir(field))
        print(f"Name: {field.GetName()}, Offset: {field.GetOffsetInBytes()}")


```

### NDK Cmake
```
"D:\\Android\\Sdk\\cmake\\3.22.1\\bin\\cmake.exe" ^
  "-HD:\\tmp2\\mywork\\uam\\ue4ss\\RE-UE4SS_Droid" ^
  "-DCMAKE_SYSTEM_NAME=Android" ^
  "-DCMAKE_EXPORT_COMPILE_COMMANDS=ON" ^
  "-DCMAKE_SYSTEM_VERSION=21" ^
  "-DANDROID_PLATFORM=android-21" ^
  "-DANDROID_ABI=arm64-v8a" ^
  "-DCMAKE_ANDROID_ARCH_ABI=arm64-v8a" ^
  "-DANDROID_NDK=D:\\Android\\android-ndk-r25c" ^
  "-DCMAKE_ANDROID_NDK=D:\\Android\\android-ndk-r25c" ^
  "-DCMAKE_TOOLCHAIN_FILE=D:\\Android\\android-ndk-r25c\\build\\cmake\\android.toolchain.cmake" ^
  "-DCMAKE_MAKE_PROGRAM=D:\\Android\\Sdk\\cmake\\3.22.1\\bin\\ninja.exe" ^
  "-DCMAKE_CXX_FLAGS=-std=c++2a" ^
  "-DCMAKE_LIBRARY_OUTPUT_DIRECTORY=D:\\tmp2\\mywork\\uam\\ue4ss\\XBuild" ^
  "-DCMAKE_RUNTIME_OUTPUT_DIRECTORY=D:\\tmp2\\mywork\\uam\\ue4ss\\XBuild" ^
  "-DCMAKE_BUILD_TYPE=Debug" ^
  "-DRC_FORCE_ALL_STATIC_LIBS=" ^
  "-DCAPSTONE_ARCHITECTURE_DEFAULT=ON" ^
  "-DANDROID_LD=lld" ^
  "-DANDROID=1" ^
  "-DANDROID_STL=c++_static" ^
  "-BD:\\tmp2\\mywork\\uam\\ue4ss\\XBuild" ^
  -GNinja

```