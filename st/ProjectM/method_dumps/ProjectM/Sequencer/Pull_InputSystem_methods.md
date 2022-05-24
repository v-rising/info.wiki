Type: Pull_InputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	System.Void OnUpdate()
		System.Int32 104 = 104

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize(this) //(Pull_InputSystem componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Pull_InputJob_entityQuery = this.<>Pull_InputJob_entityQuery
		ulong local10 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Pull_InputJob_profilerMarker = this.<>Pull_InputJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant17 != 0)
            goto INSN_184AEB771
        endif
		return

		INSN_184AEB771:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	System.Void <OnUpdate>b__0_0(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_Input& pullInput)
		ulong local3 = 0

		LambdaForEachDescriptionConstructionMethods.ThrowCodeGenInvalidMethodCalledException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Pull_Input>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Pull_InputJob_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Pull_InputJob", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Pull_InputJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPull_InputJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.Pull_Input>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_InputSystem
	static System.Void Initialize$<>c__DisplayClass_Pull_InputJob_RunWithoutJobSystem_00001DD5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


