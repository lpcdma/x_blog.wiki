# Android 编译

BUILD_SHARED_LIBS动静态库开关
```
"D:\\Android\\Sdk\\cmake\\3.22.1\\bin\\cmake.exe" ^
  "-HC:\\Users\\john\\Desktop\\tmpdir\\capstone" ^
  "-DCMAKE_SYSTEM_NAME=Android" ^
  "-DCMAKE_EXPORT_COMPILE_COMMANDS=ON" ^
  "-DCMAKE_SYSTEM_VERSION=21" ^
  "-DANDROID_PLATFORM=android-21" ^
  "-DANDROID_ABI=arm64-v8a" ^
  "-DCMAKE_ANDROID_ARCH_ABI=arm64-v8a" ^
  "-DANDROID_NDK=D:\\Android\\android-ndk-r27-beta1" ^
  "-DCMAKE_ANDROID_NDK=D:\\Android\\android-ndk-r27-beta1" ^
  "-DCMAKE_TOOLCHAIN_FILE=D:\\Android\\android-ndk-r27-beta1\\build\\cmake\\android.toolchain.cmake" ^
  "-DCMAKE_MAKE_PROGRAM=D:\\Android\\Sdk\\cmake\\3.22.1\\bin\\ninja.exe" ^
  "-DCMAKE_CXX_FLAGS=-std=c++2a" ^
  "-DCMAKE_LIBRARY_OUTPUT_DIRECTORY=C:\\Users\\john\\Desktop\\tmpdir\\capstone\\build" ^
  "-DCMAKE_RUNTIME_OUTPUT_DIRECTORY=C:\\Users\\john\\Desktop\\tmpdir\\capstone\\build" ^
  "-DCMAKE_BUILD_TYPE=Debug" ^
  "-DCAPSTONE_ARCHITECTURE_DEFAULT=ON" ^
  "-DANDROID=1" ^
  "-DANDROID_STL=c++_static" ^
  "-DBUILD_SHARED_LIBS=OFF" ^
  "-BC:\\Users\\john\\Desktop\\tmpdir\\capstone\\build" ^
  -GNinja
```