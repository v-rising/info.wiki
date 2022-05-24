Type: PatrolMoveSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ModificationSystem existingSystem2 = world2.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Pathfinding.WorldRoadGraphSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Pathfinding.WorldRoadGraphSystem>()
		this._RoadPathGraphSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant25
		ProjectM.Terrain.TerrainManager _TerrainManager = systemData._TerrainManager
		this._PlacementSystemData = _TerrainManager
		ProjectM.CastleBuilding.ApplyPlacementHistorySystem _ApplyPlacementHistorySystem = systemData._ApplyPlacementHistorySystem
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		  = systemData.
		this._PlacementSystemData = _TerrainManager
		  = systemData.
		this._PlacementSystemData = _ApplyPlacementHistorySystem
		Unity.Entities.EntityQueryDesc[] local17 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local18[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Follower>()
		local18[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local18[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local18[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local18[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LastTranslation>()
		local18[5] = componentType6
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local18) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_182417372
            endif
		endif
        
		local17[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._SnapDisabledUnitsQuery = constant53
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.Entity GetNextWaypoint(Unity.Entities.Entity& fromNode, Unity.Entities.Entity& currentNode, Unity.Mathematics.Random& random, Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> getNeighbours, System.Boolean& reachedDeadEnd)
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = getNeighbours.HasComponent()

		if (boolean != False)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.PathWaypointNeighbours item2 = .Item

		        [instruction error - managed method being called is null]

		        if (item2 == 0)

		            .Add()
		        endif
                
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_182416BF6
            endif

		    System.Int32 length4 = .Length
		    random.state = constant40

		    Unity.Entities.Entity item3 = .Item
		else
		endif
        
		return constant11



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Mathematics.float3 _MoveTowards(Unity.Mathematics.float3 source, Unity.Mathematics.float3 target, System.Single minMovementspeed, System.Single maxMovementSpeed, System.Single deltaTime, System.Single maxDistance)
		System.Single single = target.z
		ulong local8 = 0
		  =  * .
		  =  * .
		  = single * .

		System.Boolean isNaN = System.Single.IsNaN(local8) //(Single f)

		if (isNaN == False)

		    if (local8 <= )
		    endif
            

		    System.Boolean isNaN2 = System.Single.IsNaN(local8) //(Single f)

		    if (isNaN2 != False)
                goto INSN_182419129
            endif

		    if (local8 > )
                goto INSN_182419129
            endif

		    INSN_182419129:

		    System.Boolean isNaN3 = System.Single.IsNaN(local8) //(Single f)

		    if (isNaN3 != False)
                goto INSN_18241913D
            endif

		    if (local8 <= single)
                goto INSN_182419141
            endif

		    INSN_18241913D:

		    INSN_182419141:
		    System.Single single2 = target.z
		    source.z = single2
		    return source



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static System.Void CreateNextPathRequest(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity patrolEntity, Unity.Entities.DynamicBuffer`1<ProjectM.PatrolBusStopNode>& busStops, ProjectM.GlobalPatrolState& patrolState, ProjectM.MovePatrolState& movePatrolState, Unity.Mathematics.Random& random)

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		if (patrolState.PatrolType != 2)
		    ProjectM.GlobalPatrolDirection direction = patrolState.Direction

		    System.Int32 length = .Length

		    if (patrolState.PatrolType != 3)
		    else

		        System.Int32 length2 = .Length
		        patrolState.Direction = 1
		        System.Int32 local14 = length2 - 1

		        if (patrolState.PatrolType != 3)

		            System.Int32 length3 = .Length
		            System.Int32 local17 = length3 - 1
		        else
		            patrolState.Direction = 0
		        else

		            System.Int32 length4 = .Length
		            busStops.m_Buffer = constant27
		        endif
                

		        T item = .Item

		        T item2 = .Item

		        ProjectM.Terrain.RoadPathfindingRequest roadPathfindingRequest = ProjectM.Terrain.RoadPathfindingRequest.Create()
		          = roadPathfindingRequest.
		        ProjectM.Terrain.RoadPathRequestStatus status = roadPathfindingRequest.Status

		        commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        patrolState.TargetBusStopIndex = constant27
		        patrolState.PathRequestEntity = entity
		        roadPathfindingRequest. = 6
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	System.Void OnUpdate()
		ulong local3 = 0
		System.Int32 80 = 80
		ulong local17 = 0

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.BufferFromEntity`1<ProjectM.PathWaypointNeighbours> bufferFromEntity = .GetBufferFromEntity<ProjectM.PathWaypointNeighbours>()
		  = bufferFromEntity.
		ulong local31 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency = .Dependency

		.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>UpdatePatrol_entityQuery = this.<>UpdatePatrol_entityQuery

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdatePatrol>()

		base.set_Dependency()
		ProjectM.Pathfinding.WorldRoadGraphSystem _RoadPathGraphSystem = this._RoadPathGraphSystem
		ulong local48 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ulong local50 = 0

		System.Boolean boolean = _RoadPathGraphSystem.TryGetWorldRoadGraph(local3) //(WorldRoadGraph& worldRoadGraph)

		if (boolean != False)
		    ulong local53 = 0

		    ..ctor(local3) //(T value)
		endif
        

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>InstantiateGlobalPatrol_entityQuery = this.<>InstantiateGlobalPatrol_entityQuery
		ulong local61 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182417937
        endif
		 += 8

		INSN_182417937:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>InstantiateGlobalPatrol_profilerMarker = this.<>InstantiateGlobalPatrol_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol>()
		System.Int64 local67 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant74 != 0)
            goto INSN_182417FE9
        endif

		if (local67 == 0)
            goto INSN_1824179C2
        endif
		System.UInt32 local69 = local67 - 1

		INSN_1824179C2:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local76 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182417A42
        endif
		 += 8

		INSN_182417A42:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol>()
		local69 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant90 != 0)
            goto INSN_182417FF4
        endif

		if (local69 == 0)
            goto INSN_182417ACD
        endif
		System.UInt32 local82 = local69 - 1
		local69 = local82
		if ( == 580) local69 = local82

		INSN_182417ACD:

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency2 = .Dependency

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_MovePatrol>()

		.set_Dependency()

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency3 = .Dependency
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleParallel<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets>()

		.set_Dependency()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local131 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182417DB2
        endif
		 += 8

		INSN_182417DB2:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant148 != 0)
            goto INSN_182417FFF
        endif

		.WriteToDisplayClass()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int64 local142 = 30

		.UpdateChunkRange(int32, local142, 5) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Rotation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Follower> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Follower>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.PrefabGUID>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.LastTranslation> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.LastTranslation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.SpawnTransform> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.SpawnTransform>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.JobChunkExtensions.Run<ProjectM.PatrolMoveSystem/SnapDisabledUnitsJob>()
		return
		throw new System.NullReferenceException()

		INSN_182417FE9:

		INSN_182417FF4:

		INSN_182417FFF:



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static System.Boolean CheckPlacement(Unity.Entities.Entity unit, Unity.Mathematics.float3 newPosition, Unity.Mathematics.quaternion newRotation, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& getPlacementJobParams)
		ulong local4 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]
		ulong local7 = 0

		[instruction error - managed method being called is null]
		System.Single single = newPosition.z

		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		single.m_value = constant11
		System.Boolean has_value = result.UserTeam.has_value
		single. = has_value
		  = result.
		single. = constant11
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		single. = tileModelsToCreate
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		single. = tileModelsToMove
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		single. = tileModelsToBlock
		Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		single. = blockReasonsPerBlockedTileModel
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		single. = tileModelsToDestroy
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		single. = tileModelsToAttach
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		single. = tileModelsToDetach

		System.Int32 length = single.Length

		System.Int32 length2 = single.Length

		if (length2 != 0)
		else

		    single.Dispose()
		    ulong local34 = 0
		endif
        
		return local34



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForUpdatePatrol_From()
		this.<>UpdatePatrol_entityQuery = constant15

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForInstantiateGlobalPatrol_From()
		this.<>InstantiateGlobalPatrol_entityQuery = constant16
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local8 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local8, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_InstantiateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant26 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InstantiateGlobalPatrol", {'constant26' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InstantiateGlobalPatrol_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForUpdateGlobalPatrol_From()
		this.<>UpdateGlobalPatrol_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local19 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local19, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateGlobalPatrol.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateGlobalPatrol", {'constant38' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateGlobalPatrol_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForMovePatrol_From()
		this.<>MovePatrol_entityQuery = constant41

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForUpdateOffsets_From()
		this.<>UpdateOffsets_entityQuery = constant43

		Unity.Entities.EntityQuery entityQuery6 = ProjectM.PatrolMoveSystem.<>GetEntityQuery_ForSetFollowData_From()
		this.<>SetFollowData_entityQuery = constant44
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_SetFollowData.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local38 = 0
		ulong local39 = 0
		System.Int32 constant54 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetFollowData", {'constant54' (constant value of type System.UInt16)}, local38, local39) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetFollowData_profilerMarker = intPtr3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdatePatrol_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovePatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PatrolState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Velocity>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FormationOffsetBuffer>()
		local4[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionActiveUnit>()
		local4[7] = componentType8
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant46
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInstantiateGlobalPatrol_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.GlobalPatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovePatrolState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Velocity>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PatrolBusStopNode>()
		local4[5] = componentType6
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.GlobalPatrolState/Initialized>()
		local11[0] = componentType7
		entityQueryDesc.None = local11
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant47
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateGlobalPatrol_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GlobalPatrolState/Initialized>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovePatrolState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WaypointTargetBufferEntry>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.GlobalPatrolState>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionActiveUnit>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PatrolBusStopNode>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant43
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForMovePatrol_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovePatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Velocity>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FormationOffsetBuffer>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionActiveUnit>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant43
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateOffsets_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovePatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FormationOffsetBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetFollowData_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.MovePatrolState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionActiveUnit>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FormationOffsetBuffer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static System.Void Initialize$<>c__DisplayClass_InstantiateGlobalPatrol_RunWithoutJobSystem_00000B09$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateGlobalPatrol_RunWithoutJobSystem_00000B12$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem
	static System.Void Initialize$<>c__DisplayClass_SetFollowData_RunWithoutJobSystem_00000B29$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


