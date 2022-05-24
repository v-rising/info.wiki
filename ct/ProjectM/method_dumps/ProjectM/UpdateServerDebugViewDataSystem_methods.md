Type: UpdateServerDebugViewDataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		Unity.Entities.EntityManager entityManager = world.EntityManager
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local6[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		this._AllServerEntitiesDisabled = constant17

		Unity.Entities.World world2 = base.World

		Unity.Entities.EntityManager entityManager2 = world2.EntityManager
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<Unity.Entities.Disabled>()
		local14[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		this._AllServerEntitiesEnabled = constant26

		Unity.Entities.World world3 = base.World

		Unity.Entities.EntityManager entityManager3 = world3.EntityManager
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local22[0] = componentType3

		Unity.Entities.EntityQuery entityQuery3 = .CreateEntityQuery()
		this._AllServerUsers = constant36
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local26[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.Exclude<ProjectM.Dead>()
		local26[1] = componentType5

		[instruction error - managed method being called is null]
		this._FpsCounter = 0
		this._NextFpsTime = 0
		this._AiEnabledQuery = constant45
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		Unity.Entities.World world2 = base.World

		ProjectM.ServerInitializationSystemGroup existingSystem2 = world2.GetExistingSystem<ProjectM.ServerInitializationSystemGroup>()

		Unity.Entities.World world3 = base.World

		ProjectM.ServerSimulationSystemGroup existingSystem3 = world3.GetExistingSystem<ProjectM.ServerSimulationSystemGroup>()

		Unity.Entities.World world4 = base.World

		ProjectM.Network.SetupNetworkIdSystem existingSystem4 = world4.GetExistingSystem<ProjectM.Network.SetupNetworkIdSystem>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local19 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local19, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local19) //(IntPtr markerPtr)

		if (constant30 == 0)

		    .WriteToDisplayClass()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerDebugViewData>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UpdateServerDebugViewDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateServerDebugViewDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerDebugViewData>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


