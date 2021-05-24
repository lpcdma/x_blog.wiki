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
3. 三种 RPC 函数区别:
```
UFUNCTION(Server, Reliable, WithValidation) 客户端请求，服务端执行。
使用场景：涉及到数据安全的行为，比如：砍一刀扣血，扣血条件判定以及血量修改，都应该放在服务端执行。
UFUNCTION(Client, Reliable) 服务端请求，客户端执行，也可能是服务端执行（详细描述见下文）。NM_Standalone模式下，Client函数也会执行。
使用场景：只是表现相关，不涉及数据修改的行为，比如：装备升级，整备的属性修改发生在服务端，升级成功后的外观变化，服务端需要通知客户端替换武器 Mesh 和材质。
UFUNCTION(NetMulticast, Reliable) 服务端先执行，然后所有连接的客户端再执行。默认情况下只在服务端执行（详细描述见下文）。
使用场景：当前客户端做的表现也希望其他客户端也看到，比如：播放攻击动作，客户端A控制的角色A播放攻击动作，希望所有其他客户端也能看见角色A播放了攻击动作。
NetMulticast一般可以设置为 Unreliable ，表示如果网络不通畅，不重新发送 UDP 消息，比如上述装备升级，如果网络问题导致客户端未能更新装备外观，影响也不大，Unreliable 可以节省带宽。
UFUNCTION(Client, Unreliable) 并不表示是一定在客户端执行！！！也可能是服务端执行。官方文档： Since the server can own actors itself, a “Run on Owning Client” event may actually run on the server, despite its name.
官方文档：Multiplayer in Blueprints
https://docs.unrealengine.com/latest/INT/Gameplay/Networking/Blueprints/index.html
```
### 五. 发送过程
1. 
2. UNetConnection::FlushNet->UIpNetDriver::LowLevelSend
```
>	UE4Editor-Engine.dll!UNetConnection::SendRawBunch(FOutBunch & Bunch, bool InAllowMerge) Line 2448	C++
 	UE4Editor-Engine.dll!UChannel::SendRawBunch(FOutBunch * OutBunch, bool Merge) Line 1227	C++
 	UE4Editor-Engine.dll!UChannel::SendBunch(FOutBunch * Bunch, bool Merge) Line 1114	C++
 	UE4Editor-Engine.dll!UNetDriver::ProcessRemoteFunctionForChannel(UActorChannel * Ch, const FClassNetCache * ClassCache, const FFieldNetCache * FieldCache, UObject * TargetObj, UNetConnection * Connection, UFunction * Function, void * Parms, FOutParmRec * OutParms, FFrame * Stack, const bool IsServer, const UNetDriver::ERemoteFunctionSendPolicy SendPolicy) Line 2119	C++
 	UE4Editor-Engine.dll!UNetDriver::InternalProcessRemoteFunction(AActor * Actor, UObject * SubObject, UNetConnection * Connection, UFunction * Function, void * Parms, FOutParmRec * OutParms, FFrame * Stack, bool IsServer) Line 1874	C++
 	UE4Editor-Engine.dll!UNetDriver::ProcessRemoteFunction(AActor * Actor, UFunction * Function, void * Parameters, FOutParmRec * OutParms, FFrame * Stack, UObject * SubObject) Line 5442	C++
 	UE4Editor-Engine.dll!AActor::CallRemoteFunction(UFunction * Function, void * Parameters, FOutParmRec * OutParms, FFrame * Stack) Line 4110	C++
 	UE4Editor-CoreUObject.dll!UObject::ProcessEvent(UFunction * Function, void * Parms) Line 1796	C++
 	UE4Editor-Engine.dll!AActor::ProcessEvent(UFunction * Function, void * Parameters) Line 770	C++
 	UE4Editor-FPSGame.dll!AFPSCharacter::ServerFire(int x) Line 35	C++
 	UE4Editor-FPSGame.dll!AFPSCharacter::Fire() Line 72	C++
 	[Inline Frame] UE4Editor-Engine.dll!TBaseDelegate<TTypeWrapper<void>>::Execute() Line 586	C++
 	UE4Editor-Engine.dll!FInputActionUnifiedDelegate::Execute(const FKey Key) Line 252	C++
 	UE4Editor-Engine.dll!UPlayerInput::ProcessInputStack(const TArray<UInputComponent *,TSizedDefaultAllocator<32>> & InputComponentStack, const float DeltaTime, const bool bGamePaused) Line 1319	C++
 	UE4Editor-Engine.dll!APlayerController::ProcessPlayerInput(const float DeltaTime, const bool bGamePaused) Line 2477	C++
 	UE4Editor-Engine.dll!APlayerController::TickPlayerInput(const float DeltaSeconds, const bool bGamePaused) Line 4465	C++
 	UE4Editor-Engine.dll!APlayerController::PlayerTick(float DeltaTime) Line 2138	C++
 	UE4Editor-Engine.dll!APlayerController::TickActor(float DeltaSeconds, ELevelTick TickType, FActorTickFunction & ThisTickFunction) Line 4611	C++
 	UE4Editor-Engine.dll!FActorTickFunction::ExecuteTick(float DeltaTime, ELevelTick TickType, ENamedThreads::Type CurrentThread, const TRefCountPtr<FGraphEvent> & MyCompletionGraphEvent) Line 164	C++
 	UE4Editor-Engine.dll!FTickFunctionTask::DoTask(ENamedThreads::Type CurrentThread, const TRefCountPtr<FGraphEvent> & MyCompletionGraphEvent) Line 285	C++
 	UE4Editor-Engine.dll!TGraphTask<FTickFunctionTask>::ExecuteTask(TArray<FBaseGraphTask *,TSizedDefaultAllocator<32>> & NewTasks, ENamedThreads::Type CurrentThread) Line 847	C++
 	[Inline Frame] UE4Editor-Core.dll!FBaseGraphTask::Execute(TArray<FBaseGraphTask *,TSizedDefaultAllocator<32>> & CurrentThread, ENamedThreads::Type) Line 514	C++
 	UE4Editor-Core.dll!FNamedTaskThread::ProcessTasksNamedThread(int QueueIndex, bool bAllowStall) Line 686	C++
 	UE4Editor-Core.dll!FNamedTaskThread::ProcessTasksUntilQuit(int QueueIndex) Line 583	C++
 	[Inline Frame] UE4Editor-Core.dll!FTaskGraphImplementation::ProcessThreadUntilRequestReturn(ENamedThreads::Type CurrentThread) Line 1414	C++
 	UE4Editor-Core.dll!FTaskGraphImplementation::WaitUntilTasksComplete(const TArray<TRefCountPtr<FGraphEvent>,TInlineAllocator<4,TSizedDefaultAllocator<32>>> & Tasks, ENamedThreads::Type CurrentThreadIfKnown) Line 1464	C++
 	UE4Editor-Engine.dll!FTickTaskSequencer::ReleaseTickGroup(ETickingGroup WorldTickGroup, bool bBlockTillComplete) Line 557	C++
 	UE4Editor-Engine.dll!FTickTaskManager::RunTickGroup(ETickingGroup Group, bool bBlockTillComplete) Line 1518	C++
 	UE4Editor-Engine.dll!UWorld::RunTickGroup(ETickingGroup Group, bool bBlockTillComplete) Line 782	C++
 	UE4Editor-Engine.dll!UWorld::Tick(ELevelTick TickType, float DeltaSeconds) Line 1535	C++
 	UE4Editor-UnrealEd.dll!UEditorEngine::Tick(float DeltaSeconds, bool bIdleMode) Line 1638	C++
 	UE4Editor-UnrealEd.dll!UUnrealEdEngine::Tick(float DeltaSeconds, bool bIdleMode) Line 407	C++
 	UE4Editor.exe!FEngineLoop::Tick() Line 4257	C++
 	[Inline Frame] UE4Editor.exe!EngineTick() Line 62	C++
 	UE4Editor.exe!GuardedMain(const wchar_t * CmdLine, HINSTANCE__ * hInInstance, HINSTANCE__ * hPrevInstance, int nCmdShow) Line 173	C++
 	UE4Editor.exe!WinMain(HINSTANCE__ * hInInstance, HINSTANCE__ * hPrevInstance, char * __formal, int nCmdShow) Line 265	C++
 	[External Code]	

```