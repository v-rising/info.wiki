Type: AbilityStartCastingSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._RemoveAbilityCastStartedEventQuery = constant34

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType2

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'AbilityCastStartedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local6[1] = componentType3

		Unity.Entities.Entity entity = typeFromHandle2.CreateEntity(local6) //(ComponentType[] types)
		this._AbilityCastStartedEvent = entity
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local17[0] = componentType4

		[instruction error - managed method being called is null]
		this._RemoveAbilityCastFinishedEventQuery = constant52

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local22[0] = componentType5

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'AbilityCastFinishedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local22[1] = componentType6

		Unity.Entities.Entity entity2 = typeFromHandle4.CreateEntity(local22) //(ComponentType[] types)
		this._AbilityCastFinishedEvent = entity2
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastFinishedEvent>()
		local33[0] = componentType7

		[instruction error - managed method being called is null]
		this._RemoveAbilityPostCastFinishedEventQuery = constant65

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local38[0] = componentType8

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'AbilityPostCastFinishedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local38[1] = componentType9

		Unity.Entities.Entity entity3 = typeFromHandle6.CreateEntity(local38) //(ComponentType[] types)
		this._AbilityPostCastFinishedEvent = entity3
		Unity.Entities.ComponentType[] local49 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local49[0] = componentType10

		[instruction error - managed method being called is null]
		this._RemoveAbilityCastEndedEventQuery = constant78

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local54[0] = componentType11

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'AbilityCastEndedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local54[1] = componentType12

		Unity.Entities.Entity entity4 = typeFromHandle8.CreateEntity(local54) //(ComponentType[] types)
		this._AbilityCastEndedEvent = entity4
		Unity.Entities.ComponentType[] local65 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local65[0] = componentType13

		[instruction error - managed method being called is null]
		this._RemoveAbilityPostCastEndedEventQuery = constant91

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		Unity.Entities.ComponentType[] local70 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle9) //(Type type)
		local70[0] = componentType14

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'AbilityPostCastEndedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle10) //(Type type)
		local70[1] = componentType15

		Unity.Entities.Entity entity5 = typeFromHandle10.CreateEntity(local70) //(ComponentType[] types)
		this._AbilityPostCastEndedEvent = entity5
		Unity.Entities.ComponentType[] local81 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local81[0] = componentType16

		[instruction error - managed method being called is null]
		this._RemoveAbilityInterruptedEventQuery = constant104

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		Unity.Entities.ComponentType[] local86 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle11) //(Type type)
		local86[0] = componentType17

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'AbilityInterruptedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle12) //(Type type)
		local86[1] = componentType18

		Unity.Entities.Entity entity6 = typeFromHandle12.CreateEntity(local86) //(ComponentType[] types)
		this._AbilityCastInterruptedEvent = entity6
		System.Int32 16 = 16
		System.Int32 4 = 4

		typeFromHandle12..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._TryCastAbilities = constant104

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant117

		this..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = constant117

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem3 = world3.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem3

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant128
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant130

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant132

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant134

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor5 = SingletonAccessor`1.Create()
		this._WorldFrame = constant138
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void OnUpdate()
		System.Int64 local1 = 0x3CA0
		ulong local3 = 0
		System.Int64 local4 = 240
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 0xE30
		ulong local9 = 0
		System.Int64 local10 = 0xDD0
		ulong local11 = 0

		Unity.Entities.EntityManager local12 = base.EntityManager
		Unity.Entities.EntityQuery local13 = this._RemoveAbilityInterruptedEventQuery
		Unity.Entities.EntityQuery local14 = this._RemoveAbilityPostCastEndedEventQuery
		Unity.Entities.EntityQuery local15 = this._RemoveAbilityCastEndedEventQuery
		Unity.Entities.EntityQuery local16 = this._RemoveAbilityPostCastFinishedEventQuery
		Unity.Entities.EntityQuery local17 = this._RemoveAbilityCastFinishedEventQuery
		Unity.Entities.EntityQuery local18 = this._RemoveAbilityCastStartedEventQuery
		ulong local19 = 0

		System.Boolean local20 = .IsEmptyIgnoreFilter

		if (local20 == False)
		    ulong local21 = 0

		    .DestroyEntity(local18) //(EntityQuery entityQuery)
		endif
        
		ulong local22 = 0

		System.Boolean local23 = .IsEmptyIgnoreFilter

		if (local23 != False)
            goto INSN_18122A147
        endif
		ulong local24 = 0

		.DestroyEntity(local17) //(EntityQuery entityQuery)

		INSN_18122A147:
		ulong local25 = 0

		System.Boolean local26 = .IsEmptyIgnoreFilter

		if (local26 != False)
            goto INSN_18122A17D
        endif
		ulong local27 = 0

		.DestroyEntity(local16) //(EntityQuery entityQuery)

		INSN_18122A17D:
		ulong local28 = 0

		System.Boolean local29 = .IsEmptyIgnoreFilter

		if (local29 != False)
            goto INSN_18122A1B9
        endif
		ulong local30 = 0

		.DestroyEntity(local15) //(EntityQuery entityQuery)

		INSN_18122A1B9:
		ulong local31 = 0

		System.Boolean local32 = .IsEmptyIgnoreFilter

		if (local32 != False)
            goto INSN_18122A1F5
        endif
		ulong local33 = 0

		.DestroyEntity(local14) //(EntityQuery entityQuery)

		INSN_18122A1F5:
		ulong local34 = 0

		System.Boolean local35 = .IsEmptyIgnoreFilter

		if (local35 != False)
            goto INSN_18122A225
        endif
		ulong local36 = 0

		.DestroyEntity(local13) //(EntityQuery entityQuery)

		INSN_18122A225:

		.Clear()
		ProjectM.CollisionSystem local37 = this._CollisionSystem
		ulong local38 = 0

		Unity.Physics.CollisionWorld local39 = local37.GetCollisionWorldAndComplete()
		Unity.Physics.Broadphase local40 = local39.Broadphase
		  = local39.
		  = local39.
		  = local39.
		  = local39.
		  = local39.
		  = local39.
		Unity.Physics.Broadphase local41 = local39.Broadphase
		  = local39.
		  = local39.
		  = local39.
		  = local39.
		  = local39.
		ProjectM.Terrain.TerrainManager local42 = this._TerrainManager
		ulong local43 = 0

		ProjectM.Terrain.TerrainChunkLookup local44 = .GetChunksAndComplete()
		System.Int64 local45 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local46 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local46.
		System.Int64 local47 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local48 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local48.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local53 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local54 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local55 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local56 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local57 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local59 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		ProjectM.PrefabCollectionSystem local60 = this._PrefabCollectionSystem
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local61 = local59._GetTileCollision
		  = local59.



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void UpdateInterrupt(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Client/Input& input, ProjectM.AbilityBar_Client& abilityBarClient, ProjectM.AbilityBar_Shared& abilityBarShared, ProjectM.EntityInput& entityInput)

		System.Boolean isPreCasting = .IsPreCasting()

		if (isPreCasting != False)
		    ulong local7 = 0

		    if ( > 1)

		        System.Boolean isInputPressed = .IsInputPressed(0x2000000) //(InputFlag flag)
		    endif
            

		    if ( <= 2)
                goto INSN_18122B950
            endif
		    ulong local10 = 0

		    if ( > local10)
                goto INSN_18122B959
            endif

		    INSN_18122B950:

		    if (local7 == 0)
                goto INSN_18122BA76
            endif

		    INSN_18122B959:

		    ProjectM.AbilitySystemDebug/Data data = .Data

		    if (constant26 == 0)
                goto INSN_18122BA22
            endif
		    System.Int32 currentFrame = input.CurrentFrame
		    System.Int32 clientInterruptCounter = abilityBarClient.ClientInterruptCounter

		    System.String string = System.String.Format("Client CurrentFrame: {0} LocalInterrupt! ClientInterruptCounter: {1}", currentFrame, currentFrame) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_18122BA22:
		    EntityCommandBufferSafe commandBuffer = input.CommandBuffer
		    Unity.Entities.Entity abilityPostCastEndedEvent = input.AbilityPostCastEndedEvent
		    Unity.Entities.Entity abilityCastEndedEvent = input.AbilityCastEndedEvent
		    Unity.Entities.Entity abilityCastInterruptedEvent = input.AbilityCastInterruptedEvent
		    ProjectM.DebugData debugData = input.DebugData

		    ProjectM.AbilityStartCastingSystem_Client.Interrupt()

		    INSN_18122BA76:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void UpdateCast(ProjectM.AbilityStartCastingSystem_Client/Input& input, ProjectM.AbilityBar_Client& abilityBarClient, ProjectM.AbilityBar_Shared& abilityBarShared)

		System.Boolean isCasting = .IsCasting()

		if (isCasting != False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean = input.HasComponent<ProjectM.AbilityIsCastingState>(syncedEntityOrNull) //(Entity entity)

		    if (boolean != False)

		        ProjectM.AbilityIsCastingState componentData = input.GetComponentData<ProjectM.AbilityIsCastingState>()
		        System.Int32 startCastCounter = componentData.StartCastCounter

		        [instruction error - managed method being called is null]

		        if (componentData != 0)
		            System.Int32 serverCastCounter = abilityBarShared.ServerCastCounter
		            System.Boolean local13 =  <= serverCastCounter
		        endif
                
		        Unity.Entities.Entity abilityPostCastFinishedEvent = input.AbilityPostCastFinishedEvent
		        Unity.Entities.Entity abilityCastEndedEvent = input.AbilityCastEndedEvent
		        Unity.Entities.Entity abilityCastFinishedEvent = input.AbilityCastFinishedEvent
		        Unity.Entities.Entity abilityPostCastEndedEvent = input.AbilityPostCastEndedEvent
		        System.Int32 currentFrame = input.CurrentFrame

		        ProjectM.AbilityBarUtility.Update()

		        if (currentFrame != 4)
                    goto INSN_18122B80B
                endif
		        ulong local26 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        ulong local28 = 0
		        abilityBarClient.SimulatedData.CastGroup._Entity.Version = NetworkedEntity

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        abilityBarClient.SimulatedData.CastAbility._Entity.Version = NetworkedEntity

		        local28.RemoveComponent<ProjectM.AbilityIsCastingState>(syncedEntityOrNull) //(Entity e)

		        INSN_18122B80B:

		        input.SetComponentData<ProjectM.AbilityIsCastingState>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void UpdateStartCast(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Client/Input& input, ProjectM.AbilityBar_Client& abilityBarClient, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroups, ProjectM.EntityInput& entityInput, ProjectM.UnitStats& unitStats)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 version = abilityBarClient.SimulatedData.CastGroup._Entity.Version
		abilityBarClient.SimulatedData.PreviousCastGroup._Entity.Version = version

		System.Boolean isCasting = .IsCasting()

		if (abilityBarClient.IsSimulating != isCasting)
		    System.Int32 serverCastCounter = abilityBarClient.SimulatedData.ServerCastCounter

		    if (abilityBarShared.ServerCastCounter < serverCastCounter)
		        System.Int32 serverInterruptCounter = abilityBarClient.SimulatedData.ServerInterruptCounter
		    endif
            

		    if (isCasting != False)
                goto INSN_18122BC65
            endif
		    abilityBarClient.IsSimulating = local8

		    INSN_18122BC65:

		    System.Boolean isCasting2 = abilityBarShared.IsCasting()

		    if (isCasting2 != False)
                goto INSN_18122BD81
            endif

		    if (isCasting == False)
                goto INSN_18122BFFB
            endif
		    System.Int32 handledServerInterruptCounter = abilityBarClient.HandledServerInterruptCounter

		    if (abilityBarShared.ServerInterruptCounter == handledServerInterruptCounter)
                goto INSN_18122BFFB
            endif

		    ProjectM.AbilitySystemDebug/Data data = .Data

		    if (constant35 == local8)
                goto INSN_18122BD26
            endif
		    System.Int32 currentFrame = input.CurrentFrame

		    System.String string = System.String.Format("Client CurrentFrame: {0} Interrupted by server!", currentFrame) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_18122BD26:
		    Unity.Entities.Entity abilityPostCastEndedEvent = input.AbilityPostCastEndedEvent
		    Unity.Entities.Entity abilityCastEndedEvent = input.AbilityCastEndedEvent
		    Unity.Entities.Entity abilityCastInterruptedEvent = input.AbilityCastInterruptedEvent
		    ProjectM.DebugData debugData = input.DebugData

		    ProjectM.AbilityStartCastingSystem_Client.Interrupt()

		    INSN_18122BD81:

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull2 == 0)
                goto INSN_18122BDD4
            endif

		    INSN_18122BDD4:

		    if (constant50 == constant47)
                goto INSN_18122BFF4
            endif

		    ProjectM.AbilitySystemDebug/Data data2 = .Data

		    if (constant58 == local8)
                goto INSN_18122BFE7
            endif
		    System.Int64 local33 = 4
		    System.Object[] local34 = new System.Object[4]
		    System.Int32 currentFrame2 = input.CurrentFrame

		    if (local34 == 0)
                goto INSN_18122BE8E
            endif

		    if (local34 == 0)
                goto INSN_18122C88C
            endif

		    INSN_18122BE8E:
		    local34[0] = local34

		    if (local34 == 0)
                goto INSN_18122BEED
            endif

		    if (local34 == 0)
                goto INSN_18122C8AC
            endif

		    INSN_18122BEED:
		    local34[1] = local34

		    if (local34 == 0)
                goto INSN_18122BF3E
            endif

		    if (local34 == 0)
                goto INSN_18122C8CC
            endif

		    INSN_18122BF3E:
		    local34[2] = local34

		    if (local34 == 0)
                goto INSN_18122BF92
            endif

		    if (local34 == 0)
                goto INSN_18122C8EC
            endif

		    INSN_18122BF92:
		    local34[3] = local34

		    System.String string2 = System.String.Format("Client CurrentFrame: {0} StartNewCast by server! clientIsCasting: {1} abilityBarClient.SimulatedData.ServerCastCounter: {2} abilityBarShared.ServerCastCounter: {3}", local34) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    INSN_18122BFE7:

		    INSN_18122BFF4:

		    INSN_18122BFFB:

		    [instruction error - managed method being called is null]

		    if (string2 == 0)
                goto INSN_18122C1D9
            endif
		    System.Int32 m_stringLength = string2.m_stringLength
		    character. = constant94
		      = string2.
		    character. = m_stringLength
		      = string2.
		    character. = constant94
		      = string2.
		    character. = m_stringLength
		      = string2.
		    character. = constant94
		      = string2.
		    character. = m_stringLength
		    character. = constant94
		      = string2.
		    character. = constant94
		    System.Int32 m_stringLength2 = string2.m_stringLength
		    character.Index = constant95
		      = string2.
		    character. = m_stringLength2
		      = string2.
		    character. = constant95
		      = string2.
		    character. = m_stringLength2
		      = string2.
		      = syncedEntityOrNull2.
		    character. = constant95
		      = syncedEntityOrNull2.
		    character. = m_stringLength2
		    character.Index = constant96
		      = syncedEntityOrNull2.
		    character. = constant95
		      = syncedEntityOrNull2.
		    character. = constant96
		      = syncedEntityOrNull2.
		    character. = constant95
		      = syncedEntityOrNull2.
		    character. = constant96
		      = syncedEntityOrNull2.
		    character. = constant95
		      = syncedEntityOrNull2.
		    character. = constant96
		      = syncedEntityOrNull2.
		    character. = constant95
		      = syncedEntityOrNull2.
		    character. = constant96
		    character. = constant95
		    character. = string2
		    System.Int32 _Value = abilityBarClient.SimulatedData.LimitAbilityPriority._Value
		    character.Index = constant97
		    System.Double castStartTime = abilityBarClient.SimulatedData.CastStartTime
		    character. = _Value
		    ProjectM.InterruptTypes interruptTypes = abilityBarClient.SimulatedData.InterruptTypes
		    character. = castStartTime
		    System.Int32 castCompletedCounter = abilityBarClient.SimulatedData.CastCompletedCounter
		    character. = interruptTypes
		    Unity.Entities.Entity _Entity = abilityBarClient.SimulatedData.CastGroup._Entity
		    character. = castCompletedCounter
		    System.Int32 version2 = abilityBarClient.SimulatedData.CastAbility._Entity.Version
		    character. = _Entity
		    ProjectM.NetworkedEntity previousCastAbility = abilityBarClient.SimulatedData.PreviousCastAbility
		    character. = version2
		    System.Single _Value2 = abilityBarClient.SimulatedData.CooldownModifier._Value
		    character. = previousCastAbility
		    System.UInt16 _Identifier = abilityBarClient.SimulatedData.TravelCooldownModifier._Identifier
		    character.Index = _Value2
		    ProjectM.ModifiableFloat spellCooldownModifier = abilityBarClient.SimulatedData.SpellCooldownModifier
		    character. = _Identifier
		    ProjectM.SequenceState castSequence = abilityBarClient.CastSequence
		    character. = spellCooldownModifier
		    character. = castSequence
		    System.Int32 handledServerInterruptCounter2 = abilityBarClient.HandledServerInterruptCounter
		    character. = handledServerInterruptCounter2

		    ProjectM.AbilityStartCastingSystem_Client.CheckInputAndTryCast()

		    INSN_18122C1D9:

		    [instruction error - managed method being called is null]

		    if (constant98 == 0)
                goto INSN_18122C871
            endif

		    System.Int32 length = local34.Length

		    if (length == 0)
                goto INSN_18122C871
            endif

		    System.Boolean boolean = .HasComponent(syncedEntityOrNull2) //(Entity entity)

		    if (boolean == False)
                goto INSN_18122C871
            endif
		    ulong local61 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 length2 = local34.Length

		    if (length2 <= 0)
                goto INSN_18122C322
            endif

		    T item = local34.Item
		    ulong local64 = 0
		      = .

		    System.Boolean isSlotEntityInitialized = local34.IsSlotEntityInitialized

		    if (isSlotEntityInitialized == False)
                goto INSN_18122C309
            endif

		    System.Boolean boolean2 = local34.TryGetSyncedEntity(local64) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_18122C309
            endif

		    T item2 = local34.Item
		      = .
		      = .

		    Unity.Entities.Entity syncedEntityOrNull3 = local34.GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull3 == 0)
                goto INSN_18122C309
            endif

		    System.Boolean boolean3 = syncedEntityOrNull3.TryGetSyncedEntity()

		    if (boolean3 != False)
                goto INSN_18122C322
            endif

		    INSN_18122C309:
		    local8 += 1

		    System.Int32 length3 = local34.Length

		    INSN_18122C322:
		    ulong local75 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (length3 == 0)
                goto INSN_18122C871
            endif

		    System.Boolean isCasting3 = .IsCasting()

		    if (isCasting3 == False)
                goto INSN_18122C447
            endif

		    ProjectM.AbilitySystemDebug/Data data3 = .Data

		    if (constant128 == local8)
                goto INSN_18122C3ED
            endif
		    System.Int32 currentFrame3 = input.CurrentFrame

		    System.String string3 = System.String.Format("Client CurrentFrame: {0} Interrupted by new cast!", currentFrame3) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string3) //(Object message)

		    INSN_18122C3ED:
		    Unity.Entities.Entity abilityPostCastEndedEvent2 = input.AbilityPostCastEndedEvent
		    Unity.Entities.Entity abilityCastEndedEvent2 = input.AbilityCastEndedEvent
		    Unity.Entities.Entity abilityCastInterruptedEvent2 = input.AbilityCastInterruptedEvent
		    ProjectM.DebugData debugData2 = input.DebugData

		    ProjectM.AbilityStartCastingSystem_Client.Interrupt()

		    INSN_18122C447:

		    Unity.Entities.DynamicBuffer`1<T> item3 = abilityPostCastEndedEvent2.Item

		    Unity.Entities.Entity currentAbilityEntity = ProjectM.AbilityHelpers.GetCurrentAbilityEntity()

		    System.Boolean boolean4 = Unity.Entities.Entity.op_Equality(currentAbilityEntity, local8) //(Entity lhs, Entity rhs)

		    if (boolean4 != False)
                goto INSN_18122C871
            endif

		    ProjectM.AbilitySystemDebug/Data data4 = .Data

		    if (constant147 == local8)
                goto INSN_18122C547
            endif
		    System.Int32 currentFrame4 = input.CurrentFrame

		    System.String string4 = System.String.Format("Client Frame: {0} StartNewCast. newCastGroup: {1}", currentFrame4, currentFrame4) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string4) //(Object message)

		    INSN_18122C547:

		    if ( != local8)
                goto INSN_18122C7B0
            endif
		      = string4.

		    [instruction error - managed method being called is null]

		    T item4 = string4.Item
		      = .

		    if ( >= local8)
                goto INSN_18122C5F8
            endif
		      = string4.

		    [instruction error - managed method being called is null]

		    INSN_18122C5F8:

		    System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCastTimeData>()

		    if (boolean5 != False)
                goto INSN_18122C63D
            endif

		    System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCastTimeData>()

		    if (boolean6 == False)
                goto INSN_18122C655
            endif

		    INSN_18122C63D:

		    INSN_18122C655:

		    System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityInterruptData>()

		    if (boolean7 != False)
                goto INSN_18122C69D
            endif

		    System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityInterruptData>()

		    if (boolean8 == False)
                goto INSN_18122C6C7
            endif

		    INSN_18122C69D:

		    System.Single single = Unity.Mathematics.math.max()

		    INSN_18122C6C7:
		    abilityBarClient.IsSimulating = True

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()
		    System.Int32 serverCastCounter2 = abilityBarClient.SimulatedData.ServerCastCounter
		    if (serverCastCounter2 <= )   = string4.
		    System.Int32 local114 = serverCastCounter2 + 1
		    abilityBarClient.ClientCastStartedCounter = local114
		    abilityBarClient.SimulatedData.ServerCastCounter = local114
		      = string4.
		    local114 += 1
		    abilityBarClient.SimulatedData.ServerInterruptCounter = local114

		    [instruction error - managed method being called is null]
		      = local114.
		    abilityBarClient.SimulatedData.CastGroup._Entity.Version = local114

		    [instruction error - managed method being called is null]
		      = local114.
		    abilityBarClient.SimulatedData.CastAbility._Entity.Version = local114
		    abilityBarClient.SimulatedData.CastTime = local7
		    System.Double serverTime = input.ServerTime
		    abilityBarClient.SimulatedData.CastStartTime = serverTime
		    abilityBarClient.SimulatedData.PostCastTime = 0
		    abilityBarClient.SimulatedData.InterruptTypes = serverTime
		    abilityBarClient.SimulatedData.CooldownOnInterrupt = single

		    INSN_18122C7B0:
		    ulong local118 = 0
		    abilityBarClient.IsSimulating = local8
		    abilityBarClient.ClientCastGroupNetworkId = local118
		      = string4.
		    abilityBarClient.SimulatedData.ServerCastCounter = local118
		      = string4.
		    abilityBarClient.SimulatedData.ServerInterruptCounter = local118
		      = string4.
		    abilityBarClient.SimulatedData.CastGroup._Entity.Version = local118
		      = string4.
		    abilityBarClient.SimulatedData.CastAbility._Entity.Version = local118
		      = string4.
		    abilityBarClient.SimulatedData.CastTime = local118
		      = string4.
		    abilityBarClient.SimulatedData.CastStartTime = local118
		      = string4.
		    abilityBarClient.SimulatedData.PostCastTime = local118
		      = string4.
		    abilityBarClient.SimulatedData.InterruptTypes = local118
		    Unity.Entities.Entity abilityCastStartedEvent = input.AbilityCastStartedEvent
		      = string4.
		    ProjectM.DebugData debugData3 = input.DebugData

		    ProjectM.AbilityBarUtility.StartCast()

		    INSN_18122C871:
		    return

		    INSN_18122C88C:

		    INSN_18122C8AC:

		    INSN_18122C8CC:

		    INSN_18122C8EC:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void CheckInputAndTryCast(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Client/Input& input, ProjectM.AbilityBar_Client abilityBarClient, ProjectM.AbilityBar_Shared abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroups, ProjectM.EntityInput entityInput, Unity.Entities.Entity& newCastGroup)
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]

		if (local7 != 0)

		    System.Boolean isInputPressed = .IsInputPressed(0x2000000) //(InputFlag flag)

		    if (isInputPressed == False)

		        .Clear()

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 64 = 64

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 32 = 32

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 16 = 16

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 8 = 8

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 4 = 4

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()
		        System.Int32 2 = 2

		        ProjectM.AbilityStartCastingSystem_Client.TryCast()

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.PrefabGUID item = .Item
		            System.Int32 local23 = item.GuidHash

		            ProjectM.TryCastResultData abilityCastResult = ProjectM.AbilityHelpers.GetAbilityCastResult()
		            ProjectM.TryCastResult result = abilityCastResult.Result
		              = abilityCastResult.

		            .Add()

		            ProjectM.AbilitySystemDebug/Data data = .Data

		            if (constant55 != local8)
		                System.Int32 currentFrame = input.CurrentFrame

		                System.String string = System.String.Format("Client Frame: {0} GetAbilityCastResult: {1} CastGroup: {2}", currentFrame, currentFrame, local35) //(String format, Object arg0, Object arg1, Object arg2)

		                UnityEngine.Debug.Log(string) //(Object message)
		            endif
                    

		            if ( == local8)
                        goto INSN_181228DB8
                    endif
		            local8 += 1

		            System.Int32 length2 = .Length

		            INSN_181228DB8:
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void ScrollingCombatText(Unity.Entities.Entity localEntity, Unity.Collections.NativeList`1<ProjectM.TryCastResultData> abilityCastResults, System.Double serverTime)
		System.Int32 108 = 108
		ulong local7 = 0
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity sCTCollection = _PrefabCollectionSystem.SCTCollection

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.SCTTypeCollection>()

		if (boolean != False)

		    System.Int32 length = abilityCastResults.Length

		    if (length > 0)
		        ulong local16 = 0

		        ProjectM.TryCastResultData item = abilityCastResults.Item
		        ulong local18 = 0
		          = item.

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.AbilityBar_Shared componentData = this.GetComponentData<ProjectM.AbilityBar_Shared>(local18) //(Entity entity)

		        if (componentData != 11)

		            if (componentData != 7)

		                if (componentData != 1)

		                    if (componentData != 2)

		                        if (componentData != 3)

		                            if (componentData == 4)
		                                System.UInt16 _Identifier = componentData.SpellCooldownModifier._Identifier
		                                System.Single globalCooldown = componentData.GlobalCooldown
		                                this. = constant27
		                                System.Single castTime = componentData.CastTime
		                                this.m_StatePtr = globalCooldown
		                                System.Int32 serverInterruptCounter = componentData.ServerInterruptCounter
		                                this. = castTime
		                                ProjectM.PrefabGUID forceCastGroup = componentData.ForceCastGroup
		                                this._CachedTeamsChecked.m_DeprecatedAllocator = serverInterruptCounter
		                                ProjectM.NetworkedEntity castAbility = componentData.CastAbility
		                                this._CollisionSystem = forceCastGroup
		                                Unity.Entities.Entity _Entity = componentData.PreviousCastGroup._Entity
		                                this._TilePolygons = castAbility
		                                System.Int32 version = componentData.PreviousCastAbility._Entity.Version
		                                this._TilePolygons.TriangleTopLeft = _Entity
		                                ProjectM.ModifiableFloat travelCooldownModifier = componentData.TravelCooldownModifier
		                                this._TilePolygons.TriangleTopRight = version
		                                System.Single _Value = componentData.WeaponCooldownModifier._Value
		                                this._TilePolygons.TriangleBottomLeft = travelCooldownModifier
		                                this._TilePolygons.TriangleBottomRight = _Value
		                                this._DayNightCycle = _Identifier
		                                System.Single globalCooldown2 = componentData.GlobalCooldown
		                                this. = constant28
		                                System.Single castTime2 = componentData.CastTime
		                                this.m_StatePtr = globalCooldown2
		                                System.Int32 serverInterruptCounter2 = componentData.ServerInterruptCounter
		                                this. = castTime2
		                                ProjectM.PrefabGUID forceCastGroup2 = componentData.ForceCastGroup
		                                this._CachedTeamsChecked.m_DeprecatedAllocator = serverInterruptCounter2
		                                ProjectM.NetworkedEntity castAbility2 = componentData.CastAbility
		                                this._CollisionSystem = forceCastGroup2
		                                Unity.Entities.Entity _Entity2 = componentData.PreviousCastGroup._Entity
		                                this._TilePolygons = castAbility2
		                                System.Int32 version2 = componentData.PreviousCastAbility._Entity.Version
		                                this._TilePolygons.TriangleTopLeft = _Entity2
		                                ProjectM.ModifiableFloat travelCooldownModifier2 = componentData.TravelCooldownModifier
		                                this._TilePolygons.TriangleTopRight = version2
		                                System.Single _Value2 = componentData.WeaponCooldownModifier._Value
		                                this._TilePolygons.TriangleBottomLeft = travelCooldownModifier2
		                                this._TilePolygons.TriangleBottomRight = _Value2
		                                this._DayNightCycle = _Identifier

		                                Unity.Collections.FixedString512 timeString = this.GetTimeString(_Value2) //(Single value)
		                                this._TilePolygons.TriangleBottomLeft = constant30
		                                this._TilePolygons.TriangleBottomLeft = _Value2
		                                this._TilePolygons.TriangleBottomLeft = constant30
		                                this._TilePolygons.TriangleBottomLeft = _Value2
		                                this._TilePolygons.TriangleBottomLeft = constant30
		                                this._TilePolygons.TriangleBottomLeft = _Value2
		                                this._TilePolygons.TriangleBottomLeft = constant30
		                                this._TilePolygons.TriangleBottomLeft = _Value2
		                            else
		                                ulong local44 = 0

		                                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                                System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesState>(entityManager3, local44, local8) //(EntityManager entityManager, Entity entity, T& component)

		                                if (boolean2 == False)
                                            goto INSN_18122B17D
                                        endif

		                                Unity.Collections.FixedString512 timeString2 = entityManager3.GetTimeString()
		                                entityManager3. = constant37
		                                entityManager3. = 
		                                entityManager3. = constant37
		                                entityManager3. = 
		                                entityManager3. = constant37
		                                entityManager3. = 
		                                entityManager3. = constant37
		                                entityManager3. = 
		                            else

		                                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                                System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownState>()

		                                if (boolean3 == False)
                                            goto INSN_18122B17D
                                        endif

		                                System.Single currentCooldown = entityManager4.GetCurrentCooldown(serverTime) //(Double serverTime)

		                                Unity.Collections.FixedString512 timeString3 = entityManager4.GetTimeString(serverTime) //(Single value)
		                                entityManager4. = constant41
		                                entityManager4. = serverTime
		                                entityManager4. = constant41
		                                entityManager4. = serverTime
		                                entityManager4. = constant41
		                                entityManager4. = serverTime
		                                entityManager4. = constant41
		                                entityManager4. = serverTime
		                            else

		                                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownState>()

		                                if (boolean4 == False)
                                            goto INSN_18122B17D
                                        endif

		                                System.Single currentCooldown2 = entityManager5.GetCurrentCooldown(serverTime) //(Double serverTime)

		                                Unity.Collections.FixedString512 timeString4 = entityManager5.GetTimeString(serverTime) //(Single value)
		                                entityManager5. = constant45
		                                entityManager5. = serverTime
		                                entityManager5. = constant45
		                                entityManager5. = serverTime
		                                entityManager5. = constant45
		                                entityManager5. = serverTime
		                                entityManager5. = constant45
		                                entityManager5. = serverTime
		                            else
		                            else
		                            endif
                                    

		                            System.String string = StunLocalization.Localization.Get()

		                            ..ctor(string) //(String source)
		                        endif
                                
		                        ulong local71 = 0

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        ProjectM.EntityInput componentData2 = this.GetComponentData<ProjectM.EntityInput>(local71) //(Entity entity)
		                        System.Single single = componentData2.AimPosition.z
		                        this._TilePolygons.TriangleBottomLeft = constant50
		                        Unity.Mathematics.float3 aimDirection = componentData2.AimDirection
		                        this._TilePolygons.TriangleBottomLeft = single
		                        Unity.Mathematics.float3 aimPositionPlane = componentData2.AimPositionPlane
		                        this._TilePolygons.TriangleBottomLeft = aimDirection
		                        System.Int32 version3 = componentData2.HoveredEntity.Version
		                        this._TilePolygons.TriangleBottomLeft = aimPositionPlane
		                        ProjectM.InputState state = componentData2.State
		                        this._TilePolygons.TriangleBottomLeft = version3
		                        ProjectM.InputFlag inputsDown = componentData2.State.InputsDown
		                        this._TilePolygons.TriangleBottomLeft = state
		                        ProjectM.InputFlag inputsUpInThisContext = componentData2.State.InputsUpInThisContext
		                        this._TilePolygons.TriangleBottomLeft = inputsDown
		                        this._TilePolygons.TriangleBottomLeft = inputsUpInThisContext
		                        System.Single single2 = componentData2.AimPosition.z
		                        this._TilePolygons.TriangleBottomLeft = constant51
		                        Unity.Mathematics.float3 aimDirection2 = componentData2.AimDirection
		                        this._TilePolygons.TriangleBottomLeft = single2
		                        Unity.Mathematics.float3 aimPositionPlane2 = componentData2.AimPositionPlane
		                        this._TilePolygons.TriangleBottomLeft = aimDirection2
		                        System.Int32 version4 = componentData2.HoveredEntity.Version
		                        this._TilePolygons.TriangleBottomLeft = aimPositionPlane2
		                        ProjectM.InputState state2 = componentData2.State
		                        this._TilePolygons.TriangleBottomLeft = version4
		                        this._TilePolygons.TriangleBottomLeft = state2

		                        Unity.Entities.EntityManager entityManager7 = base.EntityManager
		                        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		                        ulong local89 = 0

		                        Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem2.ScrollingCombatTextEventPrefab
		                        ulong local91 = 0
		                        System.Int32 128 = 128
		                          = local89.
		                        System.Int32 128 = 128

		                        if (_PrefabCollectionSystem2 != 0)
                                    goto INSN_18122B0F0
                                endif

		                        Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.CreateLocal()
		                    endif
                            
		                    local8 += 1

		                    System.Int32 length2 = abilityCastResults.Length
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	Unity.Collections.FixedString512 GetTimeString(System.Single value)

		[instruction error - managed method being called is null]

		if ("s" == 0)

		    if (constant7 > 0.10000000149011612)
		    endif
            
		endif
        
		ulong local4 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string = .ToString("N1", invariantCulture) //(String format, IFormatProvider provider)

		System.String string2 = System.String.Concat(string, "s") //(String str0, String str1)

		..ctor(string2) //(String source)
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		ulong local14 = 0

		System.Globalization.CultureInfo invariantCulture2 = System.Globalization.CultureInfo.InvariantCulture

		System.String string3 = .ToString("N0", invariantCulture2) //(String format, IFormatProvider provider)

		System.String string4 = System.String.Concat(string3, "s") //(String str0, String str1)

		..ctor(string4) //(String source)
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		this._TilePolygons.TriangleBottomLeft = 0.10000000149011612
		this._TilePolygons.TriangleBottomLeft = value
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void Interrupt(EntityCommandBufferSafe commandBuffer, ProjectM.AbilityBar_Client& abilityBarClient, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.Entity character, System.Double serverTime, Unity.Entities.Entity abilityCastInterruptedEvent, Unity.Entities.Entity abilityCastEndedEvent, Unity.Entities.Entity abilityPostCastEndedEvent, ProjectM.DebugData debugData)

		ProjectM.AbilitySystemDebug/Data data = .Data

		if (constant17 != 0)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.String string = System.String.Format("Client Frame: {0} Interrupt. abilityBarShared.CastGroup: {1}", data, syncedEntityOrNull) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		System.Int32 serverInterruptCounter = abilityBarShared.ServerInterruptCounter
		abilityBarClient.HandledServerInterruptCounter = serverInterruptCounter
		ulong local17 = 0
		abilityBarClient.ClientCastGroupNetworkId = local17
		abilityBarClient.IsSimulating = local17

		ProjectM.AbilityBarUtility.Interrupt()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void TryCast(ProjectM.EntityInput& entityInput, ProjectM.InputFlag inputFlag, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroups, Unity.Collections.NativeList`1<ProjectM.PrefabGUID>& tryCastAbilities, ProjectM.AbilityGetters& abilityGetters)
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean isInputPressed = .IsInputPressed(inputFlag) //(InputFlag flag)

		if (isInputPressed != False)

		    System.Boolean boolean = ProjectM.AbilityHelpers.TryGetGroupSlotIndexFromInputFlag(inputFlag, local5) //(InputFlag inputFlag, Int32& groupSlotIndex)

		    if (boolean != False)

		        System.Int32 length = abilityGroups.Length

		        if (local5 < length)

		            T item = .Item
		              = .

		            System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		            if (isSlotEntityInitialized != False)

		                System.Boolean boolean2 = .TryGetSyncedEntity(local5) //(Entity& entity)

		                if (boolean2 != False)
		                     += 272

		                    T item2 = .Item
		                      = .

		                    tryCastAbilities.Add(local5) //(T& value)
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AbilityStartCastingSystem_Client.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant10
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant20 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant20' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_0 = constant27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Client>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Shared>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotBuffer>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityInput>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitStats>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000285$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


