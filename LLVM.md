### LLDB
```
/home/john/Android/Sdk/cmake/3.22.1/bin/cmake \
  -H/home/john/disk2/llvm-project/llvm \
  -DCMAKE_SYSTEM_NAME=Android \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
  -DCMAKE_SYSTEM_VERSION=21 \
  -DANDROID_PLATFORM=android-21 \
  -DANDROID_ABI=arm64-v8a \
  -DCMAKE_ANDROID_ARCH_ABI=arm64-v8a \
  -DANDROID_NDK=/home/john/Android/Sdk/ndk/27.0.11902837 \
  -DCMAKE_ANDROID_NDK=/home/john/Android/Sdk/ndk/27.0.11902837 \
  -DCMAKE_TOOLCHAIN_FILE=/home/john/Android/Sdk/ndk/27.0.11902837/build/cmake/android.toolchain.cmake \
  -DCMAKE_MAKE_PROGRAM=/home/john/Android/Sdk/cmake/3.22.1/bin/ninja \
  -DCMAKE_CXX_FLAGS=-std=c++2a \
  -DCMAKE_LIBRARY_OUTPUT_DIRECTORY=/home/john/disk2/buildAndroid \
  -DCMAKE_RUNTIME_OUTPUT_DIRECTORY=/home/john/disk2/buildAndroid \
  -DCMAKE_BUILD_TYPE=Debug \
  -DRC_FORCE_ALL_STATIC_LIBS= \
  -DCAPSTONE_ARCHITECTURE_DEFAULT=ON \
  -DANDROID_LD=lld \
  -DANDROID=1 \
  -DANDROID_STL=c++_static \
  -B/home/john/disk2/buildAndroid \
  -DLLVM_ENABLE_PROJECTS='clang;lldb' \
  -DANDROID_ALLOW_UNDEFINED_SYMBOLS=On \
  -DLLVM_ENABLE_ZLIB=FORCE_ON \
  -DCROSS_TOOLCHAIN_FLAGS_NATIVE='-DCMAKE_C_COMPILER=cc;-DCMAKE_CXX_COMPILER=c++' \
  -GNinja

//debug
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