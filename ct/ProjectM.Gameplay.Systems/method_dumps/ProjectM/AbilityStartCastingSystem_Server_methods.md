Type: AbilityStartCastingSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._RemoveAbilityCastStartedEventQuery = constant38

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
		this._RemoveAbilityCastFinishedEventQuery = constant56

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
		this._RemoveAbilityPostCastFinishedEventQuery = constant69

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
		this._RemoveAbilityCastEndedEventQuery = constant82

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
		this._RemoveAbilityPostCastEndedEventQuery = constant95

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
		this._RemoveAbilityInterruptedEventQuery = constant108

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
		Unity.Entities.ComponentType[] local97 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DamageTakenEvent>()
		local97[0] = componentType19

		[instruction error - managed method being called is null]
		this._DamageTakenEventQuery = constant122

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = constant122

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._AbilityGroupComboActiveToAdd = constant122

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ProgressionDependencySystem orCreateSystem = world2.GetOrCreateSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = orCreateSystem

		Unity.Entities.World world3 = base.World

		ProjectM.CollisionSystem orCreateSystem2 = world3.GetOrCreateSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = orCreateSystem2

		Unity.Entities.World world4 = base.World

		ProjectM.Terrain.TerrainManager orCreateSystem3 = world4.GetOrCreateSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = orCreateSystem3

		ProjectM.Tiles.TileMapCollisionMath/TilePolygons tilePolygons = ProjectM.Tiles.TileCollisionHelper.CreateLinePolygon()
		this._TilePolygons = constant138
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopLeft = tilePolygons.TriangleTopLeft
		this._TilePolygons.TriangleTopLeft = triangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleTopRight = tilePolygons.TriangleTopRight
		this._TilePolygons.TriangleTopRight = triangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomLeft = tilePolygons.TriangleBottomLeft
		this._TilePolygons.TriangleBottomLeft = triangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> triangleBottomRight = tilePolygons.TriangleBottomRight
		this._TilePolygons.TriangleBottomRight = triangleBottomRight

		Unity.Entities.World world5 = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem4 = world5.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem4

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant143

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant145

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant147

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant149

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor5 = SingletonAccessor`1.Create()
		this._WorldFrame = constant151
		System.Int32 8 = 8
		System.Int32 4 = 4

		this..ctor(8, 4) //(Int32 initialCapacity, Allocator allocator)
		this._ConsumablesToRemove = constant151
		ulong local139 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	System.Void OnDestroy()

		.Dispose()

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

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	System.Void OnUpdate()
		System.Int64 local1 = 0x3BA0
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 0x1288
		ulong local6 = 0
		System.Int64 local7 = 0x1228
		ulong local8 = 0

		Unity.Entities.EntityManager local9 = base.EntityManager
		Unity.Entities.EntityQuery local10 = this._RemoveAbilityInterruptedEventQuery
		Unity.Entities.EntityQuery local11 = this._RemoveAbilityPostCastEndedEventQuery
		Unity.Entities.EntityQuery local12 = this._RemoveAbilityCastEndedEventQuery
		Unity.Entities.EntityQuery local13 = this._RemoveAbilityPostCastFinishedEventQuery
		Unity.Entities.EntityQuery local14 = this._RemoveAbilityCastFinishedEventQuery
		Unity.Entities.EntityQuery local15 = this._RemoveAbilityCastStartedEventQuery

		ProjectM.AbilityBarUtility.DestroyEvents()
		ulong local19 = 0
		ProjectM.CollisionSystem local20 = this._CollisionSystem
		ulong local21 = 0

		Unity.Physics.CollisionWorld local22 = local20.GetCollisionWorldAndComplete()
		ProjectM.Terrain.TerrainManager local23 = this._TerrainManager
		ulong local24 = 0

		ProjectM.Terrain.TerrainChunkLookup local25 = .GetChunksAndComplete()
		System.Int64 local26 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local27 = .GetBufferFromEntity<ProjectM.Terrain.ChunkTileCollision>()
		  = local27.
		System.Int64 local28 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> local29 = .GetBufferFromEntity<ProjectM.Terrain.ChunkGameplayHeights>()
		  = local29.
		ProjectM.Tiles.TileMapCollisionMath/TilePolygons local33 = this._TilePolygons
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local34 = this._TilePolygons.TriangleTopLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local35 = this._TilePolygons.TriangleTopRight
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local36 = this._TilePolygons.TriangleBottomLeft
		Unity.Collections.NativeArray`1<ProjectM.Tiles.TileMapCollisionMath/Line> local37 = this._TilePolygons.TriangleBottomRight

		ProjectM.Tiles.TileMapCollisionMath/MapData local39 = ProjectM.Tiles.TileCollisionHelper.CreateMapData()
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local40 = local39._GetTileCollision
		  = local39.



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateInterrupt(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, ProjectM.AbilityBar_Server& abilityBarServer, ProjectM.EntityInput& entityInput, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots, System.Boolean isDead)
		System.Int32 serverInterruptCounter = abilityBarShared.ServerInterruptCounter
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 handledServerInterruptCounter = abilityBarServer.HandledServerInterruptCounter

		if (serverInterruptCounter != handledServerInterruptCounter)
		    abilityBarServer.HandledServerInterruptCounter = serverInterruptCounter
		endif
        
		System.Int32 clientInterruptCounter = abilityBarServer.ClientInterruptCounter

		if (clientInterruptCounter == constant22)
            goto INSN_1826EDC76
        endif
		abilityBarServer.HandledClientInterruptCounter = clientInterruptCounter

		INSN_1826EDC76:

		System.Boolean isCasting = abilityBarShared.IsCasting()

		if (isCasting == False)
            goto INSN_1826EE3BA
        endif

		System.Boolean boolean = .TryGetSyncedEntity(local9) //(Entity& entity)
		ulong local17 = 0

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean isPreCasting = abilityBarShared.IsPreCasting(local17) //(Double serverTime)

		if (isPreCasting == False)
            goto INSN_1826EE3BA
        endif

		if (clientInterruptCounter != )
            goto INSN_1826EE1C8
        endif

		System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean2 != False)
            goto INSN_1826EDDB9
        endif

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityIgnoreSettings>()

		if (boolean3 == False)
            goto INSN_1826EDD21
        endif

		INSN_1826EDD21:

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data = .Data

		if (constant45 == 0)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter2 = abilityBarShared.ServerInterruptCounter

		INSN_1826EDDB9:

		System.Boolean boolean4 = .HasComponent<ProjectM.AbilityHoldToCastData>()

		if (boolean4 == False)
            goto INSN_1826EDF5B
        endif

		ProjectM.AbilityGroupState componentData = .GetComponentData<ProjectM.AbilityGroupState>()
		System.Int32 slotIndex = componentData.SlotIndex

		System.Int32 length = .Length

		if (slotIndex >= length)
            goto INSN_1826EDF5B
        endif

		T item = .Item
		  = .

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		ProjectM.AbilityGroupSlot componentData2 = .GetComponentData<ProjectM.AbilityGroupSlot>()

		System.Boolean boolean5 = ProjectM.AbilityHelpers.TryGetInputFlagFromGroupSlotIndex(local8, local9) //(Int32 groupSlotIndex, InputFlag& inputFlag)
		System.Int64 local41 = 1
		 += 80

		System.Boolean isInputPressed = .IsInputPressed()

		if (isInputPressed != False)
            goto INSN_1826EDF5B
        endif

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data2 = .Data

		if (constant76 == 0)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter3 = abilityBarShared.ServerInterruptCounter

		INSN_1826EDF5B:

		if (abilityBarShared.InterruptTypes == 4)
            goto INSN_1826EDFA6
        endif
		ulong local47 = 0

		if ( <= local47)
            goto INSN_1826EDFA6
        endif
		ulong local48 = 0
		Unity.Collections.NativeArray`1<ProjectM.DamageTakenEvent> damageTakeEvents = input.DamageTakeEvents

		[instruction error - managed method being called is null]

		if (damageTakeEvents != 0)
            goto INSN_1826EE0A3
        endif
		local47 += 1
		local48 += 20

		INSN_1826EDFA6:

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>()

		if (boolean6 == False)
            goto INSN_1826EE3BA
        endif
		ulong local52 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local54 = 0
		System.Int32 1 = 1

		if (boolean6 == False)
            goto INSN_1826EE13B
        endif

		System.Boolean boolean7 = ProjectM.InventoryUtilities.HasItemInInventory()

		if (boolean7 != False)
            goto INSN_1826EE13B
        endif

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data3 = .Data

		if (constant100 == local54)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter4 = abilityBarShared.ServerInterruptCounter

		INSN_1826EE0A3:

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data4 = .Data

		if (constant114 == 0)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter5 = abilityBarShared.ServerInterruptCounter

		INSN_1826EE13B:

		[instruction error - managed method being called is null]

		if (constant116 == 0)
            goto INSN_1826EE3BA
        endif

		System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory(local8, character, local8, 1) //(EntityManager entityManager, Entity target, PrefabGUID type, Int32 stacks)

		if (boolean8 != False)
            goto INSN_1826EE3BA
        endif

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data5 = .Data

		INSN_1826EE1C8:

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data6 = .Data

		if (constant141 == 0)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter6 = abilityBarShared.ServerInterruptCounter

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data7 = .Data

		if (constant156 == 0)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter7 = abilityBarShared.ServerInterruptCounter

		ProjectM.AbilityStartCastingSystem_Server.Interrupt(input, abilityBarShared, abilityBarServer, character) //(Input& input, AbilityBar_Shared& abilityBarShared, AbilityBar_Server& abilityBarServer, Entity character)

		ProjectM.AbilitySystemDebug/Data data8 = .Data

		if (constant170 == constant158)
            goto INSN_1826EE3BA
        endif
		System.Int32 serverInterruptCounter8 = abilityBarShared.ServerInterruptCounter

		System.String string = System.String.Format()

		UnityEngine.Debug.Log(string) //(Object message)

		INSN_1826EE3BA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateCasts(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots)
		ulong local5 = 0

		System.Boolean isCasting = abilityBarShared.IsCasting()

		if (isCasting != False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    ProjectM.AbilityIsCastingState componentData = .GetComponentData<ProjectM.AbilityIsCastingState>()
		    Unity.Entities.Entity abilityCastEndedEvent = input.AbilityCastEndedEvent
		    Unity.Entities.Entity abilityCastFinishedEvent = input.AbilityCastFinishedEvent
		    Unity.Entities.Entity abilityPostCastFinishedEvent = input.AbilityPostCastFinishedEvent
		    Unity.Entities.Entity abilityPostCastEndedEvent = input.AbilityPostCastEndedEvent

		    ProjectM.AbilityBarUtility.Update()

		    ProjectM.AbilityStartCastingSystem_Server.Casted(input, abilityBarShared, abilityGroupSlots, character) //(Input& input, AbilityBar_Shared& abilityBarShared, DynamicBuffer`1& abilityGroupSlots, Entity character)

		    if (constant12 == 4)

		        ProjectM.AbilityBarUtility.EndCast()
		    endif
            

		    .SetComponentData<ProjectM.AbilityIsCastingState>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void StartNewCasts(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, ProjectM.AbilityBar_Server& abilityBarServer, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots, ProjectM.EntityInput& entityInput, ProjectM.UnitStats& unitStats)
		ulong local7 = 0
		System.Int32 version = abilityBarShared.CastGroup._Entity.Version
		ulong local9 = 0
		ProjectM.PrefabGUID forceCastGroup = abilityBarShared.ForceCastGroup
		abilityBarShared.PreviousCastGroup._Entity.Version = version
		System.Int32 version2 = abilityBarShared.CastAbility._Entity.Version
		abilityBarShared.PreviousCastAbility._Entity.Version = version2

		[instruction error - managed method being called is null]
		System.Int32 local14 = forceCastGroup.GuidHash

		[instruction error - managed method being called is null]

		if (version2 == 0)
		    System.Int32 serverCastCounter = abilityBarShared.ServerCastCounter

		    if (abilityBarServer.ClientCastStartedCounter <= serverCastCounter)
                goto INSN_1826ECEBE
            endif
		    local14 += 80

		    System.Boolean isInputPressed = local14.IsInputPressed()

		    if (isInputPressed != False)
                goto INSN_1826EC1C5
            endif
		    Unity.Entities.Entity clientCastGroup = abilityBarServer.ClientCastGroup
		    ulong local21 = 0

		    System.Boolean boolean = .HasComponent<ProjectM.PrefabGUID>(clientCastGroup) //(Entity entity)

		    if (boolean != False)
		        Unity.Entities.Entity clientCastGroup2 = abilityBarServer.ClientCastGroup

		        ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(clientCastGroup2) //(Entity entity)
		        System.Int32 local25 = componentData.GuidHash
		    endif
            

		    ProjectM.AbilitySystemDebug/Data data = .Data

		    if (constant54 == local9)
                goto INSN_1826EC170
            endif
		    System.Int32 serverCastCounter2 = abilityBarShared.ServerCastCounter

		    System.String string = System.String.Format("clientCastingAbilityPrefabGuid: {0} ServerClientCastStartedCounter: {1}", data, data) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_1826EC170:
		    ulong local31 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1826EC1B4
            endif

		    UnityEngine.Debug.LogError("Client started casting a PrefabGUID.Empty ability?") //(Object message)

		    INSN_1826EC1B4:
		else
		    ProjectM.PrefabGUID forceCastGroup2 = abilityBarShared.ForceCastGroup
		    ulong local36 = 0
		    abilityBarShared.ForceCastGroup = local36
		endif
        
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = input.PrefabLookupMap
		System.Int32 local39 = forceCastGroup2.GuidHash

		ProjectM.TryCastResultData abilityCastResult = ProjectM.AbilityHelpers.GetAbilityCastResult()
		ProjectM.TryCastResult result = abilityCastResult.Result
		  = abilityCastResult.

		ProjectM.AbilitySystemDebug/Data data2 = .Data

		if (constant82 == 0)
            goto INSN_1826EC326
        endif

		System.String string2 = System.String.Format()

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_1826EC326:

		if ( != 0)
            goto INSN_1826ECEDF
        endif

		System.Boolean isCasting = abilityBarShared.IsCasting()

		if (isCasting == False)
            goto INSN_1826EC38E
        endif

		ProjectM.AbilityStartCastingSystem_Server.Interrupt()

		INSN_1826EC38E:

		[instruction error - managed method being called is null]
		  = isCasting.
		abilityBarShared.CastGroup._Entity.Version = isCasting

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.Entity currentAbilityEntity = ProjectM.AbilityHelpers.GetCurrentAbilityEntity()
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		T item2 = .Item
		  = .
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]
		ulong local61 = 0

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_1826EC502
        endif

		T item3 = .Item
		  = .

		INSN_1826EC502:

		System.Boolean boolean3 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1826EC560
        endif

		T item4 = .Item
		  = .

		INSN_1826EC560:

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_1826EC601
        endif

		T item5 = .Item

		.set_Item()

		System.Boolean boolean5 = .HasComponent<ProjectM.AbilityGroupComboActive>()

		if (boolean5 != False)
            goto INSN_1826EC601
        endif

		.Add()

		INSN_1826EC601:

		System.Boolean boolean6 = .HasComponent<ProjectM.Network.Latency>()

		if (boolean6 == False)
            goto INSN_1826EC85F
        endif
		Unity.Entities.Entity clientCastGroup3 = abilityBarServer.ClientCastGroup

		[instruction error - managed method being called is null]

		if (boolean6 == False)
            goto INSN_1826EC85F
        endif

		ProjectM.Network.Latency componentData2 = .GetComponentData<ProjectM.Network.Latency>()

		System.Single single = Unity.Mathematics.math.clamp()

		System.Single single2 = Unity.Mathematics.math.clamp()

		ProjectM.AbilitySystemDebug/Data data3 = .Data

		if (constant151 == 0)
            goto INSN_1826EC85F
        endif
		System.Int64 local83 = 5
		System.Object[] local84 = new System.Object[5]
		local84[0] = local85
		local84[1] = string2
		local84[2] = string2
		Unity.Entities.Entity clientCastGroup4 = abilityBarServer.ClientCastGroup
		local84[3] = clientCastGroup4
		System.Int32 version3 = abilityBarServer.ClientCastGroup.Version
		local84[4] = version3

		System.String string3 = System.String.Format("Server is compensating for latency in new cast. Frame: {0} castGroup: {1}:{2} clientCastGroup: {3}:{4}", local84) //(String format, Object[] args)

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_1826EC85F:
		ulong local92 = 0

		System.Boolean boolean7 = .HasComponent()

		if (boolean7 == False)
            goto INSN_1826EC8C4
        endif

		ProjectM.AbilityInterruptData item6 = .Item

		[instruction error - managed method being called is null]

		if (item6 != 0)
            goto INSN_1826EC8C1
        endif

		if (local61 <= local92)
            goto INSN_1826EC8C4
        endif

		INSN_1826EC8C1:
		ulong local96 = 0

		INSN_1826EC8C4:

		System.Boolean boolean8 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1826EC92F
        endif

		ProjectM.AbilityInterruptData item7 = .Item

		[instruction error - managed method being called is null]

		if (item7 != 0)
            goto INSN_1826EC92F
        endif

		if (local96 > )
            goto INSN_1826EC92F
        endif

		INSN_1826EC92F:

		if (input.DisableCooldowns != False)
            goto INSN_1826ECA5F
        endif

		System.Boolean boolean9 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean9 == False)
            goto INSN_1826ECA58
        endif

		ProjectM.EnergyRequirement item8 = .Item

		ProjectM.EnergyRequirement item9 = .Item

		if (item8 == 0)
            goto INSN_1826ECA58
        endif

		if ( <= local61)
            goto INSN_1826ECA58
        endif

		System.Boolean boolean10 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean10 == False)
            goto INSN_1826ECA5F
        endif

		System.Boolean boolean11 = .HasComponent<ProjectM.Energy>(currentAbilityEntity) //(Entity entity)

		if (boolean11 == False)
            goto INSN_1826ECA5F
        endif

		ProjectM.Energy componentData3 = .GetComponentData<ProjectM.Energy>()

		.SetComponentData<ProjectM.Energy>()

		INSN_1826ECA58:

		INSN_1826ECA5F:
		abilityBarShared.CastTime = result
		System.Double serverTime = input.ServerTime
		abilityBarShared.CastStartTime = serverTime
		abilityBarShared.PostCastTime = result
		abilityBarShared.CooldownOnInterrupt = local96
		abilityBarShared.InterruptTypes = item6

		System.Boolean boolean12 = .HasComponent(currentAbilityEntity) //(Entity entity)

		if (boolean12 != False)
            goto INSN_1826ECABC
        endif
		ulong local109 = 0
		abilityBarShared.CastAbility = local109

		INSN_1826ECABC:

		[instruction error - managed method being called is null]
		  = local109.
		abilityBarShared.CastAbility._Entity.Version = local109
		ProjectM.DebugData debugData = input.DebugData
		Unity.Entities.Entity abilityCastStartedEvent = input.AbilityCastStartedEvent
		System.Int32 castStartedCounter = abilityBarShared.CastStartedCounter

		ProjectM.AbilityBarUtility.StartCast()

		ProjectM.AbilitySystemDebug/Data data4 = .Data

		if (constant230 == 0)
            goto INSN_1826ECE93
        endif
		System.Int64 local117 = 8
		System.Object[] local118 = new System.Object[8]

		if (local119 == 0)
            goto INSN_1826ECBF6
        endif

		if (local119 == 0)
            goto INSN_1826ED024
        endif

		INSN_1826ECBF6:
		local118[0] = local119

		if (local119 == 0)
            goto INSN_1826ECC4F
        endif

		if (local119 == 0)
            goto INSN_1826ED044
        endif

		INSN_1826ECC4F:
		local118[1] = local119

		if (local119 == 0)
            goto INSN_1826ECCA0
        endif

		if (local119 == 0)
            goto INSN_1826ED064
        endif

		INSN_1826ECCA0:
		local118[2] = local119
		System.Single castTime = abilityBarShared.CastTime

		if (local119 == 0)
            goto INSN_1826ECCF6
        endif

		if (local119 == 0)
            goto INSN_1826ED084
        endif

		INSN_1826ECCF6:
		local118[3] = local119

		if (local119 == 0)
            goto INSN_1826ECD47
        endif

		if (local119 == 0)
            goto INSN_1826ED0A4
        endif

		INSN_1826ECD47:
		local118[4] = local119

		if (string2 == 0)
            goto INSN_1826ECD99
        endif

		if (string2 == 0)
            goto INSN_1826ED0C4
        endif

		INSN_1826ECD99:
		local118[5] = string2
		Unity.Entities.Entity _Entity = abilityBarShared.PreviousCastGroup._Entity

		if (_Entity == 0)
            goto INSN_1826ECDEB
        endif

		if (_Entity == 0)
            goto INSN_1826ED0E4
        endif

		INSN_1826ECDEB:
		local118[6] = _Entity
		System.Int32 serverCastCounter3 = abilityBarShared.ServerCastCounter

		if (serverCastCounter3 == 0)
            goto INSN_1826ECE3D
        endif

		if (serverCastCounter3 == 0)
            goto INSN_1826ED104
        endif

		INSN_1826ECE3D:
		local118[7] = serverCastCounter3

		System.String string4 = System.String.Format("Server cast started. Frame: {0} ServerTime: {1}, compensation: {2}, compensated cast time: {3}, original cast time: {4} castGroup: {5} abilityBarShared.PreviousCastGroup: {6} abilityBarShared.ServerCastCounter: {7}", local118) //(String format, Object[] args)

		UnityEngine.Debug.Log(string4) //(Object message)

		INSN_1826ECE93:

		INSN_1826ECEBE:
		return

		INSN_1826ECEDF:

		if (constant301 == 0)
            goto INSN_1826ECEBE
        endif

		ProjectM.AbilitySystemDebug/Data data5 = .Data

		if (constant312 == 0)
            goto INSN_1826ECFBD
        endif

		System.String string5 = System.String.Format()

		UnityEngine.Debug.Log(string5) //(Object message)

		INSN_1826ECFBD:
		System.Int32 clientCastStartedCounter = abilityBarServer.ClientCastStartedCounter
		abilityBarShared.ServerCastCounter = clientCastStartedCounter
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void Interrupt(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, ProjectM.AbilityBar_Server& abilityBarServer, Unity.Entities.Entity character)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean isCasting = abilityBarShared.IsCasting()

		if (isCasting != False)

		    System.Boolean isPreCasting = abilityBarShared.IsPreCasting(local5) //(Double serverTime)

		    if (isPreCasting != False)

		        if (input.DisableCooldowns == False)
		            Unity.Entities.EntityManager entityManager = input.EntityManager
		            Unity.Entities.Entity _Entity = abilityBarShared.CastAbility._Entity
		            Unity.Entities.Entity _Entity2 = abilityBarShared.CastGroup._Entity

		            System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownState>(entityManager, _Entity2, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean != False)
		                System.Single cooldownOnInterrupt = abilityBarShared.CooldownOnInterrupt

		                .SetCooldown(cooldownOnInterrupt, local4) //(Single cooldown, Double serverTime)

		                .set_Item(_Entity2, local4) //(Entity entity, T value)
		            endif
                    
		            Unity.Entities.EntityManager entityManager2 = input.EntityManager

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownState>(entityManager2, _Entity, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean2 == False)
                        goto INSN_1826E9ACF
                    endif
		            System.Single cooldownOnInterrupt2 = abilityBarShared.CooldownOnInterrupt

		            .SetCooldown(cooldownOnInterrupt2, local4) //(Single cooldown, Double serverTime)

		            .set_Item(_Entity, local4) //(Entity entity, T value)

		            INSN_1826E9ACF:
		        endif
                
		        ulong local19 = 0

		        ProjectM.AbilityStartCastingSystem_Server.GiveGlobalCooldown(input, abilityBarShared, character) //(Input& input, AbilityBar_Shared& abilityBarShared, Entity character)
		        System.Int32 serverInterruptCounter = abilityBarShared.ServerInterruptCounter
		        abilityBarServer.HandledServerInterruptCounter = serverInterruptCounter
		        Unity.Entities.Entity abilityPostCastEndedEvent = input.AbilityPostCastEndedEvent
		        Unity.Entities.Entity abilityCastEndedEvent = input.AbilityCastEndedEvent
		        Unity.Entities.Entity abilityCastInterruptedEvent = input.AbilityCastInterruptedEvent
		        ProjectM.DebugData debugData = input.DebugData
		        EntityCommandBufferSafe commandBuffer = input.CommandBuffer

		        ProjectM.AbilityBarUtility.Interrupt(commandBuffer, abilityBarShared, character, local19, abilityCastInterruptedEvent, abilityCastEndedEvent, abilityPostCastEndedEvent, debugData) //(EntityCommandBufferSafe commandBuffer, AbilityBar_Shared& abilityBar, Entity character, Double serverTime, Entity abilityCastInterruptedEvent, Entity abilityCastEndedEvent, Entity abilityPostCastEndedEvent, DebugData debugData)
		    else

		        UnityEngine.Debug.LogError("Tried to interrupt but nothing was being cast.") //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void Casted(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots, Unity.Entities.Entity character)

		ProjectM.AbilityStartCastingSystem_Server.GiveGlobalCooldown(input, abilityBarShared, character) //(Input& input, AbilityBar_Shared& abilityBarShared, Entity character)
		ulong local6 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupComboState>()

		if (boolean != False)
		     += 1

		    .SetComponentData<ProjectM.AbilityGroupComboState>()
		endif
        

		if (input.DisableCooldowns != local6)
            goto INSN_1826E8BEF
        endif
		Unity.Entities.Entity _Entity = abilityBarShared.CastGroup._Entity
		ulong local9 = 0

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesState>()

		if (boolean2 == False)
            goto INSN_1826E8AFB
        endif

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesData>()

		if (boolean3 == False)
            goto INSN_1826E8AFB
        endif

		if (SetComponentData != local9)
            goto INSN_1826E8AE0
        endif

		System.Single cooldownModifier = ProjectM.AbilityStartCastingSystem_Server.GetCooldownModifier(input, abilityBarShared, abilityGroupSlots, _Entity, local9) //(Input& input, AbilityBar_Shared& abilityBarShared, DynamicBuffer`1& abilityGroupSlots, Entity castGroup, Boolean ignoreCooldownModifier)

		INSN_1826E8AE0:

		.SetComponentData<ProjectM.AbilityChargesState>()

		INSN_1826E8AFB:

		ProjectM.AbilityStartCastingSystem_Server.GiveCooldown(input, abilityBarShared, abilityGroupSlots) //(Input& input, AbilityBar_Shared& abilityBarShared, DynamicBuffer`1& abilityGroupSlots)
		ulong local15 = 0

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EnergyRequirement>()

		if (boolean4 == False)
            goto INSN_1826E8BEF
        endif

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Energy>()

		if (boolean5 == False)
            goto INSN_1826E8BEF
        endif

		if (boolean5 != False)
            goto INSN_1826E8BEF
        endif

		.SetComponentData<ProjectM.Energy>(character, local15) //(Entity entity, T componentData)

		INSN_1826E8BEF:

		ProjectM.AbilityStartCastingSystem_Server.UpdateDurability(input, abilityBarShared) //(Input& input, AbilityBar_Shared& abilityBarShared)
		ulong local19 = 0

		ProjectM.AbilityStartCastingSystem_Server.SpawnPrefabOnCast(character, input, abilityBarShared) //(Entity character, Input& input, AbilityBar_Shared& abilityBarShared)

		ProjectM.AbilityStartCastingSystem_Server.GiveProgressionOnCast(character, input, abilityBarShared, local19) //(Entity character, Input& input, AbilityBar_Shared& abilityBarShared, Boolean& shouldConsumeItem)
		ulong local21 = 0

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>()

		if (boolean6 == False)
            goto INSN_1826E8D8F
        endif

		System.Boolean boolean7 = .TryGetValue(local21, local21) //(TKey key, TValue& item)

		if (boolean7 == False)
            goto INSN_1826E8D8F
        endif

		ProjectM.ItemData componentData = .GetComponentData<ProjectM.ItemData>()

		[instruction error - managed method being called is null]

		if (local6 == componentData)
            goto INSN_1826E8D5D
        endif

		.Add()

		INSN_1826E8D5D:
		ulong local28 = 0

		.SetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>()

		INSN_1826E8D8F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void GiveGlobalCooldown(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.Entity character)
		ulong local4 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.GlobalCooldown>()

		if (boolean == False)
		    Unity.Entities.EntityManager entityManager2 = input.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.GlobalCooldown>()

		    if (boolean2 == False)
		        Unity.Entities.EntityManager entityManager3 = input.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.GlobalCooldown>()

		        if (boolean3 == False)
		            abilityBarShared.GlobalCooldown = local4
		        else
		            abilityBarShared.GlobalCooldown = local7
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void GiveCooldown(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots)
		Unity.Entities.Entity _Entity = abilityBarShared.CastAbility._Entity
		ulong local4 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager
		Unity.Entities.Entity _Entity2 = abilityBarShared.CastGroup._Entity

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownState>(entityManager, _Entity, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)
		    Unity.Entities.EntityManager entityManager2 = input.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityCooldownData>(entityManager2, _Entity, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        System.Single cooldownModifier = ProjectM.AbilityStartCastingSystem_Server.GetCooldownModifier(input, abilityBarShared, abilityGroupSlots, _Entity2, local4) //(Input& input, AbilityBar_Shared& abilityBarShared, DynamicBuffer`1& abilityGroupSlots, Entity castGroup, Boolean ignoreCooldownModifier)

		        System.Single single = ProjectM.CooldownUtility.ResetCooldown()

		        ProjectM.AbilitySystemDebug/Data data = .Data

		        if (constant28 != 0)

		            System.String string = System.String.Format()

		            UnityEngine.Debug.Log(string) //(Object message)
		        endif
                

		        .SetComponentData<ProjectM.AbilityCooldownState>(_Entity, local4) //(Entity entity, T componentData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Single GetCooldownModifier(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots, Unity.Entities.Entity castGroup, System.Boolean ignoreCooldownModifier)
		ulong local5 = 0

		if ( == local5)
		    System.UInt16 _Identifier = abilityBarShared.CooldownModifier._Identifier

		    [instruction error - managed method being called is null]

		    ProjectM.AbilityGroupState componentData = .GetComponentData<ProjectM.AbilityGroupState>()
		    System.Int32 slotIndex = componentData.SlotIndex

		    System.Int32 length = .Length

		    if (slotIndex < length)

		        T item = .Item
		          = .

		        ProjectM.AbilityGroupSlot componentData2 = .GetComponentData<ProjectM.AbilityGroupSlot>()

		        System.Boolean boolean = ProjectM.AbilityHelpers.TryGetInputFlagFromGroupSlotIndex()

		        if (boolean != False)

		            if (local5 != 36)
                        goto INSN_1826E9154
                    endif

		            if (local5 != 8)
                        goto INSN_1826E913E
                    endif

		            if (local5 != 192)
		                System.UInt16 _Identifier2 = abilityBarShared.SpellCooldownModifier._Identifier

		                [instruction error - managed method being called is null]
		            endif
                    
		            return constant15

		            INSN_1826E913E:

		            INSN_1826E9154:
		        endif
                



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateCombo(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared)
		Unity.Entities.Entity _Entity = abilityBarShared.CastGroup._Entity
		ulong local3 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupComboState>(entityManager, _Entity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)
		    local3 += 1

		    .SetComponentData<ProjectM.AbilityGroupComboState>(_Entity, local3) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateCharges(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroupSlots)
		Unity.Entities.Entity _Entity = abilityBarShared.CastGroup._Entity
		ulong local4 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesState>()

		if (boolean != False)
		    Unity.Entities.EntityManager entityManager2 = input.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityChargesData>(entityManager2, _Entity, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        if (local6 == local4)

		            System.Single cooldownModifier = ProjectM.AbilityStartCastingSystem_Server.GetCooldownModifier(input, abilityBarShared, abilityGroupSlots, _Entity, local4) //(Input& input, AbilityBar_Shared& abilityBarShared, DynamicBuffer`1& abilityGroupSlots, Entity castGroup, Boolean ignoreCooldownModifier)
		        endif
                

		        .SetComponentData<ProjectM.AbilityChargesState>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateEnergyDrain(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared)
		ulong local4 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.EnergyRequirement>()

		if (boolean != False)
		    Unity.Entities.EntityManager entityManager2 = input.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Energy>(entityManager2, character, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        if (local6 == 0)

		            .SetComponentData<ProjectM.Energy>(character, local4) //(Entity entity, T componentData)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void UpdateDurability(ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared)
		ulong local2 = 0
		ulong local5 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.MagicSourceDurabilityRequirement>()

		if (boolean != False)
		    Unity.Entities.EntityManager entityManager2 = input.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean2 != False)
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)

		        .GetAllEquipmentEntities(local5) //(NativeList`1 equipment)

		        System.Int32 length = .Length

		        if (length > 0)

		            Unity.Entities.Entity item = .Item
		            Unity.Entities.EntityManager entityManager3 = input.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager3, item, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean3 != False)

		                if (local5 > 4)
		                    ulong local15 = 0

		                    .ApplyDurabilityChangeBySpellUsed()

		                    .SetComponentData<ProjectM.Shared.Durability>(item, local15) //(Entity entity, T componentData)
		                endif
                        
		                local2 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void SpawnPrefabOnCast(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared)
		ulong local3 = 0
		Unity.Entities.Entity _Entity = abilityBarShared.CastAbility._Entity
		ulong local6 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilitySpawnPrefabOnCast>()

		if (boolean != False)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        System.Boolean boolean2 = .TryGetValue(local3, local6) //(TKey key, TValue& item)

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent<ProjectM.Buff>(local6) //(Entity entity)

		            if (boolean3 == False)

		                Unity.Entities.Entity entity = .Instantiate(local6) //(Entity e)

		                System.Boolean boolean4 = .HasComponent<ProjectM.Attach>(local6) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_1826EBAFD
                        endif

		                ..ctor(character) //(Entity parent)
		            else

		                if (constant28 != 1)
		                    ulong local17 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (constant28 == 0)
                                goto INSN_1826EBA99
                            endif

		                    System.Boolean boolean5 = .HasComponent<ProjectM.Buffable>()

		                    if (boolean5 == False)
                                goto INSN_1826EBA99
                            endif
		                else

		                    System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.AggroConsumer>()

		                    if (boolean6 != False)

		                        System.Boolean boolean7 = .HasComponent<ProjectM.Buffable>(character) //(Entity entity)
		                    endif
                            
		                    ulong local22 = 0
		                     += 3544
		                    System.Int32 2 = 2

		                    System.Boolean boolean8 = ProjectM.BuffUtility.TrySpawnBuff()

		                    if (boolean8 == False)
                                goto INSN_1826EBDE7
                            endif
		                endif
                        

		                System.Boolean boolean9 = .HasComponent<ProjectM.EntityOwner>(local6) //(Entity entity)

		                if (boolean9 == False)
                            goto INSN_1826EBB2C
                        endif

		                .SetComponent<ProjectM.EntityOwner>()

		                INSN_1826EBB2C:

		                System.Boolean boolean10 = .HasComponent<ProjectM.EntityCreator>(local6) //(Entity entity)

		                if (boolean10 == False)
                            goto INSN_1826EBB9E
                        endif
		                ulong local27 = 0

		                [instruction error - managed method being called is null]
		                  = boolean10.

		                .SetComponent<ProjectM.EntityCreator>(local6, local27) //(Entity e, T component)

		                INSN_1826EBB9E:

		                System.Boolean boolean11 = .HasComponent<ProjectM.SpellTarget>(local6) //(Entity entity)

		                if (boolean11 == False)
                            goto INSN_1826EBC97
                        endif

		                System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityTarget>()

		                if (boolean12 != False)
                            goto INSN_1826EBC29
                        endif

		                if (boolean12 == True)
                            goto INSN_1826EBC02
                        endif
		                ulong local31 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean12 == False)
                            goto INSN_1826EBC37
                        endif

		                INSN_1826EBC02:

		                System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.AggroConsumer>()

		                if (boolean13 == False)
                            goto INSN_1826EBC37
                        endif

		                INSN_1826EBC29:

		                Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		                INSN_1826EBC37:
		                ulong local36 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (syncedEntityOrNull == 0)
                            goto INSN_1826EBC97
                        endif

		                ProjectM.SpellTarget componentData = syncedEntityOrNull.GetComponentData<ProjectM.SpellTarget>()

		                .SetComponent<ProjectM.SpellTarget>(local6, local6) //(Entity e, T component)

		                INSN_1826EBC97:

		                [instruction error - managed method being called is null]
		                ulong local41 = 0
		                System.Boolean isInteractableSpell = componentData.IsInteractableSpell

		                [instruction error - managed method being called is null]
		                  = isInteractableSpell.

		                .AddComponent<ProjectM.AbilityOwner>(local6, local41) //(Entity e, T component)
		            else

		                ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>(_Entity) //(Entity entity)

		                System.String string = System.String.Format("Ability with PrefabGUID {0} is trying to spawn spell with PrefabGUID {1} which did not exist in prefabLookupMap!", componentData2, componentData2) //(String format, Object arg0, Object arg1)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    
		            string += 1

		            System.Int32 length2 = .Length

		            INSN_1826EBDE7:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void GiveProgressionOnCast(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, System.Boolean& shouldConsumeItem)
		ulong local4 = 0
		ulong local5 = 0
		Unity.Entities.Entity _Entity = abilityBarShared.CastGroup._Entity

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupGiveProgressionOnCast>()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        ProjectM.ControlledBy componentData = .GetComponentData<ProjectM.ControlledBy>(character) //(Entity entity)

		        ProjectM.ProgressionMapper componentData2 = .GetComponentData<ProjectM.ProgressionMapper>()
		          = componentData2.

		        Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		        Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData3.

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.UnlockedProgressionElement item = .Item
		            ProjectM.PrefabGUID local18 = item.UnlockedPrefab

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_1826E9807
                    endif
		            local5 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        if (constant36 == local5)
                    goto INSN_1826E98C4
                endif

		        System.Int32 int32 = .Add()

		        ProjectM.Network.User componentData4 = .GetComponentData<ProjectM.Network.User>()
		          = componentData4.
		          = componentData4.

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()

		        ProjectM.ProgressionUtility.UpdateUnlockedBuffers()

		        INSN_1826E9807:
		          = .
		        ulong local34 = 0

		        Unity.Entities.Entity entity2 = ProjectM.ScrollingCombatTextMessage.Create()
		        character.Index = local5
		    else

		        if (constant51 != local5)
		            ulong local38 = 0

		            .SetComponentData<ProjectM.AbilityGroupGiveProgressionOnCast>(_Entity, local38) //(Entity entity, T componentData)
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void ConsumeItemOnCast(Unity.Entities.Entity character, ProjectM.AbilityStartCastingSystem_Server/Input& input, ProjectM.AbilityBar_Shared& abilityBarShared, System.Boolean& shouldConsumeItem)
		Unity.Entities.Entity _Entity = abilityBarShared.CastGroup._Entity
		ulong local5 = 0
		Unity.Entities.EntityManager entityManager = input.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>(entityManager, _Entity, local5) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue(local5, local5) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        ProjectM.ItemData componentData = .GetComponentData<ProjectM.ItemData>()

		        if (componentData == 0)
		            shouldConsumeItem.m_value = componentData
		        endif
                

		        [instruction error - managed method being called is null]

		        if (constant18 == componentData)
                    goto INSN_1826E8F0F
                endif

		        .Add()

		        INSN_1826E8F0F:
		        ulong local13 = 0

		        .SetComponentData<ProjectM.AbilityGroupConsumeItemOnCast>()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AbilityStartCastingSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityStartCastingSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityStartCastingSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityStartCastingSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Shared>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Server>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupSlotBuffer>()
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

	Declaring Type: ProjectM.AbilityStartCastingSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000026C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


