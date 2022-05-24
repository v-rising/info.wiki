Type: CastleBuildingSearchRoomSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._AddedWallsQuery = constant21
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local4[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleWallPreviousData>()
		local4[1] = componentType3

		[instruction error - managed method being called is null]
		this._MovedWallsQuery = constant30
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleWallPreviousData>()
		local8[1] = componentType5

		[instruction error - managed method being called is null]
		this._RemovedWallsQuery = constant39
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local12[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local12[1] = componentType7

		[instruction error - managed method being called is null]
		this._AddedFloorsQuery = constant48
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local16[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local16[1] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloorPreviousData>()
		local16[2] = componentType10

		[instruction error - managed method being called is null]
		this._MovedFloorsQuery = constant59
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local21[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		local21[1] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleFloorPreviousData>()
		local21[2] = componentType13

		[instruction error - managed method being called is null]
		this._RemovedFloorsQuery = constant69

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		this.HandleFloorEvents(local2) //(NativeList`1 floorsScanQueue)

		this.HandleWallEvents(local2) //(NativeList`1 floorsScanQueue)

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		if (this.EnableDebugLogs != local3)

		    System.Int32 length = .Length

		    if (length > 0)

		        System.Int32 length2 = .Length

		        System.String string = System.String.Format("RoomSearch - IsServer:{0} - floorsScanQueue: {1}", isServerWorld, length2) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    base.CompleteDependency()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoom>()
		    Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		    Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomWallsBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomWallsBuffer>()
		      = bufferFromEntity2.

		    Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomMissingWallsBuffer>()
		      = bufferFromEntity3.

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		    Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		    Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		    Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWall>()
		    Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		    System.Boolean enableDebugLogs = this.EnableDebugLogs
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		    Unity.Entities.Entity castleRoomPrefab = _PrefabCollectionSystem.CastleRoomPrefab

		    if (_PrefabCollectionSystem != 0)
                goto INSN_184BE1111
            endif

		    Unity.Jobs.IJobExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/RoomScanFloorsJob>()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    .Dispose()

		    if (this.EnableDebugLogs == local3)
                goto INSN_184BE12B6
            endif

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local57 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(local57, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local57) //(IntPtr markerPtr)

		    if (constant83 != 0)
                goto INSN_184BE12CF
            endif

		    [instruction error - managed method being called is null]

		    INSN_184BE12B6:
		    return
		    throw new System.NullReferenceException()

		    INSN_184BE12CF:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void HandleFloorEvents(Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue)
		ulong local2 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		Unity.Entities.EntityQuery _AddedFloorsQuery = this._AddedFloorsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedFloorEventsJob>()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorPreviousData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloorPreviousData>()

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleRoomFloorsBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleRoomFloorsBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()
		Unity.Entities.EntityQuery _RemovedFloorsQuery = this._RemovedFloorsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedFloorEventsJob>()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> componentTypeHandle6 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorPreviousData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloorPreviousData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity4.m_Cache
		Unity.Entities.EntityQuery _MovedFloorsQuery = this._MovedFloorsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedFloorEventsJob>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void HandleWallEvents(Unity.Collections.NativeList`1<Unity.Entities.Entity> floorsScanQueue)

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWall>()
		Unity.Entities.EntityQuery _AddedWallsQuery = this._AddedWallsQuery
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleAddedWallEventsJob>()

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWallPreviousData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWallPreviousData>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		Unity.Entities.EntityQuery _RemovedWallsQuery = this._RemovedWallsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleRemovedWallEventsJob>()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent<ProjectM.CastleBuilding.CastleWall,ProjectM.TilePosition>>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWall> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWall>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleWallPreviousData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleWallPreviousData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity4.m_Cache
		Unity.Entities.EntityQuery _MovedWallsQuery = this._MovedWallsQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/HandleMovedWallEventsJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	static System.Void AddNeighboursToQueue(Unity.Collections.NativeList`1<Unity.Entities.Entity> queue, ProjectM.CastleBuilding.CastleFloor castleFloor)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( != 0)

		        System.Boolean boolean = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()
		    endif
            
		    ulong local17 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_184BDFDBA
            endif
		    ulong local22 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_184BDFDBA
            endif

		    System.Boolean boolean2 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		    INSN_184BDFDBA:
		    ulong local31 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean2 == False)
                goto INSN_184BDFE67
            endif
		    ulong local36 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local36, boolean2) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData == 0)
                goto INSN_184BDFE67
            endif

		    System.Boolean boolean3 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		    INSN_184BDFE67:
		    ulong local45 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean3 == False)
                goto INSN_184BDFEE2
            endif
		    ulong local48 = 0

		    System.Globalization.CultureData cultureData2 = System.Globalization.CultureData.GetCultureData(local48, boolean3) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]

		    if (cultureData2 == 0)
                goto INSN_184BDFEE2
            endif

		    System.Boolean boolean4 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		    INSN_184BDFEE2:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	static System.Void AddNeighboursToQueue(Unity.Collections.NativeList`1<Unity.Entities.Entity> queue, ProjectM.CastleBuilding.CastleWall castleWall)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)

		    System.Boolean boolean = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()
		endif
        
		ulong local7 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_184BDFB5A
        endif

		System.Boolean boolean2 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		INSN_184BDFB5A:
		ulong local13 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_184BDFB9F
        endif

		System.Boolean boolean3 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		INSN_184BDFB9F:
		ulong local18 = 0

		[instruction error - managed method being called is null]
		boolean2 = boolean3

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_184BDFBE4
        endif

		System.Boolean boolean4 = ProjectM.CastleBuilding.NativeListExtension.AddIfNotExist<Unity.Entities.Entity>()

		INSN_184BDFBE4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoomEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingSearchRoomSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleBuilding.CastleRoomEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


