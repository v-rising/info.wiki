Type: UnitCompositionSpawnerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local7[2] = componentType3

		[instruction error - managed method being called is null]
		this._PlayerQuery = constant27

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._DayNightCycle = constant30

		Unity.Entities.World world3 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant33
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
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAIEvent>()
		local22[0] = componentType4

		[instruction error - managed method being called is null]
		this._ReplaceAIQuery = constant41
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local10 = 0
		ulong local11 = 0

		Unity.Core.TimeData time = base.Time
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray = .ToComponentDataArray<Unity.Transforms.LocalToWorld>()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ulong local23 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		endif
        

		ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()
		ulong local36 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AttachedBuffer>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ResetSpawnersIfOutsideTimeSpan_entityQuery = this.<>ResetSpawnersIfOutsideTimeSpan_entityQuery
		ulong local48 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1822A65DB
        endif
		 += 8

		INSN_1822A65DB:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ResetSpawnersIfOutsideTimeSpan_profilerMarker = this.<>ResetSpawnersIfOutsideTimeSpan_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan>()
		System.Int64 local54 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant68 != 0)
            goto INSN_1822A6AF9
        endif

		if (local54 == 0)
            goto INSN_1822A6666
        endif
		System.UInt32 local56 = local54 - 1

		INSN_1822A6666:

		.WriteToDisplayClass()
		System.Int64 local58 = 1
		Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DetachEntityFromSpawnerEvent>()
		local59[0] = componentType

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> nativeArray2 = .ToComponentDataArray<ProjectM.DetachEntityFromSpawnerEvent>()

		Unity.Collections.NativeArray`1<ProjectM.ReplaceAIEvent> nativeArray3 = .ToComponentDataArray<ProjectM.ReplaceAIEvent>()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local74 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1822A678F
        endif
		 += 8

		INSN_1822A678F:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits>()
		local56 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant97 != 0)
            goto INSN_1822A6B14
        endif

		if (local56 == 0)
            goto INSN_1822A681E
        endif
		System.UInt32 local80 = local56 - 1
		local56 = local80
		if ( == 617) local56 = local80

		INSN_1822A681E:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.MiscAiGameplayData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local91 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_1822A68CC
        endif
		 += 8

		INSN_1822A68CC:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits>()
		local56 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant116 != 0)
            goto INSN_1822A6B1F
        endif

		if (local56 == 0)
            goto INSN_1822A6957
        endif
		System.UInt32 local97 = local56 - 1
		local56 = local97
		if ( == 785) local56 = local97

		INSN_1822A6957:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		ulong local100 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local103 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_1822A69F5
        endif
		 += 8

		INSN_1822A69F5:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled>(local100, <>ResetSpawnersIfOutsideTimeSpan_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local100) //(IntPtr markerPtr)

		if (constant131 != 0)
            goto INSN_1822A6B2A
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_1822A6AF9:

		INSN_1822A6B14:

		INSN_1822A6B1F:

		INSN_1822A6B2A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Single GetRandomSpawnDelay(Unity.Mathematics.Random& random, ProjectM.DayNightCycle& dayNightCycle, ProjectM.UnitCompositionSpawner& compositionSpawn)
		ProjectM.DateDuration spawnDelayFrom = compositionSpawn.SpawnDelayFrom
		System.Single manualTime = compositionSpawn.SpawnDelayFrom.ManualTime
		ProjectM.DateDuration spawnDelayTo = compositionSpawn.SpawnDelayTo
		System.Single manualTime2 = compositionSpawn.SpawnDelayTo.ManualTime

		System.Single dateInTime = ProjectM.DayNightCycleExtensions.GetDateInTime(dayNightCycle, spawnDelayFrom) //(DayNightCycle& dayNightCycle, DateDuration& duration)

		System.Single dateInTime2 = ProjectM.DayNightCycleExtensions.GetDateInTime(dayNightCycle, spawnDelayTo) //(DayNightCycle& dayNightCycle, DateDuration& duration)
		random.state = constant11
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Boolean TrySpawnUnit(Unity.Entities.Entity unitPrefab, Unity.Mathematics.float3 newPosition, Unity.Mathematics.quaternion newRotation, System.Boolean guard, ProjectM.EntityInput entityInput, EntityCommandBufferSafe spawnCommandBuffer, Unity.Entities.Entity& newEntity, ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData& getPlacementJobParams, Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData> getAiGameplayData)
		ulong local9 = 0
		ulong local12 = 0

		[instruction error - managed method being called is null]
		ulong local13 = 0

		[instruction error - managed method being called is null]
		System.Single single = newPosition.z

		ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult()
		single.m_value = constant16
		System.Boolean has_value = result.UserTeam.has_value
		single. = has_value
		  = result.
		single. = constant16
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

		    Unity.Entities.Entity entity = single.Instantiate(unitPrefab) //(Entity e)

		    single.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		    System.Single single2 = newPosition.z

		    [instruction error - managed method being called is null]

		    single.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    single.AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		    System.Single single3 = newPosition.z

		    [instruction error - managed method being called is null]

		    ProjectM.MiscAiGameplayData item = single.Item

		    single.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		    System.Single single4 = newPosition.z

		    .SetAllAimPositions()
		    single4.m_value = SetComponent
		    single4. = constant28
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4.m_value = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent
		    single4. = SetComponent

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)
		      = single4.
		    entity.Index = constant31
		      = single4.
		    entity. = SetComponent
		      = single4.
		    entity. = constant31
		      = single4.
		    entity. = SetComponent
		      = single4.
		    entity. = constant31
		      = single4.
		    entity. = SetComponent
		      = single4.
		    entity. = constant31
		    entity. = SetComponent
		      = single4.
		    entity.Index = constant32
		      = single4.
		    entity. = SetComponent
		      = single4.
		    entity. = constant32
		      = single4.
		    entity. = SetComponent
		      = single4.
		    entity. = constant32
		    entity. = SetComponent

		    [instruction error - managed method being called is null]
		    System.Int64 local52 = 1
		    return local52
		endif
        

		single.Dispose()
		ulong local54 = 0
		length2.m_value = local54
		ulong local55 = 0
		return local55



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UnitCompositionSpawnerSystem.<>GetEntityQuery_ForResetSpawnersIfOutsideTimeSpan_From()
		this.<>ResetSpawnersIfOutsideTimeSpan_entityQuery = constant17
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant27 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ResetSpawnersIfOutsideTimeSpan", {'constant27' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ResetSpawnersIfOutsideTimeSpan_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.UnitCompositionSpawnerSystem.<>GetEntityQuery_ForRemapAndTriggerRespawnForMissingUnits_From()
		this.<>RemapAndTriggerRespawnForMissingUnits_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local18 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local18, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant39 = 1
		ulong local22 = 0
		ulong local23 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemapAndTriggerRespawnForMissingUnits", {'constant39' (constant value of type System.UInt16)}, local22, local23) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemapAndTriggerRespawnForMissingUnits_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.UnitCompositionSpawnerSystem.<>GetEntityQuery_ForSpawnUnits_From()
		this.<>SpawnUnits_entityQuery = constant41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		System.Int32 constant51 = 1
		ulong local33 = 0
		ulong local34 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnUnits", {'constant51' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnUnits_profilerMarker = intPtr3
		System.Int64 local36 = 1
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local37[0] = entityQueryDesc
		System.Int64 local40 = 1
		Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local41[0] = componentType
		entityQueryDesc.All = local41
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		this.<>SetWasDisabled_entityQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local46 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local46, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local50 = 0
		ulong local51 = 0
		System.Int32 constant77 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetWasDisabled", {'constant77' (constant value of type System.UInt16)}, local50, local51) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetWasDisabled_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForResetSpawnersIfOutsideTimeSpan_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionActiveUnit>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemapAndTriggerRespawnForMissingUnits_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FormationOffsetBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionActiveUnit>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionGroupEntry>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionGroupUnitEntry>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnUnits_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FormationOffsetBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionActiveUnit>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionGroupEntry>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitCompositionGroupUnitEntry>()
		local4[4] = componentType5
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant37
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetWasDisabled_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitCompositionSpawner>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan_RunWithoutJobSystem_00000AB8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits_RunWithoutJobSystem_00000AC1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnUnits_RunWithoutJobSystem_00000ACA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_SetWasDisabled_RunWithoutJobSystem_00000AD3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


