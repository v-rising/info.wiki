Type: SpawnChainDestroyedChildTransitionsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	System.Void OnUpdate()

		this.CreateEventsForDestroyedChildren()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	System.Void CreateEventsForDestroyedChildren()
		. = 18446744073709551614
		System.Int32 120 = 120
		ulong local5 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlacementDestroyData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlacementDestroyData>()
		ulong local9 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0

		[instruction error - managed method being called is null]
		ulong local13 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local9) //(SpawnChainDestroyedChildTransitionsSystem componentSystem, <>c__DisplayClass1_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SpawnChain_ListenForDestroyedChildren_entityQuery = this.<>SpawnChain_ListenForDestroyedChildren_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SpawnChain_ListenForDestroyedChildren_profilerMarker = this.<>SpawnChain_ListenForDestroyedChildren_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant33 != 0)
            goto INSN_181E2A552
        endif

		.WriteToDisplayClass(local9) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return

		INSN_181E2A552:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainChild>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>SpawnChain_ListenForDestroyedChildren_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SpawnChainDestroyedChildTransitionsSystem/ProjectM.<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnChain_ListenForDestroyedChildren", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnChain_ListenForDestroyedChildren_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnChain_ListenForDestroyedChildren_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainChild>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainDestroyedChildTransitionsSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnChain_ListenForDestroyedChildren_RunWithoutJobSystem_00001889$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


