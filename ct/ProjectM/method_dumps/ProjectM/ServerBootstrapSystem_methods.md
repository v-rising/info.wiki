Type: ServerBootstrapSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	ProjectM.ServerHostData get_ServerHostData()
		ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		return _ServerHostData



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.String get_PersistentIdentifier()
		return ""



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean get_ServerIsInitialized()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GameBootstrap, local3) //(Object x, Object y)

		if (boolean != False)

		    if (this._LoadingSuccessful != False)
		        ProjectM.GameDataManager _GameDataManager = this._GameDataManager

		        if (_GameDataManager.GameDataInitialized != False)
		            ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		            System.Boolean isWorldInitialized = _TerrainManager.IsWorldInitialized

		            if (isWorldInitialized != False)
		                System.Boolean _IsGameDataInitialized = this._IsGameDataInitialized
		                return _IsGameDataInitialized
		            endif
                    
		            ulong local10 = 0
		            return local10
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	ProjectM.GameBootstrap get_GameBootstrap()
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		return _GameBootstrap



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Collections.Generic.List`1<ProjectM.PrefabGUID> get_StartingItemSets()
		ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		System.Collections.Generic.List`1<ProjectM.PrefabGUID> startingItemSets = _ServerHostData.StartingItemSets
		return startingItemSets
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	Stunlock.Network.SimulationData get_SimulatedLatency()

		if (il2cppMethodInfo != 0)
		    ulong local1 = 0

		    if (local1 < local2)
		        local1 += local1
		        local1 += 1
		    endif
            
		    this. = 
		    return this
		    il2cppMethodInfo += il2cppMethodInfo
		     += constant5
		endif
        
		ulong local4 = 0
		this. = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		if (_NetServer != 0)
		    ulong local3 = 0

		    if (local3 < local4)
		        local3 += local3
		        local3 += 1
		    endif
            
		endif
        
		return
		value += value
		 += 328
		 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	Stunlock.Network.ServerTransportStats GetNetworkStats()
		Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		if (_NetServer != 0)
		    ulong local2 = 0

		    if (local2 < local3)
		        local2 += local2
		        local2 += 1
		    endif
            

		    Stunlock.Network.SimulationData simulatedLatency = _NetServer.SimulatedLatency
		    return simulatedLatency
		     += IServerNetworkLayer
		    simulatedLatency += constant5
		endif
        
		return constant9



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnCreate()
		this._SetupWorldState = 0

		Unity.Entities.World world = base.World

		ProjectM.GameDataManager existingSystem = world.GetExistingSystem<ProjectM.GameDataManager>()
		this._GameDataManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.KickBanSystem_Server existingSystem4 = world4.GetExistingSystem<ProjectM.KickBanSystem_Server>()
		this._KickBanSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.AdminAuthSystem existingSystem5 = world5.GetExistingSystem<ProjectM.AdminAuthSystem>()
		this._AdminAuthSystem = existingSystem5

		Unity.Entities.World world6 = base.World

		ProjectM.Network.PacketBookkeeperSystem existingSystem6 = world6.GetExistingSystem<ProjectM.Network.PacketBookkeeperSystem>()
		this._PacketBookkeeperSystem = existingSystem6

		Unity.Entities.World world7 = base.World

		Unity.Scenes.SceneSystem existingSystem7 = world7.GetExistingSystem<Unity.Scenes.SceneSystem>()
		this._SceneSystem = existingSystem7
		ProjectM.ServerDebugSettings serverDebugSettings = new ProjectM.ServerDebugSettings()

		serverDebugSettings..ctor()
		this._ServerDebugSettings = serverDebugSettings
		ProjectM.ServerDebugSettings _ServerDebugSettings = this._ServerDebugSettings
		ulong local26 = 0
		System.String localPath = ProjectM.ServerDebugSettings.LocalPath

		_ServerDebugSettings.LoadFromFile(localPath, local26) //(String filePath, Boolean logIfFileDoesntExist)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._EditorSpawnChunkAccessor = constant64

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._BalanceSettingsAccessor = constant66

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._WorldFrame = constant69

		Unity.Entities.World world8 = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.SceneLoadSystem existingSystem8 = world8.GetExistingSystem<ProjectM.SceneLoadSystem>()
		this._SceneLoadSystem = existingSystem8

		ProjectM.Auth.SteamPlatformSystem existingSystem9 = world8.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		this._SteamPlatformSystem = existingSystem9
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem
		ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate onAuthSessionResponseDelegate = new ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate()

		onAuthSessionResponseDelegate..ctor(this, {'OnAuthSessionResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_SteamPlatformSystem.add_OnAuthSessionResponse(onAuthSessionResponseDelegate) //(OnAuthSessionResponseDelegate value)

		_SteamPlatformSystem..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._InactiveEntitiesToEnable = constant69
		System.Int32 4 = 4

		_SteamPlatformSystem..ctor(1024, 4) //(Int32 initialCapacity, Allocator allocator)
		this._HailDataBuffer = constant69
		ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse> structList = new ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse>()

		structList..ctor(16) //(Int32 capacity)
		this._AuthSessionResponses = structList

		..ctor()
		this._LoadingDataBuffer = constant69

		..ctor()
		this._LoadingData = constant69
		this._LoadingData = 

		.Write({'10' (constant value of type System.Byte)}) //(Byte source)
		ProjectM.ServerBootstrapSystem/ServerClient[] local54 = new ProjectM.ServerBootstrapSystem/ServerClient[128]
		this._ApprovedUsersLookup = local54
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32>()

		dictionary..ctor(128) //(Int32 capacity)
		this._NetEndPointToApprovedUserIndex = dictionary
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32>()

		dictionary2..ctor(128) //(Int32 capacity)
		this._PlatformIdToApprovedUserIndex = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor(128) //(Int32 capacity)
		this._UserIndexToApprovedUserIndex = dictionary3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnDestroy()

		UnityEngine.Debug.Log("ServerBootstrapSystem.OnDestroy") //(Object message)
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem
		ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate onAuthSessionResponseDelegate = new ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate()

		onAuthSessionResponseDelegate..ctor(this, {'OnAuthSessionResponse' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_SteamPlatformSystem.remove_OnAuthSessionResponse(onAuthSessionResponseDelegate) //(OnAuthSessionResponseDelegate value)

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    .Dispose()
		endif
        
		Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		ulong local8 = 0

		if (_NetServer == 0)
            goto INSN_181E63087
        endif

		if (local8 >= local9)
            goto INSN_181E6306B
        endif
		local8 += local8
		local8 += 1

		INSN_181E6306B:
		  = local8.

		INSN_181E63087:
		this._NetServer = local8
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		ulong local14 = 0

		base..ctor()
		return
		local14 += local14
		local13 += constant32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnUpdate()

		if (this._NetServer != 0)

		    ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		    System.Int64 local2 = 8

		    if (this._NetServer == 0)

		        if (this._LoadingSuccessful != local2)
                    goto INSN_181E63CEA
                endif

		        System.Boolean successfulStartup = .SuccessfulStartup

		        if (successfulStartup != False)
                    goto INSN_181E63CE3
                endif

		        System.Boolean failed = .Failed

		        if (failed == False)
                    goto INSN_181E63CEA
                endif

		        if ( != 0)
                    goto INSN_181E63CEA
                endif
		        System.Int32 1 = 1

		        UnityEngine.Diagnostics.Utils.ForceCrash(1) //(ForcedCrashCategory crashCategory)

		        INSN_181E63CE3:
		        this._LoadingSuccessful = True

		        INSN_181E63CEA:

		        if (this._IsGameDataInitialized != False)
                    goto INSN_181E63D34
                endif

		        if ( != 4)
                    goto INSN_181E63D34
                endif
		        ProjectM.GameDataManager _GameDataManager = this._GameDataManager

		        if (_GameDataManager.GameDataInitialized == False)
                    goto INSN_181E63D34
                endif

		        this.OnGameDataInitialized()
		        this._IsGameDataInitialized = True

		        INSN_181E63D34:

		        this.UpdateLoadingData()

		        this.UpdateLatency()

		        this.HandleAuthSessionResponses()

		        this.UpdatePlatformData()
		        Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		        Unity.Core.TimeData time = base.Time
		        ulong local16 = 0

		        if (local16 >= local17)
                    goto INSN_181E63DBE
                endif
		        local16 += local16
		        local16 += 1

		        INSN_181E63DBE:
		          = local16.

		        this.NetworkEventLogging()

		        this.HandleCreateCharacterEventInternal()

		        System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		        if (boolean == False)
                    goto INSN_181E63F1E
                endif
		        ulong local24 = 0

		        ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		        if (serverHostSettings <= 0)
                    goto INSN_181E63E70
                endif

		        INSN_181E63E70:

		        ProjectM.DayNightCycle singleton2 = .GetSingleton<ProjectM.DayNightCycle>()
		        System.Single dayNightCycleStartTime = singleton2.DayNightCycleStartTime
		        System.Single morningMoodTransitionDurationBeforeSunrise = singleton2.MorningMoodTransitionDurationBeforeSunrise
		        System.Single morningShadowTransitionDurationBeforeSunrise = singleton2.MorningShadowTransitionDurationBeforeSunrise
		        System.Single durationBeforeSunDamageAfterSunrise = singleton2.DurationBeforeSunDamageAfterSunrise
		        System.Int32 bloodMoonFrequency_Min = singleton2.BloodMoonFrequency_Min
		        ProjectM.DayTimeSpan dayTimeSpan = singleton2.DayTimeSpan
		        System.Int32 ambientBiome = singleton2.AmbientBiome

		        System.Int32 int32 = ProjectM.DayNightCycleExtensions.TotalDays()

		        INSN_181E63F1E:
		        System.Int32 local39 = int32 + 1
		        this._ServerDiscoveryData.Data.InGameDay = local39

		        this.ReloadSettings()

		        this.UpdateMetrics()

		        this.UpdateActivityLevel()
		    endif
            
		    return
		    il2cppMethodInfo += il2cppMethodInfo
		     += 408
		     += 
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdateLoadingData()
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean serverIsInitialized = this.ServerIsInitialized

		if (serverIsInitialized == False)
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem

		    ProjectM.BootstrapUtility.GetSubsceneLoadInfo(_SceneSystem, local2, local2) //(SceneSystem sceneSystem, Int32& numOfLoaded, Int32& numOfRequested)
		    ProjectM.SceneLoadSystem _SceneLoadSystem = this._SceneLoadSystem

		    if (_SceneLoadSystem == 0)
		    else

		        System.Boolean isLoading = _SceneLoadSystem.IsLoading()
		    endif
            
		    this._LoadingData.m_bitLength = 8

		    .Serialize()
		else
		endif
        
		Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		System.Boolean serverIsInitialized2 = this.ServerIsInitialized

		if (local2 >= local15)
            goto INSN_181E6BC96
        endif
		local2 += local2
		local2 += 1

		INSN_181E6BC96:
		  = local2.
		return
		_NetServer += _NetServer
		local2 += 392
		local2 += constant17
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SetServerGameTag(System.String tag)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(tag) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Collections.Generic.List`1<System.String> _GameTags = this._GameTags

		    System.Boolean boolean = _GameTags.Contains(tag) //(T item)

		    if (boolean == False)
		        System.Collections.Generic.List`1<System.String> _GameTags2 = this._GameTags

		        _GameTags2.Add(tag) //(T item)
		        this._GameTagsModified = True
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void RemoveServerGameTag(System.String tag)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(tag) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Collections.Generic.List`1<System.String> _GameTags = this._GameTags

		    System.Boolean boolean = _GameTags.Contains(tag) //(T item)

		    if (boolean != False)
		        System.Collections.Generic.List`1<System.String> _GameTags2 = this._GameTags

		        System.Boolean boolean2 = _GameTags2.Remove(tag) //(T item)
		        this._GameTagsModified = True
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdatePlatformData()
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if (this._SetupWorldState == 3)
		    ulong local4 = 0

		    ProjectM.Auth.SteamPlatformSystem system = ProjectM.Auth.SteamPlatformSystem.GetSystem()

		    if (system != 0)

		        System.Boolean serverReady = system.ServerReady

		        if (serverReady != False)

		            Unity.Core.TimeData time = base.Time

		            if (serverReady > False)

		                if (this._GameTagsModified == local2)
		                endif
                        
		                System.Collections.Generic.List`1<System.String> _GameTags = this._GameTags

		                System.String string = System.String.Join(",", _GameTags) //(String separator, IEnumerable`1 values)
		                this._CachedGameTags = string
		                this._GameTagsModified = local2
		                System.String sessionGuidAsString = this.SessionGuidAsString
		                ulong local15 = 0

		                ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		                System.Boolean boolean = serverHostSettings.HasPassword()
		                ulong local19 = 0

		                ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		                System.Boolean listOnMasterServer = serverHostSettings2.ListOnMasterServer
		                ulong local22 = 0

		                ProjectM.ServerHostSettings serverHostSettings3 = ProjectM.SettingsManager.ServerHostSettings
		                System.String serverBranch = serverHostSettings3.ServerBranch
		                System.Collections.Generic.List`1<System.String> _GameTags2 = this._GameTags

		                System.Boolean boolean2 = _GameTags2.Contains("ded") //(T item)

		                system.SetServerData()
		                this._InitServerData = local2

		                Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		                ulong local30 = 0

		                .ScheduleTimeInitialize()

		                base.CompleteDependency()
		                Unity.Entities.EntityQuery <>UpdatePlatformData_LambdaJob0_entityQuery = this.<>UpdatePlatformData_LambdaJob0_entityQuery
		                Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		                Unity.Profiling.ProfilerMarker <>UpdatePlatformData_LambdaJob0_profilerMarker = this.<>UpdatePlatformData_LambdaJob0_profilerMarker

		                Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0>(local30, <>UpdatePlatformData_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		                Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local30) //(IntPtr markerPtr)

		                if (constant35 != 0)
                            goto INSN_181E6C9CC
                        endif

		                [instruction error - managed method being called is null]

		                Unity.Core.TimeData time2 = .Time
		            endif
                    
		            return
		            throw new System.NullReferenceException()

		            INSN_181E6C9CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void ReloadSettings()

		Unity.Core.TimeData time = base.Time

		System.Boolean boolean = System.IO.File.Exists("ReloadSettings") //(String path)

		if (boolean != False)

		    System.IO.File.Delete("ReloadSettings") //(String path)
		    ulong local7 = 0

		    ProjectM.SettingsManager.ReloadServerSettings()
		    ulong local8 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		    System.Int32 maxConnectedUsers = serverHostSettings.MaxConnectedUsers
		    this.MaxUsers = maxConnectedUsers
		    ulong local11 = 0

		    ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		    System.Int32 minFreeSlotsNeededForNewUsers = serverHostSettings2.MinFreeSlotsNeededForNewUsers
		    this.MinFreeSlotsNeededForNewUsers = minFreeSlotsNeededForNewUsers
		    System.Int32 maxUsers = this.MaxUsers
		    this._ServerDiscoveryData.Data.UsersConnectedMax = maxUsers
		    ulong local15 = 0

		    ProjectM.ServerHostSettings serverHostSettings3 = ProjectM.SettingsManager.ServerHostSettings

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		    this._ServerDiscoveryData.Data.ServerName = constant12
		      = fixedString512.
		    this._ServerDiscoveryData.Data.ServerName = 
		    System.Byte byte0014 = fixedString512.bytes.offset0016.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte0014
		    System.Byte byte00142 = fixedString512.bytes.offset0032.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00142
		    System.Byte byte00143 = fixedString512.bytes.offset0048.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00143
		    System.Byte byte00144 = fixedString512.bytes.offset0064.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00144
		    System.Byte byte00145 = fixedString512.bytes.offset0080.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00145
		    System.Byte byte00146 = fixedString512.bytes.offset0096.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00146

		    if (serverHostSettings3 == 0)
		    endif
            

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)

		    Unity.Core.TimeData time2 = .Time
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdateMetrics()
		ulong local2 = 0

		Unity.Core.TimeData time = base.Time
		ulong local7 = 0

		if (this != this._LastUpdatedMetricsSecond)
		    this._LastUpdatedMetricsSecond = this
		    System.UInt64 local9 = (System.UInt64) this / 40
		    local9 += local9
		endif
        

		ProjectM.ServerDebugViewData data = ProjectM.ServerDebugViewData.GetData(this) //(ComponentSystemBase systemBase)
		System.Int32 packetsSentPerSecond = data.PacketsSentPerSecond

		ProjectM.ServerDebugLogs data2 = ProjectM.ServerDebugLogs.GetData()
		ulong local19 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		ulong local22 = 0

		System.UInt32 tempAllocatorSize = UnityEngine.Profiling.Profiler.GetTempAllocatorSize()
		ulong local24 = 0

		System.Int64 monoHeapSizeLong = UnityEngine.Profiling.Profiler.GetMonoHeapSizeLong()
		ulong local26 = 0

		System.Int64 monoUsedSizeLong = UnityEngine.Profiling.Profiler.GetMonoUsedSizeLong()
		ulong local28 = 0

		System.Int64 totalAllocatedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalAllocatedMemoryLong()
		ulong local30 = 0

		System.Int64 totalReservedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalReservedMemoryLong()
		ulong local32 = 0

		System.Int64 totalUnusedReservedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalUnusedReservedMemoryLong()

		.SetValue(packetsSentPerSecond) //(Double value)
		 += 12

		.SetValue(packetsSentPerSecond) //(Double value)
		 += 24

		.SetValue(packetsSentPerSecond) //(Double value)

		.SetValue(packetsSentPerSecond) //(Double value)
		ulong local41 = 0
		 += 12

		.SetValue(local41) //(Double value)
		 += 24

		.Update()
		ulong local44 = 0
		System.Single local45 =  * 1000000
		 += 36

		.Record()
		 += 48

		.SetValue(local41) //(Double value)

		ProjectM.WorldFrame singleton = .GetSingleton()
		 += 60

		.SetValue(local41) //(Double value)
		 += 72

		.SetValue(local41) //(Double value)

		Unity.Entities.World world = base.World

		Unity.Core.TimeData time2 = world.Time
		 += 84

		.SetValue(local41) //(Double value)

		.SetValue(local41) //(Double value)
		 += 12

		.SetValue(local41) //(Double value)
		ulong local58 = 0
		 += 24

		.SetValue(local41) //(Double value)

		if (local7 == 0)
            goto INSN_181E6C238
        endif
		ulong local59 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		UnsafeEntityManagerUtility.GetArchetypeStats(entityManager, local59, local58, local44) //(EntityManager entityManager, Int32& archetypeCount, Int32& archetypeChunks, Int32& activeArchetypes)
		 += 36

		.SetValue(local41) //(Double value)
		 += 48

		.SetValue(local41) //(Double value)
		 += 60

		.SetValue(local41) //(Double value)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ArchetypeChunkUtilities.AnalyzeChunkFragmentation()
		 += 72

		.SetValue(local41) //(Double value)
		 += 84

		.SetValue(local41) //(Double value)

		INSN_181E6C238:

		.SetValue(local41) //(Double value)
		 += 12

		.SetValue(local41) //(Double value)
		 += 24

		.SetValue(local41) //(Double value)
		 += 36

		.SetValue(local41) //(Double value)
		 += 48

		.SetValue(local41) //(Double value)
		 += 60

		.SetValue(local41) //(Double value)
		 += 72

		.SetValue(local41) //(Double value)
		 += 84

		.SetValue(local41) //(Double value)
		 += 96

		.SetValue(local41) //(Double value)

		.SetValue(local41) //(Double value)
		 += 12

		.SetValue(local41) //(Double value)
		ulong local86 = 0

		.SetValue(local86) //(Double value)
		ulong local88 = 0
		 += 12

		.SetValue(local88) //(Double value)
		ulong local90 = 0
		 += 24

		.SetValue(local90) //(Double value)
		ulong local92 = 0
		 += 36

		.SetValue(local92) //(Double value)
		ulong local94 = 0
		 += 48

		.SetValue(local94) //(Double value)
		ulong local96 = 0
		 += 60

		.SetValue(local96) //(Double value)

		.SetValue(local96) //(Double value)
		 += 12

		.SetValue(local96) //(Double value)
		 += 24

		.SetValue(local96) //(Double value)
		 += 36

		.SetValue(local96) //(Double value)

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)
            goto INSN_181E6C5F9
        endif

		T singleton2 = .GetSingleton()

		System.Boolean isHardCore = .IsHardCore()
		System.Boolean local111 = isHardCore != False
		local111 += 1

		.SetValue(local96) //(Double value)
		 += 12

		.SetValue(local96) //(Double value)

		INSN_181E6C5F9:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void GetProfilerData(ProjectM.ServerBootstrapSystem/ProfilerData& profilerDataCached)
		ulong local2 = 0

		System.UInt32 tempAllocatorSize = UnityEngine.Profiling.Profiler.GetTempAllocatorSize()
		ulong local4 = 0
		profilerDataCached.TempAllocatorSize = tempAllocatorSize

		System.Int64 monoHeapSizeLong = UnityEngine.Profiling.Profiler.GetMonoHeapSizeLong()
		ulong local6 = 0
		profilerDataCached.MonoHeapSize = monoHeapSizeLong

		System.Int64 monoUsedSizeLong = UnityEngine.Profiling.Profiler.GetMonoUsedSizeLong()
		ulong local8 = 0
		profilerDataCached.MonoUsedSize = monoUsedSizeLong

		System.Int64 totalAllocatedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalAllocatedMemoryLong()
		ulong local10 = 0
		profilerDataCached.TotalAllocatedMemory = totalAllocatedMemoryLong

		System.Int64 totalReservedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalReservedMemoryLong()
		ulong local12 = 0
		profilerDataCached.TotalReservedMemory = totalReservedMemoryLong

		System.Int64 totalUnusedReservedMemoryLong = UnityEngine.Profiling.Profiler.GetTotalUnusedReservedMemoryLong()
		profilerDataCached.TotalUnusedReservedMemory = totalUnusedReservedMemoryLong
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnAuthSessionResponse(System.UInt64 platformId, ProjectM.Auth.AuthSessionResponseEnum response, ProjectM.Shared.UserContentFlags userContent)
		System.Int32 local4 = userContent.value__
		System.Int32 local5 = response.value__
		ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse> _AuthSessionResponses = this._AuthSessionResponses

		_AuthSessionResponses.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void HandleAuthSessionResponses()
		ulong local2 = 0
		System.Int32 7 = 7
		ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse> _AuthSessionResponses = this._AuthSessionResponses

		if (local2 < )
		    ProjectM.StructList`1<ProjectM.ServerBootstrapSystem/AuthSessionResponse> _AuthSessionResponses2 = this._AuthSessionResponses
		    T[] values = _AuthSessionResponses2.Values
		    local2 += 2
		    local2 += values
		    System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> _PlatformIdToApprovedUserIndex = this._PlatformIdToApprovedUserIndex

		    System.Boolean boolean = _PlatformIdToApprovedUserIndex.TryGetValue()

		    if (boolean != False)
		        ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		        System.Int32 length = _ApprovedUsersLookup.Length

		        if ( != 0)
		              = local2.

		            if (local2 == 0)
		                System.Int32 1 = 1
		                ProjectM.ServerBootstrapSystem/ServerClient local12 = _ApprovedUsersLookup[]

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		                if (boolean2 != False)
		                      = local2.

		                    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                    .SetComponentData<ProjectM.Network.User>()

		                    ProjectM.UserContentUtility.UpdateUserContent()
		                else

		                    System.String string = System.String.Format()

		                    UnityEngine.Debug.LogError(string) //(Object message)
		                    Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		                    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup
		                    ProjectM.ServerBootstrapSystem/ServerClient local33 = _ApprovedUsersLookup2[local2]
		                else
		                    ProjectM.ServerBootstrapSystem/ServerClient local37 = _ApprovedUsersLookup[local2]

		                    System.String string2 = System.String.Format("NetConnection '{0}' was disconnected. Reason: '{1}' PlatformId: {2}", local37, local38, local38) //(String format, Object arg0, Object arg1, Object arg2)

		                    UnityEngine.Debug.LogWarning(string2) //(Object message)
		                    Stunlock.Network.IServerNetworkLayer _NetServer2 = this._NetServer
		                    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup3 = this._ApprovedUsersLookup
		                    ProjectM.ServerBootstrapSystem/ServerClient local45 = _ApprovedUsersLookup3[local2]
		                else

		                    System.String string3 = System.String.Format()

		                    UnityEngine.Debug.LogError(string3) //(Object message)
		                else

		                    UnityEngine.Debug.LogException(local2) //(Exception exception)
		                    System.Int32 7 = 7
		                endif
                        
		                local2 += 1
		            endif
                    

		            _AuthSessionResponses.Clear()
		            return
		            throw new System.NullReferenceException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdateInGameDay()
		ulong local2 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)
		    ulong local4 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		    ProjectM.DayNightCycle singleton = .GetSingleton<ProjectM.DayNightCycle>()
		    System.Single dayNightCycleStartTime = singleton.DayNightCycleStartTime
		    System.Single morningMoodTransitionDurationBeforeSunrise = singleton.MorningMoodTransitionDurationBeforeSunrise
		    System.Single morningShadowTransitionDurationBeforeSunrise = singleton.MorningShadowTransitionDurationBeforeSunrise
		    System.Single durationBeforeSunDamageAfterSunrise = singleton.DurationBeforeSunDamageAfterSunrise
		    System.Int32 bloodMoonFrequency_Min = singleton.BloodMoonFrequency_Min
		    ProjectM.DayTimeSpan dayTimeSpan = singleton.DayTimeSpan
		    System.Int32 ambientBiome = singleton.AmbientBiome

		    System.Int32 int32 = ProjectM.DayNightCycleExtensions.TotalDays()
		endif
        
		System.Int32 1 = 1
		this._ServerDiscoveryData.Data.InGameDay = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdateActivityLevel()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 120 = 120
		ulong local5 = 0
		ulong local6 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		[instruction error - managed method being called is null]
		System.Int64 local9 = 0xFFFFFF9B6ACB2000
		utcNow += local9

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local12 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateActivityLevel_LambdaJob0_entityQuery = this.<>UpdateActivityLevel_LambdaJob0_entityQuery
		ulong local16 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateActivityLevel_LambdaJob0_profilerMarker = this.<>UpdateActivityLevel_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0>(local12, <>UpdateActivityLevel_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local22 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (constant30 != 0)
            goto INSN_181E6B7BF
        endif

		if (local22 == 0)
            goto INSN_181E6B490
        endif
		System.UInt32 local25 = local22 - 1

		INSN_181E6B490:

		.WriteToDisplayClass()
		ulong local27 = 0

		[instruction error - managed method being called is null]
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local30 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local33 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181E6B560
        endif
		 += 8

		INSN_181E6B560:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon>(local30, <>UpdateActivityLevel_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local25 += 1
		ulong local38 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local30) //(IntPtr markerPtr)

		if (constant45 != 0)
            goto INSN_181E6B7CA
        endif

		if (local25 == 0)
            goto INSN_181E6B5F3
        endif
		System.UInt32 local40 = local25 - 1
		local25 = local40
		if ( == 393) local25 = local40

		INSN_181E6B5F3:

		.WriteToDisplayClass()
		ulong local42 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local25 == 0)
            goto INSN_181E6B714
        endif

		[instruction error - managed method being called is null]
		System.Int32 120 = 120

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local48 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_181E6B691
        endif
		 += 8

		INSN_181E6B691:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant63 != 0)
            goto INSN_181E6B7D5
        endif

		.WriteToDisplayClass()

		INSN_181E6B714:

		if ( >= 18)
            goto INSN_181E6B72C
        endif

		if ( >= 30)
            goto INSN_181E6B72C
        endif
		System.Boolean local55 =  <= 5

		INSN_181E6B72C:
		System.Int64 local56 = 2
		ulong local57 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble

		if ( <= 5)
            goto INSN_181E6B751
        endif

		.SetServerGameTag("old") //(String tag)

		INSN_181E6B751:

		if (local56 != 1)
            goto INSN_181E6B77F
        endif

		.RemoveServerGameTag("sal_hi") //(String tag)

		INSN_181E6B77F:

		if (local56 != 2)
            goto INSN_181E6B7A8
        endif

		.RemoveServerGameTag("sal_mi") //(String tag)

		.SetServerGameTag("sal_hi") //(String tag)

		INSN_181E6B7A8:
		return

		INSN_181E6B7BF:

		INSN_181E6B7CA:

		INSN_181E6B7D5:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void NetworkEventLogging()
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Boolean logAllNetworkEvents = serverHostSettings.LogAllNetworkEvents
		ulong local7 = 0

		ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		System.Boolean logDebugEvents = serverHostSettings2.LogDebugEvents
		ulong local10 = 0

		ProjectM.ServerHostSettings serverHostSettings3 = ProjectM.SettingsManager.ServerHostSettings
		System.Boolean logAdminEvents = serverHostSettings3.LogAdminEvents

		if ( == local3)

		    if ( == local3)

		        if (logAdminEvents != False)
		        endif
                

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        System.Int32 96 = 96

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>NetworkEventLogging_entityQuery = this.<>NetworkEventLogging_entityQuery
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>NetworkEventLogging_profilerMarker = this.<>NetworkEventLogging_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging>()

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant22 != 0)
                    goto INSN_181E60416
                endif

		        .WriteToDisplayClass()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_181E60416:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void HandleCreateCharacterEventInternal()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_GameBootstrap, local6) //(Object x, Object y)

		if (boolean == False)
		    Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CreateCharacterEventInternal>()
		    local8[0] = componentType

		    [instruction error - managed method being called is null]

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		        SingletonAccessor`1<ProjectM.Terrain.EditorSpawnChunk> _EditorSpawnChunkAccessor = this._EditorSpawnChunkAccessor

		        System.Nullable`1<Unity.Mathematics.float3> customSpawnPosition = ProjectM.ServerBootstrapSystem.GetCustomSpawnPosition()
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		        Unity.Collections.NativeArray`1<ProjectM.CreateCharacterEventInternal> nativeArray2 = .ToComponentDataArray<ProjectM.CreateCharacterEventInternal>()

		        if (local3 < )
		            System.Int64 local25 = local3 * 56

		            Unity.Core.TimeData time = base.Time

		            if (local3 <= )

		                if ( == 0)

		                    ProjectM.Network.User component = .GetComponent<ProjectM.Network.User>()
		                    ProjectM.NetworkedEntity localCharacter = component.LocalCharacter

		                    Unity.Entities.EntityManager entityManager = base.EntityManager

		                    System.Boolean boolean2 = .Exists()

		                    if (boolean2 == False)

		                        System.Boolean boolean3 = this.TryGetCryptSpawn()

		                        if (boolean3 == False)

		                            System.Boolean boolean4 = this.TryGetWaypointSpawn()

		                            if (boolean4 == False)

		                                UnityEngine.Debug.LogWarning("Invalid/No SpawnLocationIcon! Could not find NetherCoffin mapping.") //(Object message)
		                            else

		                                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                                System.Boolean boolean5 = .HasComponent<ProjectM.CryptSelection>()

		                                if (boolean5 != False)

		                                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                                    ProjectM.CryptSelection componentData = .GetComponentData<ProjectM.CryptSelection>()

		                                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                                    .SetComponentData<ProjectM.CryptSelection>()
		                                else

		                                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                                    System.Boolean boolean6 = .HasComponent<ProjectM.CryptSelection>()

		                                    if (boolean6 != False)

		                                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                        ProjectM.CryptSelection componentData2 = .GetComponentData<ProjectM.CryptSelection>()

		                                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                        .SetComponentData<ProjectM.CryptSelection>()
		                                    endif
                                            
		                                    System.Int32 2 = 2

		                                    ..ctor(2) //(Allocator label)
		                                    ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		                                    ProjectM.PrefabGUID characterPrefabGuid = _ServerHostData.CharacterPrefabGuid

		                                    Unity.Entities.Entity item = .Item
		                                    ProjectM.ServerHostData _ServerHostData2 = this._ServerHostData
		                                    ProjectM.PrefabGUID pvPProtectionBuff = _ServerHostData2.PvPProtectionBuff

		                                    Unity.Entities.Entity entity = ProjectM.ServerBootstrapSystem.SpawnCharacter()

		                                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                                    [instruction error - managed method being called is null]

		                                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                    .DestroyEntity()
		                                    local3 += 1

		                                    .Dispose()

		                                    if (local3 != 0)
                                                goto INSN_181E5FC7F
                                            endif

		                                    if (local3 == 0)
                                                goto INSN_181E5FBD1
                                            endif
		                                    System.Int32 -1 = 4294967295
		                                endif
                                        
		                                local3 += 1
		                            else
		                                local3 += 1
		                            endif
                                    
		                            throw new System.MissingMethodException()

		                            if (local3 != 0)
                                        goto INSN_181E5FC8A
                                    endif

		                            if (local3 == 0)
                                        goto INSN_181E5FC28
                                    endif
		                            System.Int32 -1 = 4294967295

		                            if ( != 615)
                                        goto INSN_181E5FC28
                                    endif

		                            INSN_181E5FC28:
		                            throw new System.MissingMethodException()

		                            if (local3 != 0)
                                        goto INSN_181E5FC95
                                    endif
		                        endif
                                
		                        return
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()

		                        INSN_181E5FC7F:

		                        INSN_181E5FC8A:

		                        INSN_181E5FC95:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean TryGetCryptSpawn(ProjectM.Network.NetworkId networkId, Unity.Entities.Entity& coffinEntity)
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.ChunkObjectManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.ChunkObjectManager>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ulong local17 = 0

		[instruction error - managed method being called is null]
		coffinEntity.Index = networkIdMapAsync

		System.Boolean boolean = .TryGetValue(networkId, local4) //(TKey key, TValue& item)

		if (boolean != False)

		    System.Boolean boolean2 = base.HasComponent<Unity.Transforms.Translation>(local4) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		          = component.

		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> chunkPortalsAsync = .GetChunkPortalsAsync()

		        Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> netherSpawnPositionsAsync = .GetNetherSpawnPositionsAsync()

		        .Complete()

		        .Complete()

		        ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		        System.Boolean boolean3 = .TryGetValue(terrainChunk, local4) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            T item = .Item
		            System.Int32 2 = 2
		              = .
		              = .
		              = .

		            ..ctor(2) //(Allocator allocator)

		            System.Int32 length = .Length

		            if (length > 0)

		                T item2 = .Item
		                  = .
		                  = .
		                  = .
		                  = .

		                ProjectM.Terrain.TerrainChunk terrainChunk2 = ProjectM.Terrain.TerrainChunk.FromPosition()

		                [instruction error - managed method being called is null]

		                if (terrainChunk2 != 0)

		                    .Add()
		                endif
                        
		                local4 += 1

		                System.Int32 length2 = .Length
		            endif
                    

		            System.Int32 length3 = .Length

		            if (length3 <= 0)
                        goto INSN_181E6A03C
                    endif

		            System.Int32 length4 = .Length
		            ulong local42 = 0
		            System.Int32 local43 = length4 - 1

		            [instruction error - managed method being called is null]
		            local43 = length4

		            Unity.Entities.Entity item3 = .Item
		            coffinEntity.Index = item3
		            return True
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean TryGetWaypointSpawn(ProjectM.Network.NetworkId networkId, Unity.Entities.Entity user, Unity.Entities.Entity& coffinEntity)
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		ulong local12 = 0

		[instruction error - managed method being called is null]
		coffinEntity.Index = networkIdMapAsync

		System.Boolean boolean = .TryGetValue(networkId, local4) //(TKey key, TValue& item)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.MapIconTargetEntity>(entityManager, local4, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get(this) //(ComponentSystemBase systemBase)
		            System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked

		            ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()

		            System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		            if (isWaypointUnlocked != False)
		                coffinEntity.Index = 0
		                return True
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void BeginSetupServer(ProjectM.GameBootstrap gameBootstrap, ProjectM.ServerRuntimeSettings runtimeSettings)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Guid guid = System.Guid.NewGuid()
		this.SessionGuid = constant40

		System.String string = .ToString()
		this.SessionGuidAsString = string

		System.String string2 = .ToString()

		System.Boolean boolean = System.IO.Directory.Exists(string2) //(String path)

		if (boolean == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(string2) //(String path)
		endif
        

		System.String string3 = System.IO.Path.Combine(string2, "SessionId.json") //(String path1, String path2)
		System.String sessionGuidAsString = this.SessionGuidAsString

		System.IO.File.WriteAllText(string3, sessionGuidAsString) //(String path, String contents)
		this._SetupWorldState = 2
		this._GameBootstrap = gameBootstrap
		ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		ProjectM.ServerHostData serverHostData = _GameBootstrap.ServerHostData
		this._ServerHostData = serverHostData
		System.Int32 serverMaxConnectedUsers = serverHostData.ServerMaxConnectedUsers
		this.MaxUsers = serverMaxConnectedUsers
		System.Int32 serverMaxConnectedAdmins = serverHostData.ServerMaxConnectedAdmins
		this.MaxAdmins = serverMaxConnectedAdmins
		System.Int32 serverMinFreeSlotsNeededForNewUsers = serverHostData.ServerMinFreeSlotsNeededForNewUsers
		this.MinFreeSlotsNeededForNewUsers = serverMinFreeSlotsNeededForNewUsers
		System.Int64 local24 = 128
		local24 -= serverMaxConnectedAdmins
		System.Collections.Generic.Stack`1<System.Byte> stack = new System.Collections.Generic.Stack`1<System.Byte>()

		stack..ctor(local24) //(Int32 capacity)
		this._FreeApprovedUserIndexes = stack
		System.UInt32 local26 = local24 - 1
		System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedUserIndexes = this._FreeApprovedUserIndexes

		_FreeApprovedUserIndexes.Push(local26) //(T item)
		System.Int32 maxAdmins = this.MaxAdmins
		System.Collections.Generic.Stack`1<System.Byte> stack2 = new System.Collections.Generic.Stack`1<System.Byte>()

		stack2..ctor(maxAdmins) //(Int32 capacity)
		this._FreeApprovedAdminIndexes = stack2
		System.Int32 maxAdmins2 = this.MaxAdmins
		maxAdmins2 += local24

		.Push(maxAdmins2) //(T item)

		if (maxAdmins2 >= local24)
            goto INSN_181E5C170
        endif

		ProjectM.AiUtility.SetAiDebugEnabled()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		System.Int64 lastSecondReceivedBytes = this._DefaultNetworkData.LastSecondReceivedBytes
		_TerrainManager.InitializeTerrainFlags = lastSecondReceivedBytes
		ulong local35 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings
		System.Boolean local37 = gameDataSettings.ConversionMethod == local4
		ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		ProjectM.Terrain.WorldBehaviour terrainOwner = _GameBootstrap2.TerrainOwner

		Unity.Entities.World world = base.World

		ProjectM.LoadToTargetWorld loadToTargetWorldConfig = this.GetLoadToTargetWorldConfig()

		terrainOwner.SetupTerrain(world, loadToTargetWorldConfig, local37, local4) //(World world, LoadToTargetWorld loadToTargetWorld, Boolean loadViaSubScene, Boolean blockOnLoad)
		ProjectM.GameBootstrap _GameBootstrap3 = this._GameBootstrap

		Unity.Entities.World world2 = base.World

		_GameBootstrap3.SetupServerWorld()

		if (gameDataSettings.ConversionMethod == local4)
            goto INSN_181E5C301
        endif
		ProjectM.GameBootstrap _GameBootstrap4 = this._GameBootstrap
		ulong local50 = 0

		ProjectM.GameDataBootstrap gameDataBootstrap = _GameBootstrap4.GetGameDataBootstrap(local50) //(Boolean displayDialogOnError)
		ProjectM.GameBootstrap _GameBootstrap5 = this._GameBootstrap
		Unity.Entities.World _PrefabConversionWorld = _GameBootstrap5._PrefabConversionWorld

		Unity.Entities.World world3 = base.World
		ulong local56 = 0

		gameDataBootstrap.CopyConvertedPrefabsIntoTargetWorld(_PrefabConversionWorld, world3, local56) //(World prefabConversionWorld, World targetWorld, Nullable`1 simulatedLoadToWorld)

		INSN_181E5C301:

		if ( == local4)
            goto INSN_181E5C371
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local59 = 1
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.QuickStartup>()
		local60[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local60) //(ComponentType[] types)

		INSN_181E5C371:
		Stunlock.Network.ServerDataReceivedDelegate serverDataReceivedDelegate = new Stunlock.Network.ServerDataReceivedDelegate()

		serverDataReceivedDelegate..ctor(this, {'OnDataReceivedServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ServerUserConnectedDelegate serverUserConnectedDelegate = new Stunlock.Network.ServerUserConnectedDelegate()

		serverUserConnectedDelegate..ctor(this, {'OnUserConnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ServerUserDisconnectedDelegate serverUserDisconnectedDelegate = new Stunlock.Network.ServerUserDisconnectedDelegate()

		serverUserDisconnectedDelegate..ctor(this, {'OnUserDisconnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ServerConnectionApproval serverConnectionApproval = new Stunlock.Network.ServerConnectionApproval()

		serverConnectionApproval..ctor(this, {'OnConnectionApproval' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GameBootstrap _GameBootstrap6 = this._GameBootstrap
		ProjectM.EditorSettings EditorSettings = _GameBootstrap6.<EditorSettings>k__BackingField
		System.Single local74 =  / 1000
		System.Single local75 =  / 1000
		System.String empty = System.String.Empty

		Steamworks.SteamIPAddress_t publicIP = Steamworks.SteamGameServer.GetPublicIP()
		Steamworks.ESteamIPType m_eType = publicIP.m_eType

		System.String string4 = .ToString()
		ulong local83 = 0

		ProjectM.EditorSettings editorSettings = ProjectM.SettingsManager.EditorSettings

		if (editorSettings.UseLidgrenNetwork == False)
            goto INSN_181E5C9F9
        endif
		ulong local85 = 0
		System.IntPtr invoke_impl = serverConnectionApproval.invoke_impl

		System.Boolean boolean2 = System.Net.IPAddress.TryParse()

		if (boolean2 != False)
            goto INSN_181E5C5E5
        endif

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_181E5C980
        endif

		INSN_181E5C5E5:
		ulong local90 = 0

		ProjectM.EditorSettings editorSettings2 = ProjectM.SettingsManager.EditorSettings

		if (editorSettings2.UseLidgrenNetwork != False)
            goto INSN_181E5C670
        endif
		  = editorSettings2.
		Stunlock.Network.Steam.ServerSteamTransportLayer serverSteamTransportLayer = new Stunlock.Network.Steam.ServerSteamTransportLayer()

		serverSteamTransportLayer..ctor()

		INSN_181E5C670:
		Stunlock.Network.Lidgren.LidgrenServer lidgrenServer = new Stunlock.Network.Lidgren.LidgrenServer()

		lidgrenServer..ctor()
		Stunlock.Network.ServerNetworkLayer serverNetworkLayer = new Stunlock.Network.ServerNetworkLayer()

		serverNetworkLayer..ctor()
		serverNetworkLayer. = serverNetworkLayer
		ulong local105 = 0

		ProjectM.LogCatcher.ServerStarted()

		System.Boolean isLocalServer = local105.IsLocalServer

		if (isLocalServer == False)
            goto INSN_181E5C7A8
        endif
		  = .

		System.IO.FileStream fileStream = System.IO.File.Create()

		INSN_181E5C7A8:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.Entity entity2 = .CreateEntity()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RelicType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> dynamicBuffer = .AddBuffer<ProjectM.RelicDropped>()

		.ResizeUninitialized(int32) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.RelicDropped>()
		return

		UnityEngine.Debug.LogException()
		ulong local127 = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void Shutdown()
		Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		ulong local2 = 0

		if (_NetServer != 0)

		    if (local2 < local3)
		        local2 += local2
		        local2 += 1
		    endif
            
		endif
        
		ulong local6 = 0
		this._NetServer = local2
		local6 += local6
		 += 424
		 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void FinalizeSetupServer()
		ulong local2 = 0
		ulong local5 = 0

		if (this._SetupWorldState == 2)
		    this._SetupWorldState = 3

		    Unity.Entities.World world = base.World

		    Unity.Scenes.SceneSystemGroup existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()

		    Unity.Entities.World world2 = base.World

		    ProjectM.GameDataSubSceneSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSubSceneSystem>()

		    Unity.Entities.World world3 = base.World

		    ProjectM.SceneLoadSystem existingSystem3 = world3.GetExistingSystem<ProjectM.SceneLoadSystem>()

		    ProjectM.LoadToTargetWorld loadToTargetWorldConfig = this.GetLoadToTargetWorldConfig()
		    ulong local18 = 0

		    ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		    if (gameDataSettings.ConversionMethod == local5)
		        ProjectM.GameBootstrap _GameBootstrap = this._GameBootstrap
		        ulong local22 = 0

		        ProjectM.GameDataBootstrap gameDataBootstrap = _GameBootstrap.GetGameDataBootstrap(local22) //(Boolean displayDialogOnError)
		        System.Collections.Generic.List`1<Unity.Scenes.SubScene> gameDataSubScenes = gameDataBootstrap.GameDataSubScenes

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)

		            existingSystem2.LoadGameDataSubSceneAsync()
		        endif
                
		        local5 += 1

		        .Dispose()

		        if (local5 != 0)
                    goto INSN_181E5E6D8
                endif

		        if (local5 == 0)
                    goto INSN_181E5E202
                endif
		        System.Int32 -1 = 4294967295
		    else
		    endif
            
		    ProjectM.GameBootstrap _GameBootstrap2 = this._GameBootstrap
		    Unity.Scenes.SubScene worldMapSubscene = _GameBootstrap2.WorldMapSubscene
		    ulong local33 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(worldMapSubscene, local33) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181E5E2B4
            endif
		    ProjectM.GameBootstrap _GameBootstrap3 = this._GameBootstrap

		    Unity.Entities.Entity entity = existingSystem3.LoadSceneAsync()

		    INSN_181E5E2B4:

		    existingSystem.Update()

		    existingSystem3.Update()

		    UnityEngine.Debug.Log("[Steam] FinalizeSetupServer - Setting Tags") //(Object message)

		    System.Boolean boolean3 = base.HasSingleton<ProjectM.ServerGameBalanceSettings>()

		    if (boolean3 == False)
                goto INSN_181E5E455
            endif

		    ProjectM.ServerGameBalanceSettings singleton = .GetSingleton<ProjectM.ServerGameBalanceSettings>()

		    System.String string = singleton.ToString()
		    local45 = singleton

		    System.String string2 = string.ToLower()

		    this.SetServerGameTag(string2) //(String tag)

		    System.String string3 = System.String.Format()

		    this.SetServerGameTag(string3) //(String tag)

		    System.Boolean isHardCore = .IsHardCore()

		    if (isHardCore == False)
                goto INSN_181E5E433
            endif

		    this.SetServerGameTag("hc") //(String tag)

		    INSN_181E5E433:

		    INSN_181E5E455:
		    ulong local57 = 0

		    System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()
		    ulong local59 = 0

		    System.Boolean boolean4 = ProjectM.Shared.CommandLineUtils.TryGetParameterUInt(commandLineArgs, "-parentPID", local5, local59) //(String[] commandLineArgs, String parameterName, UInt32& parameterValue, UInt32 defaultValue)

		    if (boolean4 == False)
                goto INSN_181E5E493
            endif

		    this.RemoveServerGameTag("ded") //(String tag)

		    INSN_181E5E493:

		    this.SetServerGameTag("ded") //(String tag)

		    Unity.Entities.World world4 = base.World

		    ProjectM.ServerGameSettingsSystem existingSystem4 = world4.GetExistingSystem<ProjectM.ServerGameSettingsSystem>()
		    ProjectM.ServerGameSettings _Settings = existingSystem4._Settings

		    System.Object object = _Settings.Clone()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != ServerGameSettings)
                goto INSN_181E5E516
            endif

		    INSN_181E5E516:
		    ulong local69 = 0

		    if (object == 0)
                goto INSN_181E5E717
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != ServerGameSettings)
                goto INSN_181E5E54B
            endif

		    INSN_181E5E54B:
		    ulong local71 = 0

		    if (object == 0)
                goto INSN_181E5E70F
            endif

		    System.String string4 = object.ToTemplateHash()

		    System.String string5 = System.String.Concat("Server Settings hash: ", string4) //(String str0, String str1)

		    UnityEngine.Debug.Log(string5) //(Object message)
		    ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		    System.Collections.Generic.List`1<System.String> settingPresetHashes = _ServerHostData.SettingPresetHashes

		    System.Boolean boolean5 = settingPresetHashes.Contains(string4) //(T item)

		    if (boolean5 == False)
                goto INSN_181E5E617
            endif

		    this.SetServerGameTag("std") //(String tag)

		    UnityEngine.Debug.Log("Server Settings Hash was matching a preset! Setting Standard setting tag") //(Object message)

		    INSN_181E5E617:

		    System.String string6 = System.String.Format("Size of ServerSettings: {0}", local83) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string6) //(Object message)

		    UnityEngine.Debug.Log("Server Setup Complete") //(Object message)

		    if (local5 != 0)
                goto INSN_181E5E757
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181E5E6D8:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E5E70F:

		INSN_181E5E717:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E5E757:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	ProjectM.LoadToTargetWorld GetLoadToTargetWorldConfig()
		ulong local2 = 0
		ulong local5 = 0

		Unity.Entities.World world = base.World

		Unity.Entities.EntityManager entityManager = world.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		T singleton = .GetSingleton()
		System.Int32 8 = 8
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (world == 0)
		      = .

		    System.Boolean boolean = .HadLoadFile()

		    .Dispose()

		    if (local13 != 0)
                goto INSN_181E5EDAE
            endif
		    return local13
		    throw new System.NullReferenceException()

		    INSN_181E5EDAE:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnGameDataInitialized()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		ProjectM.PrefabGUID serverDebugViewData = _ServerHostData.ServerDebugViewData

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.Entity entity = .Instantiate(item) //(Entity srcEntity)

		Unity.Entities.World world = base.World

		Unity.Entities.EntityManager entityManager2 = world.EntityManager

		ProjectM.ServerDebugViewData componentData = .GetComponentData<ProjectM.ServerDebugViewData>()
		System.Int32 entitiesEnabled = componentData.EntitiesEnabled
		System.Double networkStatsTime = componentData.NetworkStatsTime
		System.Int32 messagesMaxBytesSentPerSecond = componentData.MessagesMaxBytesSentPerSecond
		System.Int32 packetsSentPerSecond = componentData.PacketsSentPerSecond

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.SetComponentData<ProjectM.ServerDebugViewData>()
		ProjectM.ServerHostData _ServerHostData2 = this._ServerHostData
		ProjectM.PrefabGUID serverDebugLogs = _ServerHostData2.ServerDebugLogs

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.Entity entity2 = .Instantiate(item2) //(Entity srcEntity)

		Unity.Entities.World world2 = base.World

		Unity.Entities.EntityManager entityManager5 = world2.EntityManager

		ProjectM.ServerDebugLogs componentData2 = .GetComponentData<ProjectM.ServerDebugLogs>()

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		.SetComponentData<ProjectM.ServerDebugLogs>()

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		System.Int32 8 = 8
		  = singleton.
		System.Byte byte0010 = singleton.SaveDirectoryPath.bytes.offset0096.byte0010

		if (world2 == 0)
		    ulong local50 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		    this._ServerDiscoveryData.Data.ServerName = constant53
		      = fixedString512.
		    this._ServerDiscoveryData.Data.ServerName = byte0010
		    System.Byte byte0014 = fixedString512.bytes.offset0016.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte0014
		    System.Byte byte00142 = fixedString512.bytes.offset0032.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00142
		    System.Byte byte00143 = fixedString512.bytes.offset0048.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00143
		    System.Byte byte00144 = fixedString512.bytes.offset0064.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00144
		    System.Byte byte00145 = fixedString512.bytes.offset0080.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00145
		    System.Byte byte00146 = fixedString512.bytes.offset0096.byte0014
		    this._ServerDiscoveryData.Data.ServerName = byte00146

		    if (serverHostSettings != 0)
                goto INSN_181E635A0
            endif
		    System.Int32 maxUsers = this.MaxUsers
		    this._ServerDiscoveryData.Data.UsersConnectedMax = maxUsers
		    ulong local63 = 0

		    System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()
		    this._ServerDiscoveryData.Data = networkVersion
		    this._ServerDiscoveryData.Data.InGameDay = local5

		    System.Boolean boolean = .HadLoadFile()

		    if (boolean != False)
                goto INSN_181E637FA
            endif
		    ProjectM.ServerHostData _ServerHostData3 = this._ServerHostData
		    ProjectM.PrefabGUID neutralTeamPrefabGuid = _ServerHostData3.NeutralTeamPrefabGuid

		    Unity.Entities.Entity item3 = .Item

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    Unity.Entities.Entity entity3 = .Instantiate(item3) //(Entity srcEntity)
		    ProjectM.ServerHostData _ServerHostData4 = this._ServerHostData
		    ProjectM.PrefabGUID unitTeamPrefabGuid = _ServerHostData4.UnitTeamPrefabGuid

		    Unity.Entities.Entity item4 = .Item

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    Unity.Entities.Entity entity4 = .Instantiate(item4) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		    ProjectM.ServerHostData _ServerHostData5 = this._ServerHostData
		    ProjectM.PrefabGUID dayCyclePrefabGuid = _ServerHostData5.DayCyclePrefabGuid

		    Unity.Entities.Entity item5 = .Item

		    Unity.Entities.Entity entity5 = .Instantiate(item5) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager
		    ProjectM.ServerHostData _ServerHostData6 = this._ServerHostData
		    ProjectM.PrefabGUID serverTimePrefabGuid = _ServerHostData6.ServerTimePrefabGuid

		    Unity.Entities.Entity item6 = .Item

		    Unity.Entities.Entity entity6 = .Instantiate(item6) //(Entity srcEntity)
		    ulong local95 = 0

		    ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		    ulong local97 = 0
		     += local95
		    System.UInt64 local99 = (System.UInt64) local95 / 30
		    local99 += local99

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    .SetComponentData<ProjectM.ServerTime>(entity6, local97) //(Entity entity, T componentData)

		    INSN_181E637FA:
		    ProjectM.ServerHostData _ServerHostData7 = this._ServerHostData
		    ProjectM.PrefabGUID serverDebugSettings = _ServerHostData7.ServerDebugSettings

		    Unity.Entities.Entity item7 = .Item

		    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		    Unity.Entities.Entity entity7 = .Instantiate(item7) //(Entity srcEntity)

		    Unity.Entities.World world3 = base.World

		    Unity.Entities.EntityManager entityManager13 = world3.EntityManager

		    ProjectM.SyncedServerDebugSettings componentData3 = .GetComponentData<ProjectM.SyncedServerDebugSettings>()
		    System.Boolean allWaypointsUnlocked = componentData3.AllWaypointsUnlocked
		    System.Boolean everyoneIsAdmin = componentData3.EveryoneIsAdmin
		    System.Boolean _Initialized = componentData3._Initialized
		    System.Boolean local118 =  == local5

		    .Initialize()

		    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		    .SetComponentData<ProjectM.SyncedServerDebugSettings>()
		    ProjectM.ServerHostData _ServerHostData8 = this._ServerHostData
		    ProjectM.PrefabGUID timeScalePrefabGuid = _ServerHostData8.TimeScalePrefabGuid

		    Unity.Entities.Entity item8 = .Item

		    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		    Unity.Entities.Entity entity8 = .Instantiate(item8) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager16 = base.EntityManager
		    ProjectM.ServerHostData _ServerHostData9 = this._ServerHostData
		    ProjectM.PrefabGUID castleBuffsSettingsPrefab = _ServerHostData9.CastleBuffsSettingsPrefab

		    Unity.Entities.Entity item9 = .Item

		    Unity.Entities.Entity entity9 = .Instantiate(item9) //(Entity srcEntity)
		    ulong local135 = 0

		    ProjectM.ServerGameSettings serverGameSettings = ProjectM.SettingsManager.ServerGameSettings

		    if (serverGameSettings.DisableDisconnectedDeadEnabled != local5)
                goto INSN_181E63B36
            endif

		    Unity.Entities.EntityManager entityManager17 = base.EntityManager

		    .Clear()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local141 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnGameDataInitialized_LambdaJob0_entityQuery = this.<>OnGameDataInitialized_LambdaJob0_entityQuery
		    ulong local145 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_181E63A9E
            endif
		     += 8

		    INSN_181E63A9E:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnGameDataInitialized_LambdaJob0_profilerMarker = this.<>OnGameDataInitialized_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0>(local141, <>OnGameDataInitialized_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local141) //(IntPtr markerPtr)

		    if (constant117 != 0)
                goto INSN_181E63B69
            endif

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager18 = .EntityManager

		    ProjectM.ServerBootstrapSystem.RemoveDisableFromEntities()

		    INSN_181E63B36:
		    return
		    throw new System.NullReferenceException()

		    INSN_181E63B69:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void UpdateLatency()
		System.Int32 104 = 104
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Latency> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.Latency>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Controller>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateLatency_LambdaJob0_entityQuery = this.<>UpdateLatency_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateLatency_LambdaJob0_profilerMarker = this.<>UpdateLatency_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant27 == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnConnectionApproval(Stunlock.Network.NetBufferIn& netBufferIn, Stunlock.Network.NetConnectionId netConnectionId)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean serverIsInitialized = this.ServerIsInitialized

		if (serverIsInitialized != False)

		    System.Boolean boolean = ProjectM.HailMessageStruct_Client.Deserialize(netBufferIn, local4) //(NetBufferIn& netBufferIn, HailMessageStruct_Client& hailData)

		    if (boolean != False)
		        ProjectM.ServerDebugSettings _ServerDebugSettings = this._ServerDebugSettings

		        if (_ServerDebugSettings.SkipNetworkVersionCheck == local5)
		            ulong local13 = 0

		            System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()

		            if (local4 != networkVersion)

		                System.String string = System.String.Format("NetConnection '{0}' connection was denied. Reason: 'Incorrect version: {1}. Server version: {2}'", netConnectionId, local15, local15) //(String format, Object arg0, Object arg1, Object arg2)

		                UnityEngine.Debug.LogWarning(string) //(Object message)

		                System.String string2 = .Serialize()
		                Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		            else
		                ulong local23 = 0

		                ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		                System.Boolean boolean2 = serverHostSettings.HasPassword()

		                if (boolean2 != False)
		                    ulong local27 = 0

		                    ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		                    System.String password = serverHostSettings2.Password
		                    System.Int32 2 = 2

		                    System.Boolean boolean3 = password.Equals(local4, 2) //(String value, StringComparison comparisonType)

		                    if (boolean3 == False)
		                        System.Int64 local32 = 4
		                        System.Object[] local33 = new System.Object[4]
		                        local33[0] = netConnectionId
		                        local33[1] = "Incorrect Password!"
		                        local33[2] = local34
		                        local33[3] = local35

		                        System.String string3 = System.String.Format("NetConnection '{0}' connection was denied. Message: '{1}' Version: {2} PlatformId: {3}", local33) //(String format, Object[] args)

		                        UnityEngine.Debug.Log(string3) //(Object message)
		                        Stunlock.Network.IServerNetworkLayer _NetServer2 = this._NetServer
		                    else

		                        if (local4 == 0)

		                            System.String string4 = System.String.Format("NetConnection '{0}' connection was denied because of null ticket. Version: {1} PlatformId: {2}", netConnectionId, local43, local44) //(String format, Object arg0, Object arg1, Object arg2)

		                            UnityEngine.Debug.Log(string4) //(Object message)
		                            Stunlock.Network.IServerNetworkLayer _NetServer3 = this._NetServer
		                        endif
                                
		                        ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem
		                          = local4.

		                        Steamworks.EBeginAuthSessionResult eBeginAuthSessionResult = _SteamPlatformSystem.BeginAuthSession()

		                        if (eBeginAuthSessionResult == 0)
                                    goto INSN_181E60B5A
                                endif

		                        System.String string5 = eBeginAuthSessionResult.ToString()
		                        local54 = eBeginAuthSessionResult
		                        System.Int64 local55 = 4
		                        System.Object[] local56 = new System.Object[4]
		                        local56[0] = netConnectionId
		                        local56[1] = string5
		                        local56[2] = local57
		                        local56[3] = local58

		                        System.String string6 = System.String.Format("NetConnection '{0}' connection was denied. Message: '{1}' Version: {2} PlatformId: {3}", local56) //(String format, Object[] args)

		                        UnityEngine.Debug.Log(string6) //(Object message)
		                        Stunlock.Network.IServerNetworkLayer _NetServer4 = this._NetServer

		                        INSN_181E60B5A:

		                        this.TryAuthenticate(netConnectionId, local4, local4) //(NetConnectionId netConnectionId, Int32 version, UInt64 platformId)
		                    else
		                        Stunlock.Network.IServerNetworkLayer _NetServer5 = this._NetServer
		                    else

		                        ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		                          = singleton.

		                        if (_NetServer5 == 0)

		                            System.Boolean failed = .Failed
		                            Stunlock.Network.IServerNetworkLayer _NetServer6 = this._NetServer

		                            if (failed != False)
                                        goto INSN_181E60C88
                                    endif
		                            System.Int64 local80 = 9

		                            INSN_181E60C88:

		                            System.String string7 = System.String.Format()

		                            UnityEngine.Debug.LogError(string7) //(Object message)
		                        endif
                                
		                        return
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.NullReferenceException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.IndexOutOfRangeException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void TryAuthenticate(Stunlock.Network.NetConnectionId netConnectionId, System.Int32 version, System.UInt64 platformId)
		ulong local8 = 0
		ulong local9 = 0

		System.Boolean boolean = this.TryAuthenticate()

		if (boolean == False)
		    System.Int32 4 = 4
		    System.Object[] local16 = new System.Object[0]

		    if (netConnectionId != 0)

		        if (local16 == 0)
                    goto INSN_181E69B41
                endif
		    endif
            
		    local16[0] = netConnectionId

		    if (local17 == constant25)
                goto INSN_181E698DB
            endif

		    if (local17 == constant27)
                goto INSN_181E69B61
            endif

		    INSN_181E698DB:
		    local16[1] = local17

		    if (local17 == constant32)
                goto INSN_181E6992A
            endif

		    if (local17 == constant34)
                goto INSN_181E69B81
            endif

		    INSN_181E6992A:
		    local16[2] = local17

		    if (local17 == constant39)
                goto INSN_181E69979
            endif

		    if (local17 == constant41)
                goto INSN_181E69BA1
            endif

		    INSN_181E69979:
		    local16[3] = local17

		    System.String string = System.String.Format("NetConnection '{0}' connection was denied. Reason: '{1}' Version: {2} PlatformId: {3}", local16) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		    return
		endif
        
		Stunlock.Network.IServerNetworkLayer _NetServer2 = this._NetServer

		if (local9 >= local25)
            goto INSN_181E69A7B
        endif
		local9 += local9
		local9 += 1

		INSN_181E69A7B:
		  = local9.

		System.Boolean boolean2 = this.ApproveClient(netConnectionId, version, platformId, local6, local7, local9, local9, local9, local9) //(NetConnectionId netConnection, Int32 version, UInt64 platformId, Boolean isReconnect, Boolean connectedAsAdmin, User& user, Entity userEntity, ConnectAddress primaryAddress, ConnectAddress secondaryAddress)
		netConnectionId += netConnectionId
		boolean2 += constant57
		throw new System.NullReferenceException()

		INSN_181E69B41:

		INSN_181E69B61:

		INSN_181E69B81:

		INSN_181E69BA1:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean ApproveClient(Stunlock.Network.NetConnectionId netConnection, System.Int32 version, System.UInt64 platformId, System.Boolean isReconnect, System.Boolean connectedAsAdmin, ProjectM.Network.User& user, Unity.Entities.Entity userEntity, Stunlock.Network.ConnectAddress primaryAddress, Stunlock.Network.ConnectAddress secondaryAddress)
		ulong local10 = 0
		ulong local13 = 0
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> _PlatformIdToApprovedUserIndex = this._PlatformIdToApprovedUserIndex

		System.Boolean boolean = _PlatformIdToApprovedUserIndex.TryGetValue(platformId, local13) //(TKey key, TValue& value)

		if (boolean != False)
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		    System.Int32 length = _ApprovedUsersLookup.Length

		    if ( != local13)
		        ProjectM.ServerBootstrapSystem/ServerClient local18 = _ApprovedUsersLookup[local13]

		        if (local18 == 0)
                    goto INSN_181E5B373
                endif

		        System.String string = System.String.Format("Kicked already connected user: {0} {1} because of new connection: {2}", local19, local18, netConnection) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string) //(Object message)
		        Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		        this.OnUserDisconnected()
		    else

		        System.String string2 = System.String.Format("ApproveClient: Unable to find connected user platformId: {0} in the lookup map. This should never happen.", local13) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string2) //(Object message)
		        Stunlock.Network.IServerNetworkLayer _NetServer2 = this._NetServer
		    else
		    endif
            
		    System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedUserIndexes = this._FreeApprovedUserIndexes

		    System.Byte byte = _FreeApprovedUserIndexes.Pop()
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup

		    if ( != local13)

		        UnityEngine.Debug.LogError("Overwrote a user in the lookup. This should never happen.") //(Object message)
		    endif
            
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup3 = this._ApprovedUsersLookup
		     += byte
		    byte. = byte
		    byte. = platformId
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> _NetEndPointToApprovedUserIndex = this._NetEndPointToApprovedUserIndex
		    throw new System.NullReferenceException()
		    System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> _PlatformIdToApprovedUserIndex2 = this._PlatformIdToApprovedUserIndex
		    throw new System.NullReferenceException()
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> _UserIndexToApprovedUserIndex = this._UserIndexToApprovedUserIndex
		    throw new System.NullReferenceException()

		    Unity.Entities.World world = base.World
		    ulong local52 = 0

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    System.Boolean boolean2 = .Exists(local52) //(Entity entity)
		    ulong local58 = 0

		    ..ctor(local52, local58) //(NativeList`1 buffer, Int32 bitsOffset)
		    System.Int64 local60 = 20

		    .Write(local60) //(Byte source)

		    System.Boolean boolean3 = base.HasSingleton<ProjectM.ServerTime>()

		    if (boolean3 == False)
                goto INSN_181E5B585
            endif

		    ProjectM.ServerTime singleton = this.GetSingleton<ProjectM.ServerTime>()

		    INSN_181E5B585:
		    System.Boolean local65 = boolean2 == False
		    ulong local66 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		    System.String name = serverHostSettings.Name

		    local66..ctor(name) //(String source)
		      = local66.
		    System.Int32 128 = 128
		    serverHostSettings.AutoSaveCount = constant84
		    serverHostSettings.AutoSaveCount = platformId
		    serverHostSettings.AutoSaveCount = constant84
		    serverHostSettings.AutoSaveCount = platformId
		    serverHostSettings.AutoSaveCount = constant84
		    serverHostSettings.AutoSaveCount = platformId
		    serverHostSettings.AutoSaveCount = constant84
		    serverHostSettings.AutoSaveCount = platformId

		    if (serverHostSettings != 0)
                goto INSN_181E5B610
            endif
		    ulong local73 = 0

		    ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings

		    System.Boolean boolean4 = serverHostSettings2.HasPassword()
		    ulong local77 = 0
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.

		    ProjectM.ServerHostSettings serverHostSettings3 = ProjectM.SettingsManager.ServerHostSettings

		    ProjectM.HailMessageStruct_Server.Serialize(local77, local10) //(HailMessageStruct_Server& data, NetBufferOut& netBuffer)
		    System.Int64 local82 = 11
		    System.Object[] local83 = new System.Object[11]

		    if (netConnection == 0)
                goto INSN_181E5B74A
            endif

		    if (local83 == 0)
                goto INSN_181E5BBF2
            endif

		    INSN_181E5B74A:
		    local83[0] = netConnection

		    if ("connection" == 0)
                goto INSN_181E5B79D
            endif

		    if (local83 == 0)
                goto INSN_181E5BC12
            endif

		    INSN_181E5B79D:
		    local83[1] = "connection"

		    if (local83 == 0)
                goto INSN_181E5B7F0
            endif

		    if (local83 == 0)
                goto INSN_181E5BC32
            endif

		    INSN_181E5B7F0:
		    local83[2] = local83

		    if (boolean2 == False)
                goto INSN_181E5B843
            endif

		    if (boolean2 == False)
                goto INSN_181E5BC52
            endif

		    INSN_181E5B843:
		    local83[3] = boolean2

		    System.Int32 lengthBytes = .LengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5B89D
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BC72
            endif

		    INSN_181E5B89D:
		    local83[4] = lengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5B8F1
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BC92
            endif

		    INSN_181E5B8F1:
		    local83[5] = lengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5B945
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BCB2
            endif

		    INSN_181E5B945:
		    local83[6] = lengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5B99C
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BCD2
            endif

		    INSN_181E5B99C:
		    local83[7] = lengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5B9F1
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BCF2
            endif

		    INSN_181E5B9F1:
		    local83[8] = lengthBytes

		    if (lengthBytes == 0)
                goto INSN_181E5BA46
            endif

		    if (lengthBytes == 0)
                goto INSN_181E5BD12
            endif

		    INSN_181E5BA46:
		    local83[9] = lengthBytes

		    System.Int32 lengthBytes2 = .LengthBytes
		    lengthBytes = lengthBytes2

		    if (lengthBytes2 == 0)
                goto INSN_181E5BAA0
            endif

		    if (lengthBytes2 == 0)
                goto INSN_181E5BD32
            endif

		    INSN_181E5BAA0:
		    local83[10] = lengthBytes

		    System.String string3 = System.String.Format("NetEndPoint '{0}' {1} was approved. approvedUserIndex: {2} HasLocalCharacter: {3} Hail Message Size: {4} Version: {5} PlatformId: {6} UserIndex: {7} ShouldCreateCharacter: {8} IsAdmin: {9} Length: {10}", local83) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string3) //(Object message)
		    Stunlock.Network.IServerNetworkLayer _NetServer3 = this._NetServer

		    if (local13 >= local92)
                goto INSN_181E5BB36
            endif
		    local13 += local13
		    local13 += 1

		    INSN_181E5BB36:
		      = local13.
		    System.Int64 local94 = 1
		endif
        
		return local94
		_NetServer3 += _NetServer3
		local94 += constant174
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnUserConnected(Stunlock.Network.NetConnectionId netConnectionId)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> _NetEndPointToApprovedUserIndex = this._NetEndPointToApprovedUserIndex
		ulong local4 = 0

		System.Boolean boolean = _NetEndPointToApprovedUserIndex.TryGetValue()

		if (boolean != False)
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		    System.Int32 length = _ApprovedUsersLookup.Length

		    if ( != local4)
		         += 1
		        ProjectM.ServerBootstrapSystem/ServerClient local9 = _ApprovedUsersLookup[]

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.Network.User componentData = this.GetComponentData<ProjectM.Network.User>()
		        System.Int64 local12 = 8
		          = componentData.
		          = componentData.
		        System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		        System.Object[] local18 = new System.Object[8]

		        if (netConnectionId != 0)

		            if (local18 == 0)
                        goto INSN_181E654E3
                    endif
		        endif
                
		        local18[0] = netConnectionId

		        if (local18 == 0)
                    goto INSN_181E6430D
                endif

		        if (local18 == 0)
                    goto INSN_181E65503
                endif

		        INSN_181E6430D:
		        local18[1] = local18

		        if (local18 == 0)
                    goto INSN_181E64365
                endif

		        if (local18 == 0)
                    goto INSN_181E65523
                endif

		        INSN_181E64365:
		        local18[2] = local18

		        if (local18 == 0)
                    goto INSN_181E643E3
                endif

		        if (local18 == 0)
                    goto INSN_181E65543
                endif

		        INSN_181E643E3:
		        local18[3] = local18

		        if (local18 == 0)
                    goto INSN_181E64438
                endif

		        if (local18 == 0)
                    goto INSN_181E65563
                endif

		        INSN_181E64438:
		        local18[4] = local18

		        if (local18 == 0)
                    goto INSN_181E6448D
                endif

		        if (local18 == 0)
                    goto INSN_181E65583
                endif

		        INSN_181E6448D:
		        local18[5] = local18

		        if (local18 == 0)
                    goto INSN_181E644D9
                endif

		        if (local18 == 0)
                    goto INSN_181E655A3
                endif

		        INSN_181E644D9:
		        local18[6] = local18

		        if (local9 == 0)
                    goto INSN_181E6452C
                endif

		        if (local9 == 0)
                    goto INSN_181E655C3
                endif

		        INSN_181E6452C:
		        local18[7] = local9

		        System.String string = System.String.Format("User '{0}' '{1}', approvedUserIndex: {2}, Character: '{3}' connected as ID '{4},{5}', Entity '{6},{7}'.", local18) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)

		        Unity.Entities.World world = base.World

		        Unity.Entities.EntityManager entityManager2 = world.EntityManager

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IsConnected' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ConnectedUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'UserDestroyedEntityBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		        ulong local38 = 0

		        local38..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		        .AddComponents()
		        ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup
		        ProjectM.ServerBootstrapSystem/ServerClient local42 = _ApprovedUsersLookup2[componentType3]

		        Unity.Entities.World world2 = base.World

		        Unity.Entities.EntityManager entityManager3 = world2.EntityManager

		        .SetComponentData<ProjectM.Network.ConnectedUser>()

		        System.Boolean boolean2 = base.HasComponent<ProjectM.AdminUser>()

		        if (boolean2 == False)
                    goto INSN_181E64757
                endif

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean3 = .RemoveComponent<ProjectM.AdminUser>()

		        INSN_181E64757:

		        this.SendRevealedMapData()

		        System.String string2 = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendDiscoveredMapZones", "SendDiscoveredMapZones", "SendDiscoveredMapZones") //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        ulong local53 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        ProjectM.ProgressionMapper componentData2 = .GetComponentData<ProjectM.ProgressionMapper>(local53) //(Entity entity)
		        ulong local56 = 0
		          = componentData2.

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> buffer = .GetBuffer<ProjectM.Network.DiscoveredMapZoneElement>(local56) //(Entity entity)

		        ProjectM.DiscoveredMapZonesEvent discoveredMapZonesEvent = ProjectM.DiscoveredMapZonesEvent.CreateEvent()
		        System.Int64 local62 = 4
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.
		          = discoveredMapZonesEvent.

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager
		        Unity.Entities.SystemState* m_StatePtr = this.m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62.m_value = constant133
		        local62. = m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62. = constant133
		        local62. = m_StatePtr
		        local62. = constant134

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.DiscoveredMapZonesEvent>()

		        System.String string3 = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendClaimedAchievements", local66, local66) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string3) //(Object message)
		        ulong local69 = 0

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        ProjectM.AchievementOwner componentData3 = .GetComponentData<ProjectM.AchievementOwner>(local69) //(Entity entity)
		        ulong local72 = 0

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> buffer2 = .GetBuffer<ProjectM.AchievementClaimedElement>(local72) //(Entity entity)

		        ProjectM.ClaimedAchievementsEvent claimedAchievementsEvent = ProjectM.ClaimedAchievementsEvent.CreateEvent()
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.
		          = claimedAchievementsEvent.

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager
		        Unity.Entities.SystemState* m_StatePtr2 = this.m_StatePtr
		        local12. = constant162
		        local12. = m_StatePtr2
		        local12. = constant162
		        local12. = m_StatePtr2
		        local12. = constant162
		        local12. = m_StatePtr2
		        local12. = constant162
		        local12. = m_StatePtr2
		        local12.m_value = constant163

		        Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.ClaimedAchievementsEvent>()

		        System.String string4 = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendInitialUnlockedProgressionEvent", local81, local81) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string4) //(Object message)
		        ulong local84 = 0

		        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		        ProjectM.ProgressionMapper componentData4 = .GetComponentData<ProjectM.ProgressionMapper>(local84) //(Entity entity)
		        ulong local87 = 0
		          = componentData4.

		        Unity.Entities.EntityManager entityManager12 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer3 = .GetBuffer<ProjectM.UnlockedProgressionElement>(local87) //(Entity entity)

		        ProjectM.InitialUnlockedProgressionEvent initialUnlockedProgressionEvent = ProjectM.InitialUnlockedProgressionEvent.CreateEvent()

		        Unity.Entities.EntityManager entityManager13 = base.EntityManager

		        Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.InitialUnlockedProgressionEvent>()
		        ulong local98 = 0

		        System.DateTime utcNow = System.DateTime.UtcNow

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityManager entityManager14 = base.EntityManager

		        .SetComponentData<ProjectM.Network.User>()

		        Unity.Entities.EntityManager entityManager15 = base.EntityManager

		        .SetComponentData<ProjectM.Network.DisconnectedTimer>()

		        .Clear()

		        Unity.Entities.EntityManager entityManager16 = base.EntityManager
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _InactiveEntitiesToEnable = this._InactiveEntitiesToEnable

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>()

		        if (boolean4 == False)
                    goto INSN_181E65156
                endif

		        System.Boolean boolean5 = .HasComponent<ProjectM.Network.DisabledDueToInactivity>()

		        if (boolean5 == False)
                    goto INSN_181E65156
                endif

		        UnityEngine.Debug.Log("Removed DisabledDueToInactivity and Disabled from character") //(Object message)

		        ProjectM.ServerBootstrapSystem.GetInactiveEntitiesToEnable()

		        INSN_181E65156:

		        Unity.Entities.EntityManager entityManager17 = base.EntityManager
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _InactiveEntitiesToEnable2 = this._InactiveEntitiesToEnable

		        ProjectM.ServerBootstrapSystem.RemoveDisableFromEntities(entityManager17, _InactiveEntitiesToEnable2) //(EntityManager entityManager, NativeList`1 inactiveEntitiesToEnable)

		        Unity.Entities.EntityManager entityManager18 = base.EntityManager
		        System.Int64 local119 = 2
		        Unity.Entities.ComponentType[] local120 = new Unity.Entities.ComponentType[2]

		        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		        local120[0] = componentType4

		        System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'UserConnectionChangedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		        local120[1] = componentType5

		        Unity.Entities.Entity entity4 = typeFromHandle5.CreateEntity(local120) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager19 = base.EntityManager

		        this.SetComponentData<ProjectM.UserConnectionChangedEvent>()
		        ulong local133 = 0

		        ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		        System.String description = serverHostSettings.Description

		        System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(description) //(IEnumerable`1 source)

		        if (isNullOrEmpty != False)
                    goto INSN_181E65377
                endif

		        Unity.Entities.World world3 = base.World

		        Unity.Entities.EntityManager entityManager20 = world3.EntityManager
		        ulong local141 = 0

		        ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void GetEntitiesToEnableForInactiveCharacter(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Entities.Entity> inactiveEntitiesToEnable, Unity.Entities.Entity userEntity)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Network.DisabledDueToInactivity>()

		    if (boolean2 != False)

		        UnityEngine.Debug.Log("Removed DisabledDueToInactivity and Disabled from character") //(Object message)

		        ProjectM.ServerBootstrapSystem.GetInactiveEntitiesToEnable()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void RemoveDisableFromEntities(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Entities.Entity> inactiveEntitiesToEnable)
		ulong local2 = 0

		System.Int32 length = inactiveEntitiesToEnable.Length

		if (length > 0)

		    Unity.Entities.Entity item = inactiveEntitiesToEnable.Item

		    System.Boolean boolean = .RemoveComponent<ProjectM.Network.DisabledDueToInactivity>(item) //(Entity entity)

		    System.Boolean boolean2 = .HasComponent<ProjectM.DisabledDueToNoPlayersInRange>(item) //(Entity entity)

		    if (boolean2 == False)

		        System.Boolean boolean3 = .RemoveComponent<Unity.Entities.Disabled>(item) //(Entity entity)
		    endif
            
		    local2 += 1

		    System.Int32 length2 = inactiveEntitiesToEnable.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void GetInactiveEntitiesToEnable(Unity.Collections.NativeList`1<Unity.Entities.Entity> entities, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = local3.HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = local3.GetBuffer<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		    System.Int32 length = local3.Length

		    if (length <= 0)
                goto INSN_181E5EB44
            endif

		    Unity.Entities.LinkedEntityGroup item = local3.Item

		    entities.Add(local4) //(T& value)
		    local4 += 1

		    System.Int32 length2 = entities.Length
		else

		    entities.Add()
		endif
        

		System.Boolean boolean2 = entities.HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181E5EBF7
        endif

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> buffer2 = entities.GetBuffer<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		System.Int32 length3 = entities.Length

		if (length3 <= 0)
            goto INSN_181E5EBF7
        endif

		Unity.Entities.Entity item2 = entities.Item
		  = item2.

		entities.Add()
		local4 += 1

		System.Int32 length4 = entities.Length

		INSN_181E5EBF7:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnUserDisconnected(Stunlock.Network.NetConnectionId netConnectionId, Stunlock.Network.ConnectionStatusChangeReason connectionStatusReason, System.String extraData)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> _NetEndPointToApprovedUserIndex = this._NetEndPointToApprovedUserIndex

		System.Boolean boolean = _NetEndPointToApprovedUserIndex.TryGetValue(netConnectionId, local5) //(TKey key, TValue& value)

		if (boolean != False)
		    System.Int32 4 = 4
		    System.Object[] local9 = new System.Object[0]

		    if (netConnectionId != 0)

		        if (local9 == 0)
                    goto INSN_181E66335
                endif
		    endif
            
		    local9[0] = netConnectionId

		    if (local10 == 0)
                goto INSN_181E658BA
            endif

		    if (local10 == 0)
                goto INSN_181E66355
            endif

		    INSN_181E658BA:
		    local9[1] = local10

		    if (constant48 == 0)
                goto INSN_181E65916
            endif

		    if (constant48 == 0)
                goto INSN_181E66375
            endif

		    INSN_181E65916:
		    local9[2] = constant48

		    if (extraData == 0)
                goto INSN_181E6594C
            endif

		    if (constant48 == 0)
                goto INSN_181E66395
            endif

		    INSN_181E6594C:
		    local9[3] = extraData

		    System.String string = System.String.Format("User '{0}' disconnected. approvedUserIndex: {1} Reason: {2} {3}", local9) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> _NetEndPointToApprovedUserIndex2 = this._NetEndPointToApprovedUserIndex

		    System.Boolean boolean2 = _NetEndPointToApprovedUserIndex2.Remove(netConnectionId) //(TKey key)
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		    System.Int32 length = _ApprovedUsersLookup.Length

		    if ( == local6)
                goto INSN_181E662D2
            endif

		    if ( != netConnectionId)
                goto INSN_181E66276
            endif
		    System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> _PlatformIdToApprovedUserIndex = this._PlatformIdToApprovedUserIndex
		    ProjectM.ServerBootstrapSystem/ServerClient local20 = _ApprovedUsersLookup[local5]

		    System.Boolean boolean3 = _PlatformIdToApprovedUserIndex.Remove()
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup
		    System.Int32 length2 = _ApprovedUsersLookup2.Length

		    if ( != local6)
                goto INSN_181E65AAB
            endif
		    System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedUserIndexes = this._FreeApprovedUserIndexes

		    INSN_181E65AAB:
		    System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedAdminIndexes = this._FreeApprovedAdminIndexes
		    ProjectM.ServerBootstrapSystem/ServerClient local26 = _ApprovedUsersLookup2[local5]

		    _FreeApprovedAdminIndexes.Push()
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup3 = this._ApprovedUsersLookup
		    local5 += 1
		    ProjectM.ServerBootstrapSystem/ServerClient local28 = _ApprovedUsersLookup3[local5]

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.UInt64 platformId = componentData.PlatformId
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> _UserIndexToApprovedUserIndex = this._UserIndexToApprovedUserIndex
		    ProjectM.NetworkedEntity localCharacter2 = componentData.LocalCharacter
		    System.UInt64 platformId2 = componentData.PlatformId
		      = componentData.
		    System.Byte byte00023 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00024 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte00502 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    System.Boolean boolean4 = _UserIndexToApprovedUserIndex.Remove()
		    ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem

		    _SteamPlatformSystem.EndAuthSession(platformId) //(UInt64 platformId)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.Network.ConnectedUser>()

		    if (boolean5 == False)
                goto INSN_181E65F3B
            endif

		    Unity.Entities.World world = base.World

		    Unity.Entities.EntityManager entityManager3 = world.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserDestroyedEntityBuffer> buffer = .GetBuffer<ProjectM.Network.UserDestroyedEntityBuffer>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		    .Clear()

		    if (nativeArray <= 0)
                goto INSN_181E65E34
            endif
		    System.Void* local60 = nativeArray.m_Buffer

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.Network.DestroyedEntity>()

		    if (boolean6 == False)
                goto INSN_181E65E26
            endif

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.Network.DestroyedEntity componentData2 = .GetComponentData<ProjectM.Network.DestroyedEntity>()
		      = componentData2.

		    .RemoveUserBit(local5) //(Int32 userIndex)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_181E65E0C
            endif

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		    .SetComponentData<ProjectM.Network.DestroyedEntity>()

		    INSN_181E65E0C:

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    .DestroyEntity()

		    INSN_181E65E26:

		    if (isEmpty != False)
                goto INSN_181E65D30
            endif

		    INSN_181E65E34:

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local77 = 0

		    .ScheduleTimeInitialize(this, local5) //(ServerBootstrapSystem componentSystem, <>c__DisplayClass99_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUserDisconnected_LambdaJob0_entityQuery = this.<>OnUserDisconnected_LambdaJob0_entityQuery
		    ulong local81 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_181E65EA7
            endif
		     += 8

		    INSN_181E65EA7:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUserDisconnected_LambdaJob0_profilerMarker = this.<>OnUserDisconnected_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0>(local77, <>OnUserDisconnected_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local77) //(IntPtr markerPtr)

		    if (<>OnUserDisconnected_LambdaJob0_entityQuery != 0)
                goto INSN_181E66431
            endif

		    [instruction error - managed method being called is null]

		    .ClearForUser(local5) //(Int32 userIndex)

		    INSN_181E65F3B:

		    Unity.Entities.World world2 = .World

		    Unity.Entities.EntityManager entityManager8 = world2.EntityManager

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IsConnected' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ConnectedUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'UserDestroyedEntityBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		    ulong local105 = 0

		    ..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		    .RemoveComponent()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    ProjectM.ServerBootstrapSystem.ClearUserNetworkState()
		    local5 += 1
		    local5 += entityManager9
		    ulong local110 = 0
		    local5.m_value = local110
		    local5. = local110
		    local5. = local110
		    local5. = local110

		    Unity.Entities.EntityManager entityManager10 = .EntityManager
		    System.Int64 local113 = 2
		    Unity.Entities.ComponentType[] local114 = new Unity.Entities.ComponentType[2]

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		    local114[0] = componentType4

		    System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'UserConnectionChangedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		    local114[1] = componentType5

		    Unity.Entities.Entity entity = .CreateEntity(local114) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    .SetComponentData<ProjectM.UserConnectionChangedEvent>()
		endif
        
		return

		INSN_181E66276:
		ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup4 = this._ApprovedUsersLookup
		ProjectM.ServerBootstrapSystem/ServerClient local130 = _ApprovedUsersLookup4[local5]

		System.String string2 = System.String.Format("OnDisconnect was called on a userIndex: {0} with mismatching NetEndPoint. Expected: {1} Got: {2}. This should not happen.", boolean, local130, netConnectionId) //(String format, Object arg0, Object arg1, Object arg2)

		INSN_181E662D2:

		System.String string3 = System.String.Format("OnDisconnect was called with a userIndex: {0} that didn't exist in the lookup. This should not happen.", string2) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string3) //(Object message)
		throw new System.NullReferenceException()

		INSN_181E66335:

		INSN_181E66355:

		INSN_181E66375:

		INSN_181E66395:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void CreateUserConnectedEvent(Unity.Entities.Entity userEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'UserConnectionChangedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local4[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local4) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.UserConnectionChangedEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void CreateUserDisconnectedEvent(Unity.Entities.Entity userEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Disabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'UserConnectionChangedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local4[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local4) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.UserConnectionChangedEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SendClanStatusUpdate(Unity.Entities.Entity userEntity)
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 304
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 304
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local9 = 0

		ProjectM.TeamChecker local10 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local11 = local10._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnDataReceivedServer(Stunlock.Network.NetBufferIn& netBufferIn, Stunlock.Network.NetConnectionId netConnectionId)
		. = 18446744073709551614
		System.Collections.Generic.Dictionary`2<Stunlock.Network.NetConnectionId,System.Int32> _NetEndPointToApprovedUserIndex = this._NetEndPointToApprovedUserIndex

		System.Boolean boolean = _NetEndPointToApprovedUserIndex.TryGetValue()

		if (boolean != False)
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup

		    if ( != 0)

		        System.Byte byte = netBufferIn.ReadByte()

		        if (byte == constant18)

		            this.DeserializeUserStateSyncServer()
		        else

		            if (byte == constant21)

		                this.DeserializeReliableEventsPacketServer(local3, netBufferIn) //(Int32 approvedUserIndex, NetBufferIn& netBuffer)
		            else

		                System.String string = System.String.Format("OnDataReceivedServer - Incorrect packetType: {0} received from user: {1} netConnectionId: {2}", byte, local12, netConnectionId) //(String format, Object arg0, Object arg1, Object arg2)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    

		            UnityEngine.Debug.LogException()
		            return
		        endif
                

		        UnityEngine.Debug.LogError("Got data from a user that should have been connected but didn't exist in the lookup map. This should never happen!") //(Object message)
		        return
		    endif
            
		    Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer

		    if (boolean == False)
                goto INSN_181E62DA6
            endif

		    System.String string2 = System.String.Format("Connected NetConnection {0} didn't have a NetEndPointToUserIndex mapping.", netConnectionId) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    Stunlock.Network.IServerNetworkLayer _NetServer2 = this._NetServer
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void DeserializeReliableEventsPacketServer(System.Int32 approvedUserIndex, Stunlock.Network.NetBufferIn& netBuffer)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup

		if ( != local4)
		    ProjectM.ServerBootstrapSystem/ServerClient local6 = _ApprovedUsersLookup[approvedUserIndex]
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    netBuffer.ReadPadBits()

		    System.Int32 int32 = netBuffer.ReadInt32()

		    System.Int32 positionInBytes = netBuffer.PositionInBytes

		    System.Int32 lengthBytes = netBuffer.LengthBytes
		    approvedUserIndex = lengthBytes

		    System.Int32 positionInBytes2 = netBuffer.PositionInBytes
		    approvedUserIndex -= positionInBytes2
		    ulong local17 = 0

		    System.UInt32 uInt32 = netBuffer.HashData(positionInBytes, approvedUserIndex, local17) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		    if (int32 == uInt32)

		        ProjectM.Controller component = .GetComponent<ProjectM.Controller>()

		        ProjectM.Network.User component2 = .GetComponent<ProjectM.Network.User>()
		        System.Boolean _AllowDebugCommands = this._AllowDebugCommands
		        ulong local24 = 0
		        ulong local25 = 0

		        System.Boolean boolean = base.HasSingleton<ProjectM.ServerRuntimeSettings>()

		        if (boolean != False)
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.
		              = boolean.

		            if (boolean == False)
		                  = boolean.
		                  = boolean.
		                  = boolean.
		                  = boolean.
		                  = boolean.
		                  = boolean.
		                  = boolean.
		                  = boolean.

		                if (boolean != False)
                            goto INSN_181E5D420
                        endif
		                  = boolean.
		            endif
                    

		            System.Boolean boolean2 = base.HasComponent<ProjectM.AdminUser>()

		            if (boolean2 == False)
                        goto INSN_181E5D4C0
                    endif

		            ProjectM.AdminUser component3 = base.GetComponent<ProjectM.AdminUser>()

		            INSN_181E5D4C0:

		            System.Int32 int322 = netBuffer.ReadInt32()

		            while (local4 < int322)

		                NetworkEvents_Serialize.DeserializeNetworkEvent()
		                local4 += 1
		            endwhile
                    

		            Unity.Entities.World world = base.World

		            Unity.Entities.EntityManager entityManager = world.EntityManager

		            [instruction error - managed method being called is null]
		        else

		            System.String string = System.String.Format("NetworkEvent Packet Validation - Malformed packet {0} Expected {1}", uInt32, uInt32) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            if (string != 0)

		                System.String string2 = string.ToString()
		            else
		                ulong local48 = 0
		            endif
                    

		            System.String string3 = System.String.Concat("Exception was caught while deserializing client events. Exception: ", local48) //(String str0, String str1)

		            UnityEngine.Debug.LogError(string3) //(Object message)
		        endif
                

		        .Dispose()

		        if (local4 != 0)
                    goto INSN_181E5D725
                endif
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_181E5D725:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void DeserializeUserStateSyncServer(Stunlock.Network.NetBufferIn netBufferIn, System.Int32 approvedUserIndex)
		ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		ulong local5 = 0
		System.Int32 local6 = approvedUserIndex + 1
		ulong local7 = 0
		ProjectM.ServerBootstrapSystem/ServerClient local8 = _ApprovedUsersLookup[local6]
		ProjectM.ServerBootstrapSystem/ServerClient local9 = _ApprovedUsersLookup[local6]

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingClientMessage> buffer = this.GetBuffer<ProjectM.Network.IncomingClientMessage>(local7) //(Entity entity)

		System.Int32 length = this.Length

		if (length != 16)
		    ulong local13 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingNetBuffer> buffer2 = this.GetBuffer<ProjectM.Network.IncomingNetBuffer>(local13) //(Entity entity)

		    System.Int32 length2 = this.Length

		    if (length2 > 0)

		        System.Int32 length3 = this.Length
		        System.Int32 local18 = length3 - 1

		        ProjectM.Network.IncomingClientMessage item = this.Item

		        System.Int32 length4 = this.Length
		        System.Int32 local21 = length4 - 1

		        ProjectM.Network.IncomingClientMessage item2 = this.Item

		        System.Int32 int32 = Stunlock.Network.NetUtility.BytesToHoldBits()
		        local5 += int32
		    endif
            

		    System.Int32 lengthBytes = netBufferIn.LengthBytes
		    ulong local27 = 0

		    System.Int32 positionInBytes = netBufferIn.PositionInBytes
		    System.Int32 m_bitLength = netBufferIn.m_bitLength
		    lengthBytes -= positionInBytes
		    System.Int32 m_readPosition = netBufferIn.m_readPosition

		    netBufferIn.ResizeUninitialized(local27) //(Int32 length)

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = netBufferIn.Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = netBufferIn.AsNativeArray()

		    System.Int32 positionInBytes2 = netBufferIn.PositionInBytes

		    Unity.Collections.NativeArray`1.Copy()
		    m_bitLength -= m_readPosition

		    System.Int32 int322 = .Add(positionInBytes2) //(T elem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean SendPacketToUser(Unity.Collections.NativeArray`1<System.Byte> data, System.Int32 lengthBits, System.Int32 userIndex, System.Boolean reliable)
		ulong local5 = 0
		ulong local6 = 0

		if (this._NetServer != local5)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> _UserIndexToApprovedUserIndex = this._UserIndexToApprovedUserIndex

		    System.Boolean boolean = _UserIndexToApprovedUserIndex.TryGetValue(userIndex, local6) //(TKey key, TValue& value)

		    if (boolean == False)
                goto INSN_181E67B84
            endif
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup

		    if ( == local6)
                goto INSN_181E67B2B
            endif

		    ..ctor()
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup
		    Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		    ProjectM.ServerBootstrapSystem/ServerClient local14 = _ApprovedUsersLookup2[local6]

		    if (local6 < local15)
		        local6 += local6
		        local6 += 1
		    endif
            
		    System.Int64 local16 = 4
		      = local6.
		    System.Boolean local17 = local6 == 1
		endif
        
		return local5
		 += "SendPacketToUser with a userIndex: {0} that doesn't exist."
		local5 += 376
		local5 += 

		INSN_181E67B2B:

		System.String string = System.String.Format("SendPacketToUser with a userIndex: {0} that doesn't exist.", local5) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_181E67B84:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Boolean TryAuthenticate(System.UInt64 platformId, ProjectM.Shared.UserContentFlags defaultUserContent, System.Boolean& isReconnect, System.Boolean& connectedAsAdmin, Stunlock.Network.ConnectionStatusChangeReason& error, ProjectM.Network.User& user, Unity.Entities.Entity& userEntity)
		. = 18446744073709551614
		ulong local8 = 0
		ulong local9 = 0
		ulong local12 = 0
		ProjectM.KickBanSystem_Server _KickBanSystem = this._KickBanSystem

		System.Boolean isBanned = _KickBanSystem.IsBanned(platformId) //(UInt64 platformId)

		if (isBanned == False)
		    System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedUserIndexes = this._FreeApprovedUserIndexes
		    System.Int64 local19 = 128
		    System.Boolean local20 = local19 <= this.MaxUsers
		    ProjectM.AdminAuthSystem _AdminAuthSystem = this._AdminAuthSystem

		    System.Boolean isAdmin = _AdminAuthSystem.IsAdmin(platformId) //(UInt64 platformId)

		    if (isAdmin != False)
		        System.Collections.Generic.Stack`1<System.Byte> _FreeApprovedAdminIndexes = this._FreeApprovedAdminIndexes
		        System.Boolean local25 =  == local8
		    endif
            

		    if (local20 != False)
                goto INSN_181E6965E
            endif
		    ulong local28 = 0

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>TryAuthenticate_LambdaJob0_entityQuery = this.<>TryAuthenticate_LambdaJob0_entityQuery
		    ulong local37 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_181E68B64
            endif
		     += 8

		    INSN_181E68B64:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>TryAuthenticate_LambdaJob0_profilerMarker = this.<>TryAuthenticate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0>()
		    System.Int64 local43 = 1
		    ulong local44 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant52 != 0)
                goto INSN_181E696A8
            endif

		    if (local43 == 0)
                goto INSN_181E68C02
            endif
		    System.UInt32 local47 = local43 - 1

		    INSN_181E68C02:

		    .WriteToDisplayClass()
		    ulong local49 = 0

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean = .Exists(local49) //(Entity entity)

		    if (boolean != False)
                goto INSN_181E695EE
            endif

		    if (local19 >= constant69)
                goto INSN_181E69638
            endif

		    Unity.Entities.World world = .World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		    Unity.Entities.EntityQuery _RegisterPrefabWithoutSilentQuery = existingSystem._RegisterPrefabWithoutSilentQuery

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.Entity entity = .Instantiate(item) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingNetBuffer> buffer = .GetBuffer<ProjectM.Network.IncomingNetBuffer>()
		    System.Int64 local67 = 0x578

		    .EnsureCapacity(local67) //(Int32 length)

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingClientMessage> buffer2 = .GetBuffer<ProjectM.Network.IncomingClientMessage>()
		    System.Int64 local72 = 16

		    .EnsureCapacity(local72) //(Int32 length)

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer> buffer3 = .GetBuffer<ProjectM.Network.PriorityEntitiesToSerializeBuffer>()
		    System.Int64 local77 = 1024

		    .EnsureCapacity(local77) //(Int32 length)

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.PanicEntitiesToSerializeBuffer> buffer4 = .GetBuffer<ProjectM.Network.PanicEntitiesToSerializeBuffer>()
		    System.Int64 local82 = 1024

		    .EnsureCapacity(local82) //(Int32 length)
		      = buffer4.

		    Unity.Entities.Entity item2 = .Item

		    Unity.Entities.EntityManager entityManager7 = .EntityManager

		    Unity.Entities.Entity entity2 = .Instantiate(item2) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    [instruction error - managed method being called is null]
		      = entityManager8.

		    .SetComponentData<ProjectM.Network.InputCommandDataProxy>()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager
		    System.Int32 92 = 92

		    .SetComponentData<ProjectM.Network.InputCommandState>()

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer> buffer5 = .GetBuffer<ProjectM.Network.OnlySyncToUserBuffer>()

		    System.Int32 int32 = .Add()
		      = int32.

		    Unity.Entities.Entity item3 = .Item

		    Unity.Entities.EntityManager entityManager11 = .EntityManager

		    Unity.Entities.Entity entity3 = .Instantiate(item3) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager12 = .EntityManager

		    [instruction error - managed method being called is null]
		      = entityManager12.

		    .SetComponentData<ProjectM.ProgressionMapper>()

		    Unity.Entities.EntityManager entityManager13 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer> buffer6 = .GetBuffer<ProjectM.Network.OnlySyncToUserBuffer>()

		    System.Int32 int322 = .Add()
		    ulong local119 = 0

		    Unity.Entities.EntityManager entityManager14 = .EntityManager

		    ..ctor(local119) //(Entity parent)

		    .SetComponentData<ProjectM.Attach>(entity3, local44) //(Entity entity, T componentData)
		    ulong local122 = 0

		    [instruction error - managed method being called is null]
		    ulong local124 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local127 = 0

		    System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled2 == False)
                goto INSN_181E6928A
            endif
		     += 8

		    INSN_181E6928A:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1>(local124, <>TryAuthenticate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    ulong local132 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local124) //(IntPtr markerPtr)

		    if (local44 != 0)
                goto INSN_181E696BF
            endif

		    .WriteToDisplayClass(local122) //(<>c__DisplayClass107_1& displayClass)

		    if ( == 0)
                goto INSN_181E6938A
            endif

		    Unity.Entities.EntityManager entityManager15 = .EntityManager

		    Unity.Entities.Entity userMapZoneDataPrefab = .UserMapZoneDataPrefab

		    T value = .Value

		    ProjectM.SetCurrentMapZoneSystem_Server.InstantiateMapEntity()

		    INSN_181E6938A:
		      = .

		    Unity.Entities.Entity item4 = .Item

		    Unity.Entities.EntityManager entityManager16 = .EntityManager

		    Unity.Entities.Entity entity4 = .Instantiate(item4) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager17 = .EntityManager

		    ProjectM.UserTeam componentData = .GetComponentData<ProjectM.UserTeam>()

		    [instruction error - managed method being called is null]
		      = componentData.

		    Unity.Entities.EntityManager entityManager18 = .EntityManager

		    .SetComponentData<ProjectM.UserTeam>()

		    ..ctor(entity4) //(Entity value)
		    ulong local153 = 0

		    Unity.Entities.EntityManager entityManager19 = .EntityManager

		    .SetComponentData<ProjectM.Team>(local153, local9) //(Entity entity, T componentData)
		    . = 1
		    . = 4294967295
		    ulong local156 = 0

		    Unity.Entities.EntityManager entityManager20 = .EntityManager

		    .SetComponentData<ProjectM.Network.User>(local156, local9) //(Entity entity, T componentData)

		    INSN_181E695EE:
		    System.Int64 local162 = 1
		    return local162

		    INSN_181E69638:

		    INSN_181E6965E:
		else
		endif
        
		isReconnect.m_value = local8
		throw new System.NullReferenceException()

		INSN_181E696A8:

		INSN_181E696BF:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void ClearUserNetworkState(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity userEntity)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.UserEntityNetworkState> buffer = .GetBuffer<ProjectM.Network.UserEntityNetworkState>(userEntity) //(Entity entity)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Network.UserEntityNetworkState>()

		ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		  = componentData.
		  = componentData.

		.SetComponentData<ProjectM.Network.User>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingNetBuffer> buffer2 = .GetBuffer<ProjectM.Network.IncomingNetBuffer>(userEntity) //(Entity entity)

		.Clear()

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.IncomingClientMessage> buffer3 = .GetBuffer<ProjectM.Network.IncomingClientMessage>()

		.Clear()
		ulong local17 = 0

		.SetComponentData<ProjectM.Network.ServerNetworkState>(userEntity, local17) //(Entity entity, T componentData)

		ProjectM.Network.InputCommandDataProxy componentData2 = .GetComponentData<ProjectM.Network.InputCommandDataProxy>(userEntity) //(Entity entity)
		  = componentData2.
		ulong local19 = 0

		.SetComponentData<ProjectM.Network.InputCommandData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Nullable`1<Unity.Mathematics.float3> GetCustomSpawnPosition()

		System.Nullable`1<Unity.Mathematics.float3> customSpawnPosition = ProjectM.ServerBootstrapSystem.GetCustomSpawnPosition()
		this. = constant3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Nullable`1<Unity.Mathematics.float3> GetCustomSpawnPosition(SingletonAccessor`1<ProjectM.Terrain.EditorSpawnChunk> editorSpawnChunkAccessor)

		System.Boolean boolean = il2cppMethodInfo.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .

		    if (singleton == 0)

		        Unity.Mathematics.float2 worldCenter = .GetWorldCenter()

		        ProjectM.Terrain.EditorSpawnChunk singleton2 = .GetSingleton()
		        ProjectM.Terrain.SubSceneGUID chunkGuid = singleton2.ChunkGuid
		        ulong local12 = 0

		        ..ctor()
		    else
		        ulong local13 = 0
		    endif
            
		    editorSpawnChunkAccessor._SingletonQuery = local13
		    return editorSpawnChunkAccessor



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.Entity SpawnCharacter(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity prefab, Unity.Entities.Entity user, System.Nullable`1<Unity.Mathematics.float3> customSpawnPosition, Unity.Entities.Entity previousCharacter, Unity.Entities.Entity fadeOutEntity, System.Int32 spawnLocationIndex, ProjectM.CustomizationFeatures customization, Unity.Entities.Entity coffinEntity, ProjectM.PrefabGUID pvpProtectionBuff)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()
		System.Boolean has_value = customSpawnPosition.has_value
		  = .

		T valueOrDefault = .GetValueOrDefault(customSpawnPosition) //(T defaultValue)
		ulong local16 = 0
		  = .

		[instruction error - managed method being called is null]
		ulong local20 = 0

		[instruction error - managed method being called is null]
		ulong local21 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local23 = 0

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	Unity.Entities.Entity RespawnCharacter(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity user, System.Nullable`1<Unity.Mathematics.float3> customSpawnLocation, Unity.Entities.Entity previousCharacter, Unity.Entities.Entity fadeOutEntity, System.Int32 spawnLocationIndex)
		ulong local7 = 0

		if ( == local7)
		    SingletonAccessor`1<ProjectM.Terrain.EditorSpawnChunk> _EditorSpawnChunkAccessor = this._EditorSpawnChunkAccessor

		    System.Nullable`1<Unity.Mathematics.float3> customSpawnPosition = ProjectM.ServerBootstrapSystem.GetCustomSpawnPosition()
		    customSpawnLocation.value = constant7
		endif
        
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		ProjectM.PrefabGUID characterPrefabGuid = _ServerHostData.CharacterPrefabGuid

		Unity.Entities.Entity item = .Item
		ulong local16 = 0

		Unity.Entities.Entity entity = ProjectM.ServerBootstrapSystem.SpawnCharacter()
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	Unity.Entities.Entity RespawnCharacter(Unity.Entities.EntityManager entityManager, EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity user, ProjectM.PrefabGUID characterPrefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, System.Nullable`1<Unity.Mathematics.float3> customSpawnLocation, Unity.Entities.Entity previousCharacter, Unity.Entities.Entity fadeOutEntity, System.Int32 spawnLocationIndex, ProjectM.Network.NetworkId spawnLocationIcon)
		ulong local11 = 0

		System.Boolean boolean = this.TryGetCryptSpawn()

		if (boolean == False)

		    System.Boolean boolean2 = this.TryGetWaypointSpawn()

		    if (boolean2 == False)
                goto INSN_181E66AFB
            endif
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.CryptSelection>(user) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181E66AFB
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.CryptSelection componentData = this.GetComponentData<ProjectM.CryptSelection>(user) //(Entity entity)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.SetComponentData<ProjectM.CryptSelection>()

		INSN_181E66AFB:

		Unity.Entities.Entity item = this.Item

		Unity.Entities.Entity entity = ProjectM.ServerBootstrapSystem.SpawnCharacter()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	Unity.Entities.Entity SpawnFadeToBlackEntity(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity playerEntity)
		ulong local3 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.ServerHostData _ServerHostData = this._ServerHostData
		ProjectM.PrefabGUID fadeToBlackPrefabGuid = _ServerHostData.FadeToBlackPrefabGuid

		Unity.Entities.Entity item = .Item

		Unity.Entities.Entity entity = commandBuffer.Instantiate(item) //(Entity e)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.ControlledBy componentData2 = .GetComponentData<ProjectM.ControlledBy>(playerEntity) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void Kick(System.UInt64 platformId)
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Int32> _PlatformIdToApprovedUserIndex = this._PlatformIdToApprovedUserIndex

		System.Boolean boolean = _PlatformIdToApprovedUserIndex.TryGetValue()

		if (boolean != False)
		    ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup = this._ApprovedUsersLookup
		    System.Int32 length = _ApprovedUsersLookup.Length

		    if ( != 0)

		        if ( == platformId)
		            Stunlock.Network.IServerNetworkLayer _NetServer = this._NetServer
		            ProjectM.ServerBootstrapSystem/ServerClient local10 = _ApprovedUsersLookup[local3]
		            return
		        endif
                
		        ProjectM.ServerBootstrapSystem/ServerClient[] _ApprovedUsersLookup2 = this._ApprovedUsersLookup
		        ProjectM.ServerBootstrapSystem/ServerClient local13 = _ApprovedUsersLookup2[local3]

		        System.String string = System.String.Format("Kick was called on a userIndex: {0} with mismatching PlatformId. Expected: {1} Got: {2}. This should not happen.", local11, local13, local13) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        return
		    endif
            

		    System.String string2 = System.String.Format("Kick was called with a userIndex: {0} that didn't exist in the lookup. This should not happen.", local17) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    return
		endif
        

		System.String string3 = System.String.Format("Unable to find platformId: {0} to kick", boolean) //(String format, Object arg0)

		UnityEngine.Debug.Log(string3) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SendRevealedMapData(Unity.Entities.Entity userEntity, ProjectM.Network.User user)
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.NetworkedEntity localCharacter = user.LocalCharacter
		System.UInt64 platformId = user.PlatformId
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0016.byte0002
		System.Byte byte00022 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		System.String string = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendRevealedMapData", local5, local5) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement> buffer = .GetBuffer<ProjectM.UserMapZoneElement>()

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		while (local4 < )
		    System.Int64 local25 = local4 * 28

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.UserMapZonePackedRevealElement>()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZonePackedRevealElement> buffer2 = .GetBuffer<ProjectM.UserMapZonePackedRevealElement>()

		        ProjectM.RevealedMapEvent revealedMapEvent = ProjectM.RevealedMapEvent.CreateEvent()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    endif
            
		    local4 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local39 != 0)
            goto INSN_181E6804E
        endif
		return

		INSN_181E6804E:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SendDiscoveredMapZones(Unity.Entities.Entity userEntity, ProjectM.Network.User user)
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		System.String string = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendDiscoveredMapZones", "SendDiscoveredMapZones", "SendDiscoveredMapZones") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.ProgressionMapper componentData = .GetComponentData<ProjectM.ProgressionMapper>(local11) //(Entity entity)
		ulong local14 = 0
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> buffer = .GetBuffer<ProjectM.Network.DiscoveredMapZoneElement>(local14) //(Entity entity)

		ProjectM.DiscoveredMapZonesEvent discoveredMapZonesEvent = ProjectM.DiscoveredMapZonesEvent.CreateEvent()
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.
		  = discoveredMapZonesEvent.

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		System.Int32 128 = 128

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.DiscoveredMapZonesEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SendClaimedAchievements(Unity.Entities.Entity userEntity, ProjectM.Network.User user)
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		System.String string = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendClaimedAchievements", "SendClaimedAchievements", "SendClaimedAchievements") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.AchievementOwner componentData = .GetComponentData<ProjectM.AchievementOwner>(local11) //(Entity entity)
		ulong local14 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> buffer = .GetBuffer<ProjectM.AchievementClaimedElement>(local14) //(Entity entity)

		ProjectM.ClaimedAchievementsEvent claimedAchievementsEvent = ProjectM.ClaimedAchievementsEvent.CreateEvent()
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.
		  = claimedAchievementsEvent.

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		System.Int32 128 = 128

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.ClaimedAchievementsEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void SendInitialUnlockedProgressionEvent(Unity.Entities.Entity userEntity, ProjectM.Network.User user)
		  = user.
		System.Byte byte0002 = user.CharacterName.bytes.offset0032.byte0002
		System.Byte byte0050 = user.CharacterName.bytes.byte0050
		  = user.

		System.String string = System.String.Format(" -- DEBUG - {0} to user: {1}, name: {2}", "SendInitialUnlockedProgressionEvent", "SendInitialUnlockedProgressionEvent", "SendInitialUnlockedProgressionEvent") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.ProgressionMapper componentData = .GetComponentData<ProjectM.ProgressionMapper>(local11) //(Entity entity)
		ulong local14 = 0
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>(local14) //(Entity entity)

		ProjectM.InitialUnlockedProgressionEvent initialUnlockedProgressionEvent = ProjectM.InitialUnlockedProgressionEvent.CreateEvent()
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.InitialUnlockedProgressionEvent>(entityManager3, local20, user) //(EntityManager entityManager, T eventData, User& toUser)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		ulong local3 = 0

		System.Byte[] byteArray = .ToByteArray()
		System.Int32 length = byteArray.Length

		netBuffer.Write(length) //(Byte source)
		System.Int32 length2 = byteArray.Length

		if (local3 < length2)
		    System.Byte local10 = byteArray[local3]

		    netBuffer.Write(local10) //(Byte source)
		    local3 += 1
		endif
        

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> buffer = .GetBuffer<ProjectM.RelicDropped>()

		System.Int32 length3 = .Length

		netBuffer.Write(length3) //(Byte source)

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_181E681C8
        endif

		ProjectM.RelicDropped item = .Item

		netBuffer.Write()
		local3 += 1

		System.Int32 length5 = .Length

		INSN_181E681C8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local4 = 0
		ulong local5 = 0

		System.Byte byte = netBuffer.ReadByte()
		System.Byte[] local8 = new System.Byte[byte]

		if (byte != constant18)

		    System.Byte byte2 = netBuffer.ReadByte()
		    local5 += 1
		    local5. = byte2
		endif
        
		ulong local11 = 0

		..ctor(local8) //(Byte[] b)
		this.SessionGuid = local11

		System.String string = .ToString()
		this.SessionGuidAsString = string

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()

		if (local5 != byte)
            goto INSN_181E5DBF0
        endif

		System.String string2 = .ToString()

		System.Boolean boolean = System.IO.Directory.Exists(string2) //(String path)

		if (boolean != False)
            goto INSN_181E5DC76
        endif

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(string2) //(String path)

		INSN_181E5DC76:

		System.String string3 = System.IO.Path.Combine(string2, "SessionId.json") //(String path1, String path2)
		System.String sessionGuidAsString = this.SessionGuidAsString

		System.IO.File.WriteAllText(string3, sessionGuidAsString) //(String path, String contents)

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped> buffer = .GetBuffer<ProjectM.RelicDropped>()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RelicType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		.ResizeUninitialized(int32) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.RelicDropped>()

		System.Byte byte3 = netBuffer.ReadByte()

		if (byte3 == constant59)
            goto INSN_181E5DDFA
        endif

		ProjectM.RelicDropped item = .Item

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		.set_Item(local5, boolean2) //(Int32 index, T value)
		local5 += 1

		INSN_181E5DDFA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void .ctor()
		this._LastUpdatedMetricsSecond = 4294967295
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._GameTags = list
		this._InitServerData = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdatePlatformData_LambdaJob0_entityQuery = constant69
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdatePlatformData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local15 = 0
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant75 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdatePlatformData_LambdaJob0", {'constant75' (constant value of type System.UInt16)}, local15, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdatePlatformData_LambdaJob0_profilerMarker = intPtr

		if (constant76 == local16)
		endif
        
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 2
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.CurrentWorldRegion>()
		local24[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local24[1] = componentType5
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>UpdateActivityLevel_LambdaJob0_entityQuery = constant94
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant104 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateActivityLevel_LambdaJob0", {'constant104' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateActivityLevel_LambdaJob0_profilerMarker = intPtr2
		System.Int64 local37 = 1
		Unity.Entities.EntityQueryDesc[] local38 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local38[0] = entityQueryDesc3
		System.Int64 local41 = 2
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local42[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygon>()
		local42[1] = componentType7
		entityQueryDesc3.All = local42

		[instruction error - managed method being called is null]
		this.<>FindDunleyPolygon_entityQuery = constant123
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local48 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local48, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindDunleyPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local52 = 0
		ulong local53 = 0
		System.Int32 constant133 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindDunleyPolygon", {'constant133' (constant value of type System.UInt16)}, local52, local53) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindDunleyPolygon_profilerMarker = intPtr3
		System.Int64 local55 = 1
		Unity.Entities.EntityQueryDesc[] local56 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local56[0] = entityQueryDesc4
		System.Int64 local59 = 2
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local60[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pylonstation>()
		local60[1] = componentType9
		entityQueryDesc4.All = local60

		[instruction error - managed method being called is null]
		this.<>UpdateActivityLevel_LambdaJob2_entityQuery = constant152
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local66 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local66, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateActivityLevel_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		ulong local70 = 0
		ulong local71 = 0
		System.Int32 constant162 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateActivityLevel_LambdaJob2", {'constant162' (constant value of type System.UInt16)}, local70, local71) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateActivityLevel_LambdaJob2_profilerMarker = intPtr4
		System.Int64 local73 = 1
		Unity.Entities.EntityQueryDesc[] local74 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local74[0] = entityQueryDesc5
		System.Int64 local77 = 2
		Unity.Entities.ComponentType[] local78 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkEventType>()
		local78[0] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local78[1] = componentType11
		entityQueryDesc5.All = local78

		[instruction error - managed method being called is null]
		this.<>NetworkEventLogging_entityQuery = constant181
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local84 = 0

		jobChunkRunWithoutJobSystemDelegate8..ctor(local84, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_NetworkEventLogging.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local85 = 0
		ulong local86 = 0
		System.Int32 constant187 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("NetworkEventLogging", {'constant187' (constant value of type System.UInt16)}, local85, local86) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>NetworkEventLogging_profilerMarker = intPtr5
		System.Int64 local88 = 1
		Unity.Entities.EntityQueryDesc[] local89 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc6 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc6..ctor()
		local89[0] = entityQueryDesc6
		System.Int64 local92 = 1
		Unity.Entities.ComponentType[] local93 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local93[0] = componentType12
		entityQueryDesc6.All = local93
		entityQueryDesc6.Options = 10

		[instruction error - managed method being called is null]
		this.<>OnGameDataInitialized_LambdaJob0_entityQuery = constant203
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local98 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local98, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local102 = 0
		ulong local103 = 0
		System.Int32 constant213 = 1

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnGameDataInitialized_LambdaJob0", {'constant213' (constant value of type System.UInt16)}, local102, local103) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnGameDataInitialized_LambdaJob0_profilerMarker = intPtr6
		System.Int64 local105 = 1
		Unity.Entities.EntityQueryDesc[] local106 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc7 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc7..ctor()
		local106[0] = entityQueryDesc7
		System.Int64 local109 = 1
		Unity.Entities.ComponentType[] local110 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local110[0] = componentType13
		entityQueryDesc7.All = local110

		[instruction error - managed method being called is null]
		this.<>UpdateLatency_LambdaJob0_entityQuery = constant229
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local115 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local115, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_UpdateLatency_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		ulong local116 = 0
		ulong local117 = 0
		System.Int32 constant235 = 1

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateLatency_LambdaJob0", {'constant235' (constant value of type System.UInt16)}, local116, local117) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateLatency_LambdaJob0_profilerMarker = intPtr7
		System.Int64 local119 = 1
		Unity.Entities.EntityQueryDesc[] local120 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc8 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc8..ctor()
		local120[0] = entityQueryDesc8
		System.Int64 local123 = 1
		Unity.Entities.ComponentType[] local124 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UpToDateUserBitMask>()
		local124[0] = componentType14
		entityQueryDesc8.All = local124
		entityQueryDesc8.Options = 2

		[instruction error - managed method being called is null]
		this.<>OnUserDisconnected_LambdaJob0_entityQuery = constant251
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local129 = 0

		jobChunkRunWithoutJobSystemDelegate12..ctor(local129, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnUserDisconnected_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		ulong local133 = 0
		ulong local134 = 0
		System.Int32 constant261 = 1

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUserDisconnected_LambdaJob0", {'constant261' (constant value of type System.UInt16)}, local133, local134) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUserDisconnected_LambdaJob0_profilerMarker = intPtr8
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local138 = 0

		jobRunWithoutJobSystemDelegate..ctor(local138, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_FindClanMembers.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local142 = 0
		ulong local143 = 0
		System.Int32 constant271 = 1

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindClanMembers", {'constant271' (constant value of type System.UInt16)}, local142, local143) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindClanMembers_profilerMarker = intPtr9
		System.Int64 local145 = 1
		Unity.Entities.EntityQueryDesc[] local146 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc9 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc9..ctor()
		local146[0] = entityQueryDesc9
		System.Int64 local149 = 1
		Unity.Entities.ComponentType[] local150 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local150[0] = componentType15
		entityQueryDesc9.All = local150
		entityQueryDesc9.Options = 10

		[instruction error - managed method being called is null]
		this.<>TryAuthenticate_LambdaJob0_entityQuery = constant287
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local155 = 0

		jobChunkRunWithoutJobSystemDelegate14..ctor(local155, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate15 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate15
		ulong local159 = 0
		ulong local160 = 0
		System.Int32 constant297 = 1

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryAuthenticate_LambdaJob0", {'constant297' (constant value of type System.UInt16)}, local159, local160) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryAuthenticate_LambdaJob0_profilerMarker = intPtr10
		System.Int64 local162 = 1
		Unity.Entities.EntityQueryDesc[] local163 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc10 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc10..ctor()
		local163[0] = entityQueryDesc10
		System.Int64 local166 = 1
		Unity.Entities.ComponentType[] local167 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local167[0] = componentType16
		entityQueryDesc10.All = local167

		[instruction error - managed method being called is null]
		this.<>TryAuthenticate_LambdaJob1_entityQuery = constant313
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate16 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local172 = 0

		jobChunkRunWithoutJobSystemDelegate16..ctor(local172, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate17 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_TryAuthenticate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate17
		ulong local176 = 0
		ulong local177 = 0
		System.Int32 constant323 = 1

		System.IntPtr intPtr11 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryAuthenticate_LambdaJob1", {'constant323' (constant value of type System.UInt16)}, local176, local177) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryAuthenticate_LambdaJob1_profilerMarker = intPtr11
		System.Int64 local179 = 1
		Unity.Entities.ComponentType[] local180 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local180[0] = componentType17

		[instruction error - managed method being called is null]
		System.Int64 local183 = 1
		this._SingletonEntityQuery_ServerRuntimeSettings_1 = constant328
		Unity.Entities.ComponentType[] local184 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local184[0] = componentType18

		[instruction error - managed method being called is null]
		System.Int64 local187 = 1
		this._SingletonEntityQuery_DayNightCycle_2 = constant333
		Unity.Entities.ComponentType[] local188 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerGameBalanceSettings>()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePlatformData_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Controller>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateActivityLevel_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.CurrentWorldRegion>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindDunleyPolygon_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygon>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateActivityLevel_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pylonstation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForNetworkEventLogging_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkEventType>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnGameDataInitialized_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 10

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateLatency_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ConnectedUser>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUserDisconnected_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.UpToDateUserBitMask>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryAuthenticate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 10

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryAuthenticate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldZoneId>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateActivityLevel_LambdaJob0_RunWithoutJobSystem_0000036F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_FindDunleyPolygon_RunWithoutJobSystem_00000378$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateActivityLevel_LambdaJob2_RunWithoutJobSystem_00000381$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_OnGameDataInitialized_LambdaJob0_RunWithoutJobSystem_00000393$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_OnUserDisconnected_LambdaJob0_RunWithoutJobSystem_000003A5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_FindClanMembers_RunWithoutJobSystem_000003AD$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_TryAuthenticate_LambdaJob0_RunWithoutJobSystem_000003B4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem
	static System.Void Initialize$<>c__DisplayClass_TryAuthenticate_LambdaJob1_RunWithoutJobSystem_000003BD$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


