Type: SpawnRegionUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void OnCreate()
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 constant15 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PlacementCheck", {'constant15' (constant value of type System.UInt16)}, local1, local2) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this._PlacementProfilerMarker = intPtr

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SpawnEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local6[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local6) //(ComponentType[] types)
		this._EventPrefab = entity

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData systemData = ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData.Create()
		this._PlacementSystemData = constant37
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
		ulong local30 = 0
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 initialCapacity, Allocator allocator)
		this._QueuedSpawnRequests = local30
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAIEvent>()
		local31[0] = componentType3

		[instruction error - managed method being called is null]
		this._ReplaceAIQuery = constant49
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DetachEntityFromSpawnerEvent>()
		local34[0] = componentType4

		[instruction error - managed method being called is null]
		this._DetachAIQuery = constant55

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant59
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void OnUpdate()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    .Clear()

		    T singleton = .GetSingleton()
		    ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		    [instruction error - managed method being called is null]

		    this.ScheduleUpdateSpawnRegions()

		    System.UInt32 globalSystemVersion = base.GlobalSystemVersion
		    globalSystemVersion += 62
		    System.Int64 local15 = globalSystemVersion * 0x27D4EB2D

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnRegion> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.SpawnRegion>()

		    Unity.Entities.BufferFromEntity`1<ProjectM.SpawnPointBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.SpawnPointBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.BufferFromEntity`1<ProjectM.SpawnGroupBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.SpawnGroupBuffer>()
		      = bufferFromEntity2.

		    Unity.Entities.BufferFromEntity`1<ProjectM.SpawnRegionSpawnSlotEntry> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.SpawnRegionSpawnSlotEntry>()
		      = bufferFromEntity3.

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.TileModel> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Tiles.TileModel>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnGroupData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.SpawnGroupData>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.MapCollision>()

		    Unity.Entities.BufferFromEntity`1<ProjectM.SpawnGroup_SpawnTableBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.SpawnGroup_SpawnTableBuffer>()
		      = bufferFromEntity4.
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = .CreateJobData()

		    Unity.Jobs.JobHandle dependency = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SpawnRegionUpdateSystem/UpdateJob>()

		    base.set_Dependency()
		    ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    _SpawnBarrier2.AddJobHandleForProducer()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void ScheduleUpdateSpawnRegions(EntityCommandBufferSafe spawnECB, ProjectM.ServerTime serverTime)
		ulong local6 = 0
		System.Int32 104 = 104

		System.UInt32 globalSystemVersion = base.GlobalSystemVersion
		globalSystemVersion += 62
		System.Int64 local12 = globalSystemVersion * 0x27D4EB2D

		Unity.Collections.NativeArray`1<ProjectM.ReplaceAIEvent> nativeArray = .ToComponentDataArrayAsync<ProjectM.ReplaceAIEvent>()
		ulong local15 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArrayAsync()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> nativeArray3 = .ToComponentDataArrayAsync<ProjectM.DetachEntityFromSpawnerEvent>()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		System.Int32 constant43 = 1
		ulong local32 = 0
		ulong local33 = 0

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateReplaceEvents", {'constant43' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		Unity.Jobs.JobHandle dependency3 = .Dependency

		.ScheduleTimeInitialize()
		Unity.Entities.EntityQuery <>UpdateSpawnRegions_entityQuery = this.<>UpdateSpawnRegions_entityQuery
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions>()

		base.set_Dependency()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local50 = 0

		Unity.Jobs.JobHandle dependency4 = .Dependency
		ulong local53 = 0

		.ScheduleTimeInitialize(this, local50) //(SpawnRegionUpdateSystem componentSystem, <>c__DisplayClass16_0& displayClass)

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency5 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = .Dispose()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency6 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = .Dispose()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency7 = .Dependency

		Unity.Jobs.JobHandle jobHandle5 = .Dispose()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.SpawnRegionUpdateSystem.<>GetEntityQuery_ForUpdateSpawnRegions_From()
		this.<>UpdateSpawnRegions_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionUpdateSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateSpawnRegions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnRegion_ActiveEntities>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnRegionSpawnSlotEntry>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnRegion>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnPointBuffer>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


