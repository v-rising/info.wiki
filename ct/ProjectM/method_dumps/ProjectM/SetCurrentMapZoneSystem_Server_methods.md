Type: SetCurrentMapZoneSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.WorldZoneCollectionQueries worldZoneCollectionQueries = ProjectM.WorldZoneCollectionQueries.Create()
		this._WorldZoneCollectionQueries = constant8
		Unity.Entities.EntityQuery zoneQuery = worldZoneCollectionQueries.ZoneQuery
		this._WorldZoneCollectionQueries.ZoneQuery = zoneQuery
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		ProjectM.WorldZoneCollectionQueries _WorldZoneCollectionQueries = this._WorldZoneCollectionQueries
		Unity.Entities.EntityQuery zoneQuery = this._WorldZoneCollectionQueries.ZoneQuery

		ProjectM.WorldZoneCollection worldZoneCollection = ProjectM.WorldZoneCollection.Create()
		Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId> worldZoneIds = worldZoneCollection.WorldZoneIds
		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> terrainChunkMetadatas = worldZoneCollection.TerrainChunkMetadatas
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local28 = 1
		ulong local29 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant29 != 0)
            goto INSN_18212FA70
        endif

		if (local28 == 0)
            goto INSN_18212F92A
        endif
		System.UInt32 local31 = local28 - 1

		INSN_18212F92A:

		.WriteToDisplayClass()

		Unity.Entities.Entity userMapZoneDataPrefab = .UserMapZoneDataPrefab

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18212F9FE
        endif

		T current = .Current

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.SetCurrentMapZoneSystem_Server.InstantiateMapEntity()

		INSN_18212F9FE:

		.Dispose()

		if (constant48 != 0)
            goto INSN_18212FA7B
        endif

		.Dispose()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_18212FA70:

		INSN_18212FA7B:



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	static System.Void InstantiateMapEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity mapZoneDataPrefab, Unity.Entities.Entity userEntity, ProjectM.Terrain.WorldZoneId zoneId)

		Unity.Entities.Entity entity = .Instantiate(mapZoneDataPrefab) //(Entity srcEntity)
		ulong local7 = 0
		ulong local8 = 0

		..ctor(userEntity) //(Entity parent)

		.SetComponentData<ProjectM.Attach>(entity, local8) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZonePackedRevealElement> buffer = .GetBuffer<ProjectM.UserMapZonePackedRevealElement>(entity) //(Entity entity)

		.ResizeUninitialized(0x2000) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.UserMapZonePackedRevealElement>()
		ulong local11 = 0

		[instruction error - managed method being called is null]

		.SetComponentData<ProjectM.Terrain.WorldZoneId>(entity, local11) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZoneElement> buffer2 = .GetBuffer<ProjectM.UserMapZoneElement>(entity) //(Entity entity)

		System.Int32 int32 = .Add(entity) //(T elem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.SetCurrentMapZoneSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SetCurrentMapZoneSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CurrentMapZone>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserMapZoneElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetCurrentMapZoneSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001344$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


