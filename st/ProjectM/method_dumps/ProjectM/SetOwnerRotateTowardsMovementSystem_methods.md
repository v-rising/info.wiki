Type: SetOwnerRotateTowardsMovementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Spawn_entityQuery = this.<>Spawn_entityQuery
		ulong local25 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Spawn_profilerMarker = this.<>Spawn_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant29 != 0)
            goto INSN_1848D780F
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1848D780F:



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.SetOwnerRotateTowardsMovementSystem.<>GetEntityQuery_ForSpawn_From()
		this.<>Spawn_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SetOwnerRotateTowardsMovementSystem/ProjectM.<>c__DisplayClass_Spawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Spawn", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Spawn_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SetOwnerRotateTowardsMovement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SetOwnerRotateTowardsMovementSystem/Modification>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetOwnerRotateTowardsMovementSystem
	static System.Void Initialize$<>c__DisplayClass_Spawn_RunWithoutJobSystem_00001413$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


