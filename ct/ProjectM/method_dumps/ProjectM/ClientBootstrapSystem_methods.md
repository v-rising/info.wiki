Type: ClientBootstrapSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	VFXReplacementSettings get_VFXReplacementSettings()
		VFXReplacementSettings VFXReplacementSettings = this.<VFXReplacementSettings>k__BackingField
		return VFXReplacementSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void set_VFXReplacementSettings(VFXReplacementSettings value)
		this.<VFXReplacementSettings>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Boolean get_ConnectRequestIsEnqueued()
		  = this.
		return 
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Boolean get_HasBeenConnected()
		System.Boolean _HasBeenConnected = this._HasBeenConnected
		return _HasBeenConnected



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	Stunlock.Network.ClientConnectData get_LastConnectionData()

		if (il2cppMethodInfo != 0)
		    ulong local1 = 0

		    if (local1 < local2)
		        local1 += local1
		        local1 += 1
		    endif
            
		    this. = 
		    this.m_StatePtr = 
		    this._StatusChangedEventQuery.__seqno = 
		    il2cppMethodInfo += il2cppMethodInfo
		     += 328
		     += constant5
		endif
        
		System.Int32 80 = 80
		this. = 0
		this.m_StatePtr = 0
		this._StatusChangedEventQuery.__seqno = 0
		this._ReceivePacketQuery.__seqno = 0
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	Stunlock.Network.ClientConnectState get_ConnectionStatus()
		ProjectM.ClientCreateData _ClientCreateData = this._ClientCreateData

		if (_ClientCreateData != 0)

		    if (_ClientCreateData.PlayClientReplay != False)
		        return 4
		    endif
            
		    Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		    if (_NetClient == 0)
                goto INSN_1823EF74E
            endif

		    INSN_1823EF74E:
		    return 5



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Single get_Latency()
		Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		if (_NetClient != 0)
		    return 
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Boolean get_SkipClickToFade()
		ProjectM.ClientCreateData _ClientCreateData = this._ClientCreateData
		System.Boolean playClientReplay = _ClientCreateData.PlayClientReplay
		return playClientReplay
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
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
		    this += constant5
		endif
        
		ulong local4 = 0
		this. = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void set_SimulatedLatency(Stunlock.Network.SimulationData value)
		Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		if (_NetClient != 0)
		    ulong local3 = 0

		    if (local3 < local4)
		        local3 += local3
		        local3 += 1
		    endif
            
		endif
        
		return
		value += value
		 += 360
		 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	Stunlock.Network.ClientTransportStats GetNetworkStats()
		Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		if (_NetClient != 0)
		endif
        
		return constant7



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	ProjectM.LoadToTargetWorld GetLoadToTargetWorldConfig()
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacketBuffer>()
		local2[1] = componentType2

		[instruction error - managed method being called is null]
		this._ReceivePacketQuery = constant19

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._HailMessageAccessor = constant22

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ClientNetworkStateAccessor = constant25

		Unity.Entities.World world = base.World

		ProjectM.GameDataManager existingSystem = world.GetExistingSystem<ProjectM.GameDataManager>()
		this._GameDataManager = existingSystem

		Unity.Entities.World world2 = base.World

		Unity.Scenes.SceneSystem existingSystem2 = world2.GetExistingSystem<Unity.Scenes.SceneSystem>()
		this._SceneSystem = existingSystem2

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local20[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacket>()
		local20[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ReceivedPacketBuffer>()
		local20[2] = componentType5

		Unity.Entities.Entity entity = .CreateEntity(local20) //(ComponentType[] types)
		this._PacketPrefab = entity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		if (this._IsGameDataInitialized == local2)
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem

		    ProjectM.BootstrapUtility.GetSubsceneLoadInfo()
		    ProjectM.GameDataManager _GameDataManager = this._GameDataManager

		    if (_GameDataManager.GameDataInitialized != local2)
		        this._IsGameDataInitialized = True
		    endif
            

		    this.UpdateConnectRequest()

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _ReceivePacketQuery = this._ReceivePacketQuery

		    .DestroyEntity(_ReceivePacketQuery) //(EntityQuery entityQuery)
		    Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		    if (_NetClient == 0)
                goto INSN_1823EED98
            endif

		    Unity.Core.TimeData time = base.Time

		    if (local2 >= local15)
                goto INSN_1823EED7B
            endif
		    local2 += local2
		    local2 += 1

		    INSN_1823EED7B:
		      = local2.

		    INSN_1823EED98:

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = base.System.Collections.IEnumerator.MoveNext()
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		    ulong local28 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local21) //(IntPtr markerPtr)

		    if (constant25 != 0)
                goto INSN_1823EEF07
            endif
		    local28 += local28
		    local21 += 440
		    local21 += constant18
		      = local21.

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager3 = .EntityManager
		    ulong local32 = 0

		    .DestroyEntity(_ReceivePacketQuery) //(EntityQuery entityQuery)
		    . = 0
		    . = 5
		    return
		    throw new System.NullReferenceException()

		    INSN_1823EEF07:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		UnityEngine.Debug.Log("ClientBootstrapSystem.OnDestroy") //(Object message)
		ulong local2 = 0

		ProjectM.StressTest.Shutdown()
		Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		if (_NetClient != 0)
		endif
        
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void BeginSetupClient(ProjectM.GameBootstrap gameBootstrap)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameBootstrap, local3) //(Object x, Object y)

		if (boolean == False)
		    this.GameBootstrap = gameBootstrap
		    ulong local5 = 0

		    ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings
		    ProjectM.PrefabConversionMethod conversionMethod = gameDataSettings.ConversionMethod
		      = gameDataSettings.

		    Unity.Entities.World world = base.World
		    ulong local10 = 0
		    System.Boolean local13 = conversionMethod == 0

		    gameBootstrap.SetupTerrain()
		      = world.
		    this._ClientCreateData = world
		      = world.
		    this.<VFXReplacementSettings>k__BackingField = world

		    Unity.Entities.World world2 = base.World

		    ProjectM.Hybrid.HybridModelSystem existingSystem = world2.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()
		      = world2.

		    [instruction error - managed method being called is null]
		    existingSystem.GenderCollectionGUID = existingSystem

		    this.BeginSetupClientWorld()
		    this.ClientState = 1
		    return
		endif
        

		UnityEngine.Debug.LogError("GameBootstrap has not been initialized!") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void BeginSetupClientWorld()
		ulong local1 = 0
		this._SetupWorldState = 2
		ulong local2 = 0
		this._HasBeenConnected = local2
		ulong local4 = 0
		this._NextConnectionAttempt = local1

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("Settings.Graphics.DisableBatchedFluff", local4) //(String key, Int32 defaultValue)

		if (int == 1)

		    System.Boolean boolean = base.HasSingleton<ProjectM.Terrain.DisableFluffSingleton>()

		    if (boolean == False)

		        UnityEngine.Debug.Log("Creating Singleton: DisableBatchedFluff") //(Object message)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity entity = this.CreateEntity()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = this.AddComponent<ProjectM.Terrain.DisableFluffSingleton>(entity) //(Entity entity)
		    endif
            
		    ulong local15 = 0

		    ProjectM.GraphicsSettingsManager.InitializeGameSettings()

		    System.Boolean boolean3 = ProjectM.ClientDebugSettingsSystem.TryGetSettings(local15) //(ClientDebugSettings& settings)

		    if (boolean3 == False)
                goto INSN_1823EBCA5
            endif
		      = boolean3.
		    UnityEngine.Rendering.HighDefinition.StunlockSettings.LineOfSightEnabled = 

		    INSN_1823EBCA5:

		    ProjectM.UI.DisableUISettingsSingleton disableUISettingsSingleton = ProjectM.UI.DisableUISettingsSingleton.CreateFromPlayerSettings()
		    System.Boolean hideLogs = disableUISettingsSingleton.HideLogs
		    System.Boolean hideHUDMenus = disableUISettingsSingleton.HideHUDMenus

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.Entity entity2 = this.CreateEntity()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean4 = this.AddComponentData<ProjectM.UI.DisableUISettingsSingleton>()
		    ProjectM.GameBootstrap gameBootstrap = this.GameBootstrap

		    Unity.Entities.World world = base.World

		    gameBootstrap.SetupClientWorld()

		    Unity.Entities.World world2 = base.World

		    Unity.Entities.EntityManager entityManager5 = world2.EntityManager

		    Unity.Entities.Entity entity3 = world2.CreateEntity()

		    Unity.Entities.World world3 = base.World

		    Unity.Entities.EntityManager entityManager6 = world3.EntityManager
		    ulong local43 = 0

		    System.Boolean boolean5 = world3.AddComponentData<ProjectM.Network.ClientNetworkState>(entity3, local43) //(Entity entity, T componentData)

		    Unity.Entities.World world4 = base.World
		    ulong local48 = 0

		    Unity.Entities.EntityManager entityManager7 = world4.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedServerFrame> dynamicBuffer = .AddBuffer<ProjectM.Network.ReceivedServerFrame>(local48) //(Entity entity)

		    Unity.Entities.World world5 = base.World
		    ulong local53 = 0

		    Unity.Entities.EntityManager entityManager8 = world5.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Network.OutgoingNetBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.Network.OutgoingNetBuffer>(local53) //(Entity entity)
		    System.Int64 local56 = 0x186A0

		    .ResizeUninitialized(local56) //(Int32 length)
		    ProjectM.ClientCreateData _ClientCreateData = this._ClientCreateData

		    if (_ClientCreateData.PlayClientReplay != False)
                goto INSN_1823EBF46
            endif

		    if (_ClientCreateData.RecordClientReplay == False)
                goto INSN_1823EC0B6
            endif

		    Unity.Entities.World world6 = base.World

		    Unity.Entities.EntityManager entityManager9 = world6.EntityManager
		    System.Int64 local63 = 1
		    Unity.Entities.ComponentType[] local64 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Replays.ClientReplayRecorderEnabled>()
		    local64[0] = componentType

		    Unity.Entities.Entity entity4 = .CreateEntity(local64) //(ComponentType[] types)

		    INSN_1823EBF46:

		    Unity.Entities.World world7 = base.World

		    Unity.Entities.EntityManager entityManager10 = world7.EntityManager

		    Unity.Entities.Entity entity5 = world7.CreateEntity()

		    Unity.Entities.World world8 = base.World

		    Unity.Entities.EntityManager entityManager11 = world8.EntityManager
		    ProjectM.ClientCreateData _ClientCreateData2 = this._ClientCreateData

		    if (_ClientCreateData2 != 0)
                goto INSN_1823EBFD0
            endif
		    ulong local81 = 0
		    _ClientCreateData2.ClientReplayFilePath = local81
		    _ClientCreateData2.ClientReplayFilePath = 
		    _ClientCreateData2.ClientReplayFilePath = local81
		    _ClientCreateData2.ClientReplayFilePath = 
		    _ClientCreateData2.ClientReplayFilePath = local81
		    _ClientCreateData2.ClientReplayFilePath = 
		    _ClientCreateData2.ClientReplayFilePath = local81
		    _ClientCreateData2.ClientReplayFilePath = 

		    if (_ClientCreateData2 != 0)
                goto INSN_1823EC040
            endif
		    _ClientCreateData2.ClientReplayFilePath = local81

		    System.Boolean boolean6 = .AddComponentData<ProjectM.Replays.ClientReplayPlayerEnabled>()

		    INSN_1823EC0B6:
		    ProjectM.ClientCreateData _ClientCreateData3 = this._ClientCreateData

		    if (_ClientCreateData3.QuickStartup == False)
                goto INSN_1823EC130
            endif

		    Unity.Entities.World world9 = base.World

		    Unity.Entities.EntityManager entityManager12 = world9.EntityManager
		    System.Int64 local88 = 1
		    Unity.Entities.ComponentType[] local89 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.QuickStartup>()
		    local89[0] = componentType2

		    Unity.Entities.Entity entity6 = .CreateEntity(local89) //(ComponentType[] types)

		    INSN_1823EC130:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void FinalizeSetupClient()
		ulong local2 = 0
		ulong local3 = 0

		if (this._SetupWorldState == 2)
		    this._SetupWorldState = 3

		    Unity.Entities.World world = base.World

		    Unity.Scenes.SceneSystemGroup existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()

		    Unity.Entities.World world2 = base.World

		    ProjectM.GameDataSubSceneSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSubSceneSystem>()

		    Unity.Entities.World world3 = base.World

		    ProjectM.SceneLoadSystem existingSystem3 = world3.GetExistingSystem<ProjectM.SceneLoadSystem>()
		    ulong local16 = 0

		    ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		    if (gameDataSettings.UseSubscenesForUI == local3)

		        Unity.Entities.World world4 = base.World
		        ProjectM.GameBootstrap gameBootstrap = this.GameBootstrap
		        ProjectM.WeakAssetReference`1<UnityEngine.GameObject> hUDConversionPrefab = gameBootstrap.HUDConversionPrefab

		        ProjectM.GameDataBootstrap.ConvertWithoutSubScenes(world4, hUDConversionPrefab) //(World targetWorld, WeakAssetReference`1 conversionPrefab)
		        ulong local23 = 0

		        ProjectM.GameDataSettings gameDataSettings2 = ProjectM.SettingsManager.GameDataSettings

		        if (gameDataSettings2.ConversionMethod != local3)
                    goto INSN_1823ED177
                endif
		        ProjectM.GameBootstrap gameBootstrap2 = this.GameBootstrap
		        ulong local27 = 0

		        ProjectM.GameDataBootstrap gameDataBootstrap = gameBootstrap2.GetGameDataBootstrap(local27) //(Boolean displayDialogOnError)
		        System.Collections.Generic.List`1<Unity.Scenes.SubScene> gameDataSubScenes = gameDataBootstrap.GameDataSubScenes

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_1823ED0E4
                endif

		        existingSystem2.LoadGameDataSubSceneAsync()
		    endif
            
		    ProjectM.GameBootstrap gameBootstrap3 = this.GameBootstrap
		    Unity.Scenes.SubScene hUDSubScene = gameBootstrap3.HUDSubScene
		    ulong local36 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(hUDSubScene, local36) //(Object x, Object y)

		    if (boolean2 != False)
		        ulong local38 = 0

		        System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		        if (isBatchMode == False)
		            ProjectM.GameBootstrap gameBootstrap4 = this.GameBootstrap

		            Unity.Entities.Entity entity = existingSystem3.LoadSceneAsync()

		            existingSystem.Update()

		            existingSystem3.Update()

		            INSN_1823ED0E4:
		            local3 += 1
		            ulong local44 = 0

		            .Dispose()

		            if (local3 != 0)
                        goto INSN_1823ED317
                    endif

		            if (local3 == 0)
                        goto INSN_1823ED177
                    endif
		            System.Int32 -1 = 4294967295

		            if ( == 306)
                        goto INSN_1823ED1FA
                    endif

		            INSN_1823ED177:
		            ulong local46 = 0

		            ProjectM.GameDataBootstrap gameDataBootstrap2 = .GetGameDataBootstrap(local46) //(Boolean displayDialogOnError)

		            Unity.Entities.World world5 = .World
		            ulong local50 = 0

		            gameDataBootstrap2.CopyConvertedPrefabsIntoTargetWorld()

		            INSN_1823ED1FA:
		              = world5.
		            ulong local52 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(gameDataBootstrap2, local52) //(Object x, Object y)

		            if (boolean3 == False)
                        goto INSN_1823ED281
                    endif
		              = local52.

		            Unity.Entities.Entity entity2 = existingSystem3.LoadSceneAsync()

		            INSN_1823ED281:

		            existingSystem.Update()

		            existingSystem3.Update()
		            ulong local55 = 0

		            ProjectM.LogCatcher.ClientStarted()
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_1823ED317:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Boolean HasLoadedAllChunks(Unity.Entities.Entity userEntity)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		System.Int32 version = componentData.PreviouslyControlled.Version

		System.Boolean boolean = .TryGetSyncedEntity(local2) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(entityManager2, local2, local3) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        if (boolean2 != False)
                    goto INSN_1823ED5DA
                endif

		        if (boolean2 != False)
                    goto INSN_1823ED5E0
                endif
		    endif
            
		    ulong local14 = 0
		    return local14

		    INSN_1823ED5DA:

		    INSN_1823ED5E0:

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    Unity.Entities.World world = base.World

		    Unity.Scenes.SceneSystem existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystem>()

		    Unity.Entities.World world2 = base.World

		    Unity.Entities.EntityManager entityManager3 = world2.EntityManager
		    Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<Unity.Entities.SceneTag>()
		    local24[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		    local24[1] = componentType2

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.LoadTerrainChunkRequest> nativeArray2 = .ToComponentDataArray<ProjectM.Terrain.LoadTerrainChunkRequest>()

		    [instruction error - managed method being called is null]

		    if (local34 == 0)
		        local2 += 1
		    endwhile
            
		    goto INSN_1823ED77A
            

		    System.Boolean isSceneLoaded = existingSystem.IsSceneLoaded()
		    local2 += 1

		    INSN_1823ED77A:
		    local2 += 1
		    throw new System.MissingMethodException()

		    if (constant50 != 0)
                goto INSN_1823ED883
            endif

		    if (local2 == 0)
                goto INSN_1823ED7C7
            endif
		    System.Int32 -1 = 4294967295

		    if (-1 != 298)
                goto INSN_1823ED7C0
            endif

		    INSN_1823ED7C0:

		    if (-1 == 296)
                goto INSN_1823ED7BE
            endif

		    INSN_1823ED7C7:
		    throw new System.MissingMethodException()

		    if (constant58 != 0)
                goto INSN_1823ED88E
            endif

		    if (local2 == 0)
                goto INSN_1823ED80F
            endif
		    System.Int32 -1 = 4294967295

		    if (-1 != 298)
                goto INSN_1823ED806
            endif

		    INSN_1823ED806:

		    if (-1 != 296)
                goto INSN_1823ED80F
            endif

		    INSN_1823ED80F:

		    .Dispose()

		    if (constant66 != 0)
                goto INSN_1823ED899
            endif

		    if (local2 != 0)
		        System.Int32 -1 = 4294967295
		        throw new System.NullReferenceException()

		        INSN_1823ED883:

		        INSN_1823ED88E:

		        INSN_1823ED899:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void Connect(Stunlock.Network.ConnectAddress connectAddress, System.UInt64 platformId, System.Byte[] sessionTicket, System.String password)
		System.Int32 80 = 80
		ProjectM.GameBootstrap gameBootstrap = this.GameBootstrap
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameBootstrap, local8) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.ClientCreateData _ClientCreateData = this._ClientCreateData

		    if (_ClientCreateData.PlayClientReplay == False)

		        if (this._NetClient != 0)
		            ProjectM.ClientCreateData _ClientCreateData2 = this._ClientCreateData

		            if (_ClientCreateData2 != 0)

		                if (_ClientCreateData2.PlayClientReplay == False)
		                endif
                        
		                Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		                if (_NetClient == 0)
                            goto INSN_1823EC562
                        endif

		                if (_ClientCreateData2 == 5)
                            goto INSN_1823EC562
                        endif
		            endif
                    
		            System.Int32 88 = 88
		            Stunlock.Network.IClientNetworkLayer _NetClient2 = this._NetClient
		            this._RequestedDisconnect = True

		            if (_NetClient2 == 0)
                        goto INSN_1823EC523
                    endif

		            INSN_1823EC523:
		            . = 1
		        else

		            this.CreateNetClient()
		        endif
                
		          = connectAddress.
		        System.Byte byte0028 = connectAddress.Address.bytes.byte0028
		        ulong local21 = 0

		        System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()
		        ulong local23 = 0
		        System.Int32 88 = 88

		        ..ctor(local23) //(T value)
		        this._QueuedConnectRequest = 0
		        this. = platformId
		        this. = 0
		        this. = platformId
		        this. = 0
		        this.RetryAttempts = 0

		        Unity.Core.TimeData time = base.Time
		        this._NextConnectionAttempt = constant58
		        ProjectM.GameBootstrap gameBootstrap2 = this.GameBootstrap

		        System.Boolean shouldHaveDedicatedServerRunning = gameBootstrap2.ShouldHaveDedicatedServerRunning
		        this.ClientState = gameBootstrap2

		        this.UpdateConnectRequest()
		    else

		        UnityEngine.Debug.LogWarning("Playing replay, shouldn't call connect!") //(Object message)
		    else

		        UnityEngine.Debug.LogError("GameBootstrap has not been initialized!") //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void CreateNetClient()
		ulong local1 = 0

		UnityEngine.Debug.Log("Creating NetClient.") //(Object message)
		Stunlock.Network.ClientDataReceivedDelegate clientDataReceivedDelegate = new Stunlock.Network.ClientDataReceivedDelegate()

		clientDataReceivedDelegate..ctor(this, {'OnDataReceivedClient' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ClientConnectedDelegate clientConnectedDelegate = new Stunlock.Network.ClientConnectedDelegate()

		clientConnectedDelegate..ctor(this, {'OnClientConnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ClientDisconnectedDelegate clientDisconnectedDelegate = new Stunlock.Network.ClientDisconnectedDelegate()

		clientDisconnectedDelegate..ctor(this, {'OnClientDisconnected' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Stunlock.Network.ClientLoadingDataDelegate clientLoadingDataDelegate = new Stunlock.Network.ClientLoadingDataDelegate()

		clientLoadingDataDelegate..ctor(this, {'OnLoadingDataReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.GameBootstrap gameBootstrap = this.GameBootstrap
		ProjectM.EditorSettings EditorSettings = gameBootstrap.<EditorSettings>k__BackingField
		ulong local13 = 0
		System.Single local14 =  / 1000
		System.Single local15 =  / 1000

		ProjectM.EditorSettings editorSettings = ProjectM.SettingsManager.EditorSettings

		if (editorSettings.UseLidgrenNetwork == False)
		    Stunlock.Network.Steam.ClientSteamTransportLayer clientSteamTransportLayer = new Stunlock.Network.Steam.ClientSteamTransportLayer()
		    local15 = local14

		    clientSteamTransportLayer..ctor()
		else
		    ulong local19 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    ulong local23 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient2 = clientSettings2.GameClient
		    Stunlock.Network.Lidgren.LidgrenClient lidgrenClient = new Stunlock.Network.Lidgren.LidgrenClient()
		    local15 = local14

		    lidgrenClient..ctor()
		endif
        
		Stunlock.Network.ClientNetworkLayer clientNetworkLayer = new Stunlock.Network.ClientNetworkLayer()

		clientNetworkLayer..ctor()
		this._NetClient = clientNetworkLayer
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnLoadingDataReceived(Stunlock.Network.NetBufferIn& loadingData)
		this.ClientState = 8

		System.Boolean boolean = ProjectM.Network.ServerLoadProgress.Deserialize()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void UpdateConnectRequest()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if ( != local1)
		    ProjectM.GameBootstrap gameBootstrap = this.GameBootstrap

		    System.Boolean shouldHaveDedicatedServerRunning = gameBootstrap.ShouldHaveDedicatedServerRunning

		    if (shouldHaveDedicatedServerRunning != False)
		          = .

		        System.Boolean boolean = System.IO.File.Exists()

		        if (boolean == False)

		            Unity.Core.TimeData time = base.Time

		            if (boolean > False)
                        goto INSN_1823EF65F
                    endif
		        endif
                

		        Unity.Core.TimeData time2 = base.Time

		        if (boolean > False)
                    goto INSN_1823EF65F
                endif

		        T value = .Value
		        this._LastConnectData = constant25
		          = .
		        this._LastConnectData = 
		          = .
		        this._LastConnectData = constant25
		          = .
		        this._LastConnectData = 
		          = .
		        this._LastConnectData = constant25
		        System.Int32 88 = 88
		        this._SetClientStateToRunning = local2

		        ..ctor()
		        ulong local18 = 0
		        ulong local20 = 0

		        ..ctor(local1, local20) //(NativeArray`1 buffer, Int32 bitsOffset)
		        System.Int64 local22 = 30

		        .Write(local22) //(Byte source)

		        ProjectM.HailMessageStruct_Client.FromConnectData()

		        ProjectM.HailMessageStruct_Client.Serialize(local18, local1) //(NetBufferOut& netBufferOut, HailMessageStruct_Client& hailData)
		        Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		        if (local2 >= local26)
                    goto INSN_1823EF53C
                endif
		        local2 += local2
		        local2 += 1

		        INSN_1823EF53C:
		          = local2.

		        System.String string = System.String.Format("Connecting to: {0}", local2) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)
		        this.ClientState = 3
		        this.DisconnectChangeReason = 0
		        this.DisconnectReasonExtraData = local2
		        ulong local31 = 0
		        local31 += local31
		        string += constant39
		        throw new System.MissingMethodException()

		        if (constant52 != 0)
                    goto INSN_1823EF698
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_1823EF698:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void Disconnect(System.Boolean graceful, Stunlock.Network.ConnectionStatusChangeReason reason)
		System.Int32 88 = 88
		Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient
		this._RequestedDisconnect = graceful

		if (_NetClient != 0)
		endif
        
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Boolean SendPacketToServer(Unity.Collections.NativeArray`1<System.Byte> data, System.Int32 lengthBits, System.Boolean reliable)
		ulong local4 = 0

		if (this._NetClient != local4)
		    ProjectM.ClientCreateData _ClientCreateData = this._ClientCreateData

		    if (_ClientCreateData != 0)

		        if (_ClientCreateData.PlayClientReplay == False)
		        endif
                
		        Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient

		        if (_NetClient == 0)
                    goto INSN_1823EF079
                endif

		        if (_ClientCreateData != 4)
                    goto INSN_1823EF079
                endif
		    endif
            

		    ..ctor()
		    Stunlock.Network.IClientNetworkLayer _NetClient2 = this._NetClient
		    ulong local11 = 0

		    if (local11 >= local12)
                goto INSN_1823EF037
            endif
		    local11 += local11
		    local11 += 1

		    INSN_1823EF037:
		      = local11.
		    System.Boolean local14 = local11 != 3
		     += constant18
		    local14 += constant15
		endif
        
		System.Int64 local15 = 1
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnClientConnected(Stunlock.Network.NetBufferIn& hailData)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local5 = 1
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StatusChangedEvent>()
		local6[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local6) //(ComponentType[] types)
		this.ClientState = 4

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.Network.StatusChangedEvent>()

		System.Int32 lengthBytes = hailData.LengthBytes

		System.String string = System.String.Format("Client: {0} HailMessageSize: {1}", local14, lengthBytes) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		System.Int32 m_bitLength = hailData.m_bitLength
		System.Int32 m_readPosition = hailData.m_readPosition

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    m_bitLength -= m_readPosition

		    if (m_bitLength > 0)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.NetworkUtilities.SetupHailMessage(entityManager3, hailData) //(EntityManager entityManager, NetBufferIn& netBufferIn)
		        return
		    endif
            

		    UnityEngine.Debug.LogError("HailData was null on connect.") //(Object message)
		    Stunlock.Network.IClientNetworkLayer _NetClient = this._NetClient
		    . = 1
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnClientDisconnected(Stunlock.Network.ConnectionStatusChangeReason connectionStatusChangeReason, System.String extraData)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StatusChangedEvent>()
		ulong local7 = 0
		local5[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local5) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.Network.StatusChangedEvent>(entity, local7) //(Entity entity, T componentData)
		ulong local13 = 0

		System.String string = System.String.Format("Client: {0} Reason: {1} - {2}", local12, local12, extraData) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.Log(string) //(Object message)

		if (connectionStatusChangeReason != constant34)
		    System.Boolean local16 = connectionStatusChangeReason == constant35
		endif
        

		if (1 == 0)
            goto INSN_1823EE04C
        endif
		System.Int32 retryAttempts = this.RetryAttempts

		if (retryAttempts >= 5)
            goto INSN_1823EE04C
        endif
		retryAttempts += 1
		this.RetryAttempts = retryAttempts
		System.Object[] local18 = new System.Object[5]

		if (local18 == 0)
            goto INSN_1823EDDEE
        endif

		if (local18 == 0)
            goto INSN_1823EE116
        endif

		INSN_1823EDDEE:
		local18[0] = local18

		if (extraData == 0)
            goto INSN_1823EDE24
        endif

		if (local18 == 0)
            goto INSN_1823EE136
        endif

		INSN_1823EDE24:
		local18[1] = extraData

		if (local18 == 0)
            goto INSN_1823EDE7C
        endif

		if (local18 == 0)
            goto INSN_1823EE156
        endif

		INSN_1823EDE7C:
		local18[2] = local18
		System.Int32 retryAttempts2 = this.RetryAttempts

		if (retryAttempts2 == 0)
            goto INSN_1823EDED0
        endif

		if (retryAttempts2 == 0)
            goto INSN_1823EE176
        endif

		INSN_1823EDED0:
		local18[3] = retryAttempts2

		if (local21 == 0)
            goto INSN_1823EDF22
        endif

		if (local21 == 0)
            goto INSN_1823EE196
        endif

		INSN_1823EDF22:
		local18[4] = local21

		System.String string2 = System.String.Format("Got {0} error on connect. Reason: {1} Retrying in {2} seconds. Retry attempt: {3}/{4}", local18) //(String format, Object[] args)

		UnityEngine.Debug.Log(string2) //(Object message)
		this._SetClientStateToRunning = False

		Unity.Core.TimeData time = base.Time
		ulong local27 = 0
		System.Int32 88 = 88
		  = this.
		  = this.

		..ctor(local27) //(T value)
		this._QueuedConnectRequest = 0
		this. = 0
		this. = 0
		this. = 0
		this. = 0

		INSN_1823EE04C:

		if (this._RequestedDisconnect != False)
            goto INSN_1823EE0A8
        endif

		if (local18 != 13)
            goto INSN_1823EE06C
        endif

		ProjectM.Network.VersionMismatchError versionMismatchError = ProjectM.Network.VersionMismatchError.Deserialize()
		this.VersionMismatchError = versionMismatchError

		INSN_1823EE06C:
		this._SetClientStateToRunning = False
		this.DisconnectReasonExtraData = local21
		this.ClientState = 6
		this.DisconnectChangeReason = local18
		System.Int32 88 = 88

		INSN_1823EE0A8:
		. = 1
		return
		throw new System.NullReferenceException()

		INSN_1823EE116:

		INSN_1823EE136:

		INSN_1823EE156:

		INSN_1823EE176:

		INSN_1823EE196:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnDataReceivedClient(Stunlock.Network.NetBufferIn& netBufferIn)

		System.Boolean boolean = base.HasSingleton<ProjectM.GameDataInitializedSingleton>()

		if (boolean != False)

		    System.Byte byte = netBufferIn.ReadByte()

		    if (byte == constant9)

		        this.OnStateSyncReceived(netBufferIn) //(NetBufferIn& netBufferIn)
		    else

		        if (byte == constant10)

		            this.OnReliableEventsReceived(netBufferIn) //(NetBufferIn& netBuffer)
		        else

		            System.String string = System.String.Format("OnDataReceivedClient - Incorrect packetType: {0} received.", byte) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                

		        UnityEngine.Debug.LogException()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnStateSyncReceived(Stunlock.Network.NetBufferIn& netBufferIn)
		System.Int32 m_bitLength = netBufferIn.m_bitLength
		ulong local3 = 0
		System.Int32 m_readPosition = netBufferIn.m_readPosition

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _PacketPrefab = this._PacketPrefab
		ulong local9 = 0

		Unity.Entities.Entity entity = this.Instantiate(_PacketPrefab) //(Entity srcEntity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		m_bitLength -= m_readPosition

		this.SetComponentData<ProjectM.Network.ReceivedPacket>(entity, local9) //(Entity entity, T componentData)
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> buffer = this.GetBuffer<ProjectM.Network.ReceivedPacketBuffer>(local13) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = this.Reinterpret<System.Byte>()

		System.Int32 positionInBytes = netBufferIn.PositionInBytes

		System.Int32 lengthBytes = netBufferIn.LengthBytes
		ulong local21 = 0

		System.Int32 positionInBytes2 = netBufferIn.PositionInBytes
		lengthBytes -= positionInBytes2

		Unity.Collections.NativeArray`1<T> subArray = .GetSubArray(local21, positionInBytes) //(Int32 start, Int32 length)

		.CopyFrom(local21) //(NativeArray`1 v)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	Unity.Entities.DynamicBuffer`1<System.Byte> CreateReceivedPacketEntity(System.Int32 lengthBits)
		ulong local2 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = lengthBits.EntityManager
		  = lengthBits.

		Unity.Entities.Entity entity = .Instantiate(local4) //(Entity srcEntity)

		Unity.Entities.EntityManager entityManager2 = lengthBits.EntityManager

		.SetComponentData<ProjectM.Network.ReceivedPacket>()

		Unity.Entities.EntityManager entityManager3 = lengthBits.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.ReceivedPacketBuffer> buffer = .GetBuffer<ProjectM.Network.ReceivedPacketBuffer>()

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()
		this. = constant19
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnReliableEventsReceived(Stunlock.Network.NetBufferIn& netBuffer)

		netBuffer.ReadPadBits()

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 positionInBytes = netBuffer.PositionInBytes

		System.Int32 lengthBytes = netBuffer.LengthBytes

		System.Int32 positionInBytes2 = netBuffer.PositionInBytes
		lengthBytes -= positionInBytes2
		ulong local13 = 0

		System.UInt32 uInt32 = netBuffer.HashData(positionInBytes, lengthBytes, local13) //(Int32 startByte, Int32 lengthBytes, UInt32 seed)

		if (int32 == uInt32)
		    System.Int32 3 = 3

		    netBuffer..ctor(3) //(Allocator label)

		    NetworkEvents_Serialize.DeserializeNetworkEvent()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    [instruction error - managed method being called is null]

		    this.Dispose()
		else

		    System.String string = System.String.Format("NetworkEvent Packet Validation - Malformed packet {0} Expected {1}", uInt32, uInt32) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StatusChangedEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant25
		this._StatusChangedEventQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientBootstrapSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.StatusChangedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


