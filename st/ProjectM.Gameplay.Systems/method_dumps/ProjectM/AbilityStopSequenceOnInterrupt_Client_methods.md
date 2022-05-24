Type: AbilityStopSequenceOnInterrupt_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._SequencesToDestroy = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	System.Void OnUpdate()
		System.Int32 104 = 104
		Unity.Collections.NativeList`1<ProjectM.SequenceState> _SequencesToDestroy = this._SequencesToDestroy

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>StopSequenceOnInterrupt_entityQuery = this.<>StopSequenceOnInterrupt_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>StopSequenceOnInterrupt_profilerMarker = this.<>StopSequenceOnInterrupt_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt>()
		ulong local17 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 != 0)
            goto INSN_180EC4045
        endif

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_180EC4029
        endif

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_180EC4018
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.SequenceState item = .Item

		ProjectM.Shared.DestroyUtility.Destroy()
		local17 += 1

		System.Int32 length3 = .Length

		INSN_180EC4018:

		.Clear()

		INSN_180EC4029:
		return

		INSN_180EC4045:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>StopSequenceOnInterrupt_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("StopSequenceOnInterrupt", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>StopSequenceOnInterrupt_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForStopSequenceOnInterrupt_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client
	static System.Void Initialize$<>c__DisplayClass_StopSequenceOnInterrupt_RunWithoutJobSystem_000001A1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


