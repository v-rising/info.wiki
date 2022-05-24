Type: SubScenePrefabSpawnerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._NeutralTeam = constant16

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		ulong local13 = 0
		this._ServerTime = constant20
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._RequiredPrefabs = local13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void OnUpdate()
		ulong local6 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        T singleton = .GetSingleton()
		        ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		        [instruction error - managed method being called is null]
		        Unity.Entities.EntityQuery _NetworkedQuery = this._NetworkedQuery

		        .DestroyEntity(_NetworkedQuery) //(EntityQuery entityQuery)
		        Unity.Entities.EntityQuery _SpawnChainQuery = this._SpawnChainQuery

		        .DestroyEntity(_SpawnChainQuery) //(EntityQuery entityQuery)
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		        ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors dataAccessors = ProjectM.NetworkedSubScenePrefabSpawning/DataAccessors.Create()
		          = dataAccessors.

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>SpawnNetworkedSubScenePrefabs_entityQuery = this.<>SpawnNetworkedSubScenePrefabs_entityQuery
		        ulong local41 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>SpawnNetworkedSubScenePrefabs_profilerMarker = this.<>SpawnNetworkedSubScenePrefabs_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs>()
		        System.Int64 local47 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant49 != 0)
                    goto INSN_182C242B3
                endif

		        if (local47 == 0)
                    goto INSN_182C2419E
                endif
		        System.UInt32 local49 = local47 - 1

		        INSN_182C2419E:

		        .WriteToDisplayClass()

		        [instruction error - managed method being called is null]

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local56 = 0

		        System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled2 == False)
                    goto INSN_182C24218
                endif
		         += 8

		        INSN_182C24218:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs>()

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant65 != 0)
                    goto INSN_182C242BE
                endif

		        .WriteToDisplayClass()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_182C242B3:

		    INSN_182C242BE:



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void ConvertNetworkedPrefabsOnDemand()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	static System.Void FindRequiredNetworkedChildrenRecursively(Unity.Collections.NativeList`1<ProjectM.PrefabGUID> requiredPrefabs, ProjectM.PrefabGUID prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren> getNetworkedPrefabChildren)
		ulong local4 = 0

		requiredPrefabs.Add()

		System.Boolean boolean = prefabLookupMap.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = getNetworkedPrefabChildren.HasComponent(local4) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.Tiles.NetworkedPrefabChildren item = getNetworkedPrefabChildren.Item

		        ProjectM.Tiles.NetworkedPrefabChildrenData value = .Value

		        if ( > local4)

		            ProjectM.Tiles.NetworkedPrefabData item2 = value.Item
		            Unity.Entities.LookupCache m_Cache = getNetworkedPrefabChildren.m_Cache

		            ProjectM.SubScenePrefabSpawnerSystem.FindRequiredNetworkedChildrenRecursively()
		            local4 += 1
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SubSceneNetworkedPrefab>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>SpawnNetworkedSubScenePrefabs_entityQuery = constant32
		this._NetworkedQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnNetworkedSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnNetworkedSubScenePrefabs", {'constant43' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnNetworkedSubScenePrefabs_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local25[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SubSceneSpawnChainPrefab>()
		local25[1] = componentType4
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>SpawnSpawnChainSubScenePrefabs_entityQuery = constant65
		this._SpawnChainQuery = constant66
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SubScenePrefabSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant76 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnSpawnChainSubScenePrefabs", {'constant76' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnSpawnChainSubScenePrefabs_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnNetworkedSubScenePrefabs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SubSceneNetworkedPrefab>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnSpawnChainSubScenePrefabs_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SubSceneSpawnChainPrefab>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnNetworkedSubScenePrefabs_RunWithoutJobSystem_00001B68$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubScenePrefabSpawnerSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnSpawnChainSubScenePrefabs_RunWithoutJobSystem_00001B71$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


