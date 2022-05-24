Type: CheckSpawnTagWithoutPrefabGuidSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(local5, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant12 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem
	System.Void <OnUpdate>b__0_0(Unity.Entities.Entity entity)
		System.Object[] local3 = new System.Object[5]

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		if (isServerWorld == False)
		endif
        

		if ("Server" == 0)
            goto INSN_182947001
        endif

		if (isServerWorld == False)
            goto INSN_1829471CB
        endif

		INSN_182947001:
		local3[0] = "Server"

		if (isServerWorld == False)
            goto INSN_18294704F
        endif

		if (isServerWorld == False)
            goto INSN_1829471EB
        endif

		INSN_18294704F:
		local3[1] = isServerWorld

		if (entity == 0)
            goto INSN_1829470A4
        endif

		if (entity == 0)
            goto INSN_18294720B
        endif

		INSN_1829470A4:
		local3[2] = entity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		System.String entityInfo = debug.GetEntityInfo(entity) //(Entity entity)

		if (entityInfo == 0)
            goto INSN_18294710F
        endif

		if (entityInfo == 0)
            goto INSN_18294722B
        endif

		INSN_18294710F:
		local3[3] = entityInfo

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager2, entity) //(EntityManager entityManager, Entity entity)

		if (debugName == 0)
            goto INSN_182947160
        endif

		if (debugName == 0)
            goto INSN_18294724B
        endif

		INSN_182947160:
		local3[4] = debugName

		System.String string = System.String.Format("{0} Found an entity with SpawnTag but that didn't have PrefabGUID. This is weird. Entity: {1}:{2} {3} {4}", local3) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1829471CB:

		INSN_1829471EB:

		INSN_18294720B:

		INSN_18294722B:

		INSN_18294724B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant14 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant14' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckSpawnTagWithoutPrefabGuidSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PrefabGUID>()
		local6[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Static>()
		local6[1] = componentType3
		entityQueryDesc.None = local6
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()


