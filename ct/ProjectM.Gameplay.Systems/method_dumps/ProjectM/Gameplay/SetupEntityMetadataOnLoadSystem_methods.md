Type: SetupEntityMetadataOnLoadSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		ProjectM.Gameplay.EntityMetadataSystem existingSystem = world.GetExistingSystem<ProjectM.Gameplay.EntityMetadataSystem>()
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata> _ActiveMetadatas = existingSystem._ActiveMetadatas

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetupEntityMetadataOnPersistenceLoad_entityQuery = this.<>SetupEntityMetadataOnPersistenceLoad_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SetupEntityMetadataOnPersistenceLoad_profilerMarker = this.<>SetupEntityMetadataOnPersistenceLoad_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad>(local10, <>SetupEntityMetadataOnPersistenceLoad_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant19 != 0)
            goto INSN_1824A1275
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		.AddComponent<ProjectM.Gameplay.EntityMetadata>()
		return
		throw new System.NullReferenceException()

		INSN_1824A1275:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem.<>GetEntityQuery_ForSetupEntityMetadataOnPersistenceLoad_From()
		this.<>SetupEntityMetadataOnPersistenceLoad_entityQuery = constant8
		this._LoadedQuery = constant9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant19 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetupEntityMetadataOnPersistenceLoad", {'constant19' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetupEntityMetadataOnPersistenceLoad_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetupEntityMetadataOnPersistenceLoad_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.EntitySpawnedMetadata>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Gameplay.EntityMetadata>()
		local8[0] = componentType4
		entityQueryDesc.None = local8
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem
	static System.Void Initialize$<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad_RunWithoutJobSystem_00000F7B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


