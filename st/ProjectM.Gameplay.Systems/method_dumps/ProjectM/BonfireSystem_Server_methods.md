Type: BonfireSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 104 = 104
		ulong local4 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime

		System.Boolean allowHex = base.AllowHex
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local19 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant29 != 0)
            goto INSN_1810DDB5D
        endif

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1810DDB2A
        endif

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_1810DDB2A
        endif

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Bonfire componentData = .GetComponentData<ProjectM.Bonfire>()
		System.Single timeToGetToFullStrength = componentData.TimeToGetToFullStrength
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		if (boolean == False)
            goto INSN_1810DDB0F
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		.SetComponentData<ProjectM.Bonfire>()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.BurnContainer componentData2 = .GetComponentData<ProjectM.BurnContainer>(item) //(Entity entity)

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		.SetComponentData<ProjectM.BurnContainer>(item, componentData2) //(Entity entity, T componentData)

		INSN_1810DDB0F:
		local19 += 1

		System.Int32 length3 = .Length

		INSN_1810DDB2A:

		.Dispose()
		return

		INSN_1810DDB5D:



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.BonfireSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.InventoryBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Bonfire>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.BurnContainer>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EditableTileModel>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000002F4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


