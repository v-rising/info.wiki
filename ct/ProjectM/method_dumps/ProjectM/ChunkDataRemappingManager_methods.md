Type: ChunkDataRemappingManager


	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID> GetDropTableByChunkLookup()
		this. = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID> GetRandomizedSpawnChainByChunkLookup()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	ProjectM.ChunkRemappingLookup`1<StunLocalization.LocalizationKey> GetMapIconNameByChunkLookup()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 capacity, Allocator allocator)
		ulong local2 = 0
		this._ReplacedDropTablesByChunk = local1
		System.Int32 4 = 4

		..ctor(512, 4) //(Int32 capacity, Allocator allocator)
		ulong local3 = 0
		this._ReplacedRandomizedSpawnChainsByChunk = local2
		System.Int32 32 = 32
		System.Int32 4 = 4

		..ctor(32, 4) //(Int32 capacity, Allocator allocator)
		this._ReplacedMapIconNamesByChunk = local3

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		this._MapIconNamesReplaced = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 112 = 112

		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceDropTableElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.ReplaceDropTableElement>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceRandomizedSpawnChainElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.ReplaceRandomizedSpawnChainElement>()
		  = bufferFromEntity2.
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> _ReplacedDropTablesByChunk = this._ReplacedDropTablesByChunk
		Unity.Collections.NativeHashMap`2<ProjectM.ChunkRemapping`1<ProjectM.PrefabGUID>,ProjectM.PrefabGUID> _ReplacedRandomizedSpawnChainsByChunk = this._ReplacedRandomizedSpawnChainsByChunk

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local21 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant37 != 0)
            goto INSN_1823E499D
        endif

		.WriteToDisplayClass()

		Unity.Entities.BufferFromEntity`1<Unity.Scenes.ResolvedSectionEntity> bufferFromEntity3 = .GetBufferFromEntity<Unity.Scenes.ResolvedSectionEntity>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.TerrainChunkMetadata>()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapIconNameOverride> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.Terrain.MapIconNameOverride>()
		  = bufferFromEntity4.

		System.Boolean boolean = .HasSingleton<ProjectM.Terrain.WorldAssetSingleton>()

		if (boolean == False)
            goto INSN_1823E497D
        endif
		. = 1

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.WorldAssetChunks> buffer = .GetBuffer<ProjectM.Terrain.WorldAssetChunks>()
		ulong local41 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1823E497D
        endif

		T item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		T item3 = .Item
		ulong local49 = 0

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1823E4962
        endif

		T item4 = .Item
		  = .

		T item5 = .Item
		  = .

		.Add()
		local49 += 1

		System.Int32 length3 = .Length

		INSN_1823E4962:
		local41 += 1

		System.Int32 length4 = .Length

		INSN_1823E497D:
		return
		throw new System.NullReferenceException()

		INSN_1823E499D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	System.Void OnCreateForCompiler()

		if (constant1 == 0)
		endif
        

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
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ChunkDataRemappingManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldAssetSingleton>()
		local20[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldAssetSingleton_11 = constant46
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChunkDataRemappingManager
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.ChunkDataRemappingManager
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B3F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


