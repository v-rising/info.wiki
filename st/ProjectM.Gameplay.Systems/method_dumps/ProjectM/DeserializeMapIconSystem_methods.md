Type: DeserializeMapIconSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(DeserializeMapIconSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetupMapIconPositions_entityQuery = this.<>SetupMapIconPositions_entityQuery
		ulong local9 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SetupMapIconPositions_profilerMarker = this.<>SetupMapIconPositions_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions>(local5, <>SetupMapIconPositions_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant13 != 0)
            goto INSN_18148A9B0
        endif
		return

		INSN_18148A9B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.DeserializeMapIconSystem.<>GetEntityQuery_ForSetupMapIconPositions_From()
		this.<>SetupMapIconPositions_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetupMapIconPositions", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetupMapIconPositions_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetupMapIconPositions_From(Unity.Entities.ComponentSystemBase componentSystem)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MapIconPosition>()
		local5[1] = componentType2
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MapIconPosition>()
		local10[0] = componentType3

		.SetChangedVersionFilter(local10) //(ComponentType[] componentType)
		componentSystem. = local9
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem
	static System.Void Initialize$<>c__DisplayClass_SetupMapIconPositions_RunWithoutJobSystem_00000865$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


