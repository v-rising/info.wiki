Type: MaxHealthBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier orCreateSystem = world.GetOrCreateSystem<ProjectM.PostUpdateBarrier>()
		this._BarrierSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ModificationSystem orCreateSystem2 = world2.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	System.Void OnUpdate()
		System.Int32 104 = 104
		ulong local5 = 0
		System.Int32 120 = 120
		ProjectM.PostUpdateBarrier _BarrierSystem = this._BarrierSystem

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Spawn_entityQuery = this.<>Spawn_entityQuery
		ulong local28 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Spawn_profilerMarker = this.<>Spawn_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn>()
		System.Int64 local34 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant36 != 0)
            goto INSN_1810AD6AD
        endif

		if (local34 == 0)
            goto INSN_1810AD571
        endif
		System.UInt32 local36 = local34 - 1

		INSN_1810AD571:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local42 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1810AD5EC
        endif
		 += 8

		INSN_1810AD5EC:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant53 != 0)
            goto INSN_1810AD6B8
        endif

		[instruction error - managed method being called is null]

		.RemoveComponent<ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification>()
		return
		throw new System.NullReferenceException()

		INSN_1810AD6AD:

		INSN_1810AD6B8:



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.MaxHealthBuffSystem.<>GetEntityQuery_ForSpawn_From()
		this.<>Spawn_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Spawn", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Spawn_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local14[0] = entityQueryDesc
		System.Int64 local17 = 1
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification>()
		local18[0] = componentType
		entityQueryDesc.All = local18
		System.Int64 local20 = 1
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MaxHealthBuff>()
		local21[0] = componentType2
		entityQueryDesc.None = local21

		[instruction error - managed method being called is null]
		this.<>Destroy_entityQuery = constant46
		this._DestroyQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MaxHealthBuffSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local30 = 0
		ulong local31 = 0
		System.Int32 constant57 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Destroy", {'constant57' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Destroy_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MaxHealthBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.MaxHealthBuffSystem/MaxHealthBuffModification>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MaxHealthBuff>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	static System.Void Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00000422$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MaxHealthBuffSystem
	static System.Void Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_0000042B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


