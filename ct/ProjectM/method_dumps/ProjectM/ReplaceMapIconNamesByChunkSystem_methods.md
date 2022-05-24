Type: ReplaceMapIconNamesByChunkSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ChunkDataRemappingManager existingSystem = world.GetExistingSystem<ProjectM.ChunkDataRemappingManager>()
		this._ChunkDataRemappingManager = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ProjectM.ChunkDataRemappingManager _ChunkDataRemappingManager = this._ChunkDataRemappingManager

		ProjectM.ChunkRemappingLookup`1<StunLocalization.LocalizationKey> mapIconNameByChunkLookup = .GetMapIconNameByChunkLookup()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ReplaceMapIconNamesByChunk_entityQuery = this.<>ReplaceMapIconNamesByChunk_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ReplaceMapIconNamesByChunk_profilerMarker = this.<>ReplaceMapIconNamesByChunk_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk>(local10, <>ReplaceMapIconNamesByChunk_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant17 != 0)
            goto INSN_1825C2EAA
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_1825C2EAA:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapIconData>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ReplaceMapIconNamesByChunk_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ReplaceMapIconNamesByChunkSystem/ProjectM.<>c__DisplayClass_ReplaceMapIconNamesByChunk.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ReplaceMapIconNamesByChunk", {'constant42' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ReplaceMapIconNamesByChunk_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForReplaceMapIconNamesByChunk_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapIconData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceMapIconNamesByChunkSystem
	static System.Void Initialize$<>c__DisplayClass_ReplaceMapIconNamesByChunk_RunWithoutJobSystem_00000DAF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


