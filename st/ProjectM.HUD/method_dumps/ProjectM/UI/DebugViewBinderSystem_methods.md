Type: DebugViewBinderSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	ProjectM.UI.DebugViewCategory get_EnabledDebugModes()
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = this._EnabledDebugModes
		return _EnabledDebugModes



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void set_EnabledDebugModes(ProjectM.UI.DebugViewCategory value)
		this._EnabledDebugModes = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	ProjectM.UI.DebugViewCategory get_LastEnabledDebugViewModes()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void set_LastEnabledDebugViewModes(ProjectM.UI.DebugViewCategory value)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._AllClientEntitiesDisabled = constant17
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		this._AllClientEntitiesEnabled = constant24
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[0] = componentType3

		[instruction error - managed method being called is null]
		this._AllClientUsers = constant31
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local11[0] = componentType4
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_18143174A
            endif
		endif
        
		local10[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._AllClientNetworkedEntities = constant46

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._ClientTerrainManager = existingSystem

		this.UpdateServerWorld()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void UpdateServerWorld()
		ulong local2 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", local2) //(String name, Boolean includeInactive)
		ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData = this._ServerData

		if (_ServerData != 0)
		else
		    ulong local6 = 0
		endif
        

		if (local6 == world)
            goto INSN_1814326A9
        endif

		if (_ServerData == 0)
            goto INSN_18143264E
        endif

		_ServerData.Dispose()

		INSN_18143264E:
		this._ServerData = 0

		if (world == 0)
            goto INSN_1814326A9
        endif
		ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess serverWorldAccess = new ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess()

		serverWorldAccess..ctor(world) //(World serverWorld)
		this._ServerData = serverWorldAccess

		INSN_1814326A9:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Boolean IsModeEnabled(ProjectM.UI.DebugViewCategory mode)
		ProjectM.UI.DebugViewCategory _EnabledDebugModes = this._EnabledDebugModes
		System.Boolean local3 = _EnabledDebugModes == mode
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0

		if (this._EnabledDebugModes != local1)

		    this.UpdateServerWorld()

		    if (this._EnabledDebugModes == 1)
		        ulong local7 = 0
		        this.DebugViewData = local7
		        this. = local7
		    else
		        ulong local8 = 0

		        System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		        System.Int32 _FpsCounter = this._FpsCounter
		        ulong local11 = 0
		        this.DebugViewData = _FpsCounter
		        this._FpsCounter = local1

		        System.Double realtimeSinceStartupAsDouble2 = UnityEngine.Time.realtimeSinceStartupAsDouble
		        ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData = this._ServerData

		        if (_ServerData != 0)
		            ProjectM.ServerSimulationSystemGroup serverSimulationSystemGroup = _ServerData.ServerSimulationSystemGroup
		            ProjectM.ServerInitializationSystemGroup serverInitializationSystemGroup = _ServerData.ServerInitializationSystemGroup
		        endif
                
		        this. = local5

		        Unity.Entities.World world = base.World

		        System.Single clientFrameTimeMs = ProjectM.PerformanceMonitoringUtility.GetClientFrameTimeMs(world) //(World world)
		        this. = clientFrameTimeMs
		    endif
            
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes = this._EnabledDebugModes

		    if (_EnabledDebugModes != 1)
                goto INSN_1814319F8
            endif
		    ulong local21 = 0
		    this.DebugViewData.Entities = local21
		    this.DebugViewData.Entities.ServerEntitiesEnabled = local21
		    this.DebugViewData.Entities.ClientEntitiesDisabled = local21

		    INSN_1814319F8:

		    System.Int32 int32 = .CalculateEntityCount()
		    this.DebugViewData.Entities.ClientEntitiesDisabled = int32

		    System.Int32 int322 = .CalculateEntityCount()
		    this.DebugViewData.Entities.ClientEntitiesEnabled = int322
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes2 = this._EnabledDebugModes

		    if (_EnabledDebugModes2 != 1)
                goto INSN_181431A2F
            endif
		    ulong local27 = 0
		    this.DebugViewData.Archetype = local27

		    INSN_181431A2F:
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData2 = this._ServerData

		    if (_ServerData2 == 0)
                goto INSN_181431A41
            endif

		    INSN_181431A41:

		    System.Nullable`1<System.Int32> archetypeCount = this.GetArchetypeCount(local1) //(World serverWorld)
		    this.DebugViewData.Archetype = archetypeCount

		    Unity.Entities.World world2 = base.World

		    System.Nullable`1<System.Int32> archetypeCount2 = this.GetArchetypeCount(world2) //(World serverWorld)
		    ulong local36 = 0

		    System.Int32 valueOrDefault = .GetValueOrDefault(local36) //(T defaultValue)
		    this.DebugViewData.Archetype.ClientArchetypeCount = valueOrDefault
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes3 = this._EnabledDebugModes

		    if (_EnabledDebugModes3 != 1)
                goto INSN_181431AC8
            endif
		    ulong local39 = 0
		    this.DebugViewData.Network = local39
		    this.DebugViewData.Network.ServerNetworkedEntities = local39
		    this.DebugViewData.Network.ClientNetworkedEntities = local39
		    this. = local39
		    this. = local39
		    this.DebugViewData.Network.ClientNetworkStatsString = local39
		    this.DebugViewData.Network.ServerNetworkStatsString = local39

		    INSN_181431AC8:
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData3 = this._ServerData

		    if (_ServerData3 == 0)
                goto INSN_181431B04
            endif

		    System.Int32 int323 = .CalculateEntityCount()

		    ..ctor(int323) //(T value)

		    INSN_181431B04:
		    this.DebugViewData.Network.ServerUsers = local1
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData4 = this._ServerData

		    if (_ServerData4 == 0)
                goto INSN_181431B55
            endif
		    ProjectM.ServerBootstrapSystem serverBootstrapSystem = _ServerData4.ServerBootstrapSystem
		    System.Int32 maxUsers = serverBootstrapSystem.MaxUsers

		    serverBootstrapSystem..ctor(maxUsers) //(T value)

		    INSN_181431B55:
		    this.DebugViewData.Network.MaxServerUsers = local1

		    System.Int32 int324 = .CalculateEntityCount()
		    this.DebugViewData.Network.ClientUsers = int324
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData5 = this._ServerData

		    if (_ServerData5 == 0)
                goto INSN_181431BC4
            endif
		    ProjectM.Network.SetupNetworkIdSystem networkedServerSystem = _ServerData5.NetworkedServerSystem

		    System.Int32 maxIds = networkedServerSystem.MaxIds

		    networkedServerSystem..ctor(maxIds) //(T value)
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData6 = this._ServerData

		    INSN_181431BC4:

		    if (_ServerData6 == 0)
                goto INSN_181431C0F
            endif
		    ProjectM.Network.SetupNetworkIdSystem networkedServerSystem2 = _ServerData6.NetworkedServerSystem

		    System.Int32 numOfFreeIds = networkedServerSystem2.NumOfFreeIds

		    networkedServerSystem2..ctor(numOfFreeIds) //(T value)

		    INSN_181431C0F:

		    if ( == local1)
                goto INSN_181431C46
            endif
		    local1 -= local1

		    local1..ctor(local1) //(T value)

		    INSN_181431C46:
		    this.DebugViewData.Network.ServerNetworkedEntities = local1

		    System.Int32 int325 = .CalculateEntityCount()
		    this.DebugViewData.Network.ClientNetworkedEntities = int325

		    Unity.Entities.World world3 = base.World

		    ProjectM.ClientBootstrapSystem existingSystem = world3.GetExistingSystem<ProjectM.ClientBootstrapSystem>()

		    if (existingSystem != 0)
                goto INSN_181431C94
            endif
		    this.DebugViewData.Network = local1

		    INSN_181431C94:

		    Stunlock.Network.ClientTransportStats networkStats = existingSystem.GetNetworkStats()

		    System.Single latency = existingSystem.Latency

		    System.Int32 int326 = UnityEngine.Mathf.CeilToInt(latency) //(Single f)
		    this.DebugViewData.Network = int326

		    Stunlock.Network.ClientConnectState connectionStatus = existingSystem.ConnectionStatus
		    this.DebugViewData.Network.ClientConnectState = connectionStatus

		    if (existingSystem == 0)
                goto INSN_181431F53
            endif
		    System.Int64 local69 = 8
		    System.Object[] local70 = new System.Object[8]

		    System.String string = .ToString("N1") //(String format)
		    local70[0] = string

		    System.String string2 = .ToString("N1") //(String format)
		    local70[1] = string2
		    local70[2] = local75
		    local75 = local76
		    local75 = local76
		    local70[3] = local75
		    System.Int32 messagesSentPerSecond = networkStats.MessagesSentPerSecond
		    local75 = messagesSentPerSecond
		    messagesSentPerSecond = local75
		    local70[4] = local75
		    System.Int32 messagesReceivedPerSecond = networkStats.MessagesReceivedPerSecond
		    local75 = messagesReceivedPerSecond
		    messagesReceivedPerSecond = local75
		    local70[5] = local75
		    System.Int32 packetsSentPerSecond = networkStats.PacketsSentPerSecond
		    local75 = packetsSentPerSecond
		    packetsSentPerSecond = local75
		    local70[6] = local75
		    System.Int32 packetsReceivedPerSecond = networkStats.PacketsReceivedPerSecond
		    local70[7] = packetsReceivedPerSecond

		    System.String string3 = System.String.Format("C kB/s S/R: {0} / {1} ({2} / {3}) M/s: {4} / {5} P/s: {6} / {7}", local70) //(String format, Object[] args)
		    this.DebugViewData.Network.ClientNetworkStatsString = string3

		    INSN_181431F53:
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes4 = this._EnabledDebugModes

		    if (_EnabledDebugModes4 != 1)
                goto INSN_181431F86
            endif
		    ulong local84 = 0
		    this.DebugViewData.Chunks = local84
		    this.DebugViewData.Chunks.ServerChunksRequested = local84
		    this.DebugViewData.Chunks.ServerChunksLoaded = local84
		    this.DebugViewData.Chunks.ClientChunksTotal = local84
		    this.DebugViewData.Chunks.ClientChunksLoaded = local84

		    INSN_181431F86:
		    ProjectM.UI.DebugViewBinderSystem/ServerWorldAccess _ServerData7 = this._ServerData

		    if (_ServerData7 == 0)
                goto INSN_181431F98
            endif

		    INSN_181431F98:

		    this.GetChunksLoadedInfo()

		    Unity.Entities.World world4 = base.World

		    this.GetChunksLoadedInfo()
		    this.DebugViewData.Chunks.ClientChunksLoaded = local1
		    this.DebugViewData.Chunks.ClientChunksRequested = local1
		    this.DebugViewData.Chunks.ClientChunksTotal = local1
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes5 = this._EnabledDebugModes

		    if (_EnabledDebugModes5 != 1)
                goto INSN_181432032
            endif
		    ulong local92 = 0
		    this.DebugViewData.Replay = local92
		    this.DebugViewData.Replay.CurrentTime = local92
		    this.DebugViewData.Replay.CurrentPercent = local92

		    INSN_181432032:

		    System.Boolean boolean = base.HasSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()

		    if (boolean != False)
                goto INSN_18143211E
            endif

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()

		    if (boolean2 != False)
                goto INSN_181432068
            endif
		    this.DebugViewData.Replay = local1

		    INSN_181432068:

		    ProjectM.Replays.ClientReplayRecorderEnabled singleton = this.GetSingleton<ProjectM.Replays.ClientReplayRecorderEnabled>()
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant104
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant104
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant104
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant104
		    this.DebugViewData.Network.ClientNetworkedEntities = 

		    if (boolean2 != False)
                goto INSN_181432090
            endif
		    this.DebugViewData.Replay = 1
		    this.DebugViewData.Network.ClientNetworkedEntities = constant105
		    this.DebugViewData.Replay.CurrentSnapshot = singleton
		    this.DebugViewData.Replay.CurrentPercent = 100

		    INSN_18143211E:

		    ProjectM.Replays.ClientReplayPlayerEnabled singleton2 = .GetSingleton<ProjectM.Replays.ClientReplayPlayerEnabled>()
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant108
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant108
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant108
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = 
		      = singleton2.
		    this.DebugViewData.Network.ClientNetworkedEntities = constant108
		    this.DebugViewData.Network.ClientNetworkedEntities = 

		    if (boolean2 != False)
                goto INSN_181432141
            endif
		    this.DebugViewData.Replay = 2
		    this.DebugViewData.Network.ClientNetworkedEntities = constant109
		    System.Single local99 =  * 100
		    this.DebugViewData.Replay.CurrentSnapshot = singleton2
		    this.DebugViewData.Replay.CurrentPercent = local99
		    ProjectM.UI.DebugViewCategory _EnabledDebugModes6 = this._EnabledDebugModes

		    if (_EnabledDebugModes6 != 1)
                goto INSN_1814321FA
            endif
		    ulong local101 = 0
		    this.DebugViewData.Positions = local101
		    this.DebugViewData.Positions.LocalCoordinate = local101
		    this.DebugViewData.Positions.WorldCoordinate = local101
		    this.DebugViewData.Positions.WorldCoordinate.z = local101
		    this.DebugViewData.Positions.MousePositionWorld.y = local101

		    INSN_1814321FA:

		    System.Boolean boolean3 = base.HasSingleton<ProjectM.Network.LocalControlled>()

		    if (boolean3 != False)
                goto INSN_181432254
            endif
		    this.DebugViewData.Positions = "<None>"
		endif
        
		return

		INSN_181432254:

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition(local1) //(float3 worldPos)

		Unity.Mathematics.int2 relativeTileCoordinate = .GetRelativeTileCoordinate(local1) //(float3 worldPos)
		this.DebugViewData.Positions.LocalCoordinate = 
		this.DebugViewData.Positions.LocalCoordinate.y = 
		this.DebugViewData.Positions.WorldCoordinate.z = 

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.EntityInput>(singletonEntity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1814323D3
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		ProjectM.EntityInput componentData2 = this.GetComponentData<ProjectM.EntityInput>()
		System.Single single = componentData2.AimPosition.z
		this.DebugViewData.Network.ClientNetworkedEntities = constant132
		Unity.Mathematics.float3 aimDirection = componentData2.AimDirection
		this.DebugViewData.Network.ClientNetworkedEntities = single
		Unity.Mathematics.float3 aimPositionPlane = componentData2.AimPositionPlane
		this.DebugViewData.Network.ClientNetworkedEntities = aimDirection
		System.Int32 version = componentData2.HoveredEntity.Version
		this.DebugViewData.Network.ClientNetworkedEntities = aimPositionPlane
		ProjectM.InputState state = componentData2.State
		this.DebugViewData.Network.ClientNetworkedEntities = version
		ProjectM.InputFlag inputsDown = componentData2.State.InputsDown
		this.DebugViewData.Network.ClientNetworkedEntities = state
		ProjectM.InputFlag inputsUpInThisContext = componentData2.State.InputsUpInThisContext
		this.DebugViewData.Network.ClientNetworkedEntities = inputsDown
		this.DebugViewData.Network.ClientNetworkedEntities = inputsUpInThisContext
		System.Single single2 = componentData2.AimPosition.z
		this.DebugViewData.Network.ClientNetworkedEntities = constant133
		Unity.Mathematics.float3 aimDirection2 = componentData2.AimDirection
		this.DebugViewData.Network.ClientNetworkedEntities = single2
		Unity.Mathematics.float3 aimPositionPlane2 = componentData2.AimPositionPlane
		this.DebugViewData.Network.ClientNetworkedEntities = aimDirection2
		System.Int32 version2 = componentData2.HoveredEntity.Version
		this.DebugViewData.Network.ClientNetworkedEntities = aimPositionPlane2
		ProjectM.InputState state2 = componentData2.State
		this.DebugViewData.Network.ClientNetworkedEntities = version2
		this.DebugViewData.Network.ClientNetworkedEntities = state2

		INSN_1814323D3:
		this.DebugViewData.Positions.MousePositionWorld.z = componentData2
		ProjectM.Terrain.TerrainManager _ClientTerrainManager = this._ClientTerrainManager

		System.Boolean boolean5 = .TryGetValue(terrainChunk, local1) //(TKey key, TValue& item)

		if (boolean5 == False)
            goto INSN_1814324D1
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.Terrain.TerrainChunkMetadata componentData3 = this.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		this. = constant141
		  = componentData3.
		this.m_StatePtr = state2
		ProjectM.Terrain.ChunkSceneType sceneType = componentData3.SceneType
		this.DebugViewData = sceneType
		  = componentData3.
		this.DebugViewData.Positions = state2
		System.Byte byte0012 = componentData3.ChunkName.bytes.offset0016.byte0012
		this.DebugViewData.Positions.WorldCoordinate = byte0012
		System.Byte byte00122 = componentData3.ChunkName.bytes.offset0032.byte0012
		this.DebugViewData.Positions.MousePositionWorld.y = byte00122
		System.Byte byte00123 = componentData3.ChunkName.bytes.offset0048.byte0012
		this.DebugViewData.Entities.ServerEntitiesEnabled = byte00123
		System.Byte byte00124 = componentData3.ChunkName.bytes.offset0064.byte0012
		this.DebugViewData.Network = byte00124
		System.Byte byte00125 = componentData3.ChunkName.bytes.offset0080.byte0012
		this.DebugViewData.Network.ClientNetworkedEntities = byte00125
		System.Byte byte00126 = componentData3.ChunkName.bytes.offset0096.byte0012
		this. = byte00126
		System.Byte byte0124 = componentData3.ChunkName.bytes.byte0124
		this.DebugViewData.Network.ServerNetworkStatsString = byte0124

		System.String string4 = this.ToString()

		INSN_1814324D1:

		System.String string5 = System.String.Format("{0}, {1} - {2}", local148, local148, string4) //(String format, Object arg0, Object arg1, Object arg2)
		this.DebugViewData.Positions = string5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Nullable`1<System.Int32> GetArchetypeCount(Unity.Entities.World serverWorld)
		ulong local2 = 0

		if (serverWorld != 0)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    Unity.Entities.EntityManager entityManager = serverWorld.EntityManager

		    .GetAllArchetypes(local2) //(NativeList`1 allArchetypes)

		    System.Int32 length = .Length

		    .Dispose()

		    ..ctor(length) //(T value)
		endif
        
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void GetChunksLoadedInfo(Unity.Entities.World world, System.Nullable`1<System.Int32>& numOfLoaded, System.Nullable`1<System.Int32>& numOfRequested, System.Nullable`1<System.Int32>& totalChunks)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		if (world != 0)

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainTag>()
		    local9[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    System.Int32 int32 = .CalculateEntityCount()

		    ..ctor(int32) //(T value)
		    numOfLoaded.value = local16

		    .Dispose()

		    if (local16 != 0)
                goto INSN_18143126B
            endif

		    if (local18 != 0)
		        System.UInt32 local20 = local18 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.SceneTag>()
		    local22[0] = componentType2

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.LoadToTargetWorld>()
		    local22[1] = componentType3

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.LoadTerrainChunkRequest>()
		    local22[2] = componentType4

		    Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()

		    System.Int32 int322 = .CalculateEntityCount()

		    ..ctor(int322) //(T value)
		    local18 += 1

		    .Dispose()

		    if (local31 != 0)
                goto INSN_1814312A6
            endif

		    if (local18 == 0)
                goto INSN_181431144
            endif
		    System.UInt32 local34 = local18 - 1

		    INSN_181431144:

		    [instruction error - managed method being called is null]
		    Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		    local36[0] = componentType5

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		    local36[1] = componentType6

		    Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()

		    System.Int32 int323 = .CalculateEntityCount()

		    ..ctor(int323) //(T value)

		    .Dispose()

		    if (local31 != 0)
                goto INSN_1814312D1
            endif
		else
		    numOfLoaded.value = local5
		    numOfRequested.value = local5
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_18143126B:

		INSN_1814312A6:

		INSN_1814312D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugViewBinderSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ClientReplayPlayerEnabled>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayPlayerEnabled_25 = constant14
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Replays.ClientReplayRecorderEnabled>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientReplayRecorderEnabled_26 = constant21
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local8[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_27 = constant27
		return
		throw new System.NullReferenceException()


