Type: InitializeNewSpawnChainSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local7 = 0
		this._ServerTime = constant12
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._RequiredPrefabs = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void OnUpdate()

		this.InitializeNewSpawnChains()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void InitializeNewSpawnChains()
		ulong local7 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		else
		endif
        

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetworkedSpawnChainChild> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.NetworkedSpawnChainChild>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.StaticTransformCompatible>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformIndex> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.StaticTransformIndex>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AutoChainInstanceData>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>InitializeNewSpawnChains_entityQuery = this.<>InitializeNewSpawnChains_entityQuery
		ulong local37 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182963F02
        endif
		 += 8

		INSN_182963F02:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>InitializeNewSpawnChains_profilerMarker = this.<>InitializeNewSpawnChains_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant46 != 0)
            goto INSN_182963FB1
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_182963FB1:



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void ConvertOnDemand()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.InitializeNewSpawnChainSystem.<>GetEntityQuery_ForInitializeNewSpawnChains_From()
		this.<>InitializeNewSpawnChains_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.InitializeNewSpawnChainSystem/ProjectM.<>c__DisplayClass_InitializeNewSpawnChains.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InitializeNewSpawnChains", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InitializeNewSpawnChains_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInitializeNewSpawnChains_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnChainData/ActiveChildElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnChainData/SpawnChainConstants>()
		local4[5] = componentType6
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant40
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InitializeNewSpawnChainSystem
	static System.Void Initialize$<>c__DisplayClass_InitializeNewSpawnChains_RunWithoutJobSystem_0000181A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


