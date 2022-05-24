Type: ChunkObjectManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.ChunkWaypointData> GetChunkWaypointsAsync(Unity.Jobs.JobHandle& deps)
		  = deps.
		il2cppMethodInfo. = 
		  = deps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> GetChunkPortalsAsync(Unity.Jobs.JobHandle& deps)
		  = deps.
		il2cppMethodInfo. = 
		  = deps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> GetNetherSpawnPositionsAsync(Unity.Jobs.JobHandle& deps)
		  = deps.
		il2cppMethodInfo. = 
		  = deps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void OnCreate()

		System.Int32 capacity = .Capacity

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Terrain.TerrainManager existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		ulong local12 = 0
		System.Int32 64 = 64
		System.Int32 4 = 4

		..ctor(64, 4) //(Int32 capacity, Allocator allocator)
		ulong local13 = 0
		this._ChunkWaypoints = local12
		System.Int32 4 = 4

		..ctor(256, 4) //(Int32 capacity, Allocator allocator)
		ulong local14 = 0
		this._ChunkPortals = local13
		System.Int32 64 = 64
		System.Int32 4 = 4

		..ctor(64, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local15 = 0
		this._NetherSpawnPositions = local14
		System.Int32 4 = 4

		..ctor(256, 4) //(Int32 initialCapacity, Allocator allocator)
		Unity.Entities.EntityQuery _RequiredQuery = this._RequiredQuery
		this._NewChunkObjectOwners = local15

		base.RequireForUpdate(_RequiredQuery) //(EntityQuery query)
		return
		System.Object[] local18 = new System.Object[4]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Format("The {0} that we allocated is not enough any longer! Capacity is {1} and MaxPortals is {2}. Size of each element is {3} plus padding", local18) //(String format, Object[] args)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void OnUpdate()
		ulong local1 = 0

		this.FindNewLoadedChunkObjectOwners_Build()

		System.Int32 length = .Length

		if (length > 0)

		    System.Boolean boolean = base.HasSingleton<ProjectM.ServerRuntimeSettings>()

		    if (boolean == False)
		    else

		        ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()

		        if (boolean == False)

		            System.Boolean boolean2 = .HadLoadFile()
		        endif
                
		        System.Int32 3 = 3

		        ..ctor(3) //(Allocator label)

		        this.SpawnObjects(local1, boolean2) //(EntityCommandBufferSafe commandBuffer, Boolean serverWasLoaded)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        [instruction error - managed method being called is null]

		        .Dispose()

		        .Clear()
		        ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		        Unity.Jobs.JobHandle dependency = .Dependency

		        _SpawnBarrier.AddJobHandleForProducer()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void FindNewLoadedChunkObjectOwners_Build()
		. = 18446744073709551614
		ulong local1 = 0
		Unity.Collections.NativeList`1<ProjectM.Terrain.ChunkObjectManager/NewChunkObjectOwnerToProcess> _NewChunkObjectOwners = this._NewChunkObjectOwners

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindNewChunkObjectOwnersJob_Build_entityQuery = this.<>FindNewChunkObjectOwnersJob_Build_entityQuery
		ulong local10 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindNewChunkObjectOwnersJob_Build_profilerMarker = this.<>FindNewChunkObjectOwnersJob_Build_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build>(local6, <>FindNewChunkObjectOwnersJob_Build_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_1827BDAFF
        endif

		[instruction error - managed method being called is null]
		return

		INSN_1827BDAFF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void SpawnObjects(EntityCommandBufferSafe commandBuffer, System.Boolean serverWasLoaded)
		Unity.Collections.NativeList`1<ProjectM.Terrain.ChunkObjectManager/NewChunkObjectOwnerToProcess> _NewChunkObjectOwners = this._NewChunkObjectOwners
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = _TerrainManager._TerrainChunkMetadatas

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.TerrainChunkPortalBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.TerrainChunkPortalBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkPortal> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChunkPortal>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Terrain.TerrainChunkMetadata>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local32 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SpawnObjects_LambdaJob0_profilerMarker = this.<>SpawnObjects_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant32 != 0)
            goto INSN_1827BEB68
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_1827BEB68:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	static Unity.Entities.Entity InstantiateChunkObject(EntityCommandBufferSafe commandBuffer, ProjectM.Terrain.TerrainChunk terrainChunk, ProjectM.StaticTransformIndex staticTransformIndex, Unity.Mathematics.float4x4& chunkTransform, Unity.Mathematics.float4x4& chunkObjectTRS, Unity.Entities.Entity prefab)
		Unity.Mathematics.float4 float4 = chunkTransform.c1

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		Unity.Mathematics.float4 float42 = float4x4.c1

		Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		System.Single single = position.z

		Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float43 = float4x42.c1

		Unity.Entities.Entity entity = commandBuffer.Instantiate()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkLoadedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>FindNewChunkObjectOwnersJob_Build_entityQuery = constant32
		this._RequiredQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindNewChunkObjectOwnersJob_Build", {'constant43' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindNewChunkObjectOwnersJob_Build_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobRunWithoutJobSystemDelegate..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant53 = 1
		ulong local26 = 0
		ulong local27 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnObjects_LambdaJob0", {'constant53' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnObjects_LambdaJob0_profilerMarker = intPtr2
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local29[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_5 = constant61
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindNewChunkObjectOwnersJob_Build_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkLoadedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	static System.Void Initialize$<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build_RunWithoutJobSystem_00000F44$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkObjectManager
	static System.Void Initialize$<>c__DisplayClass_SpawnObjects_LambdaJob0_RunWithoutJobSystem_00000F4C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


