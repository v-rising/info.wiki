Type: ChunkMapZoneSpawnOnLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		ulong local5 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._SystemOwnedBlobs = local5

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[12]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local8[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'MapZoneData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local8[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'MapZonePolygonVertexElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local8[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'MapZoneDiscoverableElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local8[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'TileModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local8[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'TileData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local8[5] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'TilePosition' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local8[6] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'TileBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local8[7] = componentType8

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'TileRestrictionAreaTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle9) //(Type type)
		local8[8] = componentType9

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'TileModelRegistrationState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle10) //(Type type)
		local8[9] = componentType10

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'TileModelSpatialData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle11) //(Type type)
		local8[10] = componentType11

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle12) //(Type type)
		local8[11] = componentType12

		Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		Unity.Entities.EntityQuery _RequiredQuery = this._RequiredQuery
		this._MapZonePrefab = entity

		base.RequireForUpdate(_RequiredQuery) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.Terrain.WorldAssetSingleton>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	System.Void OnDestroy()
		ulong local1 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.TileData item = .Item

		    .Dispose()
		    local1 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	System.Void OnUpdate()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		Unity.Entities.BufferFromEntity`1<Unity.Scenes.ResolvedSectionEntity> bufferFromEntity = .GetBufferFromEntity<Unity.Scenes.ResolvedSectionEntity>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.TerrainChunkMetadata>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZoneNameOverride> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.MapZoneNameOverride>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapIconNameOverride> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Terrain.MapIconNameOverride>()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas
		ulong local25 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		Unity.Entities.Entity _MapZonePrefab = this._MapZonePrefab
		Unity.Collections.NativeList`1<ProjectM.TileData> _SystemOwnedBlobs = this._SystemOwnedBlobs

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ChunkMapZoneSpawnOnLoad_entityQuery = this.<>ChunkMapZoneSpawnOnLoad_entityQuery
		ulong local36 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ChunkMapZoneSpawnOnLoad_profilerMarker = this.<>ChunkMapZoneSpawnOnLoad_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant36 != 0)
            goto INSN_1823E6212
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1823E6212:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadataLoadedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ChunkMapZoneSpawnOnLoad_entityQuery = constant26
		this._RequiredQuery = constant27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.ChunkMapZoneSpawnOnLoad/ProjectM.Terrain.<>c__DisplayClass_ChunkMapZoneSpawnOnLoad.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ChunkMapZoneSpawnOnLoad", {'constant37' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ChunkMapZoneSpawnOnLoad_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForChunkMapZoneSpawnOnLoad_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadataLoadedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneSpawnOnLoad
	static System.Void Initialize$<>c__DisplayClass_ChunkMapZoneSpawnOnLoad_RunWithoutJobSystem_00002592$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


