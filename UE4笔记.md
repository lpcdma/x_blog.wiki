### 一. 源码安装
1. 官方文档https://github.com/EpicGames/UnrealEngine
2. 提升获取源码效率git clone --depth=1 git@github.com:EpicGames/UnrealEngine.git
3. 获得指定版本git clone --depth=1 git@github.com:EpicGames/UnrealEngine.git -b 4.24.2-release
### 二. 获得示例项目
1. 安装 Epic Games https://www.epicgames.com/store/en-US/download
2. Epic Games->虚幻引擎->学习
### 三. 打包Android
1. 使用CodeWorks一件配置<d>/Engine\Extras\AndroidWorks\Win64
2. 环境变量配置

    1). ANDROID_HOME(SDK路径),ANT_HOME(ant路径),NDK_ROOT,NDKROOT,JAVA_HOME,ANDROID_NDK_ROOT,GRADLE_HOME
    
    2). PATH配置
    ```
    F:\NVPACK\android-sdk-windows\extras\android\support;F:\NVPACK\android-sdk-windows\build-tools;F:\NVPACK\android-sdk-windows\platform-tools;F:\NVPACK\android-sdk-windows\tools;F:\NVPACK\gradle-4.1\bin;F:\NVPACK\apache-ant-1.8.2\bin;F:\NVPACK\jdk1.8.0_77\bin;
    ```
### 四. 
1. 窗口模式启动游戏```.\FPSGame.exe -log -windowed resx=800 resy=400```
2. 修改端口```-port=17777```
