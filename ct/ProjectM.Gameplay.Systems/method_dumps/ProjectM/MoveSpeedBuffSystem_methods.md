Type: MoveSpeedBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem
	System.Void OnUpdate()
		ulong local5 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.World world = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Update_entityQuery = this.<>Update_entityQuery
		ulong local25 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Update_profilerMarker = this.<>Update_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_18240F471
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_18240F471:



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.MoveSpeedBuffSystem.<>GetEntityQuery_ForUpdate_From()
		this.<>Update_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Update", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Update_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdate_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementSpeedBuff>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementSpeedBuffModification>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem
	static System.Void Initialize$<>c__DisplayClass_Update_RunWithoutJobSystem_00000474$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return


