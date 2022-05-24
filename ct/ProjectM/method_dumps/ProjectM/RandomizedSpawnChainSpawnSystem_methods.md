Type: RandomizedSpawnChainSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ChunkDataRemappingManager existingSystem = world.GetExistingSystem<ProjectM.ChunkDataRemappingManager>()
		this._ChunkDataRemappingManager = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	System.Void OnUpdate()

		if (constant1 == 0)
		endif
        
		System.Int32 80 = 80
		ulong local5 = 0
		ProjectM.ChunkDataRemappingManager _ChunkDataRemappingManager = this._ChunkDataRemappingManager

		ProjectM.ChunkRemappingLookup`1<ProjectM.PrefabGUID> randomizedSpawnChainByChunkLookup = .GetRandomizedSpawnChainByChunkLookup()
		ulong local11 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RandomizedSpawnChain_SpawnJob_entityQuery = this.<>RandomizedSpawnChain_SpawnJob_entityQuery
		ulong local19 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_1828FF814
        endif
		 += 8

		INSN_1828FF814:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RandomizedSpawnChain_SpawnJob_profilerMarker = this.<>RandomizedSpawnChain_SpawnJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob>()
		System.Int64 local25 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant27 != 0)
            goto INSN_1828FF9C7
        endif

		if (local25 == 0)
            goto INSN_1828FF895
        endif
		System.UInt32 local27 = local25 - 1

		INSN_1828FF895:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local34 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1828FF90C
        endif
		 += 8

		INSN_1828FF90C:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant43 != 0)
            goto INSN_1828FF9D2
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1828FF9C7:

		INSN_1828FF9D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.RandomizedSpawnChainSpawnSystem.<>GetEntityQuery_ForRandomizedSpawnChain_SpawnJob_From()
		this.<>RandomizedSpawnChain_SpawnJob_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_SpawnJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RandomizedSpawnChain_SpawnJob", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RandomizedSpawnChain_SpawnJob_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local14[0] = entityQueryDesc
		System.Int64 local17 = 2
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local18[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RandomizedSpawnChainChild>()
		local18[1] = componentType2
		entityQueryDesc.All = local18

		[instruction error - managed method being called is null]
		this.<>RandomizedSpawnChains_HandleSpawnedChild_entityQuery = constant43
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant53 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RandomizedSpawnChains_HandleSpawnedChild", {'constant53' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RandomizedSpawnChains_HandleSpawnedChild_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRandomizedSpawnChain_SpawnJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.RandomizedSpawnChain>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRandomizedSpawnChains_HandleSpawnedChild_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RandomizedSpawnChainChild>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	static System.Void Initialize$<>c__DisplayClass_RandomizedSpawnChain_SpawnJob_RunWithoutJobSystem_0000182C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem
	static System.Void Initialize$<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild_RunWithoutJobSystem_00001835$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


